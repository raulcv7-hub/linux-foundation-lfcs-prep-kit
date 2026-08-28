# Lab: System Performance Diagnostics and Disk Space Exhaustion

Work inside `/tmp/lab03_perf` for loopback disk-exhaustion drills (never fill your real `/` filesystem). Verify `sysstat`, `strace`, `lsof`, `psmisc` (`fuser`), and `htop` are installed before starting.

---

## Setup Fixture

```bash
rm -rf /tmp/lab03_perf
mkdir -p /tmp/lab03_perf/{mnt_blocks,mnt_inodes,mnt_open,outer_mnt,outer_view}
which uptime free top vmstat mpstat pidstat sar strace lsof fuser
```

---

## Part 1 — CPU, Load Average, Context Switches, and Affinity

1. Record `nproc`, `lscpu | grep '^CPU(s):'`, `uptime`, and `cat /proc/loadavg`.
2. Start one single-threaded CPU worker (`yes > /dev/null &`), save its PID, and after 30–60s inspect:
   - `mpstat -P ALL 1 4` (aggregate `%usr` vs one core pinned near `0% idle`).
   - `pidstat -u -r -d 1 3` (observe `minflt/s` vs `majflt/s`).
   - `grep ctxt_switches /proc/<YES_PID>/status` (compare `voluntary` vs `nonvoluntary` during contention).
   - `taskset -cp <YES_PID>` (read-only affinity mask).
   - `top` hotkeys (`P`, `M`, `1`, `H`, `c`, `q`), batch `top -b -n 1 -o %CPU | head -n 20`, and `htop` (`F5`, `F4`).
3. Inspect `ps -eo pid,stat,wchan:20,comm | head -n 20`, then kill `yes` cleanly.

---

## Part 2 — Memory, `PSS`, Dirty Writeback, Slab, OOM Score, PSI, and `vmstat`

1. Inspect `free -h` and read `MemTotal`, `MemFree`, `MemAvailable`, `Buffers`, `Cached`, `Dirty`, `Writeback`, `Slab`, `SReclaimable`, `SUnreclaim`, and `AnonPages` from `/proc/meminfo`.
2. Compare `VmSize`/`VmRSS` in `/proc/$$/status` against **`Pss`** and **`Rss`** in `/proc/$$/smaps_rollup`, and inspect `cat /proc/$$/oom_score /proc/$$/oom_score_adj` plus `sudo slabtop -o | head -n 15`.
3. Check `/proc/pressure/{cpu,memory,io}` on both `ubuntu-node` and `rocky-node`. On `rocky-node`, check `/proc/cmdline` for `psi=1` (enable via `sudo grubby --update-kernel ALL --args="psi=1"` and reboot if testing live PSI on Rocky 10).
4. Inspect `sudo journalctl -k -g "Out of memory|Killed process"` and `dmesg -T | grep -iE "oom|killed process"`.
5. Run `vmstat 1 6` while writing a short burst (`dd if=/dev/zero of=/tmp/lab03_perf/vm_io.tmp bs=1M count=256 status=none`), polling `grep -E 'Dirty|Writeback' /proc/meminfo` in a second pane. Discard line 1 of `vmstat` and inspect `b`, `bo`, `wa` on lines 2–6. Delete `vm_io.tmp`.

---

## Part 3 — Historical Telemetry with `sar` / `sysstat`

