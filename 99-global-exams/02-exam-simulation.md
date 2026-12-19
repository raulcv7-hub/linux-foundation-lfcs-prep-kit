# Global Exam Simulation 03: Single-Node Ubuntu 26.04 LTS Comprehensive

- Format: Single-node performance-based exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Node: `ubuntu-node` (Ubuntu 26.04 LTS, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, one unused 5 GiB disk `EXAM_D1`)
- Rules:
  - Restore your `pre-mocks` snapshot (see `99-global-exams/README.md`) before running setup.
  - **Execution order warning (GRUB reboot):** **Complete `T17` (kernel arg + offline password reset reboot) FIRST** before executing `T02` (`udev3.img` `losetup`, `renice -12`, `SIGHUP`) and `T09` (background SOCKS5 tunnel `-D 127.0.0.1:1080`).
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and CLI utilities.
  - All changes must persist across reboots unless stated otherwise.

---

## Pre-Exam Setup

Set `EXAM_D1` (unused 5 GiB disk) and `PRIV_IF` (Adapter 2), then execute:

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)
D1P2=$(part_dev "$EXAM_D1" 2)

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

sudo systemctl stop sim3-sig.service sim3-be.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/sim3-sig.service /etc/systemd/system/sim3-be.service
for p in /var/tmp/sim3/.sig3_pid /var/tmp/sim3/.p9077; do [ -f "$p" ] && sudo kill -9 "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim3_ext4 /mnt/sim3_fast /mnt/sim3_xfs /mnt/sim3_chap /sim3_homes/* 2>/dev/null || true
sudo lvremove -f vg_sim3 2>/dev/null || true
sudo vgremove -f vg_sim3 2>/dev/null || true
sudo rm -rf /var/tmp/sim3 /srv/git3 /srv/sim3_build /etc/sim3_pki /etc/sim3_agent

sudo mkdir -p /var/tmp/sim3/{data,restored} /srv/git3 /srv/sim3_build/html /srv/sim3_homes/{alice,bob} /etc/sim3_pki
sudo chmod 0777 /var/tmp/sim3 /srv/git3 /srv/sim3_build /etc/sim3_pki

# T01 LVM ext4 600M ready to shrink + spare partition for striping
sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
sudo parted -s -a optimal "$EXAM_D1" mklabel gpt \
  mkpart p1 1MiB 1536MiB set 1 lvm on \
  mkpart p2 1536MiB 3072MiB set 2 lvm on
sudo partprobe "$EXAM_D1" && sudo udevadm settle
sudo pvcreate -f "$D1P1" "$D1P2" >/dev/null
sudo vgcreate vg_sim3 "$D1P1" "$D1P2" >/dev/null
sudo lvcreate -n lv_shrink -L 600M vg_sim3 "$D1P1" >/dev/null
sudo mkfs.ext4 -q /dev/vg_sim3/lv_shrink
sudo mkdir -p /mnt/sim3_ext4
u_sh=$(sudo blkid -s UUID -o value /dev/vg_sim3/lv_shrink)
sudo cp /etc/fstab /var/tmp/sim3/.fstab.bak
echo "UUID=$u_sh /mnt/sim3_ext4 ext4 defaults,nofail 0 0" | sudo tee -a /etc/fstab >/dev/null
sudo systemctl daemon-reload && sudo mount -a
echo "SHRINK_SEED_OK" | sudo tee /mnt/sim3_ext4/seed.txt >/dev/null

# T02 daemon wrapped in persistent unit + udev image
sudo tee /var/tmp/sim3/sig3_daemon.sh >/dev/null <<'EOF'
#!/bin/bash
echo "$$" > /var/tmp/sim3/.sig3_pid
trap 'echo "SIGHUP_OK" > /var/tmp/sim3/sig3_reloaded' HUP
trap 'exit 0' TERM
while true; do sleep 5 & wait $!; done
EOF
sudo chmod 0755 /var/tmp/sim3/sig3_daemon.sh
sudo tee /etc/systemd/system/sim3-sig.service >/dev/null <<'EOF'
[Unit]
Description=Sim3 Persistent Signal Daemon
After=local-fs.target
[Service]
Type=simple
ExecStart=/var/tmp/sim3/sig3_daemon.sh
Restart=always
[Install]
WantedBy=multi-user.target
EOF
dd if=/dev/zero of=/var/tmp/sim3/udev3.img bs=1M count=8 status=none

