# Lab: Kernel Parameters (`sysctl`), Modules, `udev`, Processes, and System Logging

Take a VM snapshot before starting. Never blacklist your root disk, filesystem, or NIC drivers — test safely with `dummy`, `cramfs`, or `udf`. Clean up every temporary drop-in rule before finishing.

---

## Pre-Lab Check

1. Compare `uname -r`, `/usr/lib/modules/$(uname -r)/`, and whether `/var/log/journal/` exists on both `ubuntu-node` (Ubuntu 26.04 LTS) and `rocky-node` (Rocky / AlmaLinux 10).
2. Confirm `psmisc` (`killall`, `pstree`) and `rsyslog` are installed.

---

## Part 1 — Kernel Parameters (`/proc/sys/` and `sysctl`)

1. Count exposed parameters (`sysctl -a | wc -l`) and read `net.ipv4.ip_forward` via `sysctl` and `/proc/sys/net/ipv4/ip_forward`. Confirm `net.bridge.bridge-nf-call-iptables` stays hidden until `sudo modprobe br_netfilter` runs.
2. Confirm loopback ping works (`ping -c 2 127.0.0.1`), set `net.ipv4.icmp_echo_ignore_all=1` non-persistently (`sudo sysctl -w`), verify `ping` drops 100%, then restore `0` directly via `/proc/sys/net/ipv4/icmp_echo_ignore_all` (`sudo tee`).
3. Set `net.ipv4.icmp_echo_ignore_all=1` via `sysctl -w` only, reboot, and confirm it reverted to `0`.
4. List drop-ins under `/etc/sysctl.d/`, `/run/sysctl.d/`, and `/usr/lib/sysctl.d/`. Create `/etc/sysctl.d/99-lab-params.conf`:
   ```text
   net.ipv4.ip_forward = 1
   vm.swappiness = 15
   vm.vfs_cache_pressure = 60
   fs.file-max = 200000
   ```
5. Reset `net.ipv4.ip_forward=0` temporarily (`sysctl -w`), run bare `sudo sysctl -p` (no filename!), verify `net.ipv4.ip_forward` stayed `0`.
6. Apply properly via `sudo sysctl --system`. Add `/etc/sysctl.d/99-zzz-override.conf` setting `vm.swappiness = 25`, run `sudo sysctl --system`, confirm `25` won, reboot, and verify `ip_forward = 1` and `vm.swappiness = 25` persisted.

---

## Part 2 — Kernel Modules (`.ko`, Signatures, `modules.alias`) and `udev`

1. Inspect `lsmod | head -n 20`, `modinfo dummy`, `modinfo -F sig_id dummy` (signature metadata if signed), and check `/usr/lib/modules/$(uname -r)/modules.dep` + `modules.alias | head -n 15`.
2. Load `dummy` via `sudo modprobe dummy numdummies=2`, confirm `dummy0` and `dummy1` in `ip -br link`, then unload (`sudo modprobe -r dummy`).
3. Persist auto-loading in `/etc/modules-load.d/lab-dummy.conf` (`dummy`) and `/etc/modprobe.d/lab-dummy.conf` (`options dummy numdummies=2`). Restart `systemd-modules-load.service` verifying `dummy0` and `dummy1` appear.
4. Confirm `modinfo cramfs` exists, load/unload once cleanly, then add **only** `blacklist cramfs` in `/etc/modprobe.d/lab-disable-cramfs.conf`. Run `sudo modprobe cramfs` and prove `lsmod | grep cramfs` still loads! Unload, append `install cramfs /bin/false`, re-run `sudo modprobe cramfs`, and verify loading is blocked. Inspect `dracut --help | head -n 25` on both VMs.
5. Create 16 MiB `/var/tmp/lab05_udev.img` (32,768 sectors) and attach via `sudo losetup -f --show /var/tmp/lab05_udev.img` (`<LOOP>`).
6. In `tmux` Pane 1 watch `sudo udevadm monitor --property`. In Pane 2 run `sudo udevadm trigger --subsystem-match=block --action=change`, inspect `udevadm info --query=all --name=<LOOP>` and `udevadm info -a -p /sys/block/$(basename <LOOP>)`.
7. Create `/etc/udev/rules.d/80-lab-disk.rules`:
   `SUBSYSTEM=="block", KERNEL=="loop*", ATTR{size}=="32768", SYMLINK+="lab_alias", OWNER="root", GROUP="disk", MODE="0660"`
   Dry-run via **`sudo udevadm test "/sys/block/$(basename <LOOP>)" 2>&1 | grep -E 'lab_alias|80-lab-disk'`**, then reload and trigger live (`udevadm control --reload-rules && udevadm trigger --subsystem-match=block`), confirming `ls -lL /dev/lab_alias` reports `660` group `disk`.

---

## Part 3 — Process Hierarchy (`TID`/`PGID`/`SID`), Zombies, Signals, and Priorities

