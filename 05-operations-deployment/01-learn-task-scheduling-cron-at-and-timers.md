# Task Scheduling (`cron`, `anacron`, `at`, and `systemd` Timers)

## 1. Traditional Task Scheduling (`cron`, `anacron`, and `at`)

### 1.1 `cron` Spools, System Crontabs, and `run-parts` Internals

`cron` (`cron.service` on Ubuntu 26.04 LTS; `crond.service` on Rocky/AlmaLinux 10) wakes up once every 60 seconds, checks cached `mtime` timestamps on its spools and config directories, and launches matching entries inside a child process. Three distinct configuration interfaces exist, and mixing up their column counts or filename rules breaks jobs silently:

| Source | Managed by | Prefix fields before command | Key rules & quirks |
| :--- | :--- | :--- | :--- |
| `/var/spool/cron/crontabs/<user>` (Ubuntu)<br>/`/var/spool/cron/<user>` (Rocky/AlmaLinux 10) | `crontab -e/-l/-r [-u <user>]` (never edit raw spool files directly) | **5 time fields** | Runs as owning `<user>` (`crontab` updates spool safely and signals `cron`) |
| `/etc/crontab` and `/etc/cron.d/<job>` | Root text edits | **5 time fields + `USER`** | Must be owned by `root`, not group/world-writable (`0644`), and **no `.` dots in `/etc/cron.d/` filenames on Ubuntu** |
| `/etc/cron.{hourly,daily,weekly,monthly}/` | `run-parts` | Executable script only | Must be `chmod +x` with `#!`. On Ubuntu/Debian, **`run-parts` silently skips any filename containing a `.`** (such as `backup.sh`) |

```text
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12 or jan-dec)
# │ │ │ │ ┌───────────── day of week (0 - 7, 0 & 7 = Sun, or sun-sat)
# * * * * *  [USER in /etc/crontab & /etc/cron.d]  command
```

Operators: `*` (all), `,` (list `0,30`), `-` (range `1-5`), `/` (step `*/5`), and macros (`@reboot`, `@yearly`, `@monthly`, `@weekly`, `@daily`, `@hourly`). Notice `@reboot` executes once when `cron` starts at boot — avoid it for tasks needing network mounts or databases (`systemd` units handle boot ordering cleanly).

### 1.2 Classic `cron` Pitfalls and Access Control

- **Day-of-Month (`dom`) vs Day-of-Week (`dow`) OR-logic:** when *both* `dom` and `dow` are non-`*`, Vixie `cron`/`cronie` triggers when **either** matches (logical OR, not AND). `30 4 1,15 * 5` runs on the 1st, the 15th, **and** every Friday! To require both ("1st or 15th strictly when it is a Friday"), leave `dow` as `*` and filter in the command:
  ```text
  30 4 1,15 * * [ "$(date +\%u)" -eq 5 ] && /usr/local/bin/job.sh
  ```
- **Unescaped `%` trap:** `cron` converts any unescaped `%` into a newline and passes everything after it into the command's `stdin`. Always escape literal percents as **`\%`** (e.g., `date +\%F`).
- **Minimal `/bin/sh` and `$PATH`:** `cron` skips `~/.bashrc` and `~/.profile`, executes lines through `/bin/sh` (`dash` on Ubuntu 26.04!), and provides a minimal `PATH=/usr/bin:/bin`. Always declare explicit headers in crontabs (`SHELL=/bin/bash`, `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`, `MAILTO=""`), pass full paths, and use `flock(1)` on long-running jobs so slow runs never overlap.
- **Access control (`/etc/cron.allow` and `/etc/cron.deny`):** placed directly inside **`/etc/`** (never `/etc/cron.d/`):
  1. If `/etc/cron.allow` exists -> **only** users listed inside may use `crontab` (`/etc/cron.deny` is ignored).
  2. Else if `/etc/cron.deny` exists -> everyone except listed users may use `crontab`.
  3. Else -> only `root` may use `crontab` (or distribution default).

### 1.3 `anacron` and `at` / `batch`

