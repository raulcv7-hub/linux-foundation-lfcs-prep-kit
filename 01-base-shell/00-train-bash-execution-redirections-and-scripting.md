# Lab: Bash Execution Model, Redirections, Pipelines, and Safe Scripting

Work inside `/tmp/lab01_bash` on `ubuntu-node` (Ubuntu 26.04 LTS, Bash `5.3`, `/bin/sh -> dash`) and compare Part 1 Exercise 3 on `rocky-node` (Rocky / AlmaLinux 10, Bash `5.2`, `/bin/sh -> bash`). Every exercise produces an observable output, file state, or exit status.

---

## Setup Fixture

Run once to initialize the sandbox:

```bash
rm -rf /tmp/lab01_bash
mkdir -p /tmp/lab01_bash/{data,out,bin,empty_dir}
cd /tmp/lab01_bash

printf 'alpha\nbeta\ngamma\ndelta\n' > data/words.txt
printf 'web-01\nweb-02\ndb-01\n' > data/hosts_a.txt
printf 'db-01\ncache-01\nweb-02\n' > data/hosts_b.txt
printf 'alice::1001:1001:Alice:/home/alice:/bin/bash\nbob:x:1002:1002::/home/bob:/bin/bash\n' > data/passwd_sample.txt
printf 'line one\nline two\\with\\slashes\n  leading and trailing  \nlast line no newline' > data/tricky.txt
touch "data/my report.tmp" "data/notes 2026.tmp" "data/keep file.txt"

printf '#!/bin/sh\necho "OUT_LINE"\necho "ERR_LINE" >&2\n' > bin/mixed.sh
chmod 0755 bin/mixed.sh
```

---

## Part 1 — Process Model, Subshells, and `/bin/sh` Duality

### 1.1 Subshell `( ... )` vs Current-Shell Grouping `{ ...; }`
1. Set `LAB_VAR=outer` and `umask 0022` in `/tmp/lab01_bash`.
2. Run a subshell block executing `cd /tmp`, `LAB_VAR=inner`, `umask 0077`, and printing all three inside. Verify none leaked back into the parent shell.
3. Repeat with `{ ...; }`, confirm all three persisted, then restore `cd /tmp/lab01_bash`, `LAB_VAR=outer`, and `umask 0022`.
4. Test omitting the space after `{` and omitting `;` before `}` to observe the exact Bash syntax errors.

### 1.2 Observing `$$`, `$BASHPID`, and `$SHLVL`
Print `$$`, `$BASHPID`, and `$SHLVL` in four contexts and verify which value shifts in each:

1. Outer shell.
2. Inside `( ... )`.
3. Inside `bash -c '...'`.
4. Inside a nested `bash` replaced via `exec bash` (nest one `bash` first so your outer terminal survives).

### 1.3 Cross-Distro `/bin/sh` Portability Trap
Run on both `ubuntu-node` and `rocky-node`:

1. Compare `ls -l /bin/sh` and `bash --version | head -n 1`.
2. Write `/tmp/lab01_bash/bin/bashisms.sh` starting with `#!/bin/sh` using `[[ 1 == 1 ]]`, `&>/dev/null`, `<<< "hi"`, and `arr=(one two)`. Execute on both VMs and compare exact errors (`dash` fails strictly on Ubuntu 26.04; Bash `--posix` on Rocky 10 tolerates several).
3. Rewrite `/tmp/lab01_bash/bin/posix_clean.sh` keeping `#!/bin/sh` using strict POSIX syntax and confirm exit `0` on both VMs.

---

## Part 2 — File Descriptors, Open File Descriptions, and Redirections

### 2.1 Live FD Inspection in `/proc/<PID>/fd/`
1. Inspect `/proc/$$/fd/` in your interactive shell to verify FDs `0`, `1`, and `2`.
2. Launch `( sleep 30 ) > out/fd_out.log 2> out/fd_err.log &` and inspect `/proc/$!/fd/` while it runs to prove FDs `1` and `2` point directly to your log files. Wait or terminate the sleep afterward.

