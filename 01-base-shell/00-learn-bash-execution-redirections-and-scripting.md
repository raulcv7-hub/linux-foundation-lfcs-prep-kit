# Bash Execution Model, Redirections, Pipelines, and Safe Scripting

## 1. Process Execution, Subshells, and the `/bin/sh` Boundary

When you press `Enter`, Bash does not run every command the same way. Knowing whether a command clones a separate OS process or executes directly inside the shell itself explains why some variable and directory changes stick, why `cd` cannot be a binary in `/usr/bin/`, and why scripts silently lose counters inside pipelines.

### 1.1 Under the Hood: `fork()` / `clone()`, Copy-on-Write, and `execve()`

- **External binaries (`/usr/bin/grep`, `/usr/sbin/ip`):**
  1. Bash invokes `clone(2)` (historically `fork(2)`) to create a child process. The kernel does **not** duplicate all of Bash's RAM immediately; it marks the parent's memory pages **Copy-on-Write (CoW)** so parent and child share physical pages read-only until either process writes to a page, copying only that single 4 KiB page.
  2. Inside the child process — *before* launching the new program — Bash applies redirections (`openat(2)`, `dup2(2)`), sets per-command environment overrides (`VAR=val cmd`), and closes descriptors marked close-on-exec (`O_CLOEXEC`).
  3. The child calls **`execve(2)`**, which replaces its memory image, stack, and code with the target executable while **keeping its PID, open file descriptors (unless `O_CLOEXEC`), current working directory, UID/GID, and `umask`**.
  4. If the target starts with `#!` (a script shebang), the kernel itself parses line 1 and invokes the interpreter with the script path (`execve("/bin/bash", ["/bin/bash", "./script.sh", ...])`). *(Note: Linux treats everything after the first whitespace on a `#!` line as a single argument unless `env -S` splits it.)* If `#!` is malformed or contains Windows `\r`, the kernel fails with `ENOENT` or `ENOEXEC`.
  5. The parent calls `waitpid(2)` (unless `&` backgrounds the job) and stores the child's 8-bit exit status (`0–255`) in `$?`.
- **Built-ins (`cd`, `export`, `read`, `umask`, `ulimit`, `exec`, `eval`):** run directly inside the current shell process with zero `clone()`/`execve()`. Because a child process receives only a private *copy* of the parent's working directory and environment, an external `/usr/bin/cd` binary could change only its own directory before immediately exiting — leaving your prompt unchanged.

### 1.2 Subshells `( ... )` vs. Current-Shell Grouping `{ ...; }`

| Construct | Execution context | Variable, `cd`, `umask`, FD changes | Exact syntax rules |
| :--- | :--- | :--- | :--- |
| `( cmd1; cmd2 )` | Child subshell (`clone()`) | Isolated; vanish when `)` closes | Spaces inside parens optional |
| `{ cmd1; cmd2; }` | Current shell process | Persist in the caller shell | Space **required** after `{`; `;` or newline **required** before `}` |

Three variables expose shell nesting depth and process identity:

- `$$`: always holds the PID of the **root** shell process, even inside `( ... )` subshells or pipeline stages.
- `$BASHPID`: holds the actual OS PID of the currently executing Bash process; it changes inside `( ... )` subshells and pipeline stages.
- `$SHLVL`: counts nested `bash` binary invocations. Launching `bash` increments `$SHLVL`; `( ... )` subshells do not; `exec bash` replaces the active shell process via `execve()` without creating a child or incrementing `$SHLVL`.

```bash
echo "root: $$ | BASHPID: $BASHPID | SHLVL: $SHLVL"
( echo "sub:  $$ | BASHPID: $BASHPID | SHLVL: $SHLVL" )
```

### 1.3 `/bin/sh` Duality Across Distributions

A script starting with `#!/bin/sh` — or commands invoked by `cron`, `at`, or `ExecStart=/bin/sh -c ...` — does **not** execute the same interpreter across Linux families:

- **Ubuntu 26.04 LTS (Bash `5.3.x`):** `/bin/sh` symlinks to **`/bin/dash`**, a tiny, fast POSIX-only shell. Bashisms (`[[ ... ]]`, `&>`, `|&`, `<<<`, `<(...)`, `source`, `{1..10}`, indexed/associative arrays, `function` keyword) fail immediately with syntax errors.
- **Rocky / AlmaLinux 10 (Bash `5.2.x`):** `/bin/sh` symlinks to `/bin/bash` (running in `--posix` mode). Bash still tolerates several non-POSIX extensions even when invoked as `sh`, hiding portability bugs until the script lands on Ubuntu.