1. Inspect `ps -eo pid,ppid,pgid,sid,ni,pri,stat,comm | head -n 20`, `ps -eLf | head -n 15` (multi-threaded LWP/TID view), `ps -ef --forest`, `pstree -ap $$`, `pgrep -af ssh`, `pidof sshd`, and `chrt -p $$` (`SCHED_OTHER`). Run `sleep 10 | cat &` briefly and observe in `ps -eo pid,pgid,sid,comm` that `sleep` and `cat` share the same `PGID`.
2. Spawn a controlled zombie (`<defunct>`, `STAT=Z`):
   ```bash
   python3 -c 'import os, time; pid = os.fork(); os._exit(0) if pid == 0 else time.sleep(120)' &
   ```
   Find parent `PPID` and zombie `PID` via `ps -eo pid,ppid,stat,comm | grep -E 'Z|python'`. Run `kill -9 <ZOMBIE_PID>` proving the zombie **remains alive**, then send `SIGTERM` to parent `PPID` confirming both vanish.
3. Practice `sleep 300`, `Ctrl+Z`, `jobs -l`, `bg %1`, `fg %1`, `kill %1`, and `nohup ... &` / `disown -h %1`.
4. Create `/var/tmp/lab05_sig.sh` trapping `HUP` (appending `RELOAD_OK` to `/var/tmp/lab05_sig.log`) and `TERM` (appending `TERM_OK` + exiting `0`) around a `sleep 5 & wait $!` loop. Start in background, then test: `kill -HUP` (same PID, `RELOAD_OK`), `kill -19` (`STAT=T` pause), `kill -18` (`SIGCONT` resume), and `kill -TERM` (`TERM_OK`, clean exit). Test `pkill -P <PPID>` on a parent spawning `sleep 100`.
5. Run `nice -n 10 sleep 200 &` (`NI=10`, `PR=30`). As normal user, renice to `+15` (ok), attempt renicing to `+5` (denied). Using `sudo`, run `sudo nice -n -10 sleep 200 &` (`NI=-10`, `PR=10`), adjust live to `-5` via `sudo renice`, verify with `ps`, and kill all scratch `sleep` jobs.

---

## Part 4 — Logging (`systemd-journald`, `dmesg`, and `rsyslog`)

1. Inspect `/etc/systemd/journald.conf` (`Storage=`, `SystemMaxUse=`, `RateLimitIntervalSec=`, `RateLimitBurst=`). Ensure `/var/log/journal/` exists (`Storage=persistent` + restart `systemd-journald` if needed), check `journalctl --list-boots` and `journalctl -b -1 -p err`.
2. Run targeted `journalctl` queries: `-u ssh|sshd -xe`, `--since "30 min ago" --until "now"`, `-k -b`, `-p err`, `-n 1 -o verbose`, `_PID=1`, `-g "Started|Starting" --no-pager -o short-iso`, and `-o json-pretty -n 2`.
3. Log `"custom alert"` via `systemd-cat -t lab05_tag -p warning`, check `journalctl -t lab05_tag`, and inspect `journalctl --disk-usage`.
4. Watch `dmesg -T | tail -n 15`, `dmesg -l err,crit,warn`, and `dmesg -w` in one pane while loading/unloading `dummy` in another.
5. Compare `/var/log/` files (`syslog`/`auth.log`/`dpkg.log` vs `messages`/`secure`/`dnf.log`, plus `/var/log/audit/audit.log`), and check `imuxsock` vs `imjournal` in `/etc/rsyslog.conf`.
6. Create `/etc/rsyslog.d/90-lab05.conf`:
   ```text
   local0.=warning   /var/log/lab05_warn_only.log
   local0.info       /var/log/lab05_all_info.log
   ```
   Run `sudo rsyslogd -N1`, restart `rsyslog`, log `local0.info` (`msg_info`), `local0.warn` (`msg_warn`), and `local0.err` (`msg_err`), confirming `lab05_warn_only.log` recorded **only** `msg_warn` while `lab05_all_info.log` recorded all three.

---

## Part 5 — Integrated Kernel, Priority, and Logging Drill

Persist `net.ipv4.ip_forward = 1` in `/etc/sysctl.d/99-capstone.conf` via `sysctl --system`, launch a loop at `NI=+12` logging via `systemd-cat -t cap05` every 3s, raise live priority to `NI=-3` as `root`, confirm both `NI=-3` (`ps`) and `cap05` logs (`journalctl -t cap05`), and stop cleanly via `SIGTERM`.

---

## Cleanup Checklist

```bash
pkill -f 'lab05_sig|cap05' 2>/dev/null || true
sudo losetup -j /var/tmp/lab05_udev.img | cut -d: -f1 | xargs -r sudo losetup -d
sudo rm -f /etc/sysctl.d/99-lab-params.conf /etc/sysctl.d/99-zzz-override.conf /etc/sysctl.d/99-capstone.conf
sudo rm -f /etc/modules-load.d/lab-dummy.conf /etc/modprobe.d/lab-dummy.conf /etc/modprobe.d/lab-disable-cramfs.conf
sudo rm -f /etc/udev/rules.d/80-lab-disk.rules /etc/rsyslog.d/90-lab05.conf /var/log/lab05_*.log
sudo rm -f /var/tmp/lab05_*
sudo sysctl --system >/dev/null
sudo modprobe -r dummy cramfs 2>/dev/null || true
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl restart rsyslog 2>/dev/null || true
```