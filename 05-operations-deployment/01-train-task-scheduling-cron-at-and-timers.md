# Lab: Task Scheduling (`cron`, `anacron`, `at`, and `systemd` Timers)

Take a VM snapshot before starting (you will create temporary `/etc/cron.d/`, `/etc/cron.allow`, and `/etc/systemd/system/` test files). Clean up all lab units and spool jobs before finishing.

---

## Part 1 — Traditional Scheduling (`cron`, `run-parts`, `anacron`, `at`, `batch`)

1. Verify `cron.service` (`ubuntu-node`) and `crond.service` (`rocky-node`) are active, and locate user spool dirs (`/var/spool/cron/crontabs/` vs `/var/spool/cron/`).
2. Create `/usr/local/bin/lab_cron.sh` (`chmod 0755`) appending `$(date -Is) user=$(id -un) path=$PATH` to `/var/tmp/lab_cron.log`. Add a 5-field user crontab entry (`crontab -e`) running `* * * * *`, wait ~70s, verify `/var/tmp/lab_cron.log` shows cron's stripped `$PATH`, then clear `crontab -r`.
3. Create `/etc/cron.d/lab_sys_cron` (`0644`) with `SHELL=/bin/bash`, explicit `PATH=`, `MAILTO=""`, and 6 prefix columns (`* * * * * root /usr/local/bin/lab_cron.sh`). Temporarily add broken `/etc/cron.d/lab_bad` omitting `root` (and on `ubuntu-node`, test creating `/etc/cron.d/lab.dotted` confirming Debian/Ubuntu cron skips files containing `.`), inspect `journalctl -u cron` / `crond` (or `/var/log/cron`), then remove `/etc/cron.d/lab_*`.
4. On `ubuntu-node`, place two identical executable scripts inside `/etc/cron.daily/`: `lab_dot.sh` and `lab_nodot`. Run `run-parts --test /etc/cron.daily` verifying `lab_dot.sh` is ignored while `lab_nodot` runs. Remove both immediately.
5. Schedule two user crontab lines for one minute:
   - Unescaped `%`: `* * * * * echo $(date +%Y-%m-%d) >> /var/tmp/pct_bad.log 2>&1`
   - Escaped `\%`: `* * * * * echo $(date +\%Y-\%m-\%d) >> /var/tmp/pct_ok.log 2>&1`
   Wait ~70s, compare `/var/tmp/pct_bad.log` against `/var/tmp/pct_ok.log`, then remove both lines.
6. Write a crontab expression firing at `04:30` on the 1st or 15th **only when that day is Friday**, using a `date +\%u` guard (`5`) so `dom`/`dow` OR-logic never misfires.
7. Create test user `cronuser` (`-m -s /bin/bash`). Place only your main user inside `/etc/cron.allow`, prove `sudo -u cronuser crontab -l` fails, switch to `/etc/cron.deny` listing `cronuser` and re-test, then remove `/etc/cron.allow`/`/etc/cron.deny` (or restore original) and delete `cronuser`.
8. Inspect `/etc/anacrontab` and `/var/spool/anacron/` timestamps (`man 8 anacron` for `-f -n`).
9. Ensure `atd.service` is active. Queue `echo 'date > /var/tmp/lab_at1.log' | at now + 2 minutes` and another job at `now + 10 minutes`. Inspect `atq`, inspect the captured environment and working directory inside **`at -c <job_id>`**, wait for `lab_at1.log`, and cancel leftover jobs with `atrm`.

---

## Part 2 — `systemd` Timers (`OnCalendar=`, Monotonic, `Persistent=`, and Coalescing)

1. Test `systemd-analyze calendar` on `"Mon..Fri *-*-* 03:30:00"` (`--iterations=5`), `"*:0/15"` (`--iterations=4`), and invalid `"2026-13-45 25:00"`.
2. Create `/etc/systemd/system/lab-tick.service` (`Type=oneshot`, `ExecStart=/bin/bash -c 'echo "tick $(date -Is)" >> /var/tmp/lab_timer.log'`, omitting `[Install]`) and `/etc/systemd/system/lab-tick.timer` (`OnCalendar=*-*-* *:*:00`, `Persistent=true`, `AccuracySec=1s`, `RandomizedDelaySec=5s`, `[Install] WantedBy=timers.target`).
3. Validate via `sudo systemd-analyze verify /etc/systemd/system/lab-tick.*`, run `sudo systemctl daemon-reload`, and run `sudo systemctl enable --now lab-tick.timer`.
4. Confirm `systemctl list-timers --all` shows `lab-tick.timer`, wait ~70s verifying `/var/tmp/lab_timer.log`, `journalctl -u lab-tick.service`, and the persistent stamp file **`ls -l /var/lib/systemd/timers/stamp-lab-tick.timer`**. Also run `sudo systemctl start lab-tick.service` manually.
5. **Overlap protection + monotonic `OnUnitActiveSec=`:** create a temporary service sleeping `25s` and a monotonic timer with `OnActiveSec=5s` + `OnUnitActiveSec=10s` + `AccuracySec=1s`. Start the timer and watch `ps` / `journalctl` over 35s to verify `systemd` never spawns a second overlapping service instance while the first run is still active! Stop and remove both test units.
6. Launch a transient one-shot timer with `sudo systemd-run --on-active=10s --unit=lab-transient /bin/sh -c 'date > /var/tmp/lab_transient.log'`, watch `systemctl list-timers`, and verify `/var/tmp/lab_transient.log` appears after ~10s.
7. As normal user, create `~/.config/systemd/user/lab-user.{service,timer}`, run `systemctl --user daemon-reload && systemctl --user enable --now lab-user.timer`, inspect `systemctl --user list-timers`, enable lingering (`sudo loginctl enable-linger "$USER"`), log out and reconnect (or verify `Linger=yes` via `loginctl show-user`), then disable, delete the user units, and revert `disable-linger`.

---

## Part 3 — Integrated Catch-Up Scheduling Drill

Deploy a weekday timer `pkg-audit.timer` (`OnCalendar=Mon..Fri *-*-* 06:00:00`, `Persistent=true`, `AccuracySec=1s`) paired with `pkg-audit.service` (`Type=oneshot`) appending `$(date -Is)` to `/var/tmp/lab_audit_sched.log`, pass `systemd-analyze verify`, enable `--now`, confirm `stamp-pkg-audit.timer` exists after running `pkg-audit.service` once manually, and also schedule a valid `/etc/cron.d/lab_cap_cron` entry using `flock` and escaped `\%F`.

---

## Cleanup Checklist

```bash
sudo systemctl stop lab-tick.timer pkg-audit.timer lab-transient.timer 2>/dev/null || true
sudo systemctl disable lab-tick.timer pkg-audit.timer 2>/dev/null || true
sudo loginctl disable-linger "$USER" 2>/dev/null || true
sudo rm -f /etc/systemd/system/lab-tick.* /etc/systemd/system/pkg-audit.* /usr/local/bin/lab_cron.sh
sudo rm -f /etc/cron.d/lab_* /var/tmp/lab_* /var/tmp/pct_*.log
sudo systemctl daemon-reload && sudo systemctl reset-failed
for id in $(atq 2>/dev/null | awk '{print $1}'); do atrm "$id"; done
```