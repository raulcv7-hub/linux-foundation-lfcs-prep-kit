# Text Processing, Regular Expressions, Links, `find`, and Archives

## 1. Globbing vs. Regular Expressions (`BRE`, `ERE`, `PCRE`)

Confusing shell globbing with regular expressions breaks searches and edits silently. Both use `*`, `?`, and `[...]`, yet they run inside different programs with completely different rules for `*`.

- **Shell globbing (pathname expansion)** runs inside Bash (or inside `find -name` and `case`) before a command starts. `*` means "zero or more of any character."
- **Regular expressions (regex)** run inside text-matching engines (`grep`, `sed`, `awk`, Bash `[[ =~ ]]`, `find -regex`). `*` is a quantifier meaning "zero or more repetitions of the preceding atom" — so "zero or more of anything" is `.*`.

### 1.1 Shell Globbing, `extglob`, and Locale Collation

- `*`: zero or more characters (skips names starting with `.` unless matched explicitly or `shopt -s dotglob` is enabled).
- `?`: any single character.
- `[abc]`, `[a-c]`: any single character in the set or range.
- `[!abc]`: any single character **not** in the set (POSIX standard; `[^abc]` works in Bash, fails in `dash`).

Use POSIX named character classes inside `[...]` instead of hardcoded `[a-z]`/`[A-Z]`. Under UTF-8 locales such as `en_US.UTF-8`, collation interleaves lowercase and uppercase letters (`a, A, b, B`) because glibc calls `strcoll(3)` rather than raw byte comparison `strcmp(3)`. Prefix `LC_ALL=C` whenever strict ASCII byte order (`A-Z` before `a-z`) is needed:

- `[[:alnum:]]`: letters and digits.
- `[[:alpha:]]`: letters only.
- `[[:digit:]]`: decimal digits `0–9`.
- `[[:lower:]]` / `[[:upper:]]`: lowercase / uppercase letters.
- `[[:punct:]]`: punctuation characters.
- `[[:space:]]`: whitespace (space, tab, newline, etc.).

Bash glob extensions:

- `shopt -s extglob`: enables `?(pat)` (0 or 1), `*(pat)` (0+), `+(pat)` (1+), `@(pat1|pat2)` (exactly 1), and `!(pat)` (anything except `pat`, e.g., `rm -f -- !(keep.txt)`).
- `shopt -s globstar`: enables `**` to traverse subdirectories recursively (`ls **/*.conf`).

Always single-quote patterns passed to `grep`, `sed`, `awk`, or `find` so Bash never expands them against files in your current directory first. *(Brace expansion `{a,b,c}` generates strings before globbing and works even when paths do not exist on disk.)*

### 1.2 Regex Dialects: `BRE` vs. `ERE` vs. `PCRE`

