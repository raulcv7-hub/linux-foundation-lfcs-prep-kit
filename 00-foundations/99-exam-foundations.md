# Exam 00: Foundations — Terminal Basics, Editors, `tmux`, `jq`, FHS, Consoles, Locales, and Local Docs

- Format: Live performance-based assessment (8 tasks, 100 points total)
- Time limit: 45 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10)
- Rules:
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, `/etc/`, and OS utilities.
  - System configuration changes must persist across reboots unless a task asks for a runtime inspection.
  - Ensure `vim`, `nano`, `tmux`, `jq`, `man-db`, and `info` are installed before starting the setup block. On minimal Rocky/AlmaLinux 10 installs with `tsflags=nodocs`, verify at least one `.info` archive exists under `/usr/share/info/` before starting Task 8 (for example by reinstalling `coreutils` or `bash` without `nodocs` if empty).

---

## Pre-Exam Setup

Run this block once before starting your timer:

```bash
sudo rm -rf /var/tmp/exam00 /var/tmp/exam00_assets /opt/exam00_bin /usr/bin/exam_probe /usr/local/bin/exam_probe /etc/tmpfiles.d/exam_cache.conf /run/exam_cache
sudo mkdir -p /var/tmp/exam00/{weird,app} /var/tmp/exam00_assets /opt/exam00_bin
sudo chmod 0777 /var/tmp/exam00 /var/tmp/exam00/weird /var/tmp/exam00/app

# Task 1 fixtures
printf 'remove me\n' > "/var/tmp/exam00/weird/-drop-me.txt"
printf 'KEEP_OK\n' > "/var/tmp/exam00/weird/keep file.txt"

printf '#!/bin/sh\r\necho "RUN00_OK" > /var/tmp/exam00/app/ran.txt\r\n' > /var/tmp/exam00/app/run.sh
chmod 0644 /var/tmp/exam00/app/run.sh

cat <<'EOF' > /var/tmp/exam00/app/service.conf
listen = 8080
root = /var/www/site
upload_dir = /var/www/uploads
debug_trace = true
debug_sql = true
mode = "old"
EOF

cat <<'EOF' > /var/tmp/exam00/app/inventory.json
{
  "nodes": [
    {"name": "app-01", "status": "active", "ip": "10.0.10.11"},
    {"name": "app-02", "status": "drain", "ip": "10.0.10.12"},
    {"name": "edge-01", "status": "active", "ip": null},
  ]
}
EOF

# Task 5 shadowing binary fixtures
sudo tee /usr/bin/exam_probe >/dev/null <<'EOF'
#!/bin/sh
echo "OLD_BINARY"
EOF
sudo tee /opt/exam00_bin/exam_probe >/dev/null <<'EOF'
#!/bin/sh
echo "NEW_BINARY"
EOF
sudo chmod 0755 /usr/bin/exam_probe /opt/exam00_bin/exam_probe

# Task 6 break man-db index cache (backup kept for cleanup)
if [ -d /var/cache/man ]; then
    sudo tar -cf /var/tmp/.exam00_man_bak.tar -C /var/cache man 2>/dev/null || true
    sudo find /var/cache/man -name 'index.db*' -delete 2>/dev/null || true
fi

# Task 8 unindexed local manual page
cat <<'EOF' | sudo tee /var/tmp/exam00_assets/examtool.1 >/dev/null
.TH EXAMTOOL 1 "2026-12-19" "LFCS Exam" "User Commands"
.SH NAME
examtool \- offline diagnostic target inspector
.SH SYNOPSIS
.B examtool
[\fB\-v\fR]
.I TARGET
.SH DESCRIPTION
Validates local directory persistence and documentation readiness.
.SH EXIT STATUS
.TP
.B 0
Target is healthy and persistent.
.TP
.B 42
Target requires a persistent rule under /etc/tmpfiles.d/.
.SH FILES
.I /etc/tmpfiles.d/exam_cache.conf
EOF

# Pre-flight info documentation check
if ! find /usr/share/info -type f \( -name '*.info*' \) 2>/dev/null | grep -q .; then
    echo "NOTE: /usr/share/info appears empty (nodocs?). Install a package with info docs before Task 8.3."
fi

tmux kill-session -t exam00_mon 2>/dev/null || true
echo "Exam 00 setup complete. Start your 45-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — File Operations, Editing, Line Endings, and JSON (20 Points)

1. Remove `/var/tmp/exam00/weird/-drop-me.txt` without deleting or modifying `/var/tmp/exam00/weird/keep file.txt`.
2. Convert `/var/tmp/exam00/app/run.sh` to Unix line endings, make it executable, and execute it so `/var/tmp/exam00/app/ran.txt` contains `RUN00_OK`.
3. Update `/var/tmp/exam00/app/service.conf` so that:
   - `listen = 9090`
   - `/var/www` paths are changed to `/srv/www`
   - `debug_trace` and `debug_sql` lines are commented out with a leading `#`
   - `mode = "prod"`
