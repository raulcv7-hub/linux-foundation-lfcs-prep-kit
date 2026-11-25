# Exam 05: Operations Deployment — Kernel, Processes, Logs, Scheduling, Packages, Boot Rescue, SELinux, KVM, and Containers

- Format: Live performance-based assessment (8 tasks, 100 points total)
- Time limit: 60 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10)
  *(Tasks 1, 2, 3, 7, and 8 run identically on either node; Task 4 splits by distro package manager; Task 5 covers each distro's boot recovery flow; Task 6 runs on `rocky-node` with SELinux `Enforcing`.)*
- Rules:
  - Take a clean VM snapshot before starting.
  - **Execution order warning (GRUB reboot):** **Complete Task 5 (persistent kernel argument + offline password reset reboot) FIRST** before executing Tasks 1.4 (`losetup`), 2.1 (`renice` on the running worker PID), and 3, so your reboot does not wipe runtime loop mounts or process niceness.
  - Offline only: use locally installed `man`, `help`, `/usr/share/doc/`, and OS CLI tools. Keep Adapter 1 (NAT) active for `apt-get update`/`dnf` checks and pre-pull `docker.io/library/nginx:latest` (`sudo podman pull`) before starting your timer.
  - Ensure `rsyslog`, `at`, `tree`, `podman`, `qemu-kvm`, `libvirt` (`virt-install`/`virtinst`), `httpd` + `policycoreutils-python-utils` + `createrepo_c` (on Rocky), and `python3` are installed beforehand.
  - All system changes must persist across reboots unless stated otherwise.

---

## Pre-Exam Setup

Run this block once before starting your timer:

```bash
sudo systemctl stop exam05-sig.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/exam05-sig.service
sudo systemctl daemon-reload
[ -f /var/tmp/exam05/.sig_pid ] && sudo kill -9 "$(cat /var/tmp/exam05/.sig_pid)" 2>/dev/null || true
sudo rm -rf /var/tmp/exam05 /srv/exam05_www /srv/exam05_pod
sudo mkdir -p /var/tmp/exam05 /srv/exam05_www /srv/exam05_pod
sudo chmod 0777 /var/tmp/exam05

# Task 1 udev 16 MiB disk image (32768 512-byte sectors)
sudo dd if=/dev/zero of=/var/tmp/exam05/udev_disk.img bs=1M count=16 status=none

# Task 2 signal-handling worker daemon (wrapped in a service so reboot in Task 5 never kills it)
sudo tee /var/tmp/exam05/sig_daemon.sh >/dev/null <<'EOF'
#!/bin/bash
echo "$$" > /var/tmp/exam05/.sig_pid
trap 'echo "RELOADED" >> /var/tmp/exam05/sig_status.log' HUP
trap 'exit 0' TERM
echo "STARTED" >> /var/tmp/exam05/sig_status.log
while true; do
    sleep 5 &
    wait $!
done
EOF
sudo chmod 0755 /var/tmp/exam05/sig_daemon.sh
command -v restorecon >/dev/null && sudo restorecon -v /var/tmp/exam05/sig_daemon.sh >/dev/null 2>&1 || true

sudo tee /etc/systemd/system/exam05-sig.service >/dev/null <<'EOF'
[Unit]
Description=Exam 05 Test Signal Daemon
After=local-fs.target

[Service]
Type=simple
ExecStart=/var/tmp/exam05/sig_daemon.sh
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now exam05-sig.service

# Task 4 ASCII GPG key fixture for Ubuntu DEB822 test
if command -v gpg >/dev/null 2>&1; then
    mkdir -p /tmp/.exam05_gpg
    chmod 700 /tmp/.exam05_gpg
    GNUPGHOME=/tmp/.exam05_gpg gpg --batch --passphrase '' --quick-generate-key "Exam05 Repo <repo@exam05.local>" default default never >/dev/null 2>&1 || true
    GNUPGHOME=/tmp/.exam05_gpg gpg --armor --export "repo@exam05.local" > /var/tmp/exam05/dummy_repo.asc 2>/dev/null || true
    rm -rf /tmp/.exam05_gpg
fi

# Task 5 boot password recovery user with randomized unknown password
sudo cp /etc/default/grub /var/tmp/exam05/.grub.bak 2>/dev/null || true
sudo useradd -m -s /bin/bash exam05_reset 2>/dev/null || true
rand_pw="Tmp$(date +%s%N)!"
printf 'exam05_reset:%s\n' "$rand_pw" | sudo chpasswd

# Task 6 deliberately mislabeled moved web asset (rocky-node)
if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" = "Enforcing" ]; then
    sudo cp /etc/httpd/conf/httpd.conf /var/tmp/exam05/.httpd.conf.bak 2>/dev/null || true
    echo "EX05_SELINUX_OK" > /tmp/exam05_index.html
    sudo mv /tmp/exam05_index.html /srv/exam05_www/index.html
    sudo chmod 0755 /srv/exam05_www && sudo chmod 0644 /srv/exam05_www/index.html
fi

# Task 8 Quadlet web asset
echo "EX05_QUADLET_OK" | sudo tee /srv/exam05_pod/index.html >/dev/null
sudo chmod 0755 /srv/exam05_pod && sudo chmod 0644 /srv/exam05_pod/index.html

echo "Exam 05 setup complete. Recommended: complete Task 5 reboot FIRST, then Tasks 1-4 & 6-8."
```

---

## Tasks (100 Points Total)

### Task 1 — Kernel Parameters, Modules, and `udev` (15 Points)

1. Persist `net.ipv4.ip_forward = 1` and `vm.swappiness = 15` in `/etc/sysctl.d/99-exam05.conf` and apply all system drop-ins live.
2. Configure kernel module `dummy` to load persistently at boot with `numdummies=2` (`/etc/modules-load.d/exam05-dummy.conf` and `/etc/modprobe.d/exam05-dummy.conf`) and load it immediately so `dummy0` and `dummy1` exist.
3. Unconditionally block kernel module `cramfs` via `/etc/modprobe.d/exam05-block.conf` so even explicit `sudo modprobe cramfs` fails.
4. Create `/etc/udev/rules.d/85-exam05-blk.rules` matching `SUBSYSTEM=="block"`, `KERNEL=="loop*"`, `ATTR{size}=="32768"` to create symlink `/dev/exam05_blk`. Reload rules, attach `/var/tmp/exam05/udev_disk.img` as a loop device, trigger `udev`, and verify `/dev/exam05_blk` resolves.

### Task 2 — Processes, Signals, Journal Persistence, and `rsyslog` (10 Points)

1. Using the PID stored in `/var/tmp/exam05/.sig_pid`, set its live niceness to `-5` and send `SIGHUP` so `RELOADED` appends to `/var/tmp/exam05/sig_status.log` without changing its PID.
2. Ensure `systemd-journald` persists logs across reboots under `/var/log/journal/`.
3. Configure `/etc/rsyslog.d/95-exam05.conf` to route strictly `warning` severity messages (never `info` or `err`) on facility `local4` to `/var/log/exam05_warn.log`. Validate syntax, restart `rsyslog`, and inject both a `local4.info` (`EX05_INFO_SKIP`) and a `local4.warn` (`EX05_WARN_HIT`) test entry.

### Task 3 — Scheduled Tasks (`cron`, `at`, and `systemd.timer`) (15 Points)

1. Create `/etc/cron.d/exam05_cron` running as `root` every 5 minutes (`*/5 * * * *`) appending `/bin/date +%Y-%m-%d` to `/var/tmp/exam05/cron_date.log`.
2. Queue a one-time `at` job running `/usr/bin/touch /var/tmp/exam05/at_marker` at `now + 60 minutes`.
3. Create paired units `/etc/systemd/system/exam05-tick.timer` and `exam05-tick.service` (`Type=oneshot` writing `TIMER_OK` into `/var/tmp/exam05/timer_ran`):
   - Schedule `Mon..Fri *-*-* 04:15:00` with `Persistent=true` and `AccuracySec=1s`.
   - Enable and start the timer, and run the service manually once so `/var/tmp/exam05/timer_ran` exists.

### Task 4 — Distribution Package and Repository Management (15 Points)

Complete the section matching your active VM:

- **`ubuntu-node` (`APT 3.1` / `dpkg`):**
  1. Install `tree`, confirm package verification is clean, and hold `tree` against upgrades.
  2. Dearmor `/var/tmp/exam05/dummy_repo.asc` into `/etc/apt/keyrings/exam05.gpg` (`0644`).
  3. Create a valid DEB822 file `/etc/apt/sources.list.d/exam05.sources` (`Types: deb`, `URIs: https://packages.example.invalid/apt`, `Suites: resolute`, `Components: main`, `Signed-By: /etc/apt/keyrings/exam05.gpg`, `Enabled: no`) and confirm `sudo apt update` exits `0` with no conflicts.
- **`rocky-node` (`DNF4` / `rpm`):**
  1. Install `tree`, confirm package verification is clean, and write the package name providing `/usr/sbin/semanage` into `/var/tmp/exam05/provides_semanage.txt`.
  2. Download `tree` (or `jq`) RPM into `/var/tmp/exam05/rpm_repo/`, generate repository metadata, configure enabled repository `exam05-local` in `/etc/yum.repos.d/exam05-local.repo`, and verify it appears enabled.

### Task 5 — Persistent Kernel Argument and Offline Boot Recovery (15 Points)

*(Complete this reboot task first before running Tasks 1.4 and 2.1.)*

1. Persist kernel argument `exam05_boot=1` across reboots.
2. Reboot via the hypervisor console, interrupt GRUB, and reset `exam05_reset`'s password offline to `Recovered05!`.
3. Once booted back into normal mode, verify `/proc/cmdline` includes `exam05_boot=1`, `exam05_reset` accepts `Recovered05!`, and SELinux labels on `/etc/shadow` remain valid on `rocky-node`.

### Task 6 — SELinux Enforcement (`rocky-node` Only) (15 Points)

Configure `httpd` to serve `/srv/exam05_www` (`EX05_SELINUX_OK`) on TCP port `8098` with SELinux strictly `Enforcing`:

1. Configure `httpd` (`Listen 8098`, `DocumentRoot /srv/exam05_www`, `Require all granted`), enable and start `httpd`, and open `8098/tcp` persistently in the firewall.
2. Apply persistent SELinux file contexts (`httpd_sys_content_t` on `/srv/exam05_www(/.*)?`), persistent port labeling (`8098/tcp` as `http_port_t`), and persistent boolean `httpd_can_network_connect` enabled, confirming `curl -s http://127.0.0.1:8098/` outputs `EX05_SELINUX_OK`.

### Task 7 — Virtualization (`qemu-img` and `libvirt`) (5 Points)

Create a 1 GiB `qcow2` disk `/var/lib/libvirt/images/exam05-disk.qcow2`, define a persistent `libvirt` domain `exam05-vm` (`1` vCPU, `1024M` RAM, `virtio` disk, `default` network), and ensure `default` virtual network is active and set to autostart.

### Task 8 — Persistent Container Service via Podman Quadlet (10 Points)

Create `/etc/containers/systemd/exam05-web.container` running `docker.io/library/nginx:latest` named `exam05-web`, publishing `8099:80`, bind-mounting `/srv/exam05_pod:/usr/share/nginx/html:ro,Z`, `Restart=always`, `TimeoutStartSec=180`, `WantedBy=multi-user.target`. Start the generated service cleanly and confirm `curl -s http://127.0.0.1:8099/` outputs `EX05_QUADLET_OK`.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam05.sh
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
check 4 "T1.1: ip_forward=1 and swappiness=15 active and persisted" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    [ "$(sysctl -n vm.swappiness)" = "15" ] &&
    grep -rqE "^\s*net\.ipv4\.ip_forward\s*=\s*1" /etc/sysctl.d/ &&
    grep -rqE "^\s*vm\.swappiness\s*=\s*15" /etc/sysctl.d/
'
check 4 "T1.2: dummy auto-loaded with numdummies=2 (dummy0 and dummy1 up)" bash -c '
    ip link show dummy0 && ip link show dummy1 &&
    grep -rq "^dummy$" /etc/modules-load.d/ &&
    grep -rq "numdummies=2" /etc/modprobe.d/
'
check 3 "T1.3: cramfs blocked unconditionally (blacklist + install /bin/false)" bash -c '
    grep -rq "blacklist cramfs" /etc/modprobe.d/ &&
    grep -rqE "install cramfs (/usr)?/bin/false" /etc/modprobe.d/ &&
    ! sudo modprobe cramfs 2>/dev/null
'
check 4 "T1.4: udev rule resolves /dev/exam05_blk to block device" bash -c '
    [ -f /etc/udev/rules.d/85-exam05-blk.rules ] &&
    [ -L /dev/exam05_blk ] &&
    [ -b /dev/exam05_blk ]
'

# Task 2 (10 pts)
check 5 "T2.1: sig_daemon niceness=-5 and SIGHUP reloaded without PID change" bash -c '
    pid=$(cat /var/tmp/exam05/.sig_pid)
    [ "$(ps -p "$pid" -o ni= | tr -d " ")" = "-5" ] &&
    grep -qx "RELOADED" /var/tmp/exam05/sig_status.log
'
check 5 "T2.2: journald persistent and rsyslog local4.=warning isolates warnings" bash -c '
    [ -d /var/log/journal ] &&
    [ -f /etc/rsyslog.d/95-exam05.conf ] &&
    grep -q "local4\.=warning" /etc/rsyslog.d/95-exam05.conf &&
    grep -q "EX05_WARN_HIT" /var/log/exam05_warn.log &&
    ! grep -q "EX05_INFO_SKIP" /var/log/exam05_warn.log
'

# Task 3 (15 pts)
check 5 "T3.1: /etc/cron.d/exam05_cron has root field and escaped \\%" bash -c '
    grep -qE "^\*/5\s+\*\s+\*\s+\*\s+\*\s+root\s+.*date\s+\+\\%Y-\\%m-\\%d" /etc/cron.d/exam05_cron
'
check 3 "T3.2: at job queued (or executed) touching /var/tmp/exam05/at_marker" bash -c '
    [ -e /var/tmp/exam05/at_marker ] && exit 0
    for id in $(atq | awk "{print \$1}"); do
        at -c "$id" | grep -q "/var/tmp/exam05/at_marker" && exit 0
    done
    exit 1
'
check 7 "T3.3: exam05-tick.timer enabled/active, Persistent=true, service wrote TIMER_OK" bash -c '
    systemctl is-enabled exam05-tick.timer | grep -qx "enabled" &&
    systemctl is-active exam05-tick.timer | grep -qx "active" &&
    grep -q "Persistent=true" /etc/systemd/system/exam05-tick.timer &&
    grep -qx "TIMER_OK" /var/tmp/exam05/timer_ran
'

# Task 4 (15 pts)
if command -v apt >/dev/null 2>&1; then
    check 15 "T4 (Ubuntu): tree installed/clean/held, 0644 keyring, valid DEB822 .sources" bash -c '
        dpkg -s tree >/dev/null &&
        sudo dpkg -V tree &&
        apt-mark showhold | grep -qx "tree" &&
        [ "$(stat -c %a /etc/apt/keyrings/exam05.gpg)" = "644" ] &&
        grep -q "Signed-By: /etc/apt/keyrings/exam05.gpg" /etc/apt/sources.list.d/exam05.sources &&
        grep -q "Enabled: no" /etc/apt/sources.list.d/exam05.sources &&
        sudo apt-get update -qq
    '
else
    check 15 "T4 (Rocky): tree installed/clean, provides_semanage.txt, exam05-local repo active" bash -c '
        rpm -q tree >/dev/null &&
        sudo rpm -V tree &&
        grep -qi "policycoreutils-python-utils" /var/tmp/exam05/provides_semanage.txt &&
        dnf repolist --enabled | grep -q "exam05-local"
    '
fi

# Task 5 (15 pts)
check 7 "T5.1: exam05_boot=1 present in /proc/cmdline" grep -qw "exam05_boot=1" /proc/cmdline
check 8 "T5.2: exam05_reset authenticates with Recovered05! and shadow_t intact" bash -c '
    if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" = "Enforcing" ]; then
        ls -Z /etc/shadow | grep -q "shadow_t" || exit 1
    fi
    sudo -u nobody python3 - <<'\''PY'\''
import os, pty, select, time
pid, fd = pty.fork()
if pid == 0:
    os.environ["LC_ALL"] = "C"
    os.execv("/bin/su", ["/bin/su", "-s", "/bin/sh", "-c", "true", "exam05_reset"])
buf, sent, deadline = b"", False, time.time() + 8
while time.time() < deadline:
    r, _, _ = select.select([fd], [], [], 0.5)
    if not r:
        continue
    try:
        chunk = os.read(fd, 1024)
    except OSError:
        break
    if not chunk:
        break
    buf += chunk
    if not sent and b"assword:" in buf:
        os.write(fd, b"Recovered05!\n")
        sent = True
_, st = os.waitpid(pid, 0)
assert os.WIFEXITED(st) and os.WEXITSTATUS(st) == 0
PY
'

# Task 6 (15 pts)
if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" = "Enforcing" ]; then
    check 15 "T6 (SELinux): persistent fcontext, port 8098, boolean, firewall, httpd enabled & serving" bash -c '
        systemctl is-enabled httpd | grep -qx "enabled" &&
        sudo semanage fcontext -l -C | grep -q "/srv/exam05_www" &&
        sudo restorecon -Rv /srv/exam05_www >/dev/null &&
        ls -Z /srv/exam05_www/index.html | grep -q "httpd_sys_content_t" &&
        sudo semanage port -l | grep "http_port_t" | grep -qw "8098" &&
        [ "$(getsebool httpd_can_network_connect | awk "{print \$NF}")" = "on" ] &&
        sudo firewall-cmd --list-ports | grep -qw "8098/tcp" &&
        curl -s http://127.0.0.1:8098/ | grep -qx "EX05_SELINUX_OK"
    '
else
    printf '[SKIP +15] T6: SELinux Enforcing not active on Ubuntu node (run Task 6 on rocky-node)\n'
    score=$((score + 15))
fi

# Task 7 (5 pts)
check 5 "T7: exam05-disk.qcow2, persistent exam05-vm defined, default net active & autostart" bash -c '
    qemu-img info /var/lib/libvirt/images/exam05-disk.qcow2 | grep -q "file format: qcow2" &&
    sudo virsh list --all | grep -qw "exam05-vm" &&
    sudo virsh net-list | grep -qw "default" &&
    sudo virsh net-info default | grep -qiE "Autostart:\s+yes"
'

# Task 8 (10 pts)
check 10 "T8: Podman Quadlet active and serving EX05_QUADLET_OK on port 8099" bash -c '
    [ -f /etc/containers/systemd/exam05-web.container ] &&
    systemctl is-active exam05-web.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8099/ | grep -qx "EX05_QUADLET_OK"
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam05.sh
/var/tmp/verify_exam05.sh
```

---

## Cleanup

```bash
sudo systemctl stop exam05-sig.service exam05-web.service exam05-tick.timer 2>/dev/null || true
sudo systemctl disable exam05-sig.service exam05-tick.timer 2>/dev/null || true
sudo rm -f /etc/systemd/system/exam05-sig.service /etc/containers/systemd/exam05-web.container /etc/systemd/system/exam05-tick.*
sudo systemctl daemon-reload && sudo systemctl reset-failed

sudo rm -f /etc/sysctl.d/99-exam05.conf /etc/modules-load.d/exam05-dummy.conf /etc/modprobe.d/exam05-*.conf /etc/udev/rules.d/85-exam05-blk.rules /etc/rsyslog.d/95-exam05.conf /var/log/exam05_warn.log /etc/cron.d/exam05_cron
sudo sysctl --system >/dev/null
sudo modprobe -r dummy 2>/dev/null || true
sudo losetup -j /var/tmp/exam05/udev_disk.img | cut -d: -f1 | xargs -r sudo losetup -d
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl restart rsyslog 2>/dev/null || true

[ -f /var/tmp/exam05/.sig_pid ] && sudo kill -9 "$(cat /var/tmp/exam05/.sig_pid)" 2>/dev/null || true
sudo userdel -r exam05_reset 2>/dev/null || true
for id in $(atq 2>/dev/null | awk '{print $1}'); do atrm "$id"; done

command -v apt-mark >/dev/null && sudo apt-mark unhold tree 2>/dev/null || true
sudo rm -f /etc/apt/sources.list.d/exam05.sources /etc/apt/keyrings/exam05.gpg /etc/yum.repos.d/exam05-local.repo
if command -v grubby >/dev/null 2>&1; then
    sudo grubby --update-kernel ALL --remove-args="exam05_boot=1" 2>/dev/null || true
elif [ -f /var/tmp/exam05/.grub.bak ]; then
    sudo cp /var/tmp/exam05/.grub.bak /etc/default/grub
    sudo update-grub >/dev/null 2>&1 || true
fi

if command -v semanage >/dev/null 2>&1; then
    sudo cp /var/tmp/exam05/.httpd.conf.bak /etc/httpd/conf/httpd.conf 2>/dev/null || true
    sudo rm -f /etc/httpd/conf.d/*exam05* 2>/dev/null || true
    sudo semanage fcontext -d "/srv/exam05_www(/.*)?" 2>/dev/null || true
    sudo semanage port -d -t http_port_t -p tcp 8098 2>/dev/null || true
    sudo setsebool -P httpd_can_network_connect off 2>/dev/null || true
    sudo firewall-cmd --permanent --remove-port=8098/tcp 2>/dev/null || true
    sudo firewall-cmd --reload 2>/dev/null || true
    sudo systemctl stop httpd 2>/dev/null || true
fi

sudo virsh undefine exam05-vm 2>/dev/null || true
sudo rm -f /var/lib/libvirt/images/exam05-disk.qcow2
sudo rm -rf /srv/exam05_* /var/tmp/exam05 /var/tmp/verify_exam05.sh
```