# T03 Git repo
git init --bare -b main /srv/git3/policy.git >/dev/null
git clone /srv/git3/policy.git /srv/git3/policy >/dev/null 2>&1
(
    cd /srv/git3/policy
    git config user.name "Sim3 Admin" && git config user.email "admin@sim3.local"
    echo "LEGACY_CIPHER_RC4" > ciphers.conf
    git add ciphers.conf && git commit -m "Add legacy cipher" >/dev/null
    echo "# Clean ciphers" > ciphers.conf
    git add ciphers.conf && git commit -m "Remove legacy cipher" >/dev/null
    git switch -c feat-audit >/dev/null
    echo "AUDIT=1" > audit.conf && git add audit.conf && git commit -m "Enable audit" >/dev/null
    git switch main >/dev/null
    echo "BAD_ALLOW_ALL=true" > bad_rule.conf
    git add bad_rule.conf && git commit -m "Mistakenly pushed bad rule" >/dev/null
    git push -u origin main >/dev/null 2>&1
)

# T06 PKCS#12 bundle
openssl req -x509 -noenc -days 365 -newkey rsa:2048 \
  -keyout /var/tmp/sim3/raw.key -out /var/tmp/sim3/raw.crt -subj "/CN=api3.sim3.local" \
  -addext "subjectAltName=DNS:api3.sim3.local" 2>/dev/null
openssl pkcs12 -export -in /var/tmp/sim3/raw.crt -inkey /var/tmp/sim3/raw.key \
  -passout pass:Sim3P12! -out /var/tmp/sim3/bundle.p12
rm -f /var/tmp/sim3/raw.key /var/tmp/sim3/raw.crt

# T07 & T10 accounts
sudo groupadd -f leadgrp
sudo useradd -m -s /bin/bash auditor_rw 2>/dev/null || true
sudo useradd -m -s /bin/bash dev_lead 2>/dev/null || true
sudo useradd -m -s /bin/bash blocked_ssh 2>/dev/null || true
printf 'auditor_rw:Sim3Pass!\ndev_lead:Sim3Pass!\nblocked_ssh:Sim3Pass!\n' | sudo chpasswd

# T09 loopback HTTP wrapped in persistent unit so T17 reboot never kills port 9077
cat <<'EOF' > /var/tmp/sim3/be9077.py
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200); self.end_headers(); self.wfile.write(b"BE=tcp9077\n")
    def log_message(self, *a): pass
HTTPServer(("127.0.0.1", 9077), H).serve_forever()
EOF
sudo tee /etc/systemd/system/sim3-be.service >/dev/null <<'EOF'
[Unit]
Description=Sim3 Persistent Backend (9077)
After=network.target
[Service]
Type=simple
ExecStart=/usr/bin/python3 /var/tmp/sim3/be9077.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF

# T11 mandb wipe
sudo find /var/cache/man -name 'index.db*' -delete 2>/dev/null || true

# T12 systemd unit
sudo tee /usr/local/bin/sim3_mem.sh >/dev/null <<'EOF'
#!/bin/bash
echo "sim3_mem mode=${1:-default}"
while true; do sleep 10; done
EOF
sudo chmod 0755 /usr/local/bin/sim3_mem.sh
sudo tee /etc/systemd/system/sim3-mem.service >/dev/null <<'EOF'
[Unit]
Description=Sim3 Memory Service
[Service]
Type=exec
ExecStart=/usr/local/bin/sim3_mem.sh --old
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now sim3-sig.service sim3-be.service

# T13 NFS homes + iSCSI image
echo "ALICE_HOME_OK" | sudo tee /srv/sim3_homes/alice/readme.txt >/dev/null
echo "BOB_HOME_OK"   | sudo tee /srv/sim3_homes/bob/readme.txt >/dev/null
sudo chmod -R 0777 /srv/sim3_homes
sudo dd if=/dev/zero of=/var/tmp/sim3/iscsi3.img bs=1M count=200 status=none