1. On `ubuntu-node` and `rocky-node`, compare `sysstat` data dirs (`/var/log/sysstat/` vs `/var/log/sa/`), `HISTORY=`, and timers (`systemctl list-timers 'sysstat*'`).
2. Enable `sysstat` cleanly (`sudo dpkg-reconfigure sysstat` or enable `sysstat` + `sysstat-collect.timer` on `ubuntu-node`; `sudo systemctl enable --now sysstat` on `rocky-node`), trigger `sudo systemctl start sysstat-collect.service`, and verify today's `saDD` exists.
3. Capture `sar -o /tmp/lab03_perf/inc.sa 2 5` and replay with `-u`, `-r`, `-S`, `-B`, `-q`, `-d -p`, and `-n DEV` (plus `-s`/`-e` windows against today's `saDD`).

---

## Part 4 — Syscall Tracing (`strace`) and Open Descriptors (`lsof`, `fuser`)

1. Compare `strace -e open,access cat /etc/no_such_lab_file` against `strace -f -Z -e trace=%file cat /etc/no_such_lab_file` (modern `openat()` + `-Z` failing-only filter!).
2. Run `strace -f -e trace=%network curl -s http://127.0.0.1:9/` to isolate `connect(...) = -1 ECONNREFUSED`.
3. Attach briefly to `sleep 60 &` using `sudo strace -yy -tt -T -p $!` (`Ctrl+C` after 2–3s), run `strace -c ls /etc >/dev/null`, and terminate `sleep`.
4. Run `sudo lsof -iTCP -sTCP:LISTEN -nP` and `sudo lsof -p $$`. Open `less /etc/hosts` in a second pane and identify its PID via both `sudo lsof /etc/hosts` and `sudo fuser -vm /etc/hosts`, then quit `less`.

---

## Part 5 — Four-Step Disk Exhaustion Lab

1. **Reserved 5% blocks (`ext4`):** Create 100 MiB `blocks.img` (`mkfs.ext4 -q`), mount at `/tmp/lab03_perf/mnt_blocks`, check `Reserved block count` via `tune2fs -l`, make a user-owned subdir, fill as normal user until `ENOSPC`, verify `df -h` shows `100%` while `root` can still write, run `sudo tune2fs -m 0`, confirm normal user writes again, then unmount.
2. **Inode exhaustion (`df -i`):** Create 50 MiB `inodes.img` formatted with strictly `128` inodes (`mkfs.ext4 -q -N 128`), mount at `/tmp/lab03_perf/mnt_inodes`, create empty files inside `mnt_inodes/spam/` until `ENOSPC`, verify `df -h` shows ~90%+ free MB while `df -ih` shows `100% IUse%`, locate `spam/` via `find ... -xdev -printf '%h\n' | sort | uniq -c | sort -rn`, then clean up and unmount.
3. **Sparse files and hidden mount masking:**
   - Run `truncate -s 500M /tmp/lab03_perf/sparse.img`; compare `ls -lh`, `du -h`, and `du -h --apparent-size`.
   - Create 60 MiB `outer.img` and 12 MiB `inner.img` (`ext4`), mount `outer.img` at `outer_mnt`, write 20 MiB `outer_mnt/sub/hidden_20m.bin`, mount `inner.img` over `outer_mnt/sub`, verify `du -xh outer_mnt` hides the 20 MiB while `df -h outer_mnt` counts it, bind-mount `outer_mnt` to `outer_view`, remove `outer_view/sub/hidden_20m.bin`, verify `df -h outer_mnt` freed the space without unmounting `inner.img`, then unmount `outer_view`, `outer_mnt/sub`, and `outer_mnt`.
4. **Open deleted file (`lsof +L1`):** Mount 60 MiB `ext4` image at `mnt_open`, create 35 MiB `app.log`, hold FD 9 open via `bash -c 'exec 9<>/tmp/lab03_perf/mnt_open/app.log; sleep 300' &`, `rm` `app.log`, confirm `du -sh` drops while `df -h` stays ~35 MiB used, locate PID + FD via `sudo lsof +L1`, reclaim cleanly via `sudo truncate -s 0 /proc/<PID>/fd/9`, confirm `df -h` drops immediately, kill `sleep`, and unmount `mnt_open`.

---

## Part 6 — Safe Cleanup Verification and Silent-Failure Drill

1. Check `journalctl --disk-usage` and `/etc/systemd/journald.conf`. Test `truncate -s 0` on a scratch log file `/tmp/lab03_perf/active.log`.
2. Build silent-failure script `/tmp/lab03_perf/silent_check` (`#!/usr/bin/env python3` checking `/tmp/lab03_perf/.gate.conf` for `"OPEN=1"`, exiting `1` quietly if absent), isolate the missing path with `strace -f -Z -e trace=%file`, create `.gate.conf`, and confirm exit `0`.

---

## Cleanup Checklist

```bash
pkill -f 'lab03_perf/mnt_open/app\.log' 2>/dev/null || true
sudo umount /tmp/lab03_perf/outer_view /tmp/lab03_perf/outer_mnt/sub /tmp/lab03_perf/outer_mnt /tmp/lab03_perf/mnt_* 2>/dev/null || true
findmnt | grep lab03_perf || echo "NO_LAB_MOUNTS"
sudo rm -rf /tmp/lab03_perf
```