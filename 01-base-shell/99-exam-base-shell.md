# Exam 01: Base Shell — Redirections, Pipelines, Text Processing, `find`, Links, and Archives

- Format: Live performance-based assessment (7 tasks, 100 points total)
- Time limit: 45 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10)
- Rules:
  - Offline only: use locally installed `man`, `help`, `--help`, and standard OS utilities.
  - Ensure `acl` (`setfacl`/`getfacl`), `rsync`, `bzip2`, and `python3` are installed before running setup.
  - All deliverables must be placed at the exact paths and formats specified under `/var/tmp/exam01/`.

---

## Pre-Exam Setup

Run this block once before starting your timer:

```bash
rm -rf /var/tmp/exam01
mkdir -p /var/tmp/exam01/{inputs,scripts,work,backups,broken,messy_dir,archive_src/sub,archive_src/cache}
mkdir -p /var/tmp/exam01/backups/mirror_dst
chmod -R 0777 /var/tmp/exam01

cat <<'EOF' > /var/tmp/exam01/scripts/emit_streams.sh
#!/bin/sh
echo "STDOUT_OK"
echo "STDERR_ERR" >&2
EOF
chmod +x /var/tmp/exam01/scripts/emit_streams.sh

cat <<'EOF' > /var/tmp/exam01/inputs/access.log
2026-12-19 10:00:01 INFO user=alice ip=10.0.1.10 status=200 bytes=500
2026-12-19 10:01:12 ERROR user=bob ip=192.168.50.11 status=401 bytes=120
2026-12-19 10:02:05 ERROR user=carol ip=203.0.113.44 status=403 bytes=240
2026-12-19 10:03:18 INFO user=alice ip=10.0.1.10 status=200 bytes=1500
2026-12-19 10:04:40 ERROR user=bob ip=192.168.50.11 status=401 bytes=80
2026-12-19 10:05:55 WARN user=dave ip=198.51.100.9 status=403 bytes=300
EOF

cat <<'EOF' > /var/tmp/exam01/inputs/app.conf
# Primary application configuration
Listen 80
# DocumentRoot /var/www/old
RootDir /var/www/app

# Timeout setting
Port 22
EOF

cat <<'EOF' > /var/tmp/exam01/inputs/dept_map.txt
alice Platform
bob Security
carol Platform
dave Network
EOF

printf 'nginx\nchrony\nsshd\nauditd\n' > /var/tmp/exam01/inputs/services_a.txt
printf 'sshd\nfirewalld\nchrony\npodman\n' > /var/tmp/exam01/inputs/services_b.txt
printf 'bob 45\nalice 98\ncarol 82\ndave 91\neve 60\n' > /var/tmp/exam01/inputs/scores.txt
printf '  indented line  \nsecond\\with\\slashes\nthird line\nfinal_no_newline' > /var/tmp/exam01/inputs/tricky.txt

printf '#!/bin/sh\nset -e\ncount=0\ncat /var/tmp/exam01/inputs/tricky.txt | while read line; do ((count++)); done\necho "count=$count"\n' > /var/tmp/exam01/broken/counter.sh
chmod +x /var/tmp/exam01/broken/counter.sh

printf '#!/bin/bash\r\necho "CRLF_FIXED" > /var/tmp/exam01/work/crlf_ok.txt\r\n' > /var/tmp/exam01/broken/crlf_job.sh
chmod +x /var/tmp/exam01/broken/crlf_job.sh

touch "/var/tmp/exam01/messy_dir/server log 1.tmp" "/var/tmp/exam01/messy_dir/backup notes.tmp" "/var/tmp/exam01/messy_dir/keep_prod.conf"

echo "hard data" > /var/tmp/exam01/archive_src/doc_orig.txt
ln /var/tmp/exam01/archive_src/doc_orig.txt /var/tmp/exam01/archive_src/doc_hard.txt
echo "conf_a" > /var/tmp/exam01/archive_src/sub/net.conf
chmod 0664 /var/tmp/exam01/archive_src/sub/net.conf
echo "#!/bin/sh" > /var/tmp/exam01/archive_src/sub/run.sh
chmod 0775 /var/tmp/exam01/archive_src/sub/run.sh
echo "ro_conf" > /var/tmp/exam01/archive_src/sub/safe.conf
chmod 0644 /var/tmp/exam01/archive_src/sub/safe.conf
setfacl -m u:nobody:r /var/tmp/exam01/archive_src/sub/safe.conf
echo "junk" > /var/tmp/exam01/archive_src/ignore.tmp
echo "cached" > /var/tmp/exam01/archive_src/cache/temp.dat
ln -s /nonexistent/missing_target /var/tmp/exam01/archive_src/sub/broken_link
touch -d "5 days ago" /var/tmp/exam01/archive_src/legacy_5d.log
touch -d "10 hours ago" /var/tmp/exam01/archive_src/recent_10h.log
touch /var/tmp/exam01/backups/mirror_dst/stray_old_file.txt

echo "Exam 01 setup complete. Start your 45-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — Redirections, In-Place Sorting, and Literal Variables (15 Points)

1. Run `/var/tmp/exam01/scripts/emit_streams.sh` and create:
   - `/var/tmp/exam01/work/combined.log`: contains both `STDOUT_OK` and `STDERR_ERR`.
   - `/var/tmp/exam01/work/errors_only.log`: contains strictly `STDERR_ERR`.
2. Copy `/var/tmp/exam01/inputs/services_a.txt` to `/var/tmp/exam01/work/sorted_hosts.txt`, then sort `/var/tmp/exam01/work/sorted_hosts.txt` in place in `LC_ALL=C` order (preserving all 4 entries).
3. Create executable `/var/tmp/exam01/scripts/literal_gen.sh` (`chmod 0755`, `#!/bin/bash`) so running `/var/tmp/exam01/scripts/literal_gen.sh hello` prints exactly:
   - Line 1: `ARG1=hello`
   - Line 2: `PATH_LITERAL=$PATH` (the literal text `$PATH`, not the expanded contents of `PATH`).