# T14 dummy NIC + T15 build dir
sudo modprobe dummy numdummies=1
echo "SIM3_CONTAINER_OK" > /srv/sim3_build/html/index.html
echo "DO_NOT_COPY" > /srv/sim3_build/db.secret

# T16 logs and tar data
cat <<'EOF' > /var/tmp/sim3/events.log
2026-12-20 01:00:01 status=200 ip=10.1.1.1 bytes=100
2026-12-20 01:00:02 status=500 ip=192.168.56.50 bytes=400
2026-12-20 01:00:03 status=502 ip=10.9.9.9 bytes=1200
2026-12-20 01:00:04 status=500 ip=192.168.56.50 bytes=600
2026-12-20 01:00:05 status=502 ip=172.16.0.5 bytes=300
EOF
printf 'v1_f1\n' > /var/tmp/sim3/data/f1.txt
printf 'v1_f2\n' > /var/tmp/sim3/data/f2.txt

# T17 reset user & grub backup
sudo cp /etc/default/grub /var/tmp/sim3/.grub.bak
sudo useradd -m -s /bin/bash sim3_rescue 2>/dev/null || true
printf 'sim3_rescue:%s\n' "Rand3$(date +%s)!" | sudo chpasswd

# T18 Nginx TLS keypair
openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /etc/sim3_pki/ub_ws.key -out /etc/sim3_pki/ub_ws.crt \
  -subj "/CN=ws.sim3.local" -addext "subjectAltName=DNS:ws.sim3.local,IP:127.0.0.1" 2>/dev/null
sudo chmod 0600 /etc/sim3_pki/ub_ws.key

printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim3/.meta
echo "ubuntu-node ready. Complete T17 reboot FIRST, then Tasks 01-16 & 18."
```

---

## Tasks (18 Tasks — 100 Points Total)

### T01 — Storage: Shrink, Stripe, and Partition (7 Points)
Safely shrink `/dev/vg_sim3/lv_shrink` (`ext4`) down to `350M` keeping `/mnt/sim3_ext4/seed.txt` intact and mounted. Create a 2-PV striped LV `lv_fast` (`200M`, `2` stripes, `64K` stripe size) in `vg_sim3`, format `XFS`, and mount persistently by `UUID` at `/mnt/sim3_fast`. Add GPT Partition 3 (`3072MiB` to `3584MiB`) on `EXAM_D1`, format `XFS` labeled `SIM3_XFS`, and mount persistently by `UUID` at `/mnt/sim3_xfs`.

### T02 — Operations: `sysctl`, `udev`, Niceness, and Signals (5 Points)
Persist `vm.vfs_cache_pressure = 50` and `fs.protected_symlinks = 1` in `/etc/sysctl.d/99-sim3.conf` and apply live. Write udev rule `/etc/udev/rules.d/86-sim3.rules` matching `SUBSYSTEM=="block"`, `KERNEL=="loop*"`, `ATTR{size}=="16384"` to create symlink `/dev/sim3_dev`, attach `/var/tmp/sim3/udev3.img` as a loop device, and trigger udev. Set niceness of PID in `/var/tmp/sim3/.sig3_pid` to `-12` and send `SIGHUP` so `/var/tmp/sim3/sig3_reloaded` contains `SIGHUP_OK`.

### T03 — Essential: Git Revert, Merge, and History Search (5 Points)
Inside `/srv/git3/policy`, undo the pushed commit introducing `bad_rule.conf` without rewriting pushed history, merge `feat-audit` into `main` creating an explicit merge commit, push `main` to `origin`, and save the 40-character SHA of the commit that first added `LEGACY_CIPHER_RC4` into `/var/tmp/sim3/cipher_commit.txt`.

### T04 — Networking: Static Dual-Stack, Hostname, DNS Cache, and Chrony (6 Points)
Set persistent hostname `edge-ub.sim3.local` (resolving via `/etc/hosts`). Configure persistent Netplan on `<PRIV_IF>` (`192.168.56.11/24`, `2001:db8:56::21/64`, mode `0600`), flush local DNS caches, and ensure Chrony is enabled, active, and reporting `Leap status : Normal` (configure `local stratum 10` if air-gapped).

### T05 — Users & Groups: `sudo-rs` Policy and Restricted Shell (5 Points)
Create account `netops` (`UID 2550`, `/bin/bash`, home created) and configure `/etc/sudoers.d/net_admins` (`0440`) using `User_Alias ADM_NET` and `Cmnd_Alias NET_TOOLS = /usr/sbin/ip, /usr/bin/ss` granting `ADM_NET` passwordless execution without child shell escapes (`NOEXEC:`). Create `guest_ro` (`/bin/rbash`) whose `~/bin` and `.bash_profile` (`root:root`, `0755`) lock `PATH=$HOME/bin` exposing only `ls` and `uptime`.

### T06 — Essential: PKCS#12 Extraction and ECDSA Expiry Gate (5 Points)
Extract certificate and unencrypted private key (`0600`) from `/var/tmp/sim3/bundle.p12` (passphrase `Sim3P12!`) into `/etc/sim3_pki/api3.crt` and `/etc/sim3_pki/api3.key`. Generate a 15-day self-signed ECDSA `P-256` certificate `/etc/sim3_pki/ec3.crt` + `ec3.key` (`CN=ec3.sim3.local`, SAN `DNS:ec3.sim3.local`), check whether it expires within 30 days, and write `expiring_under_30d=<yes|no>` into `/var/tmp/sim3/cert_check.txt`.

### T07 — Operations: `cron` Guard, `at`, and Lingered User Timer (5 Points)
1. Add a `root` user crontab entry running at `03:00` on the 1st of the month strictly when that day is Monday, writing to `/var/tmp/sim3/mon1.log`.
2. Queue a one-shot `at` job touching `/var/tmp/sim3/at3_ok` at `now + 60 minutes`.
3. Enable lingering for `auditor_rw` and enable and start `~/.config/systemd/user/sim3-user.timer` (`OnCalendar=hourly`, `Type=oneshot`) under `auditor_rw`.

### T08 — Storage: Swap File, Paging Tunable, and `tmpfs` (6 Points)
Create a persistent `256M` zero-filled swap file `/swap_sim3` (`0600`, priority `50`, active), persist `vm.swappiness = 10` under `/etc/sysctl.d/`, and mount a persistent `tmpfs` at `/mnt/sim3_tmp` (`size=64M,noexec,nosuid,nodev`).

### T09 — Networking: OpenSSH Hardening, SFTP Chroot, and SOCKS5 Capture (6 Points)
1. Configure OpenSSH persistently on `Port 2222` enforcing `PermitRootLogin no`, `PasswordAuthentication no`, `LogLevel VERBOSE`, and chrooted SFTP-only access for `sftp3` (group `sftp3g`, `nologin`, chroot `/srv/sftp3/%u`, writable `upload/`).
2. Configure Ed25519 key auth for your normal user to localhost with `~/.ssh/config` (`0600`) stanza `Host local3` (`Port 2222`, `IdentitiesOnly yes`), run a background SOCKS5 proxy `-D 127.0.0.1:1080 local3`, verify `curl --socks5-hostname 127.0.0.1:1080 http://127.0.0.1:9077/` reaches `BE=tcp9077`, and save 5 captured packets on `lo` port `1080` to `/var/tmp/sim3/socks.pcap`.

### T10 — Users & Groups: Lockout, `pam_listfile`, and Aging (5 Points)
Configure `/etc/security/faillock.conf` with `deny = 5` and `unlock_time = 900`. Add a `pam_listfile.so` rule inside `/etc/pam.d/sshd` rejecting logins from users listed in `/etc/ssh/sim3_deny` (`0600`, containing strictly `blocked_ssh`). Change `dev_lead`'s primary group to `leadgrp` and configure aging `min=3`, `max=45`, `warn=7`, `inactive=10`.