Always declare `#!/bin/bash` explicitly when using Bash features; stick strictly to POSIX (`[ ... ]`, `>file 2>&1`, `. file`) whenever targeting `/bin/sh`.

*(Version nuance on CRLF/bad shebang errors: Bash `5.2` on Rocky/AlmaLinux 10 and Ubuntu 24.04 prints `cannot execute: required file not found`, whereas Bash `5.3` on Ubuntu 26.04 prints `bad interpreter: No such file or directory`.)*

---

## 2. File Descriptors, Open File Descriptions, and Redirections

### 2.1 Under the Hood: The Three-Layer Kernel FD Model

When beginners see `2>&1` or `cmd > log 2> log`, redirection feels like string magic. In reality, the kernel tracks open streams across **three distinct layers**:

```text
Layer 1: Per-Process FD Table       Layer 2: System Open File Description      Layer 3: Inode Table
(/proc/<PID>/fd/)                   (struct file in kernel RAM)                (on disk / VFS)
  FD 0 (stdin)   ─────────────────► [flags=O_RDONLY, offset=0]   ────────────► PTY /dev/pts/0
  FD 1 (stdout)  ──┐
                   ├──────────────► [flags=O_WRONLY, offset=42]  ────────────► /tmp/app.log
  FD 2 (stderr)  ──┘   (via 2>&1)   (SHARED offset — writes append cleanly!)

Compare with BROKEN 'cmd > /tmp/app.log 2> /tmp/app.log':
  FD 1 ───────────────────────────► [flags=O_WRONLY, offset=12]  ──┐
                                                                   ├────────► /tmp/app.log
  FD 2 ───────────────────────────► [flags=O_WRONLY, offset=0]   ──┘  (SEPARATE offsets overwrite!)
```

- `2>&1` invokes `dup2(1, 2)`, pointing FD slot `2` at the **same** kernel `struct file` as FD `1`. Both descriptors share a single byte offset, so `stdout` and `stderr` interleave cleanly without overwriting each other.
- Opening the same file path twice (`cmd > app.log 2> app.log`) creates **two independent** `struct file` entries starting at offset `0`; writes from `stderr` clobber earlier bytes written by `stdout`.
- Opening with `>>` sets **`O_APPEND`** on `struct file`, telling the kernel to atomically move the offset to EOF inside every `write(2)` syscall before copying bytes. Even across separate concurrent processes, single `write()` calls under `O_APPEND` will not overwrite each other (though multi-line critical sections still need `flock(1)`).

Interactive shells inherit three standard descriptors pointing to their controlling TTY/PTY: `0` (`stdin`), `1` (`stdout`), and `2` (`stderr`). Inspect any process's live slots under `/proc/<PID>/fd/` (or the calling process via `/dev/fd/`).

### 2.2 Left-to-Right Timing and the Truncation Catastrophe

Bash evaluates redirections strictly **left to right before calling `execve()`**.

Running `sort data.txt > data.txt` destroys `data.txt` immediately:

1. Bash opens `data.txt` for `>` (`O_WRONLY | O_CREAT | O_TRUNC`), truncating it to **0 bytes** before `sort` ever starts.
2. Only then does `sort` execute and open `data.txt` for reading, finding it empty.

Fix either by writing to a temporary file via `mktemp` (then `mv`) or by using a tool's built-in output flag (`sort -o data.txt data.txt`).

### 2.3 Output Redirection, `noclobber`, and Stream Ordering

- `> file` (`1> file`): create or truncate to zero bytes. `>> file`: create or open with `O_APPEND`.
- `set -o noclobber` (`set -C`): prevents `>` from truncating an existing regular file. Force a single intentional overwrite with `>| file`.
- `2> file` / `2>> file`: redirect `stderr` independently.
- `<> file`: open for reading and writing without truncating (useful for `/dev/tcp/<host>/<port>` sockets or preventing FIFO blocking).
- Combined streams: POSIX portable `cmd > file 2>&1` (append: `cmd >> file 2>&1`), or Bash shorthand `cmd &> file` (append: `cmd &>> file`).

