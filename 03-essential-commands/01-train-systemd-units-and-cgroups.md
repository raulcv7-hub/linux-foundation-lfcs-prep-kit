# Lab: `systemd` Services, Socket Activation, Overrides, Cgroups v2, and Sandboxing

Take a VM snapshot before starting. Never edit vendor unit files inside `/usr/lib/systemd/system/`. Works cleanly on both `ubuntu-node` (Ubuntu 26.04 LTS, `systemd 259`) and `rocky-node` (Rocky / AlmaLinux 10, `systemd 257`).

---

## Setup Fixture

```bash
sudo useradd -r -s /usr/sbin/nologin labsvc 2>/dev/null || sudo useradd -r -s /sbin/nologin labsvc 2>/dev/null || true

sudo tee /usr/local/bin/lab-worker.sh >/dev/null <<'EOF'
#!/bin/bash
trap 'echo "RELOAD_HUP $(date -Is)"' HUP
trap 'echo "STOP_TERM"; exit 0' TERM
echo "started user=$(id -un) mode=${APP_MODE:-unset} pwd=$(pwd)"
while true; do
    echo "tick $(date +%T)"
    sleep 5 &
    wait $!
done
EOF
sudo chmod 0755 /usr/local/bin/lab-worker.sh
command -v restorecon >/dev/null && sudo restorecon -v /usr/local/bin/lab-worker.sh
```

---

## Part 1 — Unit Precedence and Drop-In Overrides

1. List active `.service`, `.socket`, `.target`, `.timer`, `.mount`, and `.slice` units via `systemctl list-units --type=...`. Confirm `/lib/systemd/system` resolves to `/usr/lib/systemd/system`.
2. Inspect `chrony` / `chronyd` with `systemctl cat` to verify its vendor path.
3. Create `/etc/systemd/system/lab-worker.service`:
   - `[Unit]`: `After=network-online.target`, `Wants=network-online.target`, `ConditionPathExists=/usr/local/bin/lab-worker.sh`, `StartLimitIntervalSec=60`, `StartLimitBurst=3`.
   - `[Service]`: `Type=exec`, `User=labsvc`, `Group=labsvc`, `WorkingDirectory=/var/lib/lab-worker`, `RuntimeDirectory=lab-worker`, `StateDirectory=lab-worker`, `UMask=0027`, `Environment="APP_MODE=prod"`, `EnvironmentFile=-/etc/lab-worker/missing.env`, `ExecStartPre=+/usr/bin/true`, `ExecStart=/usr/local/bin/lab-worker.sh`, `ExecReload=/bin/kill -HUP $MAINPID`, `Restart=on-failure`, `RestartSec=3s`, `SyslogIdentifier=lab-worker`.
   - `[Install]`: `WantedBy=multi-user.target`.
4. Validate via `sudo systemd-analyze verify /etc/systemd/system/lab-worker.service`, run `sudo systemctl daemon-reload`, and run `sudo systemctl enable --now lab-worker.service`.
5. Confirm `/run/lab-worker` and `/var/lib/lab-worker` exist owned by `labsvc:labsvc`, confirm `.wants/` symlink exists, and run `sudo systemctl reload lab-worker.service` verifying `RELOAD_HUP` logs with `MainPID` unchanged.
6. Run `sudo systemctl edit lab-worker.service`, set `Environment="APP_MODE=staging"`, and intentionally add `ExecStart=/usr/local/bin/lab-worker.sh` **without** an empty `ExecStart=` reset line. Observe the duplicate `ExecStart=` error (`systemd-analyze verify`). Add the empty `ExecStart=` line above it, reload, restart, and verify `mode=staging` in the journal.
7. Add a runtime drop-in (`sudo systemctl edit --runtime lab-worker.service`, `Environment="TMP_RUN=1"`), verify it sits under `/run/systemd/system/lab-worker.service.d/`, then reset cleanly with `sudo systemctl revert lab-worker.service` and confirm `mode=prod` returns after restart.

---

## Part 2 — Dependencies, Unit Types, Prefixes, Custom `.socket`, and `mask`

1. Create two `Type=oneshot` units with `RemainAfterExit=yes`:
   - `lab-dep-a.service` (`ExecStart=/bin/sleep 1`)
   - `lab-dep-b.service` (`After=lab-dep-a.service` only, `ExecStart=/usr/bin/true`)
   Stop both, start `lab-dep-b`, confirm `lab-dep-a` stayed `inactive`. Add `Requires=lab-dep-a.service`, reload, stop both, start `lab-dep-b` (both run in order), stop `lab-dep-a` (confirm `lab-dep-b` stops too). Switch `Requires=` to `Wants=` and compare.
