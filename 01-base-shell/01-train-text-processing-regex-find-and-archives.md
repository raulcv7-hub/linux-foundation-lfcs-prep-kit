# Lab: Text Processing, Regex Dialects, Links, `find`, and Archives

Work inside `/tmp/lab02_text` on `ubuntu-node` (Ubuntu 26.04 LTS) and compare `rename`, `awk`, `plocate`, and SELinux metadata preservation on `rocky-node` (Rocky / AlmaLinux 10). Always single-quote regex and glob patterns so Bash never expands them prematurely.

---

## Setup Fixture

```bash
rm -rf /tmp/lab02_text
mkdir -p /tmp/lab02_text/{src/sub,src/node_modules,logs,configs,dst,backup,links_dir,inc_src,inc_restore,ren}
cd /tmp/lab02_text

cat <<'EOF' > configs/sshd_sample.conf
# Sample SSH Config
Port 22
  #Indented comment
#PermitRootLogin prohibit-password
PermitRootLogin yes
PasswordAuthentication yes
AllowUsers alice bob
AllowUsers carol
EOF

cat <<'EOF' > logs/app.log
2026-12-19 09:00:01 INFO  user=alice ip=192.168.10.11 action=login  status=200 bytes=512
2026-12-19 09:01:14 ERROR user=bob   ip=192.168.10.22 action=auth   status=401 bytes=128
2026-12-19 09:02:30 WARN  user=alice ip=192.168.10.11 action=upload status=413 bytes=9048
2026-12-19 09:03:02 ERROR user=root  ip=203.0.113.50  action=auth   status=403 bytes=256
2026-12-19 09:04:45 INFO  user=bob   ip=192.168.10.22 action=read   status=200 bytes=2048
2026-12-19 09:05:12 INFO  user=bob   ip=192.168.10.22 action=read   status=200 bytes=2048
2026-12-19 09:06:00 INFO  user=alice ip=192.168.10.11 action=logout status=200 bytes=64
EOF
gzip -k -f logs/app.log

cat <<'EOF' > logs/names.txt
Might, Matthew B.
Doe, Jane
Smith, John A.
EOF

printf 'alice SRE\nbob DevOps\ncarol Security\n' > logs/lookup.txt
printf 'bob 42\nalice 95\ncarol 78\nbob 12\n' > logs/scores.txt
printf 'Red Beaunes France\nWhite Riesling Germany\nRed Rioja Spain\n' > logs/food_a.txt
printf 'Beaunes Great!\nRiesling Terrible!\nRioja Meh\n' > logs/food_b.txt
printf 'nginx\nsshd\ncron\nufw\n' > logs/list1.txt
printf 'sshd\nfirewalld\nnginx\nchronyd\n' > logs/list2.txt
printf '#!/bin/bash\r\necho CRLF_OK\r\n' > logs/crlf_script.sh
chmod +x logs/crlf_script.sh
printf 'match literal [0].*here\nno match literal 0xxxxhere\n' > logs/fixed_chars.txt

touch src/keep.txt src/temp.tmp src/a1.conf src/A2.conf src/sub/deep.log src/node_modules/ignore.js
dd if=/dev/zero of=src/sub/big.bin bs=1M count=3 status=none
touch -d "3 days ago" src/old_3d.log
touch -d "36 hours ago" src/age_36h.log
touch -d "6 hours ago" src/new_6h.log
truncate -s 1048576 src/exact_1m.bin
printf '0123456789\n' > src/tiny_10b.bin
printf 'keep=1\n#comment\n' > src/sub/app.conf
chmod 0644 src/keep.txt
chmod 0664 src/a1.conf
chmod 4755 src/tiny_10b.bin

echo "f1_data" > inc_src/f1.txt
echo "f2_data" > inc_src/f2.txt
touch ren/r1.txt ren/r2.txt ren/r3.txt
```

---