- **`anacron`:** designed for laptops or hosts powered off overnight that miss `cron.{daily,weekly,monthly}`. Configured in `/etc/anacrontab` (`period_days  delay_min  job_id  command`), `anacron` writes `YYYYMMDD` date stamps inside `/var/spool/anacron/<job_id>` and catches up missed runs after boot (invoked via `/etc/cron.hourly/0anacron` or `anacron.timer`). Force a synchronous test run immediately with `sudo anacron -f -n`.
- **`at` and `batch` (`atd.service`):** schedule single deferred jobs (`/var/spool/cron/atjobs/` on Ubuntu vs `/var/spool/at/` on Rocky/AlmaLinux 10; controlled via `/etc/at.allow` and `/etc/at.deny`). Unlike `cron`, **`at` snapshots your current working directory, `umask`, and exported environment** right into the queued `/bin/sh` script (`at -c <id>` displays the exact captured script):
  ```bash
  echo "/usr/local/bin/maint.sh" | at now + 1 hour
  at -f /root/job.sh 03:30         # Accepts tomorrow, midnight, teatime, YYYY-MM-DD
  batch                            # Executes once system load drops below threshold (0.8 default)
  atq                              # List pending jobs
  at -c 4                          # Inspect captured environment and script body of job #4
  atrm 4                           # Cancel job #4
  ```

---

## 2. Modern Task Scheduling with `systemd` Timers

`systemd` timers replace most server `cron` jobs cleanly because they integrate with `journalctl`, wait on `network-online.target` or mount units, enforce cgroup CPU/RAM caps on the paired `.service`, prevent overlapping runs automatically (a `.timer` never launches a second instance while its `.service` is still active), and catch up missed runs cleanly.

### 2.1 Paired `.service` and `.timer` Blueprint

Create a paired `.service` (`Type=oneshot`, omitting `[Install]`) and `.timer` sharing the same basename inside `/etc/systemd/system/` (or set `Unit=other.service` inside `[Timer]` to point to a differently named service):

```ini
# /etc/systemd/system/db-backup.service
[Unit]
Description=Daily Database Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/db-backup.sh
```

```ini
# /etc/systemd/system/db-backup.timer
[Unit]
Description=Run DB Backup Weekdays at 03:30

[Timer]
OnCalendar=Mon..Fri *-*-* 03:30:00
Persistent=true
RandomizedDelaySec=10min
AccuracySec=1s

[Install]
WantedBy=timers.target
```

### 2.2 Under the Hood: Calendar vs. Monotonic Timers, `Persistent=`, and Coalescing

1. **Realtime (`OnCalendar=`):** fires on wall-clock schedules (`DayOfWeek YYYY-MM-DD HH:MM:SS`, `hourly`, `daily`, `weekly`, `monthly`, ranges `..`, steps `/`).
2. **Monotonic triggers (unaffected by NTP clock jumps or DST):**
   - `OnBootSec=`: delay after kernel finished booting.
   - `OnStartupSec=`: delay after PID 1 (or `systemd --user`) started.
   - `OnUnitActiveSec=`: time since paired service was **last activated** (start-to-start cadence; eliminates schedule drift!).
   - `OnUnitInactiveSec=`: time since paired service **last finished** (guarantees a fixed cooldown gap after heavy runs).
3. **`Persistent=true` stamp files:** when enabled alongside `OnCalendar=`, `systemd` updates an empty marker file at **`/var/lib/systemd/timers/stamp-<name>.timer`** (or `~/.local/share/systemd/timers/` for user timers). On boot, PID 1 compares that stamp's `mtime` against the most recent scheduled `OnCalendar=` timestamp and launches the job immediately if a run was missed while powered down.
4. **Power-saving coalescing (`AccuracySec=` & `RandomizedDelaySec=`):** by default `AccuracySec=1min`, allowing `systemd` to batch timer wakeups within a 1-minute window to minimize CPU wakeups. Set `AccuracySec=1s` (or `1us`) when exact second timing is needed, and add `RandomizedDelaySec=` (`FixedRandomDelay=true` derives a stable per-host offset from `/etc/machine-id`) to spread fleet-wide thundering herds.

Validate syntax, enable the **`.timer`** (never the `.service`), and inspect:

```bash
systemd-analyze calendar "Mon..Fri *-*-* 03:30:00" --iterations=5
sudo systemd-analyze verify /etc/systemd/system/db-backup.*
sudo systemctl daemon-reload
sudo systemctl enable --now db-backup.timer
systemctl list-timers --all
sudo systemctl start db-backup.service    # Test paired unit immediately
journalctl -u db-backup.service -n 20
```

**Transient timers (`systemd-run`):** schedule one-off delayed tasks logged straight to `journald` without creating unit files on disk:

```bash
sudo systemd-run --on-active=30s --unit=one-off-check /usr/local/bin/check.sh
```

**User-scoped timers (`~/.config/systemd/user/`):**

```bash
systemctl --user daemon-reload
systemctl --user enable --now myuser.timer
sudo loginctl enable-linger "$USER"    # Keeps user timers alive after SSH logout!
```

---