2. Add a second `ExecStart=` line on `lab-dep-a.service` (valid natively on `oneshot`) and test prefixes `-` (`/bin/false` ignored cleanly) and `:` (literal `$HOME` unexpanded).
3. Create `lab-bad-type.service` invoking `/usr/local/bin/no_such_binary`. Compare `systemctl start lab-bad-type` under `Type=simple` vs `Type=exec`.
4. **Custom socket activation (`Accept=yes`):** create `/etc/systemd/system/lab-echo.socket` (`ListenStream=127.0.0.1:9999`, `Accept=yes`, `MaxConnections=8`, `[Install] WantedBy=sockets.target`) and `/etc/systemd/system/lab-echo@.service` (`Type=oneshot`, `DynamicUser=yes`, `StandardInput=socket`, `StandardOutput=socket`, `StandardError=journal`, `ExecStart=/bin/sh -c 'IFS= read -r line && printf "ECHO:%s\n" "$line"'`). Run `daemon-reload`, enable `--now lab-echo.socket`, confirm `systemctl list-sockets 'lab-echo*'` shows PID 1 listening while **zero** `lab-echo@` services run, then send `printf 'hello_sock\n' | nc -N 127.0.0.1 9999` (or `nc 127.0.0.1 9999 <<< 'hello_sock'`) confirming `ECHO:hello_sock` replies on demand!
5. Place disposable `/run/systemd/system/lab-mask.service` (`ExecStart=/usr/bin/sleep 300`), reload, `sudo systemctl mask lab-mask.service` (inspect symlink -> `/dev/null` in `/etc/systemd/system/`), verify `start` fails, then unmask and remove.

---

## Part 3 — Decoding Failure Codes and Boot Analysis

Inject each failure temporarily, start the unit, inspect `systemctl status -l` and `journalctl -u ... -xe`, then fix:

1. `203/EXEC`: remove `+x` on a copy `/usr/local/bin/lab-nox.sh` (or use bare `>` in `ExecStart=`).
2. `200/CHDIR`: `WorkingDirectory=/nonexistent_lab_dir`.
3. `217/USER`: `User=nonexistent_lab_user`.
4. `226/NAMESPACE`: `ReadWritePaths=/nonexistent_lab_rw`.
5. `start-limit-hit`: `ExecStart=/usr/bin/false`, `Restart=always`, `RestartSec=0`, `StartLimitIntervalSec=30`, `StartLimitBurst=3` inside `[Unit]`. Trigger `start-limit-hit`, restore `ExecStart=`, `daemon-reload`, observe `start` staying blocked until `sudo systemctl reset-failed`, then start cleanly.
6. Run `systemctl list-dependencies lab-worker.service --reverse`, `systemd-analyze`, `systemd-analyze blame | head -n 15`, `systemd-analyze critical-chain`, and `systemd-analyze plot > /tmp/lab_boot.svg` (remove `/tmp/lab_boot.svg` afterward).

---

## Part 4 — Cgroups v2 Enforcement and Raw `cgroupfs` Inspection

1. Verify unified cgroup v2 (`findmnt /sys/fs/cgroup`), browse `systemd-cgls` and `systemd-cgtop` (`c`/`m`/`i`/`q`), and inspect `systemctl show lab-worker.service -p MemoryCurrent -p CPUUsageNSec -p TasksCurrent`.
2. Apply live constraints via `sudo systemctl set-property lab-worker.service CPUQuota=25% CPUWeight=50 MemoryHigh=64M MemoryMax=96M MemorySwapMax=0 TasksMax=12 LimitNOFILE=4096`. Inspect `/etc/systemd/system.control/lab-worker.service.d/` and read raw kernel files directly:
   ```bash
   cat /sys/fs/cgroup/system.slice/lab-worker.service/{cpu.max,cpu.weight,memory.high,memory.max,memory.swap.max,pids.max,cgroup.procs,memory.events}
   ```
   Verify `cpu.max` prints `25000 100000`, `memory.max` prints `100663296`, and check whether `/proc/<MainPID>/limits` reflects `LimitNOFILE=4096` only **after** restart.