### Task 2 — Repairing a Broken Automation Script (15 Points)

Do not modify `/var/tmp/exam01/inputs/tricky.txt`. Create `/var/tmp/exam01/work/fixed_counter.sh` (`chmod 0755`, `#!/bin/bash`, strict mode `set -euo pipefail`) that corrects the defects in `/var/tmp/exam01/broken/counter.sh`:

1. Allocates a private temporary directory with `mktemp -d` and removes it automatically on `EXIT`, `INT`, and `TERM`.
2. Reads `/var/tmp/exam01/inputs/tricky.txt` line by line, preserving leading and trailing spaces, literal backslashes, and the final line without a trailing newline, writing all 4 lines into `/var/tmp/exam01/work/tricky_copy.txt`.
3. Counts the 4 lines cleanly and writes `count=4` into `/var/tmp/exam01/work/line_summary.txt`.
4. Run `/var/tmp/exam01/work/fixed_counter.sh` and ensure it works even with `PATH=/usr/bin:/bin`.

### Task 3 — Regex Extraction, Stream Editing, and Aggregation (15 Points)

1. From `/var/tmp/exam01/inputs/access.log`, write the unique `LC_ALL=C`-sorted IPv4 addresses (bare IP only, one per line) for all lines with status `401` or `403` into `/var/tmp/exam01/work/blocked_ips.txt`.
2. Transform `/var/tmp/exam01/inputs/app.conf` into `/var/tmp/exam01/work/app_clean.conf` by removing all `#` comment lines and blank lines, changing `Port 22` to `Port 2222`, and changing `/var/www` to `/srv/www`.
3. Correlate `/var/tmp/exam01/inputs/dept_map.txt` and `/var/tmp/exam01/inputs/access.log` to write total `bytes` per department, sorted alphabetically by department (`<Department> <TotalBytes>`), into `/var/tmp/exam01/work/dept_bytes.txt`.

### Task 4 — Set Comparison, Numeric Sorting, and Line Endings (15 Points)