## 3. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| `cron` daemon unit | `cron.service` | `crond.service` |
| User `crontab` spool dir | `/var/spool/cron/crontabs/` | `/var/spool/cron/` |
| `at` job spool dir | `/var/spool/cron/atjobs/` | `/var/spool/at/` |
| `cron.d/` & `run-parts` filename dots | Silently **skipped** if name contains `.` | Allowed in `cron.d/` (skips `.rpmsave`/`.rpmnew`) |
| `cron` execution shell & log | `/bin/sh -> dash`; `/var/log/syslog` (`journalctl -u cron`) | `/bin/sh -> bash`; `/var/log/cron` (`journalctl -u crond`) |
| Persistent timer stamps | `/var/lib/systemd/timers/stamp-*.timer` | `/var/lib/systemd/timers/stamp-*.timer` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `0 2 1 * 5` runs on the 1st AND every Friday | Non-`*` `dom` and `dow` combine with logical OR | Keep `dow` `*`; guard inside command (`date +\%u`) |
| `date +%F` inside crontab fails weirdly | Unescaped `%` injects newline + `stdin` | Escape percents as `\%` (`date +\%F`) |
| `/etc/cron.daily/backup.sh` or `/etc/cron.d/my.job` never runs on Ubuntu | `run-parts` and Debian `cron.d` skip filenames containing `.` | Rename without dots (`backup`, `my_job`); verify with `run-parts --test` |
| `/etc/cron.d/job` throws syntax error in logs | Omitted the `USER` column (needs 6 prefix fields) | Insert `root` (or target user) after the 5 time fields |
| `systemctl list-timers` never launches `.timer` | Enabled `.service` instead of `.timer`, or forgot `daemon-reload` | Verify with `systemd-analyze calendar`, `daemon-reload`, `enable --now <x>.timer` |
| User `--user` timer stops firing after SSH logout | `systemd --user` exits when last session closes | Run `sudo loginctl enable-linger <user>` |

---

## 4. Worked End-to-End Scenario

**Situation:** Replace a brittle root crontab entry that missed runs during maintenance reboots, wrote partial dates due to unescaped `%`, and suffered overlapping slow runs, with a persistent weekday `systemd` timer running `/usr/local/bin/nightly-report.sh` at `04:15:00` plus an exact `cron.d` audit backup running on the 1st of each month strictly when it falls on Monday.

```bash
# 1. Schedule catch-up weekday report cleanly via systemd timer
sudo tee /usr/local/bin/nightly-report.sh >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
echo "REPORT_OK $(date -Is)" >> /var/log/nightly-report.log
EOF
sudo chmod 0755 /usr/local/bin/nightly-report.sh

sudo tee /etc/systemd/system/nightly-report.service >/dev/null <<'EOF'
[Unit]
Description=Weekday Nightly Report

[Service]
Type=oneshot
ExecStart=/usr/local/bin/nightly-report.sh
EOF

sudo tee /etc/systemd/system/nightly-report.timer >/dev/null <<'EOF'
[Unit]
Description=Run Nightly Report Mon-Fri at 04:15

[Timer]
OnCalendar=Mon..Fri *-*-* 04:15:00
Persistent=true
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF

systemd-analyze calendar "Mon..Fri *-*-* 04:15:00" --iterations=3
sudo systemd-analyze verify /etc/systemd/system/nightly-report.*
sudo systemctl daemon-reload
sudo systemctl enable --now nightly-report.timer
sudo systemctl start nightly-report.service

# 2. First-Monday-of-month cron.d job (no dots in filename, USER column, escaped \%, flock guard)
cat <<'EOF' | sudo tee /etc/cron.d/first_monday_audit >/dev/null
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
0 5 1 * * root [ "$(date +\%u)" -eq 1 ] && /usr/bin/flock -n /run/lock/first_mon.lock /bin/date +\%F >> /var/log/first_monday.log
EOF
sudo chmod 0644 /etc/cron.d/first_monday_audit

# 3. Verify timer registration and stamp file creation
systemctl list-timers nightly-report.timer
ls -la /var/lib/systemd/timers/stamp-nightly-report.timer
```

---

## 5. Offline Manual References

- `man 5 crontab`, `man 1 crontab`, `man 8 cron` / `man 8 crond`, `man 8 run-parts`, `man 8 anacron`, `man 5 anacrontab`
- `man 1 at`, `man 1 batch`, `man 1 flock`
- `man 5 systemd.timer`, `man 7 systemd.time`, `man 1 systemd-analyze`, `man 1 systemd-run`, `man 1 loginctl`