## Part 1 — Globbing vs. Regex Dialects (`BRE`, `ERE`, `PCRE`, `grep -F`)

1. Inside `src/`, match files starting with `a` followed by a digit using POSIX classes, then files not starting with `k` or `t` using `[!...]`. Test `[^kt]*` under `/bin/sh` (`dash` on Ubuntu 26.04) vs. Bash and compare.
2. Create `src/a src/B src/c src/D`. Compare `ls [a-z]` under your default locale vs. `LC_ALL=C ls [a-z]` confirming collation interleaving (`strcoll` vs `strcmp`). Delete those 4 scratch files.
3. Enable `extglob` in a subshell to list everything in `src/` except `keep.txt`. Enable `globstar` in a subshell to list every `**/*.log` recursively.
4. Match `ERROR` or `WARN` in `logs/app.log` three ways: default `grep` (BRE), `grep -E` (ERE), and `grep -P` (PCRE). With `grep -Po` and a positive lookbehind, extract strictly the IP addresses following `ip=` without printing `ip=`.
5. Test `grep -F '[0].*'` against `logs/fixed_chars.txt` vs `grep -E '[0].*'` to verify `-F` matches literal metacharacters cleanly.
6. Run `egrep 'ERROR|WARN' logs/app.log` and `fgrep 'status=200' logs/app.log` and observe GNU `grep 3.8+` `obsolescent` stderr warnings.

---

## Part 2 — Text Filtering, Editing, and Record Processing

### 2.1 `grep`
1. Print only active directives from `configs/sshd_sample.conf` (stripping blanks plus flush-left and indented `#` comments).
2. Extract `ERROR` lines from `logs/app.log` with line numbers and 1 line of context (`-C 1`), count `INFO` lines, and search `logs/app.log.gz` without decompressing.
3. Use `grep -q` inside an `if` block to detect `PermitRootLogin yes` silently.
4. Recursively search `src/` for `keep=` limited to `*.conf`, skipping `node_modules/`.
5. Create symlink `src/sub/conf_link -> ../../configs` and compare `grep -r PermitRootLogin src/` against `grep -R PermitRootLogin src/`. Delete the symlink afterward.
6. Pipe `grep -lZ alice logs/*` into `xargs -0 -r ls -lh`.

### 2.2 `sed`
1. Copy `configs/sshd_sample.conf` to `out_sshd.conf`.
2. Print lines 1–3 and the last line, then every 2nd line starting at line 1 via GNU step addressing.
3. Swap `"Last, First M."` into `"First M. Last"` across `logs/names.txt` via `sed -E` backreferences.
4. Replace `/var/www` with `/srv/www/public` using an alternate delimiter (zero `\/`).
5. Replace only the second `200` on matching lines of `logs/app.log` (preview changed lines only via `-n` + `p`).
6. Transliterate lowercase to uppercase on line 1 of `logs/list1.txt` with `y///`.
7. Edit `out_sshd.conf` in place with `.bak` backup changing `Port 22` -> `Port 2222` and `PasswordAuthentication yes` -> `PasswordAuthentication no`.
8. Run `sed -n '/^#/d' configs/sshd_sample.conf` (observe 0 lines), then fix it to output active lines only.
9. Create `links_dir/orig.txt` and hard link `links_dir/hard.txt`, record `ls -li`, run `sed -i 's/a/b/' links_dir/orig.txt`, and re-check `ls -li` proving the hard link split into two distinct inodes.
10. Create symlink `links_dir/sym.txt -> orig.txt`, compare `sed -i` without vs. with `--follow-symlinks` (`ls -la links_dir/`).

### 2.3 `awk`
1. Print `username -> shell` from `/etc/passwd` for `UID >= 1000` excluding `nobody`.
2. Print `$NF` and `$(NF-1)` from `logs/app.log`, then split with `-F '[ =]+'` to print pure IP and status columns.
3. Produce a `BEGIN` / main / `END` summary summing `bytes` per user plus grand total and average bytes per request.
4. Pass `TARGET=bob` via `-v` to print only `bob`'s lines prefixed with `NR`.
5. Join `logs/lookup.txt` and `logs/app.log` in one pass using `NR == FNR` so each row displays the user's team (`SRE`, `DevOps`, `Security`).