### 2.2 Left-to-Right Timing, `noclobber`, and Colliding Offsets
1. Copy `data/words.txt` to `data/victim.txt`, run `sort data.txt > data.txt` equivalent (`sort data/victim.txt > data/victim.txt`), and confirm `wc -c data/victim.txt` drops to `0`.
2. Restore `data/victim.txt` and sort safely twice: via `mktemp` + `mv`, and via `sort -o data/victim.txt data/victim.txt`.
3. Enable `set -o noclobber`, test `echo boom > data/words.txt` (blocked), force-overwrite `out/clobber.txt` using `>|`, then disable with `set +o noclobber`.
4. **Colliding `struct file` offsets:** run a tiny command emitting a long line to `stdout` and a short line to `stderr` simultaneously (`python3 -c 'import sys; sys.stdout.write("1234567890\n"); sys.stdout.flush(); sys.stderr.write("ERR\n")'`), compare `> out/collide.log 2> out/collide.log` (two independent offsets overwriting offset 0 -> `ERR` overwrites `123`!) against `> out/shared.log 2>&1` (shared offset -> both lines intact).

### 2.3 Redirect Order (`>file 2>&1` vs `2>&1 >file`)
Using `bin/mixed.sh`:

1. Redirect both streams into `out/correct.log` (`> out/correct.log 2>&1`). Verify empty terminal output and both lines inside `out/correct.log`.
2. Run reversed order (`2>&1 > out/broken.log`). Verify `ERR_LINE` leaked to terminal while only `OUT_LINE` entered `out/broken.log`.
3. Repeat using Bash `&>` and append a second run with `&>>` into `out/bash_both.log` (expect 4 lines).
4. Silence both streams completely to `/dev/null`.

### 2.4 Here-Documents and Here-Strings
1. Write `out/hd_expanded.txt` using an unquoted here-doc holding `$USER`, `$(date +%F)`, and `\$HOME`.
2. Write executable `out/hd_literal.sh` using a quoted `<<'EOF'` holding `$1`, `$PATH`, and `awk '{print $NF}'`, confirming zero premature expansion.
3. Write a script with an indented `if true; then ... fi` block using `<<-EOF` indented with literal TABs; test switching closing delimiter tabs to spaces to observe the parse error.
4. Compare `grep 'two' <<< $'one\ntwo\nthree'` against `grep 'two' <<< $"one\ntwo\nthree"` and check line counts.

### 2.5 Persistent and Dynamic Descriptors (`exec`)
Write and run `/tmp/lab01_bash/bin/exec_lab.sh`:

1. Print `BEFORE` on screen, save FD `1` to FD `6`, redirect `stdout`/`stderr` to `out/exec.log`, emit one stdout line and one stderr line, restore FD `1` from FD `6`, close FD `6`, and print `AFTER` on screen.
2. Repeat with dynamic descriptor allocation (`exec {logfd}>out/dyn.log` ... `exec {logfd}>&-`) with zero hardcoded FD numbers.

---

## Part 3 — Pipelines, `PIPE_BUF`, `tee`, `flock`, Process Substitution, and `xargs`

### 3.1 Combined Pipes, `PIPESTATUS`, `SIGPIPE`, and `pipefail`
1. Pipe `bin/mixed.sh` into `grep ERR` using both `2>&1 |` and `|&`.
2. Run `grep NO_MATCH data/words.txt | sort | wc -l`: check `$?` (`0`), capture `statuses=("${PIPESTATUS[@]}")` (`1 0 0`), and run inside `( set -o pipefail; grep NO_MATCH data/words.txt | sort | wc -l )` (`1`).
3. Observe `SIGPIPE` exit code `141` (`128 + 13`): run `yes | head -n 5 >/dev/null; echo "${PIPESTATUS[@]}"` (expect `141 0`).

### 3.2 Fixing Pipeline Subshell Variable Loss
1. Run `count=0; cat data/words.txt | while IFS= read -r l; do ((++count)); done; echo "$count"` (confirm `0`).
2. Produce `count=4` three different ways: `< <(cat data/words.txt)`, `mapfile -t arr < data/words.txt`, and a non-interactive script setting `shopt -s lastpipe` before the pipeline.

