# `systemd` Services, Socket Activation, Unit Precedence, Cgroups v2, and Sandboxing

## 1. `systemd` Architecture, Transactions, and Unit Search Order

Legacy SysV init ran daemons through sequential shell scripts. Once a daemon forked into the background, init frequently lost track of child workers, could not measure or cap CPU and memory across a service's process tree, and had no reliable dependency graph for parallel boot or clean teardown.

`systemd` (PID 1) replaces imperative scripts with declarative unit files, resolves every `start`/`stop`/`restart` request into a directed dependency **transaction**, and places every service inside its own unified **cgroup v2** subtree — keeping parent and child workers tracked together from startup to final `SIGKILL`.

*(Platform baseline: **Ubuntu 26.04 LTS** ships **`systemd 259`**, which completely removes cgroup v1 support and marks the final release series retaining SysV `/etc/init.d/` compatibility. **Rocky / AlmaLinux 10** ships **`systemd 257`**, also operating strictly on unified cgroup v2 by default.)*

### 1.1 Core Unit Types

| Suffix | Role | Typical examples |
| :--- | :--- | :--- |
| `.service` | Managed daemons or controlled one-shot commands | `sshd.service`, `nginx.service`, custom apps |
| `.socket` | Kernel-monitored listening socket activating a `.service` on demand | `ssh.socket`, `systemd-journald.socket` |
| `.target` | Synchronization milestone grouping units into boot states | `multi-user.target`, `network-online.target` |
| `.timer` | Calendar or monotonic trigger launching a paired `.service` | `fstrim.timer`, custom backup timers |
| `.mount` / `.automount` | Mount points and lazy on-demand mounts | `tmp.mount`, units generated from `/etc/fstab` |
| `.slice` / `.scope` | Resource-tree containers (`slice`) and external process trees (`scope`) | `system.slice`, `user-1000.slice`, SSH sessions |

### 1.2 Exact Unit Search Precedence (Highest to Lowest)

When loading `<unit>.service`, `systemd` chooses the **first** base file matching across this hierarchy, then merges all matching `.d/*.conf` drop-in files on top in lexicographical order (last matching scalar directive wins):

| Priority | Directory | Persistence and ownership |
| :---: | :--- | :--- |
| 1 (highest) | `/etc/systemd/system/` | Administrator custom units, manual drop-ins (`<unit>.d/*.conf`), `.wants/`/`.requires/` symlinks, masks (`-> /dev/null`) |
| 2 | `/etc/systemd/system.control/` | Persistent resource drop-ins written by `systemctl set-property` (manage via `set-property`/`revert`, never hand-edit) |
| 3 | `/run/systemd/system/` *(+ `system.control/`)* | Volatile runtime overrides (`systemctl edit --runtime`, `systemd-run`, generators such as `systemd-fstab-generator`). Wiped at reboot |
| 4 | `/usr/local/lib/systemd/system/` | Locally installed non-packaged units |
| 5 (lowest) | `/usr/lib/systemd/system/` *(symlinked at `/lib/systemd/system/`)* | Package-managed vendor defaults. Never edit directly — upgrades overwrite them |

### 1.3 Safe Overrides and the `ExecStart=` Accumulation Trap

- `systemctl edit <unit>`: creates `/etc/systemd/system/<unit>.d/override.conf` holding only changed keys (preserving future vendor updates) and runs `daemon-reload` automatically on save.
- `systemctl edit --full <unit>`: copies the entire vendor unit into `/etc/systemd/system/<unit>`.
- `systemctl edit --runtime <unit>`: writes under `/run/systemd/system/<unit>.d/` (lost on reboot).
- `systemctl revert <unit>`: wipes custom overrides, drop-ins, `set-property` edits, and masks for `<unit>`, restoring vendor defaults.

**`ExecStart=` accumulation trap:** Inside `.d/*.conf` drop-ins, list-valued keys (`ExecStart=`, `ExecStartPre=`, `ExecStartPost=`) **append** instead of replacing. For any non-`oneshot` unit, two `ExecStart=` entries cause PID 1 to reject the unit (`Service has more than one ExecStart= setting`). Always place an empty `ExecStart=` reset line directly above the replacement command:

```ini
# /etc/systemd/system/nginx.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/sbin/nginx -g "daemon off;" -c /etc/nginx/custom.conf
```

After manually creating or editing units on disk, run `sudo systemctl daemon-reload` (`systemctl show -p NeedDaemonReload <unit>` exposes stale definitions).

---