### 2.4 Columnar, Sort, Diff, Binary, and Rename Tools
1. Compare `ps aux | head -n 5 | cut -d ' ' -f 2` against `awk '{print $2}'`.
2. Replace `,` with `;` and squeeze repeated spaces using `tr` via `stdin`.
3. Sort `logs/scores.txt` numerically descending on field 2 strictly (`-k 2,2`), verify `-o` safe in-place write on a copy, and contrast against bare `-k 2`.
4. Count status frequencies in `logs/app.log` without pre-sorting vs. `LC_ALL=C sort | uniq -c | sort -nr`. Show duplicates (`-d`) and strictly unique lines (`-u`).
5. Print line count of `logs/app.log` with no filename (`wc -l < ...`).
6. Compare `logs/list1.txt` and `logs/list2.txt` via `diff -u` and `comm` (`<(LC_ALL=C sort ...)`).
7. Join `logs/food_a.txt` field 2 with `logs/food_b.txt` field 1 via `join` + `<(sort ...)`. Combine `list1` and `list2` side by side via `paste -d '|'`.
8. Split `src/sub/big.bin` into 1 MiB chunks, reassemble with `cat`, verify matching `sha256sum`, and delete chunks.
9. Inspect `logs/crlf_script.sh` with `file` and `hexdump -C` (or `od -bc`), strip `\r` (`tr -d '\r'`), and verify `./logs/crlf_script.sh` prints `CRLF_OK`.
10. Check `command -v rename && man rename` on both VMs, then rename `ren/*.txt` to `.md` with a portable Bash loop.

---

## Part 3 — Inodes, `rename(2)`, Hard Links, and Symbolic Links

1. Create `links_dir/master.txt` (`original`). Record inode, `nlink`, and all four timestamps with `stat`. Run `chmod 0640 links_dir/master.txt` and verify `ctime` changed while `mtime` stayed constant.
2. **Same-FS vs. cross-FS `rename(2)` test:** record `stat -c %i links_dir/master.txt`, `mv` it to `links_dir/master_moved.txt` (same filesystem -> identical inode!), then on `ubuntu-node` (where `/tmp` is `tmpfs` while `/var/tmp` is disk-backed — verify via `findmnt /tmp /var/tmp`) `mv` a copy from `/var/tmp/inode_mv_test` into `/tmp/inode_mv_test` and confirm the inode **changed** because `EXDEV` forced copy+unlink. Clean up both temp files.
3. Create hard link `links_dir/hard_master.txt` to `links_dir/master_moved.txt`, verify identical inode and `nlink == 2`, delete `master_moved.txt`, confirm `hard_master.txt` survives (`nlink == 1`).
4. Attempt hard-linking directory `src/` and across a filesystem boundary (to `/run` or `/tmp` `tmpfs`) to observe kernel errors.
5. Create `links_dir/sub/`; build a broken relative symlink from the wrong cwd, observe it dangling, and fix cleanly with `ln -sfn` or `ln -sr`.
6. Create `links_dir/rel_v1`, `links_dir/rel_v2`, and `links_dir/current -> rel_v1`. Run `ln -sf rel_v2 links_dir/current` (no `-n`) to observe the misplaced link inside `rel_v1/`, remove it, then switch atomically via `ln -sfn rel_v2 links_dir/current` and verify `readlink -f`.
7. Audit `links_dir/` via `find`: `-samefile`, `-links +1`, and `-xtype l`.

---

## Part 4 — Filesystem Search (`find` and `plocate`)