### T11 — Operations: `APT 3.1`, Holding, and `mandb` (5 Points)
Install and hold `jq`, write the latest transaction ID from `apt history-list` into `/var/tmp/sim3/apt_tx.txt`, write the package name owning `/etc/hosts` into `/var/tmp/sim3/hosts_owner.txt`, and rebuild the manual index cache so `man -k crontab` succeeds.

### T12 — Essential: Drop-In Override and Resource Controls (5 Points)
Add a drop-in on `sim3-mem.service` replacing `ExecStart=` with `/usr/local/bin/sim3_mem.sh --prod`, enforcing `LimitMEMLOCK=infinity`, `MemoryHigh=32M`, `MemoryMax=64M`, and `IOWeight=200`. Enable and start `sim3-mem.service`.

### T13 — Storage: Wildcard `autofs` NFSv4 and CHAP iSCSI (7 Points)
Export `/srv/sim3_homes` locally (`127.0.0.1(rw,sync,no_subtree_check,root_squash)`), configure an `autofs` wildcard indirect map mounting keys under `/sim3_homes` (`--timeout=20 --ghost`), and verify `/sim3_homes/alice/readme.txt` and `/sim3_homes/bob/readme.txt`. Export `/var/tmp/sim3/iscsi3.img` via iSCSI (`iqn.2026-12.local.sim3:chaplun`, ACL `iqn.2026-12.local.sim3:ub-chap`, CHAP `sim3chap` / `ChapSecret3!`), connect locally (`node.startup = automatic`), format `ext4`, mount persistently by `UUID` + `_netdev,nofail` at `/mnt/sim3_chap`, and create `/mnt/sim3_chap/chap_ok`.

### T14 — Networking: `nftables` Ruleset, Route Metrics, and Bridge (6 Points)
Disable `ufw`, configure and enable persistent `/etc/nftables.conf` (`table inet filter` `input` drop policy allowing `22,2222,80,443,8089,51820` + `ipv6-icmp`; `table inet nat` redirecting local TCP `8095` -> `:8089`). Persist two static routes on `<PRIV_IF>`: `172.25.0.0/24` via `192.168.56.1` (`metric 100`) and `172.25.0.0/28` via `192.168.56.1` (`metric 300`). Configure persistent `br0` (`10.240.1.11/24`, `stp: false`) bridging `dummy0`.

### T15 — Operations: Custom Image, Network, and Quadlet (5 Points)
Build `localhost/sim3app:1.0` with **`sudo podman build`** (so rootful Quadlets see the image in `/var/lib/containers/storage`!) from `/srv/sim3_build/Containerfile` (`FROM docker.io/library/nginx:latest`, copying `html/` to `/usr/share/nginx/html`, excluding `*.secret` via `.containerignore`). Create rootful Podman bridge `sim3net` (`sudo podman network create sim3net`) and deploy `localhost/sim3app:1.0` persistently via `/etc/containers/systemd/sim3app.container` on port `8089:80` attached to `sim3net` serving `SIM3_CONTAINER_OK`.

### T16 — Essential: Log Aggregation and Incremental `tar` (5 Points)
Compute total bytes per IP across `status=500` and `status=502` inside `/var/tmp/sim3/events.log` sorted numerically descending (`<IP> <BYTES>`) into `/var/tmp/sim3/top_5xx.txt`. Take a full snapshot incremental backup `/var/tmp/sim3/bk0.tar` (`--listed-incremental=/var/tmp/sim3/bk.snar`) of `/var/tmp/sim3/data/`, update `f1.txt` to `v2_f1`, delete `f2.txt`, take incremental `/var/tmp/sim3/bk1.tar`, and restore both chronologically into `/var/tmp/sim3/restored/` verifying `f2.txt` is removed on restore.

### T17 — Operations: Boot Argument and Offline Password Reset (5 Points)
*(Complete this reboot task FIRST before running `T02` and `T09`.)* Persist kernel boot argument `sim3_arg=1`, reboot via hypervisor console to reset `sim3_rescue`'s password offline to `RescueUb3!`, and confirm after reboot that `sim3_arg=1` appears in `/proc/cmdline` and `sim3_rescue` authenticates cleanly.

