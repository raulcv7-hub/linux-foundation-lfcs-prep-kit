# Kernel Parameters (`sysctl`), Modules, `udev`, Processes, and System Logging

## 1. Kernel Runtime Parameters (`/proc/sys/` and `sysctl`)

Instead of recompiling the kernel to adjust routing, virtual memory reclaim, or descriptor ceilings, Linux exposes live kernel tunables as virtual files under `/proc/sys/`. `sysctl` maps directory slashes straight into dotted keys:

`net.ipv4.ip_forward` <-> `/proc/sys/net/ipv4/ip_forward`

### 1.1 Runtime Inspection, Namespaces, and Volatile Changes

```bash
sysctl -a
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward

# Volatile runtime edits (lost on reboot):
sudo sysctl -w net.ipv4.ip_forward=1
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward >/dev/null
```

Two important kernel scoping rules:
1. **Lazy module keys:** parameters belonging to a loadable module (such as `net.bridge.bridge-nf-call-iptables`) do not appear inside `/proc/sys/` until that module (`br_netfilter`) loads.
2. **Namespace-scoped vs host-global:** `vm.*`, `fs.*`, and `kernel.*` apply host-wide, whereas many `net.*` keys (including `net.ipv4.ip_forward` and `net.core.somaxconn`) are **per network namespace** — enabling forwarding in a container namespace does not enable it on the host, and vice versa.

### 1.2 Persistent Drop-Ins (`/etc/sysctl.d/*.conf`) and the `sysctl -p` Trap

Both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10 apply persistent settings via `systemd-sysctl.service` reading `/etc/sysctl.d/*.conf`:

- Directory precedence: `/etc/sysctl.d/` (admin, highest) -> `/run/sysctl.d/` -> `/usr/local/lib/sysctl.d/` -> `/usr/lib/sysctl.d/` (vendor, lowest). Identical filenames in higher directories override lower ones; across distinct names, files load alphabetically (`00-*` through `99-*`, **last write wins**).
- **`sysctl -p` trap:** running bare `sudo sysctl -p` reads **only** legacy `/etc/sysctl.conf` (missing or empty on modern hosts) and completely ignores `/etc/sysctl.d/*.conf`. Always reload drop-ins with `sudo sysctl --system` (or pass an explicit file `sudo sysctl -p /etc/sysctl.d/99-custom.conf`).

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-network.conf >/dev/null
net.ipv4.ip_forward = 1
net.ipv4.icmp_echo_ignore_all = 0
EOF
sudo sysctl --system
```

### 1.3 High-Value Kernel Parameters

| Key | Purpose | Common value |
| :--- | :--- | :--- |
| `net.ipv4.ip_forward` | Enables IPv4 packet forwarding between NICs | `1` on routers, NAT gateways, VM/container hosts |
| `net.ipv6.conf.all.forwarding` | Enables IPv6 packet forwarding between NICs | `1` |
| `net.ipv4.icmp_echo_ignore_all` | Drops inbound IPv4 echo requests (ping) in kernel | `1` (ignore) / `0` (reply) |
| `net.core.somaxconn` | Listen backlog queue cap for `listen(2)` sockets | `4096` on busy reverse proxies |
| `vm.swappiness` | Swap vs Page Cache balance (`0–200`, default `60`) | `10` on servers |
| `vm.vfs_cache_pressure` | Inode/dentry cache reclaim eagerness (default `100`) | `50` to retain directory lookup cache |
| `fs.file-max` / `fs.nr_open` | System max open files / per-process `RLIMIT_NOFILE` ceiling | Raised on high-concurrency servers |
| `kernel.sysrq` | Magic SysRq emergency bitmask (`REISUB`) | `1` (all) or restricted mask (`16`/`176`) |
| `fs.protected_symlinks` / `fs.protected_regular` | Blocks symlink/file hijacks in `1777` directories | `1` / `2` |

---

## 2. Kernel Loadable Modules and `udev` Device Management

### 2.1 Under the Hood: ELF `.ko` Modules, `depmod`, Signatures, and `modprobe`

Loadable kernel modules reside under `/usr/lib/modules/$(uname -r)/` as compressed ELF objects (`.ko.zst` / `.ko.xz`). When a kernel package installs, `depmod -a` builds two critical indexes inside that directory:
- `modules.dep` (`modules.dep.bin`): dependency DAG between modules.
- `modules.alias`: maps hardware bus identifiers (`pci:v00008086d...`, `usb:...`) to module names so hotplug hardware auto-loads its driver.

On UEFI **Secure Boot** systems, kernels reject unsigned third-party `.ko` modules unless signed with an enrolled MOK key (check signature fields via `modinfo -F sig_id <module>`).

```bash
lsmod                                    # Loaded modules, RAM size, refcount, dependents
modinfo br_netfilter                     # Path, depends, parm options, license, signer
sudo modprobe br_netfilter               # Loads module + dependency chain cleanly
sudo modprobe dummy numdummies=2         # Passes module parameter at load time
sudo modprobe -r br_netfilter            # Unloads module + unused dependencies
```

Prefer `modprobe` over low-level `insmod`/`rmmod`, which require full `.ko` paths and ignore dependencies.

### 2.2 Persistent Auto-Load, Parameters, and Unconditional Blacklisting

- Boot auto-load (`systemd-modules-load.service`): list module names one per line in `/etc/modules-load.d/*.conf`:
  ```text
  # /etc/modules-load.d/bridge.conf
  br_netfilter
  ```
- Persistent parameters:
  ```text
  # /etc/modprobe.d/dummy.conf
  options dummy numdummies=2
  ```
- **Blacklist bypass trap:** `blacklist cramfs` inside `/etc/modprobe.d/` blocks **only** `udev` hardware-alias auto-loading; another driver's dependency or an explicit `sudo modprobe cramfs` still loads it! Block unconditionally by combining `blacklist` with `install ... /bin/false`:
  ```text
  # /etc/modprobe.d/disable-cramfs.conf
  blacklist cramfs
  install cramfs /bin/false
  ```
- Early-boot `initramfs`: if a blacklisted/configured module lives inside the initial RAM disk, rebuild `initramfs` using **`sudo dracut -f`** (default on both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10; Ubuntu 24.04 LTS used `update-initramfs -u`).

### 2.3 Dynamic Device Management (`udev` / `systemd-udevd`)

Because hardware probing order is asynchronous, raw nodes like `/dev/sdb` can shift across boots. When the kernel detects hardware, it broadcasts a **`uevent`** over a `NETLINK_KOBJECT_UEVENT` socket. `systemd-udevd` consumes those events to auto-load drivers via `modules.alias`, assign device permissions, create deterministic symlinks (`/dev/disk/by-uuid/`, `by-id/`, `by-path/`), and trigger units.

Rule search order: `/etc/udev/rules.d/` (admin, highest) -> `/run/udev/rules.d/` -> `/usr/lib/udev/rules.d/` (vendor, lowest).

```bash
udevadm monitor --property                         # Watch live kernel uevents + udev property state
udevadm info --query=all --name=/dev/sdb1          # Read stored udev DB fields (ID_FS_UUID, DEVLINKS)
udevadm info -a -p /sys/block/sdb                  # Walk sysfs parent tree for match attributes
sudo udevadm test /sys/block/sdb                   # Simulate rule matching without changing disk state
```

Rule matching and `ATTR{}` vs `ATTRS{}` pitfall:
- Match conditions with `==` / `!=`; assign actions with `=` / `+=` (`SYMLINK+=`, `OWNER=`, `GROUP=`, `MODE=`, `ENV{SYSTEMD_WANTS}=`).
- **`ATTR{}` vs `ATTRS{}`:** `ATTR{size}` matches strictly on the target device itself, whereas `ATTRS{vendor}` walks upward through parent sysfs devices. **Never match `ATTRS{}` from two different ancestor nodes in the same rule** (udev evaluates ancestors one level at a time).
- **Never block inside `RUN+=`:** `systemd-udevd` kills slow helper commands. For long tasks triggered on device plug-in, use `TAG+="systemd", ENV{SYSTEMD_WANTS}="myjob.service"`.

```text
# /etc/udev/rules.d/80-custom-disk.rules
SUBSYSTEM=="block", ACTION=="add", ENV{ID_SERIAL_SHORT}=="ABCD1234", SYMLINK+="appdisk", OWNER="root", GROUP="disk", MODE="0660"
```

Reload and trigger live:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=block
```

---

## 3. Process Hierarchy, Signals, Job Control, and Priorities

### 3.1 Under the Hood: `PID`, `TGID`, `PGID`, `SID`, and `STAT`

```bash
ps aux
ps -ef
ps -eo pid,ppid,pgid,sid,ni,pri,stat,pcpu,pmem,comm --sort=-pcpu
ps -eLf                          # Expands individual kernel threads (TID/LWP)
ps -ef --forest
pstree -ap 1234
pgrep -af nginx
pidof sshd
```

- **`PID` vs `TGID`:** inside a multi-threaded program, each kernel thread has a distinct thread ID (`LWP`/`TID`), while all threads in that process share one **Thread Group ID (`TGID`)** displayed as user-space `PID`. *(Names wrapped in brackets like `[kworker/0:1]` are kernel threads running zero user-space code.)*
- **`PGID` (Process Group ID):** pipelines such as `cmd1 | cmd2` share one `PGID` so pressing `Ctrl+C` signals the entire foreground process group simultaneously.
- **`SID` (Session ID):** a login shell or daemon calling `setsid(2)` starts a session (`s` in `STAT`) owning a controlling terminal (`+` marks foreground group).

Decoding `STAT`:
- `R`: running on CPU or queued runnable.
- `S`: interruptible sleep (waiting on input/timer; delivers signals immediately).
- **`D`:** uninterruptible sleep (inside kernel disk/NFS wait). **Ignores `kill -9` (`SIGKILL`)** because signal delivery executes only when returning from kernel space to user space!
- `T`: stopped (`Ctrl+Z`/`SIGTSTP`, `SIGSTOP`, or debugger `ptrace`).
- **`Z`:** zombie (`<defunct>`). Process already exited, holding only its exit-code slot until its parent (`PPID`) calls `waitpid(2)`. **`kill -9` does nothing to a zombie** — signal or restart its parent `PPID`.
- Modifiers: `<` negative nice (higher priority), `N` positive nice (lower priority), `s` session leader, `l` multi-threaded, `+` foreground process group.

### 3.2 Job Control, POSIX Signals, and Scheduling Policies (`nice`, `renice`, `chrt`)

```bash
sleep 300 &             # Background job ([1] + PID)
# Ctrl+Z                # Sends SIGTSTP -> STAT becomes T
jobs -l                 # List jobs + PIDs
bg %1 && fg %1          # Continue in background / bring back to foreground
nohup long_job &        # Ignores SIGHUP and writes output to nohup.out
disown -h %1            # Detaches job from shell SIGHUP on terminal close
```

Key POSIX signals (`kill -l` prints all):

| Signal | Number | Effect |
| :--- | :---: | :--- |
| `SIGHUP` | `1` | Hangup; daemon convention (`nginx`, `sshd`, `rsyslog`) to reload configuration live |
| `SIGINT` | `2` | Interactive interrupt (`Ctrl+C`) |
| `SIGKILL` | `9` | Uncatchable hard kill — skips flushing buffers and cleanup (last resort) |
| `SIGTERM` | `15` | Default graceful termination allowing cleanup |
| `SIGCONT` | `18` | Resume stopped (`T`) process |
| `SIGSTOP` | `19` | Uncatchable stop/pause |
| `SIGTSTP` | `20` | Interactive terminal stop (`Ctrl+Z`) |

```bash
kill 1842                         # SIGTERM (15)
kill -HUP 1842                    # Equivalent: kill -1 1842
sudo pkill -SIGTERM -u bob
sudo pkill -P 1200                # Direct children of PPID 1200
sudo pkill -f "worker.py --test"  # Preview with pgrep -af first!
sudo killall -HUP nginx           # Exact binary name match (psmisc)
```

CPU niceness (`NI`) and scheduling classes:
- Under standard time-sharing (`SCHED_OTHER` / EEVDF, inspectable via `chrt -p <PID>`), `NI` spans `-20` (highest CPU weight) through `0` (default) to `+19` (lowest weight), mapping to `PR = 20 + NI`. Unprivileged users can only **increase** niceness (`0` -> `+19`); only `root` (`CAP_SYS_NICE`) can assign negative nice values or lower a running PID's `NI`.
- Real-time policies (`SCHED_FIFO` / `SCHED_RR`, priority `1–99` via `chrt`) strictly preempt all `SCHED_OTHER` tasks — use carefully so a spin loop never starves SSH!

```bash
nice -n 10 /usr/local/bin/backup.sh &
sudo nice -n -10 /usr/local/bin/urgent.sh &   # POSIX '-n -10' beats legacy '--10'
sudo renice -n -5 -p 1842                     # Adjust live PID (-u user / -g group also valid)
ps -eo pid,ni,pri,comm -p 1842
```

---

## 4. Logging Architecture (`systemd-journald`, `dmesg`, and `rsyslog`)

```text
Kernel ring buffer (/dev/kmsg) ──┐
systemd units (stdout/stderr)    ├──► systemd-journald (indexed binary journal + rate-limiting)
/dev/log (syslog Unix socket)    ┘         │
                                           ├──► journalctl (structured queries)
                                           └──► rsyslog (imjournal / imuxsock) -> /var/log/*
```

### 4.1 `systemd-journald` Persistence, Retention, and Rate Limiting

Ubuntu 26.04 LTS stores persistent journals in `/var/log/journal/<machine-id>/` by default; minimal Rocky/AlmaLinux installs may start volatile-only inside `/run/log/journal/` (`Storage=auto`). Persist logs across reboots inside `/etc/systemd/journald.conf`:

```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
MaxRetentionSec=1month
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

Apply with `sudo systemctl restart systemd-journald`. *(Watch `RateLimitBurst=` when diagnosing chatty crash loops: if one unit exceeds the burst inside `RateLimitIntervalSec`, `journald` logs `Suppressed N messages` and drops excess lines until the window resets.)*

```bash
journalctl -u ssh.service -xe                          # Unit logs + catalog explanations
journalctl -u nginx.service -f -n 50                   # Live follow
journalctl -b                                          # Current boot (-b -1 previous boot)
journalctl --list-boots
journalctl --since "1 hour ago" --until "10 min ago"
journalctl -p err                                      # Severities 0..3 (emerg, alert, crit, err)
journalctl -k -b                                       # Kernel ring buffer only
journalctl _UID=1000 _PID=2314                         # Field filter (view all fields via -o verbose)
journalctl -g "timeout|failed" --no-pager -o short-iso
echo "Job finished" | systemd-cat -t myjob -p info     # Write structured log from shell scripts
journalctl --disk-usage
sudo journalctl --vacuum-size=200M                     # Or --vacuum-time=14d
```

Syslog severity levels (`0–7`): `0 emerg`, `1 alert`, `2 crit`, `3 err`, `4 warning`, `5 notice`, `6 info`, `7 debug`.

### 4.2 `dmesg` and `rsyslog`

- `dmesg -T` (human timestamps), `dmesg -w` (follow live), `dmesg -l err,crit` (severity filter).
- `rsyslog` (`/etc/rsyslog.conf` and `/etc/rsyslog.d/*.conf`) pulls events via `imjournal` (cursor saved under `/var/lib/rsyslog/` on Rocky/AlmaLinux 10) or `imuxsock` (`/run/systemd/journal/syslog` on Ubuntu), routing by **`facility.severity  destination`**:
  - Facilities: `auth`, `authpriv`, `cron`, `daemon`, `kern`, `mail`, `syslog`, `user`, `local0`–`local7`, `*`.
  - Qualifiers: `local0.warning` (`warning` and higher), **`local0.=warning`** (strictly `warning` only), `*.info;mail.none` (exclude `mail`).
  - Validate with `sudo rsyslogd -N1`, restart `rsyslog`, and inject test events via `logger -p local0.warn "test"`.

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| General syslog file | `/var/log/syslog` | `/var/log/messages` |
| Auth / SSH / `sudo` log | `/var/log/auth.log` | `/var/log/secure` |
| Package transaction log | `/var/log/dpkg.log`, `/var/log/apt/` | `/var/log/dnf.log` |
| `initramfs` builder | `dracut` (`sudo dracut -f`) *(24.04: `update-initramfs -u`)* | `dracut` (`sudo dracut -f`) |
| `rsyslog` journal input | `imuxsock` (`/run/systemd/journal/syslog`) | `imjournal` (`/var/lib/rsyslog/`) |
| Kernel param drop-ins | `/etc/sysctl.d/*.conf` (`sysctl --system`) | `/etc/sysctl.d/*.conf` (`sysctl --system`) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Added param in `/etc/sysctl.d/`, ran `sysctl -p`, stayed `0` | Bare `sysctl -p` reads `/etc/sysctl.conf` only | Run `sudo sysctl --system` |
| `sudo kill -9 <PID>` leaves `<defunct>` (`Z`) | Zombie already dead; parent hasn't called `wait()` | Inspect `ps -o ppid= -p <Z_PID>`, signal/restart parent |
| `sudo kill -9 <PID>` leaves `STAT=D` | Stuck in kernel disk/NFS I/O syscall | Resolve underlying disk/NFS stall |
| `journalctl -b -1` says `no persistent journal was found` | Volatile `/run/log/journal/` only | Set `Storage=persistent` in `journald.conf` and restart `systemd-journald` |
| Blacklisted module still loads manually or via dependency | `blacklist` stops `udev` aliases only | Pair with `install <mod> /bin/false` and `sudo dracut -f` |
| Normal user gets `Permission denied` on `renice -n -5` | Negative niceness requires `root` (`CAP_SYS_NICE`) | Use `sudo`, or raise niceness (`0` -> `+19`) |
| `udev` rule matches wrong ancestor or kills script | Mixed `ATTRS{}` parents or blocking `RUN+=` | Keep `ATTR{}` / single `ATTRS{}` level; offload via `ENV{SYSTEMD_WANTS}=` |

---

## 6. Worked End-to-End Scenario

**Situation:** Prepare a proxy/storage host by: (1) setting `net.core.somaxconn = 4096` persistently across reboots, (2) unconditionally disabling `cramfs` (even against explicit `modprobe` and early boot), (3) verifying `udev` rule matching via dry-run without rebooting, (4) prioritizing a backup job while reloading a live worker cleanly, and (5) isolating strictly `local7.=err` logs into `/var/log/sync_errors.log`.

```bash
# 1. Persistent sysctl applied via sysctl --system
echo 'net.core.somaxconn = 4096' | sudo tee /etc/sysctl.d/99-proxy-tuning.conf >/dev/null
sudo sysctl --system && sysctl net.core.somaxconn

# 2. Unconditional block + initramfs rebuild
cat <<'EOF' | sudo tee /etc/modprobe.d/disable-cramfs.conf >/dev/null
blacklist cramfs
install cramfs /bin/false
EOF
sudo dracut -f
sudo modprobe cramfs 2>&1 || echo "BLOCKED_OK"

# 3. Inspect udev dry-run on block device
sudo udevadm test /sys/block/sda 2>&1 | grep -E 'NAME=|DEVLINKS=' | head -n 10

# 4. Priority adjustment + graceful SIGHUP reload
ps -eo pid,ppid,pgid,sid,ni,pri,stat,comm | grep -E 'worker|backup'
sudo renice -n -5 -p 2410
sudo kill -HUP 2415

# 5. Exact-severity rsyslog routing (=err only, ignoring crit/info)
echo 'local7.=err    /var/log/sync_errors.log' | sudo tee /etc/rsyslog.d/90-sync-err.conf >/dev/null
sudo rsyslogd -N1 && sudo systemctl restart rsyslog
logger -p local7.err  "SYNC_ERR_CAPTURED"
logger -p local7.info "SYNC_INFO_IGNORED"
grep "SYNC_ERR_CAPTURED" /var/log/sync_errors.log
```

---

## 7. Offline Manual References

- `man 8 sysctl`, `man 5 sysctl.d`, `man 5 proc_sys`
- `man 8 lsmod`, `man 8 modinfo`, `man 8 modprobe`, `man 8 depmod`, `man 5 modprobe.d`, `man 5 modules-load.d`
- `man 7 udev`, `man 8 udevadm`, `man 1 ps`, `man 1 nice`, `man 1 renice`, `man 1 chrt`, `man 7 signal`
- `man 1 journalctl`, `man 5 journald.conf`, `man 1 systemd-cat`, `man 8 rsyslogd`, `man 5 rsyslog.conf`