## 2. Writing Custom `.service` Units

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=Internal API Service
Documentation=man:myapp(8)
After=network-online.target postgresql.service
Wants=network-online.target
Requires=postgresql.service
ConditionPathExists=/etc/myapp/config.yml
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Type=exec
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
RuntimeDirectory=myapp
StateDirectory=myapp
UMask=0027
Environment="APP_ENV=production"
EnvironmentFile=-/etc/myapp/secrets.env
ExecStartPre=+/usr/local/bin/myapp-precheck.sh
ExecStart=/opt/myapp/bin/myapp --config /etc/myapp/config.yml
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s
TimeoutStopSec=20s
StandardOutput=journal
SyslogIdentifier=myapp

[Install]
WantedBy=multi-user.target
```

### 2.1 `[Unit]`: Ordering vs. Activation Dependencies

- `After=` / `Before=` control **start order only** (and reverse stop order on shutdown); they never activate the referenced unit.
- `Wants=` / `Requires=` control **activation only**; without `After=`, `systemd` spawns both units in parallel.
- `Wants=`: attempts to start the dependency and continues if it fails.
- `Requires=`: aborts startup if the dependency fails and stops this unit if the dependency stops (pair with `After=`).
- `BindsTo=`: additionally stops this unit immediately if the dependency crashes unexpectedly. `PartOf=`: propagates `stop`/`restart` downward without forcing startup.
- `network.target` vs `network-online.target`: daemons binding non-loopback IPs or reaching remote servers need `After=network-online.target` paired with `Wants=network-online.target`.
- `ConditionPathExists=` skips startup cleanly (leaving status `inactive (dead)`, not `failed`); `AssertPathExists=` marks the unit `failed`.
- `StartLimitIntervalSec=` / `StartLimitBurst=` limit crash loops (`start-limit-hit`) and belong inside **`[Unit]`** (deprecated inside `[Service]`).

### 2.2 `[Service]`: Lifecycle Types, `sd_notify(3)`, and `ExecStart=` Prefixes

- **`simple`** *(default when `ExecStart=` is set)*: reports `active` as soon as `clone()` returns — missing binaries or missing `+x` may not fail `systemctl start` immediately.
- **`exec`:** waits until `execve(2)` itself completes cleanly inside the child — catches typos, bad shebangs, and permission errors immediately.
- **`forking`:** for legacy daemons that double-fork into the background (`PIDFile=/run/myapp/myapp.pid` identifies `MainPID`).
- **`oneshot`:** runs commands sequentially to completion before `After=` units proceed. Natively supports multiple `ExecStart=` lines. Add `RemainAfterExit=yes` to keep status `active (exited)` so `ExecStop=` runs later on `systemctl stop`.
- **`notify`:** daemon sends readiness datagrams (`READY=1`, `RELOADING=1`, `STOPPING=1`, `STATUS=...`, or `WATCHDOG=1`) over the Unix socket named in **`$NOTIFY_SOCKET`** (shell scripts can send notifications via `systemd-notify --ready`). Pair with `WatchdogSec=30s` so PID 1 automatically kills and restarts hung daemons that stop sending `WATCHDOG=1`.

Managed directories & environment: `User=`/`Group=` drop privileges (`DynamicUser=yes` allocates an ephemeral UID/GID per invocation); `RuntimeDirectory=`, `StateDirectory=`, `LogsDirectory=`, and `CacheDirectory=` auto-create `/run/`, `/var/lib/`, `/var/log/`, and `/var/cache/` subdirectories owned by `User=`/`Group=`; `EnvironmentFile=-/etc/myapp/env` skips cleanly if missing (`-`).

Command execution rules: `ExecStart=` requires an absolute path and **does not launch a shell** (`>`, `|`, `&&`, `*`, `$HOME` pass literally unless wrapped in `/bin/sh -c '...'`). Prefix modifiers (`man 5 systemd.service`):

| Prefix | Exact behavior |
| :---: | :--- |
| `-` | Ignore non-zero exit codes (treat failure as success) |
| `+` | Run with full `root` privileges, bypassing `User=`, `Group=`, capabilities, and sandboxing |
| `!` | Elevate user/group while keeping sandboxing restrictions active |
| `!!` | Same as `!`, only on systems lacking ambient capabilities |
| `@` | Pass second token as `argv[0]` |
| `:` | Disable `$VAR`/`${VAR}` environment substitution (keeps `%` unit specifiers) |

### 2.3 `[Install]`: Enablement

`WantedBy=multi-user.target` creates a symlink inside `/etc/systemd/system/multi-user.target.wants/` on `systemctl enable` (`RequiredBy=` uses `.requires/`). Units lacking `[Install]` show `static` and activate only via sockets, timers, or another unit's dependency.

---

## 3. Custom Socket Activation (`.socket` Units)

In socket activation (used by `ssh.socket` on Ubuntu 26.04 LTS, `systemd-journald.socket`, and modular `libvirt` sockets on Rocky 10), PID 1 calls `socket()`, `bind()`, and `listen()` itself — keeping the port open continuously even while the target daemon is stopped or restarting. Incoming client SYN packets queue harmlessly in the kernel listen backlog while PID 1 starts the daemon with zero dropped connections.

Two distinct modes controlled by `Accept=`:

- **`Accept=no` *(default — single daemon):*** PID 1 passes the already-listening socket FD directly as FD `3` alongside `LISTEN_FDS=1` and `LISTEN_PID=<pid>` (`sd_listen_fds(3)`). The single daemon handles all connections (`ssh.socket`, `nginx`, `postgresql`).
- **`Accept=yes` *(inetd-style per-connection instance):*** PID 1 accepts each client TCP connection and spawns a separate template unit `myecho@<conn>.service` with `stdin`/`stdout` wired straight to the accepted client socket (`StandardInput=socket`, `StandardOutput=socket`). Zero socket programming required!

```ini
# /etc/systemd/system/myecho.socket
[Unit]
Description=On-Demand Echo Socket