### T18 — Networking: Nginx HTTPS WebSocket Reverse Proxy (7 Points)
Configure Nginx (`/etc/nginx/conf.d/sim3-ws.conf`, enabled and active) serving HTTPS `443` with HTTP/2 (`/etc/sim3_pki/ub_ws.crt` and `ub_ws.key`), `upstream sim3_ws` (`server 127.0.0.1:8089; keepalive 32;`), and `location /ws/` supporting WebSocket `Upgrade` and `Connection "upgrade"` plus `X-Forwarded-Proto $scheme`, passing `nginx -t` and serving `SIM3_CONTAINER_OK` over `https://127.0.0.1/ws/`.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_sim3_ubuntu.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim3/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim3/.meta)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P3=$(part_dev "$EXAM_D1" 3)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 7 "T01: lv_shrink <=360M (seed.txt OK), striped lv_fast, D1P3 SIM3_XFS by UUID" bash -c '
    sz=$(sudo lvs --noheadings -o lv_size --units m vg_sim3/lv_shrink | tr -dc "0-9.") &&
    [ "${sz%.*}" -le 360 ] && grep -qx "SHRINK_SEED_OK" /mnt/sim3_ext4/seed.txt &&
    sudo lvs --noheadings -o segtype vg_sim3/lv_fast | grep -qw "striped" &&
    findmnt -no FSTYPE /mnt/sim3_fast | grep -qx "xfs" &&
    [ "$(blkid -s LABEL -o value "$D1P3")" = "SIM3_XFS" ] &&
    u3=$(blkid -s UUID -o value "$D1P3") && grep -q "UUID=$u3" /etc/fstab
'
check 5 "T02: sysctl persisted, /dev/sim3_dev symlink, sig3 NI=-12 & SIGHUP_OK" bash -c '
    [ "$(sysctl -n vm.vfs_cache_pressure)" = "50" ] &&
    [ "$(sysctl -n fs.protected_symlinks)" = "1" ] &&
    [ -L /dev/sim3_dev ] &&
    pid=$(cat /var/tmp/sim3/.sig3_pid) &&
    [ "$(ps -p "$pid" -o ni= | tr -d " ")" = "-12" ] &&
    grep -qx "SIGHUP_OK" /var/tmp/sim3/sig3_reloaded
'
check 5 "T03: Git revert bad_rule, --no-ff merge, cipher_commit.txt valid" bash -c '
    cd /srv/git3/policy && [ ! -e bad_rule.conf ] && [ -f audit.conf ] &&
    git log --oneline -n 5 | grep -qi "revert" &&
    [ "$(git rev-parse main)" = "$(git rev-parse origin/main)" ] &&
    sha=$(tr -d "[:space:]" < /var/tmp/sim3/cipher_commit.txt) &&
    git show "$sha" | grep -q "LEGACY_CIPHER_RC4"
'
check 6 "T04: edge-ub.sim3.local, Netplan 0600 dual-stack, Chrony Normal" bash -c '
    [ "$(hostname)" = "edge-ub.sim3.local" ] &&
    getent hosts edge-ub.sim3.local >/dev/null &&
    ip -br addr show "$PRIV_IF" | grep -q "192.168.56.11/24" &&
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::21/64" &&
    systemctl is-enabled chrony | grep -qx "enabled" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal"
'
check 5 "T05: netops sudoers Aliases+NOEXEC valid, guest_ro rbash locked" bash -c '
    [ "$(id -u netops)" = "2550" ] && sudo visudo -c &&
    sudo -l -U netops | grep -q "NOEXEC:" &&
    [ "$(getent passwd guest_ro | cut -d: -f7)" = "/bin/rbash" ] &&
    [ "$(stat -c %U /home/guest_ro/.bash_profile)" = "root" ] &&
    ! sudo su - guest_ro -c "cd /etc" </dev/null 2>/dev/null