4. Repair `/var/tmp/exam00/app/inventory.json` so it is valid JSON, then write all `active` nodes (sorted alphabetically, unquoted raw text, one per line, format `<name> <ip_or_none>`) into `/var/tmp/exam00/active_nodes.txt`.

### Task 2 — Persistent Terminal Session (10 Points)

Create a detached `tmux` session named `exam00_mon` containing a window named `logs` with at least two panes. Leave the session running when you finish the exam.

### Task 3 — FHS, `/usr`-Merge, `/tmp` Backing, and `/run` Persistence (15 Points)

1. Write `/var/tmp/exam00/fhs_audit.txt` in exact `key=value` format (no spaces around `=`):
   - `bash_bin_inode=<inode_of_/bin/bash>`
   - `bash_usrbin_inode=<inode_of_/usr/bin/bash>`
   - `systemd_resolved_dir=<canonical_directory_path_of_/lib/systemd/system>`
   - `tmp_fstype=<active_filesystem_type_backing_/tmp>`
2. Ensure `/run/exam_cache` exists now owned by `root:root` with mode `0750` and is recreated automatically on every reboot via `/etc/tmpfiles.d/exam_cache.conf`.

### Task 4 — Consoles, Sessions, and Default Boot Target (10 Points)

Without modifying `/etc/systemd/logind.conf` or the default boot target, write `/var/tmp/exam00/session_audit.txt` in exact `key=value` format (note: on Ubuntu 26.04 LTS without `utmp`, use `uptime -s` for `last_boot`):

- `current_tty=<active_terminal_device_for_your_shell>`
- `autovts_configured=<effective_numeric_NAutoVTs_value>`
- `default_target=<persistent_default_systemd_target>`
- `last_boot=<YYYY-MM-DD HH:MM>`

### Task 5 — Command Lookup Precedence and Cache Recovery (10 Points)

1. Run `exam_probe` once in your interactive shell.
2. Move `/opt/exam00_bin/exam_probe` to `/usr/local/bin/exam_probe` (mode `0755`) and ensure running bare `exam_probe` in your active shell outputs `NEW_BINARY`.
3. Write `/var/tmp/exam00/cmd_audit.txt` in exact `key=value` format (`primary` values must be one of `alias`, `keyword`, `builtin`, or `file`):
   - `cd_primary=<type>`
   - `time_primary=<type>`
   - `time_has_external_binary=<yes|no>`
   - `exam_probe_active_path=<resolved_path_of_exam_probe>`

### Task 6 — Manual Database Recovery and Lookup (15 Points)

1. Repair the system manual keyword index database without removing any manual pages.
2. Using only local manuals, write `/var/tmp/exam00/man_audit.txt` in exact `key=value` format:
   - `passwd_file_section=<section_number_for_/etc/passwd_format>`
   - `crontab_file_path=<physical_path_on_disk_for_section_5_crontab_page>`
   - `allowusers_manpage=<section_5_page_name_documenting_AllowUsers>`
   - `xsystemd_idle_manpage=<section_5_page_name_documenting_x-systemd.idle-timeout>`
   - `shadow_field8_name=<short_meaning_of_field_8_in_shadow>`

### Task 7 — `/usr/share/doc/` and Package Ownership (10 Points)

1. Save strictly the package name owning `/etc/nsswitch.conf` (single line, package name only) to `/var/tmp/exam00/nss_owner.txt`.
2. Copy one README or example file from `/usr/share/doc/` as readable uncompressed plain text into `/var/tmp/exam00/doc_sample` without modifying or removing the original file.
3. Save the list of absolute `/etc/` configuration file paths shipped by `openssh-server` (or `chrony` if `openssh-server` is not installed), sorted in ASCII byte order (`LC_ALL=C`), one path per line, to `/var/tmp/exam00/pkg_configs.txt`.

### Task 8 — Unindexed Manual, `systemd.directives`, and GNU `info` (10 Points)