### 3.3 `tee`, `sudo` Redirection, FIFOs, and `flock`
1. Pipe `ip -br addr` through `tee out/net.txt`, then append `date -Is` via `tee -a out/net.txt`.
2. Create `/tmp/lab01_root.txt` (`root:root 0644`). Confirm `sudo echo x >> /tmp/lab01_root.txt` fails as normal user, append cleanly via `echo x | sudo tee -a /tmp/lab01_root.txt >/dev/null`, inspect, and remove `/tmp/lab01_root.txt`.
3. Create `out/lab_fifo` (`mkfifo`, verify type `p` and size `0`). Write `"fifo msg"` in `tmux` Pane 1 (blocks) and read with `cat out/lab_fifo` in Pane 2 (both unblock).
4. **Non-overlapping jobs with `flock`:** write `bin/locked_job.sh`:
   ```bash
   #!/bin/bash
   exec 9>/tmp/lab01_bash/out/job.lock
   flock -n 9 || { echo "BUSY_SKIPPED"; exit 0; }
   echo "RUNNING"
   sleep 3
   ```
   Run `./bin/locked_job.sh &` and immediately run `./bin/locked_job.sh` in the foreground: verify the second call prints `BUSY_SKIPPED` instantly, then wait for completion and confirm a third run prints `RUNNING`.

### 3.4 Process Substitution and Safe `xargs`
1. Run `diff -u <(sort data/hosts_a.txt) <(sort data/hosts_b.txt)` with zero temp files.
2. Pipe mixed `INFO` and `ERROR` lines through `tee >(grep ERROR > out/errs.log) > out/all.log` and compare counts.
3. Observe `find data -name '*.tmp' | xargs ls -l` breaking on spaces; fix with `-print0 | xargs -0 -r ls -l`. Test `*.nonexistent` confirming `-r` avoids running `ls`.
4. Copy `*.tmp` into `out/copied_tmp/` with `xargs -0 -r -I {} cp -- {} out/copied_tmp/`.
5. Time `printf '1\n1\n1\n' | xargs -n 1 -P 3 -t sleep` (confirm wall clock ~1s rather than ~3s). Check `getconf ARG_MAX`.

---

## Part 4 — Quoting, `$IFS`, `nullglob`, and Expansion Order

1. Set `n=5`; run `echo {1..$n}` confirming brace expansion ran before variable expansion.
2. Set `target="data/my report.tmp"` and `glob="*.txt"`; compare `ls -l $target` vs `ls -l "$target"`, and `printf '[%s]\n'` across `$glob`, `"$glob"`, and `'$glob'`.
3. Inside `empty_dir/`, run `printf '[%s]\n' *.conf` (prints literal `*.conf`), then run inside a subshell with `shopt -s nullglob` (prints nothing) and `shopt -s failglob` (fails loudly with error).
4. Print `don't touch "$HOME"` literally on one line with zero expansion.
5. Parse `data/passwd_sample.txt` with scoped `IFS=: read -r user pass uid gid gecos home shell`, proving `alice`'s empty field leaves `uid=1001` intact and outer `$IFS` unchanged.
6. Feed `"a   b   c"` to `read -r x y z` under default `$IFS` confirming whitespace collapsing.

---

## Part 5 — Variables, Arrays, Parameter Expansion, and Exit Codes