Shared building blocks: `.` (any single character except newline), `^` / `$` (start / end of line), `\<` / `\>` or `\b` (word boundary), `[abc]` / `[^abc]` (inside brackets `.`, `*`, `+` are literal), quantifiers (`?`, `*`, `+`, `{m}`, `{m,}`, `{m,n}`), grouping/captures `(...)` with backreferences `\1`–`\9`, alternation `|`, and backslash escaping `\`.

| Feature | BRE (Basic) | ERE (Extended) | PCRE (Perl-compatible) |
| :--- | :--- | :--- | :--- |
| Tools | Default `grep`, default `sed` | `grep -E`, `sed -E`, `awk`, Bash `[[ =~ ]]`, `find -regextype posix-extended` | `grep -P` (GNU grep with PCRE2) |
| Groups & backrefs | `\(abc\)`, `\1` | `(abc)`, `\1` (not standard `awk`) | `(abc)`, `(?:abc)`, `\1` |
| Alternation (`OR`) | `\|` (GNU extension) | `\|` is literal; `|` alternates | `|` alternates |
| `+`, `?`, `{m,n}` | Must escape: `\+`, `\?`, `\{m,n\}` | Native; escaping makes them literal | Native plus lazy `+?`, `*?`, `??` |
| Shorthands & lookarounds | POSIX classes only | POSIX classes only | `\d`, `\w`, `\s`, `(?<=...)`, `(?=...)` |

### 1.3 Under the Hood: Finite Automata vs. Backtracking Engines (ReDoS)

Not all regex engines execute with the same performance guarantees:

- **Thompson NFA / DFA engines** (`awk`, and `grep -E` when no backreferences exist): track all candidate match states in parallel as each byte streams past, guaranteeing **linear `O(N)` time** relative to input length — safe against untrusted logs.
- **Backtracking NFA engines** (`grep -P` / PCRE2, or `grep -E` once `\1` backreferences appear): recursively try one branch and rewind on mismatch. They unlock lookbehinds and lazy quantifiers, yet pathological nested quantifiers such as `(a+)+b` against `"aaaaaaaaaaaaac"` trigger exponential `O(2^N)` CPU stalls (*catastrophic backtracking* / ReDoS).

Use `grep -F` for literal strings (uses Boyer-Moore/Aho-Corasick byte matching with zero regex overhead) and `grep -E` for general patterns; reserve `grep -P` for extractions that truly need lookarounds or `\d`/`\s`.

GNU `grep 3.8+` (default on both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10) emits `obsolescent` warnings on `stderr` for `egrep`/`fgrep` and warns on stray backslashes before ordinary characters (like `\/` or `\-`). Always write `grep -E` and `grep -F`.

---

## 2. Filtering, Transforming, and Comparing Text Streams

### 2.1 `grep`: Pattern Filtering

Engine selectors: `-G` (BRE default), `-E` (ERE), `-F` (fixed literal string — ignores regex metacharacters like `.` or `[`), `-P` (PCRE2). Search compressed logs directly without unpacking via `zgrep` (`.gz`), `xzgrep` (`.xz`), and `bzgrep` (`.bz2`).

High-value flags:

- `-i`: case-insensitive match.
- `-v`: invert match (strip comments and blank lines: `grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config`).
- `-w` / `-x`: match whole word / whole line.
- `-n`: show line numbers. `-c`: count matching lines per file.
- `-H` / `-h`: force / suppress filename prefix.
- `-l` / `-L`: print only filenames with / without matches.
- `-o`: print only the matched substring (ideal for extracting IPs or tokens).
- `-q`: quiet mode; exits `0` immediately upon the **first** match with zero output (fast for `if grep -q ...`).
- `-A N` / `-B N` / `-C N`: lines after / before / around each match.
- `-r` vs. `-R`: `-r` follows symlinks only if passed directly on the command line; `-R` follows every symlink encountered inside subdirectories. Pair with `--include='*.conf'` and `--exclude-dir=.git`.
- `-Z`: terminate `-l` filenames with NUL (`\0`) for safe piping into `xargs -0`.

```bash
grep -Rni --include='*.conf' 'PermitRootLogin' /etc/ssh/
grep -Po '(?<=ip=)[0-9.]+' access.log              # PCRE lookbehind extracts IP only
grep -E '^(.*)\1$' /usr/share/dict/words          # Backreference matches doubled words
```

*(Outside the LFCS exam environment, modern tools such as `rg` (ripgrep) and `fd` offer fast `.gitignore`-aware defaults; always master `grep` and `find` because servers and exams ship them universally.)*

### 2.2 `sed`: Line-Oriented Stream Editor

`sed` reads one line at a time (stripping `\n`) into its **pattern space**, runs every matching command in order, prints the pattern space plus `\n` (unless `-n` is passed), clears it, and advances to the next line. *(A secondary buffer called **hold space** allows rare multi-line edits with `h`/`H`/`g`/`G`, though `awk` is far clearer for multi-line logic.)*

Flags:

- `-n`: suppress automatic output (pair with explicit `p`).
- `-E`: enable ERE syntax (eliminates `\(` `\)` `\+` escaping).
- `-f script.sed`: read commands from file.
- `-i` / `-i.bak`: in-place edit (no space between `-i` and `.bak`). **Inode and symlink trap:** `sed -i` creates a brand-new temporary file and calls `rename(2)` over the original path, assigning a **new inode**. That silently breaks hard links and replaces symlinks with detached regular files unless `--follow-symlinks` is supplied.

Addresses:

- Line numbers: `5p`, `$p` (last line).
- Ranges: `1,13p`, `/BEGIN/,/END/p`.
- GNU steps/offsets: `1~5p` (every 5th line starting at 1), `1,+4p` (line 1 plus 4 following lines).
- Negation: `/^#/!p`.

Commands:

- `s/pattern/replacement/flags`: flags `g` (all matches on line), `2` (2nd match only), `i` (case-insensitive), `p` (print only lines changed — pairs with `-n`), `w file` (write changed lines). Replacement tokens: `&` (whole match), `\1`–`\9` (captures). Swap delimiter (`s|/var/www|/srv/www|g`) to avoid escaping slashes.
- `d`: deletes pattern space and immediately skips to the next line. **Trap:** `sed -n '/^#/d' file` prints zero lines because `-n` disabled printing of surviving lines; omit `-n` (`sed '/^#/d' file`).
- `p` (print), `q` (exit immediately, e.g., `sed '12q' file`), `y/src/dst/` (character-by-character transliteration), `a\` (append after), `i\` (insert before), `c\` (replace entire line), `{ cmd1; cmd2; }` (group under one address).

```bash
sed -n '1,13p;40p' file.txt
sed -E 's/^([A-Za-z]+), ([A-Za-z]+)/\2 \1/' names.txt
sed -i.bak -E '/^#?PasswordAuthentication/c\PasswordAuthentication no' /etc/ssh/sshd_config
```

### 2.3 `awk`: Record- and Field-Oriented Language

Unlike `sed`, `awk` splits each input record (`$0`) into fields (`$1`, `$2`, ..., `$NF`). Minimal Ubuntu installs may symlink `awk` to `mawk` (`gawk` is installable for GNU extensions like `BEGINFILE`/`ENDFILE` and `-i inplace`), whereas Rocky/AlmaLinux 10 ships `gawk`.

Execution blocks: `BEGIN { ... }` (runs once before input), `pattern { action }` (runs per matching record; omitting `{ action }` defaults to `{ print $0 }`), and `END { ... }` (runs once after EOF).

Built-in variables: `$0` (full record), `$1`–`$NF` (fields; `$(NF-1)` second-to-last), `NF` (field count), `NR` (cumulative record number across all files), `FNR` (record number inside the current file, resetting to `1` per file), `FS` / `-F regex` (default `FS=" "` trims leading/trailing blanks and splits on runs of spaces/tabs; explicit `-F:` or `-F '[ =]+'` applies literal/ERE delimiters), `OFS`/`ORS`/`RS`, and `FILENAME`.

```bash
awk -F: '$3 >= 1000 && $1 != "nobody" { printf "%s -> %s\n", $1, $7 }' /etc/passwd
awk -F: -v u="$TARGET_USER" '$1 == u { print $6 }' /etc/passwd
# Single-pass two-file join: NR == FNR holds true only while reading the FIRST file
awk 'NR==FNR { team[$1]=$2; next } $1 in team { print $0, team[$1] }' lookup.txt events.txt
# Aggregation using associative array
ps aux | awk '/nginx/ { sum += $6 } END { printf "RSS: %.1f MiB\n", sum/1024 }'
```

Never interpolate `$shell_var` inside single-quoted `awk` code; pass variables safely with `-v`.

### 2.4 Columnar, Sorting, Diff, Binary, and Rename Tools

| Tool | Key flags | Critical traps |
| :--- | :--- | :--- |
| `cut` | `-d ','`, `-f 2,3` or `2-4`, `-c 1-10`, `--complement` | `-d ' '` splits on every single space, breaking aligned output like `ps aux`; use `awk` |
| `tr` | `-d` delete, `-s` squeeze repeats, `tr 'a-z' 'A-Z'` | Reads `stdin` only (`tr ',' ';' < file.csv`, never `tr ',' ';' file.csv`) |
| `sort` | `-n` numeric, `-h` human sizes, `-r` reverse, `-u` unique, `-t ':'`, `-k M,N`, `-o file` | `-k 2` sorts from field 2 through EOL — use **`-k 2,2`** for field 2 only. Always add `LC_ALL=C` for byte order |
| `uniq` | `-c` count, `-d` duplicates only, `-u` non-repeated only, `-i` | Collapses adjacent identical lines only — always `sort` first |
| `wc` / `nl` | `wc -l`/`-w`/`-c`/`-m`; `nl -ba` | `wc -l < file` omits the filename |
| `diff` / `patch` | `diff -u old new`, `-ur` dirs, `-q`; `patch -p1 < fix.patch` | Prefer unified `-u` format for readable config diffs |
| `comm` | `-1`/`-2`/`-3` suppress col 1/2/3 | Requires pre-sorted inputs (`comm -23 <(LC_ALL=C sort a) <(LC_ALL=C sort b)`) |
| `join` / `paste` | `join -1 2 -2 1 -t:`; `paste -d:` | `join` requires pre-sorted key fields |
| `split` | `-l 1000`, `-b 50M`, `-n 4` | Reassemble via `cat x* > restored` |
| `fmt` / `expand` | `fmt -u`, `expand -t 4` (`unexpand` reverses) | Wrap / tab conversion |
| `od` / `xxd` / `hexdump` | `od -bc`, `hexdump -C`, `xxd` | Exposes hidden `\r\n` CRLF (`0d 0a`) and UTF-8 BOM (`ef bb bf`) |
| `file` / `touch` | `file -sL`; `touch -d "3 days ago"`, `-r ref` | `file` reads magic bytes, ignoring extensions |
| `rename` | Differs completely by distro | Ubuntu (optional Perl `rename`): `rename -n 's/\.txt$/.md/' *.txt`. Rocky/AlmaLinux (`util-linux`): `rename .txt .md *.txt` (no regex). Portable Bash: `for f in *.txt; do mv -- "$f" "${f%.txt}.md"; done` |

*(Ubuntu 26.04 LTS note: most tools above — `cut`, `tr`, `sort`, `uniq`, `wc`, `nl`, `comm`, `join`, `paste`, `split`, `fmt`, `expand`, `od`, `touch` — run via `rust-coreutils` (`uutils`). Standard flags behave identically; `gnu*`-prefixed binaries remain available if a niche GNU flag ever differs.)*

---

## 3. Inodes, Directories, Hard Links, Symbolic Links, and `rename(2)`

Linux filesystems separate filenames from metadata and data blocks:

- **Directory entry (`dentry`):** maps a filename string to an inode number inside that directory (`ls -i`). Filenames are never stored inside the inode itself. Modern filesystems index large directories using trees rather than linear scans (`htree` hashed B-trees on `ext4`; B+ trees on `XFS`).
- **Inode:** fixed metadata record unique **per filesystem** storing file type (`-`, `d`, `l`, `b`, `c`, `p`, `s`), mode bits, owner UID/GID, hard-link count (`nlink`), byte size, allocated blocks, extent pointers (contiguous block runs on `ext4`/`XFS`), extended attributes (`xattr`/ACLs/SELinux), and four timestamps (`stat <file>`):
  - `atime`: last content read (commonly throttled via `relatime`).
  - `mtime`: last content modification.
  - `ctime`: last inode metadata change (`chmod`, `chown`, `ln`, `mv`, or write) — cannot be faked backward with `touch`.
  - `btime`: creation time (available on `ext4` and modern `XFS`).

| Property | Hard link (`ln target link`) | Symbolic link (`ln -s target link`) |
| :--- | :--- | :--- |
| Inode | Shares exact same inode; increments `nlink` | Separate inode (type `l`) storing target pathname string |
| Target deleted | Data stays intact via `link` (`nlink` decrements) | Becomes dangling/broken (`ENOENT`) |
| Across filesystems | Forbidden (`EXDEV` — inode numbers are per-FS) | Allowed |
| Directories | Forbidden for standard users/tools (prevents loops) | Allowed (`/bin -> usr/bin`) |

### 3.1 Under the Hood: `unlink(2)`, `rename(2)`, and Reclamation

- **Reclamation rule:** `rm` only removes a directory entry and decrements `nlink`. Disk blocks and the inode are freed **only when `nlink == 0` AND open file descriptor count across all processes `== 0`**. A deleted log still held open by a daemon keeps filling disk space until that process closes its FD or restarts.
- **Atomicity of `rename(2)`:** moving or replacing a file within the **same mount** swaps directory pointers atomically inside one metadata operation — readers never observe a half-written file (this is why atomic config updates write to `mktemp` in the same directory and `mv` into place). Across different mounts (for example `/home` -> `/tmp` `tmpfs`), `rename(2)` returns `EXDEV`, forcing `mv` to copy all bytes onto a new inode and unlink the source.

Two frequent symlink traps:

1. Relative symlink targets resolve relative to the **symlink's parent directory**, not your current working directory. Use an absolute target or GNU `ln -sr target link` so `ln` calculates the relative hop cleanly.
2. Overwriting a symlink pointing to a directory: `ln -sf /srv/v2 current` (when `current -> /srv/v1`) dereferences `current` and places `/srv/v1/v2` inside the old directory. Always pass **`-n`** (`--no-dereference`, or `-T`):
   ```bash
   ln -sfn /srv/v2 /srv/current
   readlink -f /srv/current
   unlink /srv/current             # Never append a trailing slash when unlinking a symlink
   ```

Link audits via `find`:

```bash
find /dir -samefile /dir/file                    # Every hard link sharing that inode
find /dir -type f -links +1 -printf '%i %n %p\n' # Multi-linked regular files
find /dir -inum 7404301                          # Locate unprintable filename by inode
find /etc -xtype l                               # Broken/dangling symlinks
```

---

## 4. Filesystem Search (`find` and `plocate`)

### 4.1 Traversal Controls and `-prune`

Global options belong immediately after starting path(s) and before test predicates: `-maxdepth N`, `-mindepth N`, `-xdev` (stay strictly on the starting mount — skips `/proc`, `/sys`, `/dev`, and remote mounts), `-P` (default, do not follow symlinks) vs. `-L`, and `-depth` (children before parent directory; implied by `-delete`).

When skipping subtrees with `-prune`, always include an explicit `-print` on the matching branch — otherwise `find`'s implicit outer `-print` outputs the pruned directory paths too:

```bash
find / \( -path /proc -o -path /sys -o -path /dev \) -prune -o -type f -name '*.conf' -print
```

### 4.2 High-Trap Predicates and Precedence

- Names/paths: `-name '*.conf'`, `-iname`, `-path '*/nginx/*.conf'`, `-regextype posix-extended -regex '.*\.[0-9]+$'`.
- Metadata: `-type f|d|l|b|c|p|s`, `-user`, `-group`, `-nouser`, `-nogroup` (orphans from deleted accounts), `-empty`, `-inum`, `-links +1`.
- **Size rounding trap:** units are `c` (bytes), `k` (KiB), `M` (MiB), `G` (GiB), and `b` (512-byte blocks if omitted). `find` rounds sizes **up** to whole units, so `-size 1M` matches anything from `1 byte` to `1 MiB`! Use `-size +1000000c -size -2000000c` for exact byte ranges.
- **Truncated 24-hour `-mtime` trap:** `-mtime 0` is `0–24h` ago; `-mtime 1` is `24–48h` ago (not "within 1 day"); `-mtime -2` is `< 48h`; `-mtime +2` is **`> 72h`** ago (`(2+1)*24`). Use `-mmin -60` or `-newer ref` / `! -newer ref` for precise cutoffs.
- Permissions (`-perm`): `-perm 644` (exact match), `-perm -020` / `-perm -g=w` (all listed bits set), `-perm /6000` (any listed bit set — e.g., SUID or SGID audit).
- **Boolean precedence:** implicit `-a` (AND) binds tighter than `-o` (OR). Wrap OR branches in `\( ... \)` (spaces inside!) so trailing actions apply to both branches.
- Actions: `-print`, `-print0`, `-ls`, `-printf '%i %n %m %u:%g %p\n'`, `-exec cmd {} \;` (one `fork`/`exec` per match) vs. `-exec cmd {} +` (batched like `xargs`) vs. `-execdir` (executes inside file's parent directory, safer against path races). **Always place `-delete` last** (`find . -delete -name '*.tmp'` wipes everything!).

### 4.3 Indexed Search (`plocate` and `updatedb`)

Both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10 ship `plocate` (`/var/lib/plocate/plocate.db`, refreshed daily via `plocate-updatedb.timer`), replacing legacy `mlocate` from EL9. `/etc/updatedb.conf` (`PRUNEPATHS`, `PRUNEFS`) skips `/tmp`, `/var/tmp`, `/media`, and network mounts. Files created moments ago remain invisible to `locate` until `sudo updatedb` runs — always use `find` for live accuracy.

---

## 5. Archiving, Synchronization, and Raw Block Copies

### 5.1 `tar` (Formats, Compression, and Metadata)

| Flag | Compressor | Extension | Notes |
| :---: | :--- | :--- | :--- |
| *(none)* | — | `.tar` | Instant; only format supporting `-r` append / `-u` update |
| `-z` | `gzip` | `.tar.gz` / `.tgz` | Fast, moderate ratio |
| `-j` | `bzip2` | `.tar.bz2` | Slower, tighter ratio |
| `-J` | `xz` | `.tar.xz` | Slowest compression, highest ratio |
| `--zstd` | `zstd` | `.tar.zst` | Fast + high ratio; multithreaded via `-I 'zstd -T0'` (`zstd` pkg needed) |

Under the hood, classic `ustar` headers truncate long filenames and cannot carry POSIX ACLs or SELinux labels. Modern GNU `tar` stores extended metadata (`--acls --xattrs --selinux`) using **POSIX.1-2001 `pax` extended headers** (`SCHILY.xattr.*` key-value records attached per member).

Rules preventing broken backups:

- Auto-detection works on `-tf` (list) and `-xf` (extract).
- Place `-f` immediately before the archive name (`tar -czvf out.tar.gz src/`, never `-cfvz`). `-f -` streams via `stdin`/`stdout`.
- Anchor relative member paths with `-C /dir` on both create and extract (`tar -czf etc.tar.gz -C /etc ssh`). Extraction strips leading `/` by default unless `-P` is passed.
- Put `--exclude='*.log'` / `--exclude-from=list` **before** source paths.
- Preserve full server metadata (mandatory for ACLs and SELinux labels on Rocky/AlmaLinux 10) by passing **`-p --numeric-owner --acls --xattrs --selinux`** on **both** create and extract.
- Incremental snapshot backups: record state with `--listed-incremental=backup.snar` on full and subsequent incrementals; restore strictly in chronological order passing `--listed-incremental=/dev/null` on each extraction so deleted entries are removed cleanly.

### 5.2 `rsync` (Delta-Transfer Mechanics)

`rsync` mirrors trees locally or over SSH. Over a **network**, it splits existing destination files into fixed blocks, computes a fast weak rolling checksum plus a strong cryptographic digest, and transmits only changed byte ranges (dramatically reducing WAN bandwidth). For **local** copies (`src/` -> `/backup/`), `rsync` defaults to `--whole-file` because reading and rewriting locally is faster than hashing blocks.

- `-a` (`-rlptgoD`) omits hard links, ACLs, and xattrs/SELinux labels — use **`-aHAX`** for full metadata fidelity.
- Always preview with `-n` (`--dry-run`) before adding `--delete`.
- `-P` (`--partial --progress`), `-z` (compress on slow WAN links only), `-e "ssh -p 2222 -i ~/.ssh/id_ed25519"`, `--exclude=...`.
- Trailing-slash rule:
  ```bash
  rsync -a /srv/web/data  /backup/   # Creates /backup/data/...
  rsync -a /srv/web/data/ /backup/   # Copies contents straight into /backup/...
  ```

### 5.3 `dd` (Raw Block I/O)

Copies raw byte streams bypassing filesystem logic completely. Verify `of=/dev/...` with `lsblk` immediately beforehand (`dd` never prompts):

```bash
dd if=/dev/sdb of=/mnt/recovery/sdb.img bs=64K conv=noerror,sync status=progress
dd if=/dev/sdb bs=1M | gzip -c > sdb.img.gz
dd if=/dev/zero of=/mnt/test/bench.bin bs=1M count=256 oflag=direct   # Bypasses Page Cache
# conv=fdatasync / conv=fsync flushes dirty Page Cache to disk before exiting
```

*(Choosing `bs=4K` spawns vastly more syscalls than `bs=1M` or `bs=4M`; match `bs` to modern storage alignment while avoiding `bs` larger than available RAM.)*

---

## 6. Legacy Shifts, Cross-Distro Matrix, and Common Failures

### 6.1 Cross-Distro Matrix

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Core text tools (`sort`/`cut`/`wc`/`od`) | `rust-coreutils` (`uutils`); `cp`/`mv`/`rm` GNU `9.7` | GNU `coreutils` |
| Default `awk` | `mawk` on minimal (`gawk` installable) | `gawk` |
| `locate` package | `plocate` | `plocate` |
| `rename` syntax | Optional Perl `rename 's/a/b/' *` | `util-linux` `rename old new *` |
| Extended metadata during backup | `--acls --xattrs` / `rsync -aHAX` | `--acls --xattrs --selinux` / `rsync -aHAX` |

### 6.2 Common Failure Modes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `find . -name *.conf` fails (`paths must precede expression`) | Bash expanded unquoted `*.conf` | Single-quote: `find . -name '*.conf'` |
| `uniq -c` lists duplicate values repeatedly | `uniq` collapses adjacent lines only | `sort file \| uniq -c \| sort -nr` |
| `sed -i` turns symlink into regular file / breaks hard link | `-i` writes a new temp inode and renames over target | Pass `sed -i --follow-symlinks` or edit `readlink -f` |
| `find /var -name '*.log' -o -name '*.tmp' -delete` deletes only `*.tmp` | `-a` binds tighter than `-o` | Group: `\( -name '*.log' -o -name '*.tmp' \) -delete` |
| `find / -mtime 1` skips files edited 10 hours ago | `-mtime 1` matches `24–48h` ago | Use `-mtime 0`, `-mtime -1`, or `-mmin -1440` |
| `rsync` creates unwanted nested folder at destination | Missing trailing `/` on source path | Add trailing `/` to copy contents; preview with `-n` |
| `egrep`/`fgrep` spam `stderr` warnings | Deprecated in GNU `grep 3.8+` | Use `grep -E` and `grep -F` |

---

## 7. Worked End-to-End Scenario

**Situation:** Before switching a web service from `/srv/releases/v1` to `/srv/releases/v2`, you need to: (1) sum HTTP `502`/`504` bytes per customer from a rotated log joined with a lookup table, (2) update `/srv/releases/v2/nginx.conf` replacing `/var/www` with `/srv/www` without breaking symlinks, (3) flip `/srv/current` cleanly from `v1` to `v2`, and (4) archive `v1` preserving POSIX ACLs, xattrs, and SELinux labels, then verify zero drift against disk.

1. Join customer names and aggregate 5xx bytes in a single linear `awk` pass:
   ```bash
   awk '
     NR==FNR { cust[$1]=$2; next }
     $3 ~ /^(502|504)$/ { bytes[cust[$1] ? cust[$1] : $1] += $4 }
     END { for (k in bytes) printf "%s %d\n", k, bytes[k] }
   ' customers.txt access.log | LC_ALL=C sort -k2,2nr
   ```
2. Update the config using an alternate delimiter while preserving symlink targets:
   ```bash
   sed -i.bak --follow-symlinks 's|/var/www|/srv/www|g' /srv/releases/v2/nginx.conf
   ```
3. Flip `/srv/current` atomically without nesting `v2` inside `v1`:
   ```bash
   ln -sfn /srv/releases/v2 /srv/current
   readlink -f /srv/current
   ```
4. Archive `v1` with relative paths and `pax` extended headers, excluding transient caches, then compare against disk:
   ```bash
   tar --exclude='cache/*' --acls --xattrs --selinux -czpf /var/backups/v1.tar.gz -C /srv/releases v1
   tar --acls --xattrs --selinux -dzf /var/backups/v1.tar.gz -C /srv/releases
   ```
   A silent exit `0` from `tar -d` verifies every file, mode, ACL, and label matches disk.

---

## 8. Offline Manual References

- `man 7 glob`, `man 7 regex`, `man 1 grep`, `man 1 sed`, `man 1 awk`
- `man 1 sort`, `man 1 uniq`, `man 1 cut`, `man 1 tr`, `man 1 comm`, `man 1 join`
- `man 1 find`, `man 1 ln`, `man 1 stat`, `man 2 rename`, `man 2 unlink`
- `man 1 tar`, `man 1 rsync`, `man 1 dd`, `man 1 zstd`