1. Read `/var/tmp/exam00_assets/examtool.1` without copying or moving it into `/usr/share/man/`.
2. Write `/var/tmp/exam00/directives_audit.txt` in exact `key=value` format:
   - `examtool_exit_code=<non_zero_exit_code_for_missing_tmpfiles_rule>`
   - `memorymax_manpage=<page_name_documenting_MemoryMax=>`
   - `oncalendar_manpage=<page_name_documenting_OnCalendar=>`
3. Save the first 10 lines of a flattened plain-text GNU `info` manual (`coreutils`, `bash`, or `tar`) into `/var/tmp/exam00/info_head.txt`.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam00.sh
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

# Task 1 (20 pts)
check 4 "T1.1: -drop-me.txt deleted and keep file.txt intact" bash -c '
    [ ! -e "/var/tmp/exam00/weird/-drop-me.txt" ] &&
    grep -qx "KEEP_OK" "/var/tmp/exam00/weird/keep file.txt"
'
check 5 "T1.2: run.sh Unix LF, executable, produced RUN00_OK" bash -c '
    ! grep -q $'\''\r'\'' /var/tmp/exam00/app/run.sh &&
    [ -x /var/tmp/exam00/app/run.sh ] &&
    grep -qx "RUN00_OK" /var/tmp/exam00/app/ran.txt
'
check 6 "T1.3: service.conf updated accurately" bash -c '
    f=/var/tmp/exam00/app/service.conf
    grep -qx "listen = 9090" "$f" &&
    grep -qx "root = /srv/www/site" "$f" &&
    grep -qx "upload_dir = /srv/www/uploads" "$f" &&
    ! grep -q "/var/www" "$f" &&
    grep -qE "^#\s*debug_trace = true" "$f" &&
    grep -qE "^#\s*debug_sql = true" "$f" &&
    grep -qx "mode = \"prod\"" "$f"
'
check 5 "T1.4: inventory.json valid and active_nodes.txt exact" bash -c '
    jq empty /var/tmp/exam00/app/inventory.json &&
    [ "$(cat /var/tmp/exam00/active_nodes.txt)" = "$(printf "app-01 10.0.10.11\nedge-01 none")" ]
'