3. Test `--runtime` property update writing under `/run/systemd/system.control/`.
4. Trigger an isolated cgroup OOM kill via `systemd-run`:
   ```bash
   sudo systemd-run --unit=oom-test -p MemoryMax=40M -p MemorySwapMax=0 \
     python3 -c 'b = bytearray(100 * 1024 * 1024)'
   ```
   Check `systemctl status oom-test` and `journalctl -k -n 10` for `oom-kill`, then `reset-failed`.
5. Run `sudo systemd-run --unit=cpu-test -p CPUQuota=20% /bin/sh -c 'while true; do :; done'`, verify `systemd-cgtop` clamps near `20%`, then stop `cpu-test`.

---

## Part 5 — Execution Sandboxing, Capabilities, and `seccomp-bpf`

1. Record baseline exposure from `systemd-analyze security lab-worker.service`.
2. Inspect predefined syscall groups with `systemd-analyze syscall-filter @system-service | head -n 25`.
3. Add a drop-in with `ProtectSystem=strict`, `ReadWritePaths=/var/lib/lab-worker`, `ProtectHome=yes`, `PrivateTmp=yes`, `PrivateDevices=yes`, `NoNewPrivileges=yes`, `RestrictAddressFamilies=AF_UNIX`, `SystemCallArchitectures=native`, `SystemCallFilter=@system-service`, and `SystemCallErrorNumber=EPERM`. Restart `lab-worker`, verify it stays `active (running)`, and compare the reduced `systemd-analyze security` exposure score!
4. Confirm `sudo systemd-run -p ProtectSystem=strict -p ProtectHome=yes -t /bin/sh -c 'touch /etc/sand_test 2>&1; ls /home 2>&1'` blocks `/etc` writes and hides `/home`.
5. Confirm `sudo systemd-run --wait -p User=labsvc python3 -m http.server 88` fails with `Permission denied`, then re-run (without `--wait`) adding `-p CapabilityBoundingSet=CAP_NET_BIND_SERVICE -p AmbientCapabilities=CAP_NET_BIND_SERVICE`, verify `labsvc` holds port `88` via `sudo ss -tlnp sport = :88`, and stop the transient unit.

---

## Part 6 — Hardened Service Deployment Drill

Deploy `/etc/systemd/system/syshealth.service` running `/usr/local/bin/syshealth.sh` (logging `$(date -Is)` + `MemAvailable` every 5s into `/var/lib/syshealth/health.log`) with `User=labsvc`, `Type=exec`, `StateDirectory=syshealth`, `Restart=on-failure`, `StartLimitIntervalSec=60`, `StartLimitBurst=3`, `CPUQuota=15%`, `MemoryHigh=32M`, `MemoryMax=64M`, `MemorySwapMax=0`, `TasksMax=8`, `LimitNOFILE=2048`, `ProtectSystem=strict`, `ReadWritePaths=/var/lib/syshealth`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`, and `SystemCallFilter=@system-service`. Pass `systemd-analyze verify`, enable `--now`, confirm `health.log` grows, verify `cgroupfs` values, and verify `/proc/<MainPID>/limits` shows `2048`.

---

## Cleanup Checklist

```bash
sudo systemctl stop lab-echo.socket 2>/dev/null || true
sudo systemctl disable lab-echo.socket 2>/dev/null || true
sudo rm -f /etc/systemd/system/lab-echo.socket /etc/systemd/system/lab-echo@.service /tmp/lab_boot.svg

for u in lab-worker lab-dep-a lab-dep-b lab-bad-type lab-mask syshealth; do
    sudo systemctl stop "${u}.service" 2>/dev/null || true
    sudo systemctl disable "${u}.service" 2>/dev/null || true
    sudo systemctl unmask "${u}.service" 2>/dev/null || true
    sudo systemctl revert "${u}.service" 2>/dev/null || true
    sudo rm -rf "/etc/systemd/system/${u}.service"* "/run/systemd/system/${u}.service"* "/etc/systemd/system.control/${u}.service.d"
done
sudo rm -f /usr/local/bin/lab-worker.sh /usr/local/bin/lab-nox.sh /usr/local/bin/syshealth.sh
sudo rm -rf /var/lib/lab-worker /var/lib/syshealth /run/lab-worker
sudo userdel labsvc 2>/dev/null || true
sudo systemctl daemon-reload
sudo systemctl reset-failed
systemctl --failed
```