[Socket]
ListenStream=127.0.0.1:9999
Accept=yes
MaxConnections=16

[Install]
WantedBy=sockets.target
```

```ini
# /etc/systemd/system/myecho@.service
[Unit]
Description=Per-Connection Echo Handler

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'IFS= read -r line && printf "ECHO:%s\n" "$line"'
StandardInput=socket
StandardOutput=socket
StandardError=journal
DynamicUser=yes
```

Enable the **`.socket`**, never the `.service`:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myecho.socket
systemctl list-sockets 'myecho*'
```

*(Note: on dual-stack `[::]:8080`, `BindIPv6Only=both` accepts native IPv6 and IPv4-mapped clients simultaneously, whereas `ipv6-only` disables IPv4 mapping.)*

---

## 4. Lifecycle Control, Inspection, and Diagnostics

```bash
sudo systemctl start|stop|restart|reload myapp.service
sudo systemctl try-restart myapp.service           # Restart only if currently active
sudo systemctl reload-or-restart myapp.service     # Reload if ExecReload= exists, else restart
sudo systemctl enable --now myapp.service
sudo systemctl disable --now myapp.service
sudo systemctl mask myapp.service                  # Symlink -> /dev/null: blocks manual, boot, AND deps
sudo systemctl unmask myapp.service
systemctl is-active myapp.service && systemctl is-enabled myapp.service
```

Validation and debugging:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service
systemctl cat myapp.service
systemctl show myapp.service -p ExecStart -p User -p MemoryMax
systemctl list-dependencies myapp.service          # --reverse shows downstream dependents
systemctl --failed
sudo systemctl status myapp.service -l
sudo journalctl -u myapp.service -xe
```

Decoding frequent failure codes:

- **`203/EXEC`:** missing file, missing `+x`, missing `#!`, Windows `\r\n`, relative path, bare `>`/`|` in `ExecStart=`, or SELinux denial (script left in `/home`/`/tmp` instead of `/usr/local/bin/` with `bin_t`).
- **`200/CHDIR`:** `WorkingDirectory=` missing or untraversable by `User=`.
- **`217/USER`:** `User=` account does not exist.
- **`226/NAMESPACE`:** path named in `ReadWritePaths=` or `BindPaths=` does not exist while constructing the mount namespace.
- **`start-limit-hit`:** unit exceeded `StartLimitBurst=`. Fix cause, run `sudo systemctl daemon-reload`, clear with `sudo systemctl reset-failed <unit>`, then start again.

Boot timing and transaction inspection: `systemd-analyze`, `systemd-analyze blame`, `systemd-analyze critical-chain myapp.service`, `systemd-analyze plot > /tmp/boot.svg`, and `systemd-analyze dump`.

---

## 5. Service Resource Constraints with Cgroups v2

`/etc/security/limits.conf` applies strictly to PAM user login sessions and per-process `RLIMIT_*` bounds — it cannot cap CPU percentage, throttle aggregate memory across forked workers, or govern `systemd` units.

Both Ubuntu 26.04 LTS (`systemd 259`) and Rocky/AlmaLinux 10 (`systemd 257`) mount the unified **cgroup v2** hierarchy at `/sys/fs/cgroup/`. Every service runs in its own directory (typically `/sys/fs/cgroup/system.slice/<unit>.service/`), enforcing collective limits over the daemon and every descendant thread or child process.