Why `cmd > file 2>&1` captures both streams while `cmd 2>&1 > file` leaks errors to screen: `M>&N` copies FD `N`'s pointer *at that instant*; it does not wire the two slots together permanently.

```text
CORRECT: cmd > file 2>&1
  Start:       FD 1 -> TTY,  FD 2 -> TTY
  1) > file:   FD 1 -> file, FD 2 -> TTY
  2) 2>&1:     FD 2 copies FD 1 -> FD 2 -> file   (both go to file)

BROKEN:  cmd 2>&1 > file
  Start:       FD 1 -> TTY,  FD 2 -> TTY
  1) 2>&1:     FD 2 copies FD 1 -> FD 2 -> TTY
  2) > file:   FD 1 -> file, FD 2 -> TTY          (stderr still leaks to TTY!)
```

Discard output cleanly: `cmd > /dev/null` drops `stdout` only; `cmd > /dev/null 2>&1` (POSIX) or `cmd &> /dev/null` (Bash) drops both.

### 2.4 Input Redirection, Here-Documents, and Here-Strings

- `< file`: opens `file` (`O_RDONLY`) on FD `0`.
- **Here-document (`<<DELIMITER`):** feeds inline multi-line text to `stdin` until a line containing strictly `DELIMITER` (zero trailing spaces). Behind the scenes, Bash creates either a temporary unlinked file or an anonymous pipe.
  - Unquoted `<<EOF`: expands `$vars`, `$(cmd)`, and `\` escapes (good for templates).
  - Quoted `<<'EOF'` (or `<<\EOF`): disables **all** expansions inside the body. Always quote when generating scripts, Nginx configs (`$host`), or `awk` (`$NF`) snippets so variables remain literal.
  - Tab-stripping `<<-EOF`: strips leading TAB (`\t`) characters only — never spaces — from body lines and the closing delimiter so indented blocks stay clean.
- **Here-string (`<<< word`):** sends a single word plus newline into FD `0` without spawning an `echo | cmd` pipeline.
  - ANSI-C quoting `$'one\ntwo'` turns escapes (`\n`, `\t`, `\r`, `\xHH`) into actual control bytes; locale-translation quoting `$"..."` does **not**.

### 2.5 Persistent and Dynamic Descriptors (`exec`)

`exec` with no command mutates the FD table of the **current shell** directly:

```bash
exec 6>&1                      # Save original stdout (TTY) in FD 6
exec > /tmp/run.log 2>&1       # Point all subsequent stdout and stderr to run.log
echo "running step 1"
ls /missing_path
exec 1>&6 6>&-                 # Restore original stdout, then close FD 6
```

Close descriptors with `N>&-` (output) or `N<&-` (input). To avoid colliding with hardcoded FD numbers inherited from a caller, let Bash allocate a free FD `>= 10` dynamically:

```bash
exec {logfd}>/tmp/app.log
echo "started $(date -Is)" >&"$logfd"
exec {logfd}>&-
```

---

## 3. Pipelines, Kernel Pipe Buffers, `tee`, Process Substitution, and `xargs`

### 3.1 Under the Hood: Kernel Pipe Buffers and `PIPE_BUF`

`cmd1 | cmd2` invokes `pipe(2)` to allocate a unidirectional ring buffer in kernel RAM (default **64 KiB** on Linux, inspectable/tunable up to `/proc/sys/fs/pipe-max-size`), wiring `cmd1`'s FD `1` to the write end and `cmd2`'s FD `0` to the read end. Both processes run **concurrently**:

- **Backpressure:** if `cmd2` reads slowly and the 64 KiB buffer fills, the kernel puts `cmd1` to sleep inside `write(2)` until `cmd2` drains space.
- **Early close (`SIGPIPE`):** if `cmd2` exits early (like `head -n 5` reading a huge stream), the kernel closes the read end. On `cmd1`'s next write, the kernel returns `EPIPE` and sends **`SIGPIPE`**, terminating `cmd1` with exit status **`141`** (`128 + 13`).
- **`PIPE_BUF` atomicity:** Linux guarantees writes of `<= 4096` bytes (`PIPE_BUF`, see `man 7 pipe`) to a pipe or FIFO are written atomically without interleaving bytes from concurrent writers.
- Combined pipe: POSIX `cmd1 2>&1 | cmd2` or Bash shorthand `cmd1 |& cmd2`.

### 3.2 Two High-Frequency Pipeline Traps

1. **Subshell variable loss:** By default, Bash executes every pipeline stage inside a child subshell. Counters or arrays modified in the right-hand `while read` vanish when the pipe finishes:
   ```bash
   count=0
   printf "a\nb\n" | while IFS= read -r line; do ((++count)); done
   echo "$count"   # Prints 0!
   ```
   Three reliable fixes:
   - Redirection / process substitution (works everywhere in Bash): `while IFS= read -r line; do ((++count)); done < <(printf "a\nb\n")`.
   - Load into an array first via `mapfile -t`.
   - Enable `shopt -s lastpipe` inside non-interactive scripts (job control must be disabled, which is the script default).

2. **Masked exit status (`$?` vs `PIPESTATUS` vs `pipefail`):**
   - `$?` reports only the **rightmost** stage (`grep missing file | sort` exits `0`).
   - `${PIPESTATUS[@]}` captures every stage's status immediately after the pipeline (copy it right away before any other command overwrites it).
   - `set -o pipefail` makes a pipeline return the rightmost non-zero status (`0` only when every stage succeeded).

### 3.3 `tee` and Named Pipes (`mkfifo`)

- `tee` copies `stdin` simultaneously to `stdout` and one or more files (`-a` appends). This fixes the classic `sudo` redirection error: `sudo echo x=1 >> /etc/sysctl.d/99.conf` fails because the **unprivileged parent shell** attempts to open `>>` before `sudo` executes. Fix with:
  ```bash
  echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/99-net.conf >/dev/null
  ```
- `mkfifo /tmp/myfifo` creates a persistent directory entry (type `p` in `ls -l`) backed by zero disk blocks. Opening only the read end or only the write end blocks until a peer opens the opposite end, passing bytes directly through a kernel pipe buffer.

### 3.4 Process Substitution (`<(cmd)` and `>(cmd)`)

Tools such as `diff`, `comm`, `join`, and `paste` expect **filenames**, not `stdin`. Bash creates an anonymous pipe (or FIFO) and substitutes `<(cmd)` with `/dev/fd/<N>`:

```bash
diff -u <(sort list_a.txt) <(sort list_b.txt)
./deploy.sh | tee >(grep -i error > /tmp/errors.log) > /tmp/full.log
```

Because `/dev/fd/<N>` is a sequential pipe, programs that call `lseek(2)` to jump backward inside a file fail on `<(...)`.

### 3.5 Argument Building and Parallelism (`xargs`)

Utilities like `rm`, `chmod`, `cp`, and `mv` ignore `stdin` and read targets strictly from `argv[]` (capped overall by `ARG_MAX`, viewable via `getconf ARG_MAX`). Default `xargs` splits on whitespace and interprets quotes/backslashes, breaking on filenames containing spaces or apostrophes.

- Always pair `find ... -print0` (or `grep -Z` / `jq --raw-output0`) with **`xargs -0`** (`\0` cannot exist inside Linux filenames).
- Use `-d '\n'` for clean newline-delimited streams when `\0` is unavailable.
- Always add **`-r`** (`--no-run-if-empty`) so `xargs` skips executing the command on empty input.
- `-I {}`: places each item at `{}` (required when target path is not the last arg; runs one item per call).
- `-n <N>`: max args per invocation. `-P <procs>`: run up to `<procs>` children in parallel (`-P "$(nproc)"`). `-t`: trace constructed commands to `stderr`.

```bash
find /var/log -name '*.tmp' -print0 | xargs -0 -r rm -f
find ./src -name '*.conf' -print0 | xargs -0 -r -I {} cp {} /backup/
```

---

## 4. Quoting, `$IFS`, and Exact Expansion Order

Before Bash calls `execve()`, it transforms command words strictly across **five sequential stages** — which explains why commands never see quotes, why `{1..$n}` fails, and why unquoted variables break on spaces and `*`:

1. **Brace expansion:** `{a,b,c}`, `{1..5}`, `{01..10..2}` — runs *before* variables are read, so `{1..$n}` produces literal `{1..5}` rather than counting.
2. **Simultaneous left-to-right pass:** tilde (`~`), parameter/variable (`$var`, `${...}`), arithmetic (`$(( ... ))`), command substitution (`$( ... )`), and process substitution (`<( ... )`, `>( ... )`).
3. **Word splitting (`$IFS`):** scans **only unquoted results** from stage 2 and breaks them on characters in `$IFS`.
4. **Pathname expansion (globbing):** scans **only unquoted tokens** containing `*`, `?`, or `[...]` and replaces them with matching disk entries sorted per locale (`LC_ALL=C` = byte order).
   - Useful Bash glob guards: **`shopt -s nullglob`** expands an unmatched `*.conf` to **zero arguments** instead of the literal string `*.conf`; **`shopt -s failglob`** aborts with an error instead of passing a literal glob.
5. **Quote removal:** strips syntactic `'`, `"`, and `\` before populating `argv[]` for `execve()`.