1. Write entries present only in `/var/tmp/exam01/inputs/services_a.txt` (compared against `services_b.txt`), sorted in `LC_ALL=C` order one per line, into `/var/tmp/exam01/work/only_in_a.txt`.
2. Write the top 3 highest-scoring rows from `/var/tmp/exam01/inputs/scores.txt`, sorted numerically descending by score, into `/var/tmp/exam01/work/top3_scores.txt`.
3. Repair `/var/tmp/exam01/broken/crlf_job.sh` in place (leave no `.bak` file in `/var/tmp/exam01/broken/`) and run it so `/var/tmp/exam01/work/crlf_ok.txt` contains `CRLF_FIXED`.

### Task 5 — `find`, Permissions, Inodes, and Safe Batch Operations (15 Points)

1. Move all `*.tmp` files from `/var/tmp/exam01/messy_dir/` into `/var/tmp/exam01/work/quarantine_tmp/`, leaving `keep_prod.conf` untouched.
2. Audit `/var/tmp/exam01/archive_src/` and produce four `LC_ALL=C`-sorted output files:
   - `/var/tmp/exam01/work/old_files.txt`: basenames only of regular files modified more than 48 hours ago.
   - `/var/tmp/exam01/work/broken_links.txt`: full paths of broken symlinks.
   - `/var/tmp/exam01/work/hardlinked.txt`: full paths of regular files with link count greater than 1.
   - `/var/tmp/exam01/work/writable_audit.txt`: full paths of `*.conf` or `*.sh` files with group write permission set.

### Task 6 — Archiving and Mirroring with Metadata Preservation (15 Points)

1. Create a `bzip2`-compressed archive at `/var/tmp/exam01/backups/src_clean.tar.bz2` from `/var/tmp/exam01/archive_src/` with member paths relative to `/var/tmp/exam01/archive_src/` (no `/var/tmp/exam01` or `archive_src` leading prefix), excluding all `*.tmp` files and the `cache/` directory. Preserve permissions, ACLs, and extended attributes.
2. Mirror the contents of `/var/tmp/exam01/archive_src/` directly into `/var/tmp/exam01/backups/mirror_dst/` (no nested `mirror_dst/archive_src/` folder), preserving hard links, permissions, POSIX ACLs, and extended attributes, and deleting any extraneous files already at the destination.

### Task 7 — Pure Bash Path Inspector (10 Points)

Create executable `/var/tmp/exam01/scripts/path_info.sh` (`chmod 0755`, `#!/bin/bash`, `set -euo pipefail`) using only Bash built-ins and parameter expansion (no `basename`, `dirname`, `sed`, `awk`, `tr`, or `cut`):

1. Require one non-empty positional argument; print an error to `stderr` and exit non-zero if missing or empty.
2. Print 4 lines to `stdout`:
   - `dir=<directory_portion>`
   - `file=<filename_portion>`
   - `stem=<filename_with_all_extensions_stripped>`
   - `upper_stem=<stem_converted_to_uppercase>`
3. Run `/var/tmp/exam01/scripts/path_info.sh /var/log/nginx/app.tar.gz > /var/tmp/exam01/work/path_out.txt`.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam01.sh
#!/usr/bin/env bash
score=0