### 5.1 Core Directives Mapped to Real `cgroupfs` Files (`man 5 systemd.resource-control`)

| Resource | Directive (`[Service]`) | Underlying kernel file (`cgroupfs`) | Behavior |
| :--- | :--- | :--- | :--- |
| CPU hard cap | `CPUQuota=25%` | `cpu.max` (`25000 100000`) | Hard bandwidth ceiling (`100%` = 1 logical core; `200%` = 2 cores) |
| CPU share | `CPUWeight=100` | `cpu.weight` (`100`) | Contention share (`1–10000`), active only when CPU saturates |
| Memory soft throttle | `MemoryHigh=400M` | `memory.high` | Reclaims cache and throttles allocations before invoking OOM |
| Memory hard cap | `MemoryMax=512M` | `memory.max` | Hard RAM ceiling; hitting it triggers isolated cgroup OOM killer |
| Memory floor | `MemoryLow=` / `MemoryMin=` | `memory.low` / `memory.min` | Protects active pages from host-wide memory reclaim |
| Swap cap | `MemorySwapMax=0` | `memory.swap.max` | `0` disables swapping so leaks fail fast without thrashing |
| Task/thread cap | `TasksMax=64` | `pids.max` | Caps simultaneous processes and threads |
| Block I/O weight | `IOWeight=100` | `io.weight` | Relative contention share (`1–10000`) |
| Block I/O rate | `IOReadBandwidthMax=/dev/sda 10M` | `io.max` | Per-device bandwidth or `*IOPSMax=` ceiling |
| POSIX `RLIMIT_*` | `LimitNOFILE=65535` | *(process `rlim`, not cgroupfs)* | Sets `LimitNOFILE=`, `LimitNPROC=`, `LimitMEMLOCK=infinity`, `LimitCORE=0` |

Inside `/sys/fs/cgroup/system.slice/<unit>.service/`, you can inspect live kernel state directly:
- `cgroup.procs`: every PID currently inside the cgroup.
- `memory.current`: current RAM usage (anon + cache + kernel slab attributed to this unit).
- `memory.events`: counters (`low`, `high`, `max`, `oom`, `oom_kill`) proving whether throttling or OOM kills fired!
- `cpu.pressure`, `memory.pressure`, `io.pressure`: per-service PSI stall metrics (when kernel PSI is active).

### 5.2 Applying Constraints and Live Monitoring

- Drop-in edit: `sudo systemctl edit myapp.service` + `sudo systemctl restart myapp.service`.
- Live runtime update (persists in `/etc/systemd/system.control/`; add `--runtime` for `/run/systemd/system.control/`):
  ```bash
  sudo systemctl set-property myapp.service MemoryMax=512M CPUQuota=25% TasksMax=50
  ```
- Transient one-off sandboxed command (zero unit file needed):
  ```bash
  sudo systemd-run --unit=backup-job -p MemoryMax=256M -p CPUQuota=50% /usr/local/bin/backup.sh
  ```
- Live monitors: `systemd-cgls` (tree), `systemd-cgtop` (`c`/`m`/`i` sorting), and `systemctl show myapp.service -p MemoryCurrent -p CPUUsageNSec -p TasksCurrent`.

---

## 6. Execution Sandboxing Internals (`systemd.exec`)

When you enable sandboxing options, `systemd` configures isolated Linux kernel **mount namespaces** (`unshare(CLONE_NEWNS)` with `MS_PRIVATE` propagation so private mounts never leak outward), **`seccomp-bpf`** syscall filters, and capability bounding masks right before calling `execve(2)`:

- **Filesystem isolation:** `ProtectSystem=full|strict` (`strict` mounts `/` read-only except `ReadWritePaths=` / `StateDirectory=` / `LogsDirectory=`), `ProtectHome=yes|read-only`, `PrivateTmp=yes` (private `/tmp` and `/var/tmp`), `PrivateDevices=yes` (private minimal `/dev` without raw disks).
- **Kernel & privilege hardening:** `NoNewPrivileges=yes` (sets `PR_SET_NO_NEW_PRIVS`, disabling SUID/SGID and file caps permanently for the process and children), `ProtectKernelTunables=yes`, `ProtectControlGroups=yes`, `LockPersonality=yes`.
- **Capabilities:** `CapabilityBoundingSet=` + `AmbientCapabilities=CAP_NET_BIND_SERVICE` lets non-root `User=myapp` bind ports `< 1024`.
- **Network & syscall filters (`seccomp-bpf`):**
  ```ini
  RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
  SystemCallArchitectures=native
  SystemCallFilter=@system-service
  SystemCallFilter=~@privileged @mount
  SystemCallErrorNumber=EPERM
  ```
  Inspect predefined syscall groups with `systemd-analyze syscall-filter @system-service` and audit total unit exposure via `systemd-analyze security myapp.service`.