'
check 5 "T06: api3 PKCS#12 extracted cleanly, ec3 P-256, cert_check.txt=yes" bash -c '
    [ "$(stat -c %a /etc/sim3_pki/api3.key)" = "600" ] &&
    [ "$(openssl x509 -in /etc/sim3_pki/api3.crt -pubkey -noout | openssl sha256)" = "$(openssl pkey -in /etc/sim3_pki/api3.key -pubout | openssl sha256)" ] &&
    openssl pkey -in /etc/sim3_pki/ec3.key -text -noout | grep -q "ASN1 OID: prime256v1" &&
    grep -qx "expiring_under_30d=yes" /var/tmp/sim3/cert_check.txt
'
check 5 "T07: Monday-1st cron guard, at job queued/ran, lingered auditor_rw timer active" bash -c '
    sudo crontab -l | grep -qE "0\s+3\s+1\s+\*\s+\*.*date\s+\+\\%u" &&
    { [ -e /var/tmp/sim3/at3_ok ] || [ "$(atq | wc -l)" -ge 1 ]; } &&
    loginctl show-user auditor_rw -p Linger | grep -qx "Linger=yes" &&
    sudo -u auditor_rw XDG_RUNTIME_DIR="/run/user/$(id -u auditor_rw)" systemctl --user is-enabled sim3-user.timer | grep -qx "enabled"
'
check 6 "T08: /swap_sim3 (0600, pri=50), swappiness=10, hardened /mnt/sim3_tmp" bash -c '
    [ "$(stat -c %a /swap_sim3)" = "600" ] &&
    swapon --show --noheadings | grep -qE "^/swap_sim3\s+file\s+.*\s50$" &&
    [ "$(sysctl -n vm.swappiness)" = "10" ] &&
    findmnt -no FSTYPE /mnt/sim3_tmp | grep -qx "tmpfs" &&
    findmnt -no OPTIONS /mnt/sim3_tmp | grep -q "noexec"
'
check 6 "T09: sshd Port 2222 hardened, sftp3 chroot, SOCKS5 1080->9077 & socks.pcap" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "port 2222" &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T -C user=sftp3,addr=127.0.0.1 | grep -qx "forcecommand internal-sftp" &&
    [ "$(stat -c "%a %U %G" /srv/sftp3/sftp3)" = "755 root root" ] &&
    curl -s --socks5-hostname 127.0.0.1:1080 http://127.0.0.1:9077/ | grep -qx "BE=tcp9077" &&
    [ -s /var/tmp/sim3/socks.pcap ]
'
check 5 "T10: faillock 5/900, pam_listfile sim3_deny 0600, dev_lead group & full chage" bash -c '
    grep -qE "^\s*deny\s*=\s*5\b" /etc/security/faillock.conf &&
    grep -q "pam_listfile.so" /etc/pam.d/sshd &&
    [ "$(stat -c %a /etc/ssh/sim3_deny)" = "600" ] && grep -qx "blocked_ssh" /etc/ssh/sim3_deny &&
    [ "$(id -gn dev_lead)" = "leadgrp" ] &&
    sh=$(sudo grep "^dev_lead:" /etc/shadow) &&
    [ "$(echo "$sh" | cut -d: -f4)" = "3" ] &&
    [ "$(echo "$sh" | cut -d: -f5)" = "45" ] &&
    [ "$(echo "$sh" | cut -d: -f6)" = "7" ] &&
    [ "$(echo "$sh" | cut -d: -f7)" = "10" ]
'
check 5 "T11: jq held, apt_tx.txt numeric, hosts_owner.txt matches dpkg -S, mandb clean" bash -c '
    apt-mark showhold | grep -qx "jq" &&
    grep -qE "^[0-9]+$" /var/tmp/sim3/apt_tx.txt &&
    dpkg -S /etc/hosts | grep -q "^$(tr -d "[:space:]" < /var/tmp/sim3/hosts_owner.txt):" &&
    man -k crontab
'
check 5 "T12: sim3-mem.service enabled/active with --prod, MEMLOCK, MemoryMax=64M, IOWeight=200" bash -c '
    systemctl is-enabled sim3-mem.service | grep -qx "enabled" &&
    systemctl is-active sim3-mem.service | grep -qx "active" &&
    systemctl show -p ExecStart sim3-mem.service | grep -q -- "--prod" &&
    [ "$(systemctl show -p MemoryMax --value sim3-mem.service)" = "67108864" ] &&
    [ "$(systemctl show -p IOWeight --value sim3-mem.service)" = "200" ]