1. Test `LOCAL_V=1`, `export EXPORT_V=2`, and one-shot `TEMP_V=9 bash -c 'echo $TEMP_V'`.
2. Test `declare -r`, `declare -i` (`3+4*5` -> `23`), and `declare -l` (`"MIXED_Case"`).
3. Build `nodes=(n1 n2 "node three"); nodes+=(n4)` and compare `"${nodes[@]}"`, `"${nodes[*]}"`, unquoted `${nodes[@]}`, `${#nodes}` vs `${#nodes[@]}`, `${!nodes[@]}`, and slice `${nodes[@]:1:2}`. Build `declare -A ports=([ssh]=22 [http]=80 [https]=443)` and print pairs. Verify `bad=(a, b, c)` embeds commas inside element 0.
4. Load `data/tricky.txt` with `mapfile -t` and `*.tmp` with `readarray -d ''`.
5. Build `/tmp/lab01_bash/bin/param_lab.sh` (`chmod 0755`, zero external text tools) demonstrating `$10` vs `${10}`, `"$@"` vs `"$*"`, `:-`, `-`, `:=`, `:?`, `:+`, `${#var}`, `${var: -4}`, `${p##*/}`, `${p%/*}`, `${s/a/X}`, `${s//a/X}`, `${s^^}`, `${s,,}`, and scalar `${!ref}`.
6. Compute `5 / 2` in `$(( ... ))` (`2`), then 2 decimal places via `bc -l` or `awk`.
7. Verify `$?` values `0`, `126`, `127`, `130` (`Ctrl+C`), `141` (`SIGPIPE`), `143` (`SIGTERM` + `wait`), and `137` (`SIGKILL` + `wait`).

---

## Part 6 — Control Flow, Strict Mode, Argument Injection, and `cron` Environment

1. Compare `[ $empty = foo ]` vs `[ "$empty" = foo ]`. Inside `out/`, observe `[ 2 > 10 ]` creating file `10`, delete it, then use `[ 2 -gt 10 ]` and `(( 2 > 10 ))`.
2. In `[[ ... ]]`, contrast `== *.conf` vs `== "$pat"` (`pat='*.conf'`). Extract all 4 octets of `192.168.56.11` via unquoted regex variable `=~` and `${BASH_REMATCH[@]}`.
3. Read `data/tricky.txt` verbatim via `while IFS= read -r line || [[ -n $line ]]; do ...; done < data/tricky.txt` (all 4 lines intact); contrast against `for line in $(cat data/tricky.txt)`.
4. Verify `local` isolation inside functions, and capture `stdout` while checking `return 3`.
5. Synchronize two parallel `sleep 1 &` jobs via `wait "$p1" && wait "$p2"` (~1s total).
6. Build `bin/strict_test.sh` (`set -euo pipefail`) triggering the `(( count++ ))` exit-1 trap from `0`, fix with `(( ++count ))`, and add `mktemp -d` + `trap cleanup EXIT INT TERM`, verifying cleanup on success, forced failure, and `Ctrl+C`. Trace with `PS4='+ ${BASH_SOURCE}:${LINENO}: ' bash -x`.
7. **Argument injection test:** create a file literally named `-v` inside `out/`, pass `out/-v` or run `(cd out && grep foo -- -v)` vs without `--` (`grep` treats `-v` as invert-match flag!). Also confirm `env -i PATH=/usr/bin:/bin` runs scripts cleanly only when `PATH=` is set explicitly.

---

## Part 7 — Build a Cron-Ready, Lock-Protected Log Auditor

Create `/tmp/lab01_bash/bin/audit_entries.sh` (`chmod 0755`, `#!/bin/bash`, `set -euo pipefail`, explicit `PATH=` and `LC_ALL=C`):

1. Require one readable file argument (`${1:?Usage: ...}`), exiting non-zero to `stderr` if missing/unreadable.
2. Acquire a non-blocking `flock -n 9` lock so concurrent launches exit cleanly without clobbering output.
3. Allocate a private `mktemp -d` cleaned up on `EXIT`, `INT`, and `TERM`.
4. Read lines verbatim (spaces, backslashes, final line lacking `\n`), skipping blanks and `#` comments.
5. Track valid lines, skipped lines, and unique entries using an associative array (no subshell counter loss; safe under `set -e` starting at `0`).
6. Output report to both `stdout` and `/tmp/lab01_bash/out/audit_report.txt` via `tee --`.
7. Confirm execution passes under `env -i PATH=/usr/bin:/bin /tmp/lab01_bash/bin/audit_entries.sh /tmp/lab01_bash/data/tricky.txt` reporting line count `4`.

---

## Cleanup Checklist

```bash
set +o noclobber +o pipefail
sudo rm -f /tmp/lab01_root.txt
rm -rf /tmp/lab01_bash
```