---

## 7. Legacy Shifts, Cross-Distro Matrix, and Common Failures

### 7.1 Cross-Distro Matrix

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| `systemd` version & cgroups | `systemd 259`, cgroup v2 only | `systemd 257`, cgroup v2 default |
| Vendor unit directory | `/usr/lib/systemd/system/` (`/lib` symlink) | `/usr/lib/systemd/system/` (`/lib` symlink) |
| Custom & `set-property` paths | `/etc/systemd/system/` & `system.control/` | `/etc/systemd/system/` & `system.control/` |
| Common service names | `apache2`, `ssh` (+ `ssh.socket`), `cron` | `httpd`, `sshd`, `crond` |
| Default MAC blocker on `ExecStart=` | AppArmor (`/etc/apparmor.d/`) | SELinux (`bin_t` vs `user_home_t`) |

### 7.2 Common Failure Modes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `systemctl edit` reports `more than one ExecStart=` | Drop-in appended instead of clearing | Put blank `ExecStart=` immediately above replacement |
| Service launches before dependency | `After=` orders only; does not activate | Pair `After=` with `Requires=` or `Wants=` |
| Manual unit edits ignored | PID 1 cached old definition (`NeedDaemonReload=yes`) | Run `sudo systemctl daemon-reload` before `restart` |
| Fails immediately with `203/EXEC` | Missing `+x`, missing `#!`, CRLF, relative path, bare `>`/`\|`, or wrong SELinux label | Move to `/usr/local/bin/`, `chmod 0755`, `restorecon`, wrap shell in `/bin/sh -c` |
| Stuck at `start-limit-hit` even after fix | Hit `StartLimitBurst=` counter | `daemon-reload`, `sudo systemctl reset-failed <unit>`, then `start` |
| RAM crosses `MemoryHigh=` without stopping | `MemoryHigh=` throttles only; does not OOM-kill | Set `MemoryMax=` and `MemorySwapMax=0` |
| `systemctl enable myecho.service` fails for socket-activated unit | No `[Install]` on service | Enable `myecho.socket` instead |

---

## 8. Worked End-to-End Scenario

**Situation:** Deploy `/usr/local/bin/relay_http.py` listening on TCP port `81` as an ephemeral non-root user (`DynamicUser=yes`), persisting state in `/var/lib/relay-http`, capped at `30%` CPU, `96M` hard RAM (zero swap), `10` tasks, restricted to `AF_UNIX`/`AF_INET`/`AF_INET6` and `@system-service` syscalls, verified through both `systemctl` and raw `cgroupfs`.

```ini
# /etc/systemd/system/relay-http.service
[Unit]
Description=Sandboxed HTTP Relay on Port 81
After=network-online.target
Wants=network-online.target
ConditionPathExists=/usr/local/bin/relay_http.py
StartLimitIntervalSec=60
StartLimitBurst=3

[Service]
Type=exec
DynamicUser=yes
StateDirectory=relay-http
WorkingDirectory=/var/lib/relay-http
ExecStart=/usr/bin/python3 /usr/local/bin/relay_http.py 81
Restart=on-failure
RestartSec=3s

CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

CPUQuota=30%
MemoryHigh=64M
MemoryMax=96M
MemorySwapMax=0
TasksMax=10
LimitNOFILE=4096

ProtectSystem=strict
ReadWritePaths=/var/lib/relay-http
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
NoNewPrivileges=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
SystemCallArchitectures=native
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM

[Install]
WantedBy=multi-user.target
```

Verification:

```bash
sudo systemd-analyze verify /etc/systemd/system/relay-http.service
sudo systemctl daemon-reload
sudo systemctl enable --now relay-http.service
systemctl status relay-http.service -l
systemd-analyze security relay-http.service | tail -n 5
cat /sys/fs/cgroup/system.slice/relay-http.service/{cpu.max,memory.max,pids.max,memory.events}
pid=$(systemctl show -p MainPID --value relay-http.service)
grep "Max open files" "/proc/$pid/limits"
```

---

## 9. Offline Manual References

- `man 5 systemd.unit`, `man 5 systemd.service`, `man 5 systemd.socket`, `man 5 systemd.exec`, `man 5 systemd.resource-control`
- `man 1 systemctl`, `man 1 systemd-analyze`, `man 1 systemd-run`, `man 1 systemd-notify`, `man 7 cgroups`, `man 3 sd_notify`