check() {
    local pts=$1 desc=$2
    shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"
        score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

# Task 1 (15 pts)
check 4 "T1.1a: combined.log has exactly STDOUT_OK and STDERR_ERR" bash -c '
    f=/var/tmp/exam01/work/combined.log
    [ "$(wc -l < "$f")" -eq 2 ] && grep -qx "STDOUT_OK" "$f" && grep -qx "STDERR_ERR" "$f"
'
check 3 "T1.1b: errors_only.log has strictly STDERR_ERR" bash -c '
    f=/var/tmp/exam01/work/errors_only.log
    [ "$(wc -l < "$f")" -eq 1 ] && grep -qx "STDERR_ERR" "$f"
'
check 4 "T1.2: sorted_hosts.txt sorted in place without truncation" bash -c '
    [ "$(cat /var/tmp/exam01/work/sorted_hosts.txt)" = "$(printf "auditd\nchrony\nnginx\nsshd")" ]
'
check 4 "T1.3: literal_gen.sh expands \$1 and emits literal \$PATH" bash -c '
    out=$(/var/tmp/exam01/scripts/literal_gen.sh testarg)
    [ "$(printf "%s\n" "$out" | wc -l)" -eq 2 ] &&
    printf "%s\n" "$out" | grep -qx "ARG1=testarg" &&
    printf "%s\n" "$out" | grep -Fqx "PATH_LITERAL=\$PATH"
'

# Task 2 (15 pts)
check 5 "T2.1: fixed_counter.sh has bash shebang, strict mode, mktemp, trap, and runs with bare PATH" bash -c '
    s=/var/tmp/exam01/work/fixed_counter.sh
    [ -x "$s" ] &&
    head -n1 "$s" | grep -qE "^#!/bin/bash|^#!/usr/bin/env bash" &&
    grep -qE "set -[a-z]*e" "$s" &&
    grep -qE "set -[a-z]*u" "$s" &&
    grep -q "pipefail" "$s" &&
    grep -q "mktemp" "$s" &&
    grep -q "trap" "$s" &&
    env -i PATH=/usr/bin:/bin "$s"
'
check 5 "T2.2: line_summary.txt equals count=4" grep -qx "count=4" /var/tmp/exam01/work/line_summary.txt
check 5 "T2.3: tricky_copy.txt preserves all 4 lines verbatim" python3 -c '
src = open("/var/tmp/exam01/inputs/tricky.txt", "r", encoding="utf-8").read().splitlines()
dst = open("/var/tmp/exam01/work/tricky_copy.txt", "r", encoding="utf-8").read().splitlines()
assert len(dst) == 4 and dst == src
'

# Task 3 (15 pts)
check 5 "T3.1: blocked_ips.txt lists unique sorted 401/403 IPv4s" bash -c '
    [ "$(cat /var/tmp/exam01/work/blocked_ips.txt)" = "$(printf "192.168.50.11\n198.51.100.9\n203.0.113.44")" ]
'
check 5 "T3.2: app_clean.conf stripped comments/blanks and updated Port and path" bash -c '
    [ "$(cat /var/tmp/exam01/work/app_clean.conf)" = "$(printf "Listen 80\nRootDir /srv/www/app\nPort 2222")" ]
'
check 5 "T3.3: dept_bytes.txt correlates bytes per department" bash -c '
    [ "$(cat /var/tmp/exam01/work/dept_bytes.txt)" = "$(printf "Network 300\nPlatform 2240\nSecurity 200")" ]
'

# Task 4 (15 pts)
check 5 "T4.1: only_in_a.txt equals auditd and nginx" bash -c '
    [ "$(cat /var/tmp/exam01/work/only_in_a.txt)" = "$(printf "auditd\nnginx")" ]
'
check 5 "T4.2: top3_scores.txt shows top 3 descending numeric scores" bash -c '
    [ "$(cat /var/tmp/exam01/work/top3_scores.txt)" = "$(printf "alice 98\ndave 91\ncarol 82")" ]
'
check 5 "T4.3: crlf_job.sh Unix LF, no .bak, outputs CRLF_FIXED" bash -c '
    [ ! -e /var/tmp/exam01/broken/crlf_job.sh.bak ] &&
    ! grep -q $'\''\r'\'' /var/tmp/exam01/broken/crlf_job.sh &&
    /var/tmp/exam01/broken/crlf_job.sh &&
    grep -qx "CRLF_FIXED" /var/tmp/exam01/work/crlf_ok.txt
'

# Task 5 (15 pts)
check 4 "T5.1: *.tmp files moved cleanly, keep_prod.conf intact" bash -c '
    [ -f "/var/tmp/exam01/work/quarantine_tmp/server log 1.tmp" ] &&
    [ -f "/var/tmp/exam01/work/quarantine_tmp/backup notes.tmp" ] &&
    [ -f "/var/tmp/exam01/messy_dir/keep_prod.conf" ] &&
    [ ! -e "/var/tmp/exam01/messy_dir/server log 1.tmp" ] &&
    [ ! -e "/var/tmp/exam01/messy_dir/backup notes.tmp" ]
'
check 3 "T5.2: old_files.txt matches legacy_5d.log only" bash -c '
    [ "$(cat /var/tmp/exam01/work/old_files.txt)" = "legacy_5d.log" ]
'
check 2 "T5.3: broken_links.txt identifies broken_link" bash -c '
    [ "$(cat /var/tmp/exam01/work/broken_links.txt)" = "/var/tmp/exam01/archive_src/sub/broken_link" ]
'
check 3 "T5.4: hardlinked.txt identifies doc_hard.txt and doc_orig.txt" bash -c '
    [ "$(cat /var/tmp/exam01/work/hardlinked.txt)" = "$(printf "/var/tmp/exam01/archive_src/doc_hard.txt\n/var/tmp/exam01/archive_src/doc_orig.txt")" ]
'
check 3 "T5.5: writable_audit.txt identifies net.conf and run.sh only" bash -c '
    [ "$(cat /var/tmp/exam01/work/writable_audit.txt)" = "$(printf "/var/tmp/exam01/archive_src/sub/net.conf\n/var/tmp/exam01/archive_src/sub/run.sh")" ]
'

# Task 6 (15 pts)
check 7 "T6.1: src_clean.tar.bz2 valid bzip2 with relative paths and exclusions" bash -c '
    list=$(tar -tjf /var/tmp/exam01/backups/src_clean.tar.bz2)
    file /var/tmp/exam01/backups/src_clean.tar.bz2 | grep -qi "bzip2" &&
    ! printf "%s\n" "$list" | grep -qE "^/?(\./)?(var/tmp|archive_src)" &&
    ! printf "%s\n" "$list" | grep -qE "(\.tmp$|cache/)" &&
    printf "%s\n" "$list" | grep -q "doc_orig.txt"
'
check 8 "T6.2: rsync mirror flat, stray file removed, hard link and ACL preserved" bash -c '
    [ ! -e /var/tmp/exam01/backups/mirror_dst/stray_old_file.txt ] &&
    [ ! -d /var/tmp/exam01/backups/mirror_dst/archive_src ] &&
    [ -f /var/tmp/exam01/backups/mirror_dst/doc_orig.txt ] &&
    [ "$(stat -c %i /var/tmp/exam01/backups/mirror_dst/doc_orig.txt)" = "$(stat -c %i /var/tmp/exam01/backups/mirror_dst/doc_hard.txt)" ] &&
    getfacl -p /var/tmp/exam01/backups/mirror_dst/sub/safe.conf | grep -q "user:nobody:r--"
'

# Task 7 (10 pts)
check 10 "T7: path_info.sh uses pure Bash builtins, validates args, runs with empty PATH" bash -c '
    s=/var/tmp/exam01/scripts/path_info.sh
    [ -x "$s" ] &&
    python3 - "$s" <<'\''PY'\'' &&
import re, sys

def strip_bash_comments(text):
    out = []
    for line in text.splitlines():
        res = []
        in_sq = in_dq = esc = False
        for i, ch in enumerate(line):
            if esc:
                res.append(ch); esc = False; continue
            if ch == "\\" and not in_sq:
                res.append(ch); esc = True; continue
            if ch == "\x27" and not in_dq:
                in_sq = not in_sq; res.append(ch); continue
            if ch == "\"" and not in_sq:
                in_dq = not in_dq; res.append(ch); continue
            if ch == "#" and not in_sq and not in_dq:
                if i == 0 or line[i - 1] in " \t;|&()":
                    break
            res.append(ch)
        out.append("".join(res))
    return "\n".join(out)

cleaned = strip_bash_comments(open(sys.argv[1], encoding="utf-8").read())
assert not re.search(r"\b(basename|dirname|sed|awk|tr|cut)\b", cleaned)
PY
    ! "$s" >/dev/null 2>&1 &&
    ! "$s" "" >/dev/null 2>&1 &&
    out=$(env -i PATH= /bin/bash "$s" /var/log/nginx/app.tar.gz) &&
    [ "$out" = "$(printf "dir=/var/log/nginx\nfile=app.tar.gz\nstem=app\nupper_stem=APP")" ] &&
    [ "$(cat /var/tmp/exam01/work/path_out.txt)" = "$(printf "dir=/var/log/nginx\nfile=app.tar.gz\nstem=app\nupper_stem=APP")" ]
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam01.sh
/var/tmp/verify_exam01.sh
```

---

## Cleanup

```bash
rm -rf /var/tmp/exam01 /var/tmp/verify_exam01.sh
```