1. Search `/` for `*.conf` with `-xdev` pruning `/proc`, `/sys`, and `/dev` — omit final `-print` first to see pruned dirs leak, then fix.
2. Search `src/` for `*.log` OR `*.conf` running `-exec ls -lh {} +` — omit `\( ... \)` first to observe precedence bug, then group properly.
3. Confirm rounding trap: `find src -type f -size 1M` matches 11-byte `tiny_10b.bin`. Compare with `-size +1000000c -size -2000000c`.
4. Test `-mtime 0`, `-mtime 1`, `-mtime -1`, `-mtime +1`, and `-mmin -720` across `new_6h.log`, `age_36h.log`, and `old_3d.log`.
5. Test `-perm 664`, `-perm -g=w`, and `-perm /6000` on `src/`.
6. Compare `-exec echo {} \;`, `-exec echo {} +`, and `-execdir ls -l {} \;`.
7. Copy `src/` -> `src_del/` and run `find src_del -name '*.tmp' -delete` safely.
8. Inspect `/etc/updatedb.conf` (`PRUNEPATHS`) and test `locate brand_new_file` immediately after creating `/tmp/lab02_text/brand_new_file`.

---

## Part 5 — Archiving (`tar`), Mirroring (`rsync`), and Raw Copies (`dd`)

1. Archive `src/` using `-C` (no leading path prefix) into `.tar.gz`, `.tar.bz2`, and `.tar.xz` (plus `.tar.zst` using `tar -I 'zstd -T0' -cpf src.tar.zst -C src .` if `zstd` is installed). Compare sizes (`ls -lh`) and list via `tar -tf` without `-z`/`-j`/`-J`.
2. Create uncompressed `plain.tar`, append (`-r`), update (`-u`), and diff (`-d`). Confirm `-r` fails on `.tar.gz`.
3. Create a file carrying a POSIX ACL (`setfacl -m u:nobody:r` — plus custom SELinux label on `rocky-node`), archive once with plain `-cpf` and once with `--acls --xattrs --selinux -cpf` (also inspect raw `pax` strings with `grep -a SCHILY.xattr` on an uncompressed `.tar`!). Extract both into separate dirs and compare `getfacl` (and `ls -Z` on `rocky-node`).
4. Run a 2-step snapshot incremental backup of `inc_src/` (`--listed-incremental=backup/snap.snar`): take `full.tar`, remove `f1.txt`, modify `f2.txt`, add `f3.txt`, take `inc1.tar`, restore chronologically into `inc_restore/` passing `--listed-incremental=/dev/null`, and verify `f1.txt` disappeared while `f2.txt` and `f3.txt` match.
5. Compare `rsync -a src dst/no_slash` vs. `rsync -a src/ dst/with_slash/` (`ls -la`).
6. Remove a file in `src/`, drop `stray.txt` in `dst/with_slash/`, dry-run `rsync -an --delete --exclude='node_modules' --exclude='*.tmp' src/ dst/with_slash/`, then apply live. Verify hard links survive via `rsync -aHAX` on `links_dir/`.
7. Create 20 MiB `backup/raw20m.img` (`dd status=progress`), pipe through `gzip -c` -> `raw20m.img.gz`, restore, and verify identical `sha256sum`. Benchmark 64 MiB with vs. without `oflag=direct` (plus `conv=fdatasync`), then remove benchmark file.

---

## Part 6 — Integrated Migration Verification Drill

Using only tools from this unit (no intermediate sorted temp files):

1. Extract unique `LC_ALL=C`-sorted usernames from `logs/app.log` that returned HTTP `4xx`.
2. Mirror `configs/` into `backup/configs_mirror/` with `-aHAX` excluding `*.bak`, verifying zero drift via `diff -ur`.
3. Archive `backup/configs_mirror/` into `backup/configs_mirror.tar.xz` with relative paths and confirm `tar -dJf backup/configs_mirror.tar.xz -C backup` exits `0`.

---

## Cleanup Checklist

```bash
cd /tmp
rm -rf /tmp/lab02_text
```