'
check 7 "T13: autofs wildcard /sim3_homes/{alice,bob} & CHAP iSCSI /mnt/sim3_chap" bash -c '
    grep -qx "ALICE_HOME_OK" /sim3_homes/alice/readme.txt &&
    grep -qx "BOB_HOME_OK" /sim3_homes/bob/readme.txt &&
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.sim3:chaplun" &&
    [ -f /mnt/sim3_chap/chap_ok ] && grep -q "_netdev" /etc/fstab
'
check 6 "T14: nftables active, /24 metric 100 & /28 metric 300 present, br0 bridges dummy0" bash -c '
    systemctl is-enabled nftables | grep -qx "enabled" &&
    systemctl is-active nftables | grep -qx "active" &&
    sudo nft list ruleset | grep -q "policy drop" &&
    ip route show 172.25.0.0/24 | grep -q "metric 100" &&
    ip route show 172.25.0.0/28 | grep -q "metric 300" &&
    ip route get 172.25.0.5 | grep -q "dev $PRIV_IF" &&
    ip -br addr show br0 | grep -q "10.240.1.11/24" &&
    ip link show master br0 | grep -q "dummy0"
'
check 5 "T15: sim3app:1.0 built (sudo, no .secret), Quadlet active on 8089 on sim3net" bash -c '
    sudo podman images | grep -q "sim3app" &&
    sudo podman network ls | grep -qw "sim3net" &&
    systemctl is-active sim3app.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8089/ | grep -qx "SIM3_CONTAINER_OK" &&
    ! sudo podman exec sim3app ls /usr/share/nginx/html/db.secret 2>/dev/null
'
check 5 "T16: top_5xx.txt exact & tar incremental deleted f2.txt" bash -c '
    [ "$(cat /var/tmp/sim3/top_5xx.txt)" = "$(printf "10.9.9.9 1200\n192.168.56.50 1000\n172.16.0.5 300")" ] &&
    grep -qx "v2_f1" /var/tmp/sim3/restored/f1.txt &&
    [ ! -e /var/tmp/sim3/restored/f2.txt ]
'
check 5 "T17: sim3_arg=1 in /proc/cmdline and sim3_rescue authenticates with RescueUb3!" bash -c '
    grep -qw "sim3_arg=1" /proc/cmdline &&
    sudo -u nobody python3 - <<'\''PY'\''
import os, pty, select, time
pid, fd = pty.fork()
if pid == 0:
    os.environ["LC_ALL"] = "C"
    os.execv("/bin/su", ["/bin/su", "-s", "/bin/sh", "-c", "true", "sim3_rescue"])
buf, sent, deadline = b"", False, time.time() + 8
while time.time() < deadline:
    r, _, _ = select.select([fd], [], [], 0.5)
    if not r: continue
    try: chunk = os.read(fd, 1024)
    except OSError: break
    if not chunk: break
    buf += chunk
    if not sent and b"assword:" in buf:
        os.write(fd, b"RescueUb3!\n"); sent = True
_, st = os.waitpid(pid, 0)
assert os.WIFEXITED(st) and os.WEXITSTATUS(st) == 0
PY
'
check 7 "T18: Nginx enabled, HTTPS /ws/ proxy with keepalive 32 & Upgrade headers" bash -c '
    systemctl is-enabled nginx | grep -qx "enabled" &&
    sudo nginx -t &&
    grep -rq "keepalive 32" /etc/nginx/ &&
    grep -rq "http_upgrade" /etc/nginx/ &&
    curl -sk https://127.0.0.1/ws/ | grep -qx "SIM3_CONTAINER_OK"
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_sim3_ubuntu.sh
/var/tmp/verify_sim3_ubuntu.sh
```

---

## Cleanup

Roll `ubuntu-node` back to your pre-exam `pre-mocks` snapshot after recording your score.