# Task 2 (10 pts)
check 10 "T2: tmux session exam00_mon running with window logs and >=2 panes" bash -c '
    tmux has-session -t exam00_mon &&
    [ "$(tmux list-windows -t exam00_mon -F "#{window_name}" | grep -cx "logs")" -ge 1 ] &&
    [ "$(tmux list-panes -t exam00_mon:logs | wc -l)" -ge 2 ]
'

# Task 3 (15 pts)
check 5 "T3.1: fhs_audit.txt matches inodes, resolved path, and /tmp fstype" bash -c '
    f=/var/tmp/exam00/fhs_audit.txt
    in1=$(stat -c %i /bin/bash)
    in2=$(stat -c %i /usr/bin/bash)
    tfs=$(findmnt -no FSTYPE -T /tmp)
    [ -n "$tfs" ] &&
    grep -qx "bash_bin_inode=$in1" "$f" &&
    grep -qx "bash_usrbin_inode=$in2" "$f" &&
    grep -qx "systemd_resolved_dir=/usr/lib/systemd/system" "$f" &&
    grep -qx "tmp_fstype=$tfs" "$f"
'
check 5 "T3.2a: /etc/tmpfiles.d/exam_cache.conf valid d rule" \
    grep -qE '^d\s+/run/exam_cache\s+0?750\s+root\s+root(\s|$)' /etc/tmpfiles.d/exam_cache.conf
check 5 "T3.2b: /run/exam_cache exists with 750 root:root" bash -c '
    [ -d /run/exam_cache ] && [ "$(stat -c "%a %U %G" /run/exam_cache)" = "750 root root" ]
'

# Task 4 (10 pts)
check 10 "T4: session_audit.txt matches live tty, NAutoVTs, default target, and boot time" bash -c '
    f=/var/tmp/exam00/session_audit.txt
    def=$(systemctl get-default)
    nvt=$(grep -E "^NAutoVTs=[0-9]+" /etc/systemd/logind.conf 2>/dev/null | tail -n1 | cut -d= -f2)
    [ -n "$nvt" ] || nvt=6
    exp_boot=$(uptime -s 2>/dev/null | grep -oE "^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}" | head -n1)
    if [ -z "$exp_boot" ]; then
        exp_boot=$(LC_ALL=C who -b 2>/dev/null | grep -oE "[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}" | head -n1)
    fi
    grep -qE "^current_tty=/dev/(pts/[0-9]+|tty[0-9]+)$" "$f" &&
    grep -qx "autovts_configured=$nvt" "$f" &&
    grep -qx "default_target=$def" "$f" &&
    if [ -n "$exp_boot" ]; then grep -qx "last_boot=$exp_boot" "$f"; else grep -qE "^last_boot=[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}$" "$f"; fi
'

# Task 5 (10 pts)
check 5 "T5.1: /usr/local/bin/exam_probe active and prints NEW_BINARY" bash -c '
    [ -x /usr/local/bin/exam_probe ] && [ "$(/usr/local/bin/exam_probe)" = "NEW_BINARY" ]
'
check 5 "T5.2: cmd_audit.txt accurately reports cd, time, and exam_probe path" bash -c '
    f=/var/tmp/exam00/cmd_audit.txt
    [ -x /usr/bin/time ] && exp_ext=yes || exp_ext=no
    grep -qx "cd_primary=builtin" "$f" &&
    grep -qx "time_primary=keyword" "$f" &&
    grep -qx "time_has_external_binary=$exp_ext" "$f" &&
    grep -qx "exam_probe_active_path=/usr/local/bin/exam_probe" "$f"
'

# Task 6 (15 pts)
check 5 "T6.1: mandb index rebuilt (man -k crontab succeeds)" man -k crontab
check 10 "T6.2: man_audit.txt values match local manuals" bash -c '
    f=/var/tmp/exam00/man_audit.txt
    p_cron=$(man -w 5 crontab)
    grep -qx "passwd_file_section=5" "$f" &&
    grep -qx "crontab_file_path=$p_cron" "$f" &&
    grep -qiE "^allowusers_manpage=sshd_config(\(5\))?$" "$f" &&
    grep -qiE "^xsystemd_idle_manpage=systemd\.mount(\(5\))?$" "$f" &&
    grep -qiE "^shadow_field8_name=.*expir" "$f"
'

# Task 7 (10 pts)
check 3 "T7.1: nss_owner.txt names exact package owning /etc/nsswitch.conf" bash -c '
    owner=$(tr -d "[:space:]" < /var/tmp/exam00/nss_owner.txt)
    [ -n "$owner" ] || exit 1
    if command -v dpkg >/dev/null 2>&1; then
        dpkg -S /etc/nsswitch.conf | grep -q "^${owner}:"
    else
        rpm -qf --qf "%{NAME}\n" /etc/nsswitch.conf | grep -qx "$owner"
    fi
'
check 3 "T7.2: doc_sample is readable uncompressed plain text" bash -c '
    [ -s /var/tmp/exam00/doc_sample ] && ! file /var/tmp/exam00/doc_sample | grep -qi "compressed"
'
check 4 "T7.3: pkg_configs.txt LC_ALL=C sorted list of /etc/ config paths" bash -c '
    f=/var/tmp/exam00/pkg_configs.txt
    [ -s "$f" ] && ! grep -qv "^/etc/" "$f" && [ "$(LC_ALL=C sort "$f")" = "$(cat "$f")" ]
'

# Task 8 (10 pts)
check 5 "T8.2: directives_audit.txt matches examtool.1 and systemd.directives" bash -c '
    f=/var/tmp/exam00/directives_audit.txt
    grep -qx "examtool_exit_code=42" "$f" &&
    grep -qiE "^memorymax_manpage=systemd\.resource-control(\(5\))?$" "$f" &&
    grep -qiE "^oncalendar_manpage=systemd\.timer(\(5\))?$" "$f"
'
check 5 "T8.3: info_head.txt contains exactly 10 lines of info manual text" bash -c '
    [ -s /var/tmp/exam00/info_head.txt ] && [ "$(wc -l < /var/tmp/exam00/info_head.txt)" -eq 10 ]
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam00.sh
/var/tmp/verify_exam00.sh
```

---

## Cleanup

```bash
tmux kill-session -t exam00_mon 2>/dev/null || true
sudo rm -f /etc/tmpfiles.d/exam_cache.conf /usr/bin/exam_probe /usr/local/bin/exam_probe
sudo rm -rf /run/exam_cache /opt/exam00_bin /var/tmp/exam00 /var/tmp/exam00_assets /var/tmp/verify_exam00.sh
if [ -f /var/tmp/.exam00_man_bak.tar ]; then
    sudo tar -xf /var/tmp/.exam00_man_bak.tar -C /var/cache 2>/dev/null || true
    sudo rm -f /var/tmp/.exam00_man_bak.tar
fi
sudo mandb -q
```