| Quoting mode | Behavior | Primary use |
| :--- | :--- | :--- |
| `'...'` | Completely literal (`$`, `\`, `*`, spaces untouched); embed an inner quote as `'don'\''t'` | Regexes (`grep`/`sed`/`awk`), remote SSH strings |
| `"..."` | Blocks splitting and globbing; allows `$var`, `$(cmd)`, `$((...))`, and `\` before `$`, `"`, `\`, newline | Nearly all variable expansions (`rm -f "$path"`) |
| `$'...'` | Interprets ANSI-C escapes (`\n`, `\t`, `\r`, `\xHH`) | Delimiters (`IFS=$'\t'`), multi-line `<<<` |
| `\` | Escapes the single next character (`\` + newline continues lines) | Bypassing aliases (`\rm`), literal metacharacters |

Prefer `$(cmd)` over legacy backticks `` `cmd` `` because `$(...)` nests cleanly without convoluted backslash escaping.

### 4.1 `$IFS` Whitespace vs. Non-Whitespace Collapsing

Default `$IFS` is `$' \t\n'`:

- **Whitespace delimiters (` `, `\t`, `\n`):** leading/trailing runs are trimmed, and consecutive delimiters collapse into **one** separator.
- **Non-whitespace delimiters (`:`, `,`, `;`):** **every** delimiter marks a field boundary, preserving empty fields (`alice::1001` keeps `1001` aligned in field 3).

Never mutate global `IFS` permanently; scope it strictly to the single `read` call:

```bash
while IFS=: read -r user pass uid gid gecos home shell; do
    printf '%s -> %s\n' "$user" "$shell"
done < /etc/passwd
```

---

## 5. Variables, Arrays, Parameter Expansion, and Exit Codes

### 5.1 Scope, Environment, and `declare`

- Zero spaces around `=` (`count=10`, never `count = 10`).
- `foo=bar` stays local to the shell. `export foo=bar` copies `foo` into the child `envp[]` array passed to `execve()`. `VAR=val cmd` exports `VAR` solely for that one command.
- `env` / `printenv` list exported variables; `set` / `declare -p` inspect local shell variables and attributes.
- Attributes: `declare -r CONST=10` (read-only), `declare -i num=3+4*5` (integer arithmetic on assignment), `declare -l low` / `declare -u up` (auto lowercase/uppercase).

### 5.2 Indexed and Associative Arrays

```bash
# Indexed array: whitespace-separated (NEVER comma-separated!)
hosts=(web1 web2 "app node 3")
hosts+=(db1)
echo "${hosts[2]}"          # app node 3
echo "${#hosts[@]}"         # 4 elements (${#hosts} returns length of element 0!)
echo "${!hosts[@]}"         # Active indices: 0 1 2 3
echo "${hosts[@]:1:2}"      # Slice 2 elements starting at index 1

# Associative array (must declare -A BEFORE assigning keys!)
declare -A ports=([ssh]=22 [https]=443)
for svc in "${!ports[@]}"; do
    printf '%s=%s\n' "$svc" "${ports[$svc]}"
done

# Safe loading from files or null-delimited streams (never arr=($(cat file))!)
mapfile -t lines < /etc/hosts
readarray -d '' tmp_files < <(find /var/log -name '*.tmp' -print0)
```

Always quote `"${arr[@]}"` to preserve spaces inside elements. `"${arr[*]}"` merges all elements into one string joined by the first character of `$IFS`.

### 5.3 Positional Parameters and Parameter Expansion

- `$0` script path; `$1`–`$9`, `${10}` (braces required from 10 onward — `$10` parses as `${1}0`!).
- `$#` arg count; `"$@"` preserves exact argument boundaries; `"$*"` joins all args into one string.
- `$?` last exit code; `$!` last background PID; `$-` active shell flags (`[[ $- == *i* ]]` checks interactive); `$_` last argument of prior command.

| Expression | Result | Typical use |
| :--- | :--- | :--- |
| `${var:-default}` | `default` if unset or empty | `PORT=${1:-8080}` |
| `${var-default}` | `default` only if unset (preserves `""`) | Distinguish omitted vs empty |
| `${var:=default}` | Same as `:-`, also assigns `var` | Lazy init |
| `${var:?msg}` | Prints `msg` to `stderr` and aborts if unset/empty | `TARGET=${1:?Missing host}` |
| `${var:+alt}` | `alt` if set and non-empty, else `""` | `${VERBOSE:+-v}` |
| `${#var}` | Character length | Validation |
| `${var:off:len}` | Substring (space needed before negative offset: `${var: -4}`) | Suffix slicing |
| `${var#pat}` / `${var##pat}` | Strip shortest / longest prefix glob | Basename: `${path##*/}` |
| `${var%pat}` / `${var%%pat}` | Strip shortest / longest suffix glob | Dirname: `${path%/*}` |
| `${var/pat/rep}` / `${var//pat/rep}` | Replace first / all (`/#` start, `/%` end) | Fast in-shell substitution |
| `${var^}` / `${var^^}` | Uppercase first / all (`,` / `,,` lowercase) | Normalization |
| `${!ref}` | Indirect expansion (scalar variable name held in `$ref`) | Dynamic lookup |

### 5.4 Arithmetic and Exit Status Conventions

- `$(( expr ))` computes 64-bit signed integer arithmetic (no `$` needed inside). `(( expr ))` returns exit `0` (true) if non-zero, `1` (false) if zero.
- Bash has no floating-point math (`$((5 / 2))` returns `2`). Use `bc -l <<< 'scale=2; 5/2'` or `awk`.
- Standard exit codes: `0` success, `1–125` program error (`2` shell usage/syntax error), `126` not executable, `127` not found, `128 + N` killed by signal `N` (`130` `SIGINT`, `137` `SIGKILL`, `141` `SIGPIPE`, `143` `SIGTERM`).

---

## 6. Control Flow, Functions, Strict Mode, and Script Security

### 6.1 Conditionals: `[ ... ]` vs `[[ ... ]]` vs `(( ... ))`

- **POSIX `[ ... ]` (`test`):** an ordinary command needing spaces around brackets. Unquoted empty variables break syntax (`[ $a = foo ]`). Avoid deprecated `-a`/`-o` (use `[ c1 ] && [ c2 ]`). Never write `[ "$a" > "$b" ]` — unescaped `>` creates an empty file named `$b`!
  - Files: `-e`, `-f`, `-d`, `-L`, `-s`, `-r`/`-w`/`-x`, `-nt`/`-ot`.
  - Strings: `=`, `!=`, `-z`, `-n`. Integers: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le`.
- **Bash `[[ ... ]]`:** shell keyword — skips splitting and globbing on left-hand variables and supports `&&`, `||`, `!`.
  - In `[[ $a == $b ]]`, an **unquoted** RHS behaves as a glob pattern; quote `"$b"` for literal comparison.
  - Regex `=~` captures groups into `${BASH_REMATCH[@]}`. Store the regex in a variable and leave it **unquoted** on the RHS.
- **Arithmetic `(( count > 10 ))`:** clearest C-style numeric test (`<`, `<=`, `>`, `>=`, `==`, `!=`).

### 6.2 Loops, Functions, and Scope

- `case "$1" in start|restart) ... ;; *) ... ;; esac` for clean dispatch.
- Always guard globs in `for` (or enable `shopt -s nullglob`): `for f in "$dir"/*.conf; do [[ -e $f ]] || continue; ...; done`.
- Verbatim line reading (preserves leading/trailing spaces, backslashes, and final line lacking `\n`):
  ```bash
  while IFS= read -r line || [[ -n $line ]]; do
      printf '%s\n' "$line"
  done < "$input_file"
  ```
- Background synchronization: record `$!` PIDs, wait individually (`wait "$pid"`) to capture exact exit codes.
- Functions: variables are **global by default** unless marked `local`. Use `return 0..255` for status only; print data to `stdout` and capture via `$(my_func)`.

### 6.3 Execution Modes, Unattended Environments, and Defensive Template

- `./script.sh` needs `#!` + `chmod +x` and executes in a child process. `source script.sh` (POSIX `. script.sh`) executes inside the active shell, keeping variable/`cd` edits.
- `cron` and `systemd` skip `~/.bashrc` and provide a bare `PATH=/usr/bin:/bin`. Always set `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` and `LC_ALL=C` when parsing command output.

Defensive Bash template:

```bash
#!/bin/bash
set -euo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export LC_ALL=C

tmpdir=$(mktemp -d)
cleanup() {
    rm -rf -- "$tmpdir"
}
trap cleanup EXIT INT TERM
```

- `set -e` (`errexit`): exits on non-zero simple commands (except inside `if`, `while`, `&&`/`||`, or `!`). **Critical trap:** `(( count++ ))` when `count=0` evaluates to `0` (exit status **`1`**) and kills the script! Use `(( ++count ))` or `(( count += 1 ))`.
- `set -u` (`nounset`): aborts on unset variables (use `${1:-}` for optional args).
- `set -o pipefail`: fails pipelines if any stage fails.
- Tracing debug mode: `PS4='+ ${BASH_SOURCE}:${LINENO}: '` with `bash -x script.sh`.

### 6.4 Security Hygiene in Admin Scripts

1. **Argument injection (`--`):** always place `--` before user- or filename-derived arguments (`rm -rf -- "$tmpdir"`, `grep -- "$pattern" "$file"`) so a name like `-rf` cannot turn into a flag.
2. **Command injection (`eval`):** never pass variables or external filenames into `eval` or `sh -c "... $var ..."`; use arrays (`args=(-n 5 "$file"); head "${args[@]}"`).
3. **Temp-file races (TOCTOU):** never hardcode `/tmp/myjob.$$`; always use `mktemp` / `mktemp -d` (creates mode `0600`/`0700` atomically with `O_CREAT | O_EXCL`).
4. **Preventing overlapping `cron` runs (`flock(1)`):** wrap periodic jobs in an advisory lock so a slow run never piles up duplicates:
   ```bash
   exec 9>/run/lock/myjob.lock
   flock -n 9 || { echo "already running" >&2; exit 0; }
   ```
   *(Because `flock` operates on the open file description, the kernel releases the lock automatically even if the script crashes or receives `SIGKILL`.)*

---

## 7. Legacy Shifts, Cross-Distro Matrix, and Common Failures

### 7.1 Outdated Patterns Replaced

| Outdated pattern | Defect | Modern standard |
| :--- | :--- | :--- |
| `arr=(a, b, c)` | Embeds literal commas inside elements | Space-separated: `arr=(a b c)` |
| `arr=($(ls))` | Splits spaces and expands globs | `shopt -s nullglob; arr=(*)` or `readarray -d ''` |
| `[[ $a = $b ]]` | Unquoted `$b` acts as a glob pattern | `[[ $a == "$b" ]]` |
| `[ "$a" = 1 -a "$b" = 2 ]` | `-a`/`-o` deprecated and ambiguous in POSIX | `[ "$a" = 1 ] && [ "$b" = 2 ]` or `[[ $a == 1 && $b == 2 ]]` |
| `for line in $(cat file)` | Splits whitespace and triggers globbing | `while IFS= read -r line \|\| [[ -n $line ]]; do ...; done < file` |
| `/tmp/job.$$` temp files | Predictable symlink/TOCTOU vulnerability | `mktemp` / `mktemp -d` + `trap cleanup EXIT INT TERM` |
| Bare backticks `` `cmd` `` | Fragile nesting/escaping | `$(cmd)` |

### 7.2 Cross-Distro Matrix

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Default interactive Bash | GNU Bash `5.3.x` | GNU Bash `5.2.x` |
| `/bin/sh` target | `/bin/dash` (strict POSIX) | `/bin/bash` (`--posix`, more permissive) |
| Global non-login interactive RC | `/etc/bash.bashrc` | `/etc/bashrc` |
| Bad-shebang / CRLF error | `bad interpreter: No such file or directory` | `cannot execute: required file not found` |

### 7.3 Common Failure Modes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `cmd 2>&1 > log` leaks errors to screen | `2>&1` copied TTY before `> log` changed FD 1 | Put file redirect first: `cmd > log 2>&1` (or `&> log`) |
| `cmd > log 2> log` scrambles or loses lines | Two independent `struct file` offsets collide | Share one description via `cmd > log 2>&1` |
| `sort data.txt > data.txt` empties the file | Shell truncates `data.txt` before `sort` reads it | Write to `mktemp` + `mv`, or `sort -o data.txt data.txt` |
| Counter inside `cat file \| while read` stays `0` | Pipeline runs loop in child subshell | Use `< file` or `< <(cmd)` instead of pipe |
| Works in `bash script.sh` on Rocky, fails on Ubuntu `cron` | Missing `#!/bin/bash`, ran under `dash`, or bare `$PATH` | Add `#!/bin/bash`, `chmod +x`, declare `PATH=` explicitly |
| `set -euo pipefail` exits at `(( count++ ))` | Post-increment evaluates `0` (exit `1`) on first pass | Use `(( ++count ))` or `(( count += 1 ))` |
| `sudo echo "x=1" >> /etc/foo` denied | Unprivileged parent shell opens `>>` before `sudo` | Pipe into `sudo tee -a /etc/foo >/dev/null` |
| `for f in /empty/*.conf` passes literal `/empty/*.conf` | Default Bash leaves unmatched globs untouched | Enable `shopt -s nullglob` or test `[[ -e $f ]] \|\| continue` |

---

## 8. Worked End-to-End Scenario

**Situation:** Write a cron-safe, lock-protected Bash auditor `/usr/local/bin/summarize_accounts.sh` that prevents overlapping runs via `flock`, reads a colon-delimited account dump (`/var/lib/import/accounts.db`, possibly holding empty fields, backslashes, and no trailing newline), skips blanks and comments, counts active accounts per department without losing counters in a subshell, logs warnings to a separate temp file, mirrors the report via `tee`, and cleans up safely on exit or signal.

```bash
#!/bin/bash
set -euo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export LC_ALL=C

input=${1:?Usage: $0 <accounts_file> <report_file>}
report=${2:?Usage: $0 <accounts_file> <report_file>}

[[ -r $input ]] || { printf 'error: cannot read %s\n' "$input" >&2; exit 1; }

# Non-blocking advisory lock: kernel releases FD 9 automatically on exit or SIGKILL
exec 9>/tmp/summarize_accounts.lock
flock -n 9 || { printf 'info: previous run still active, skipping\n' >&2; exit 0; }

tmpdir=$(mktemp -d)
cleanup() {
    rm -rf -- "$tmpdir"
}
trap cleanup EXIT INT TERM

declare -A active_by_dept=()
total=0
skipped=0
errlog="$tmpdir/parse.err"

while IFS=: read -r user secret dept state || [[ -n ${user:-} ]]; do
    if [[ -z $user || $user == \#* ]]; then
        (( ++skipped ))
        continue
    fi
    (( ++total ))
    if [[ $state == "active" ]]; then
        dept=${dept:-unassigned}
        active_by_dept["$dept"]=$(( ${active_by_dept["$dept"]:-0} + 1 ))
    elif [[ $state != "locked" ]]; then
        printf 'warn: unknown state %q for user %q\n' "$state" "$user" >> "$errlog"
    fi
done < "$input"

{
    printf '=== Account Summary (%s) ===\n' "$(date -Is)"
    printf 'processed=%d skipped=%d\n' "$total" "$skipped"
    for d in "${!active_by_dept[@]}"; do
        printf 'dept=%s active=%d\n' "$d" "${active_by_dept[$d]}"
    done | sort
} | tee -- "$report"

if [[ -s $errlog ]]; then
    cat -- "$errlog" >&2
fi
```

Every choice prevents a concrete failure: `export PATH` and `LC_ALL=C` harden against `cron` environments; `flock -n 9` blocks overlapping runs; `done < "$input"` keeps counters in the current shell; `(( ++total ))` survives `set -e` starting from `0`; `IFS=:` keeps empty fields aligned; `--` blocks argument injection on filenames beginning with `-`; and `trap cleanup EXIT INT TERM` guarantees `tmpdir` disappears cleanly.

---

## 9. Offline Manual References

- `man 1 bash` (`EXPANSION`, `REDIRECTION`, `CONDITIONAL EXPRESSIONS`, `SHELL BUILTIN COMMANDS`)
- `man 1 dash` (Ubuntu `/bin/sh` POSIX limits)
- `man 1 flock`, `man 1 xargs`, `man 1 tee`, `man 1 mktemp`
- `man 2 fork`, `man 2 clone`, `man 2 execve`, `man 2 dup`, `man 2 pipe`, `man 7 pipe`