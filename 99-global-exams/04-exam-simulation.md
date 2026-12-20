# Global Exam Simulation 05: Dual-Node 20-Task Speed Sprint

- Format: High-pace performance exam simulation (20 concise tasks, 5 points each, 100 points total)
- Time limit: 120 minutes (6 minutes average per task)
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Nodes:
  - `ubuntu-node`: Ubuntu 26.04 LTS, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, one unused 5 GiB disk (`EXAM_D1`)
  - `rocky-node`: Rocky / AlmaLinux 10, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, one unused 5 GiB disk (`EXAM_D1`)
- Rules:
  - Restore your `pre-mocks` snapshots (see `99-global-exams/README.md`) before running setup.
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and CLI utilities.
  - All changes must persist across reboots unless stated otherwise.

---

## Pre-Exam Setup

### Step A — Run on `ubuntu-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

for p in /var/tmp/sim5/.b*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim5_data /mnt/sim5_mirror /mnt/sim5_nfs /mnt/sim5_iscsi 2>/dev/null || true
sudo lvremove -f vg_sim5 2>/dev/null || true
sudo vgremove -f vg_sim5 2>/dev/null || true
sudo rm -rf /var/tmp/sim5 /etc/sim5_pki /srv/sim5_cbuild /srv/sim5_backends

sudo mkdir -p /var/tmp/sim5/tree/a/b /etc/sim5_pki /srv/sim5_cbuild/html /srv/sim5_backends
sudo chmod 0777 /var/tmp/sim5 /etc/sim5_pki /srv/sim5_cbuild

# T01 large files & log fixtures
dd if=/dev/zero of=/var/tmp/sim5/tree/a/f_big1.bin bs=1M count=6 status=none
dd if=/dev/zero of=/var/tmp/sim5/tree/a/b/f_big2.bin bs=1M count=4 status=none
dd if=/dev/zero of=/var/tmp/sim5/tree/f_big3.bin bs=1M count=3 status=none
dd if=/dev/zero of=/var/tmp/sim5/tree/small.bin bs=100K count=5 status=none
cat <<'EOF' > /var/tmp/sim5/events.log
2026-12-20 08:00:01 status=200 ip=10.1.1.1
2026-12-20 08:00:02 status=401 ip=198.51.100.7
2026-12-20 08:00:03 status=403 ip=203.0.113.9
2026-12-20 08:00:04 status=401 ip=198.51.100.7
EOF

# T07 udev image + T10 collector + T11 GPG key + T18 HTML + T20 backends
dd if=/dev/zero of=/var/tmp/sim5/udev5.img bs=1M count=12 status=none
sudo useradd -r -s /usr/sbin/nologin sim5col 2>/dev/null || true
sudo tee /usr/local/bin/sim5_collector.sh >/dev/null <<'EOF'
#!/bin/bash
trap 'echo "RELOAD" >> /var/lib/sim5col/data.log' HUP
trap 'exit 0' TERM
while true; do
    echo "PID=$$ TS=$(date -Is)" >> /var/lib/sim5col/data.log
    sleep 10 & wait $!
done
EOF
sudo chmod 0755 /usr/local/bin/sim5_collector.sh

mkdir -p /tmp/.sim5_gpg && chmod 700 /tmp/.sim5_gpg
GNUPGHOME=/tmp/.sim5_gpg gpg --batch --passphrase '' --quick-generate-key "Sim5 Repo <repo@sim5.local>" default default never >/dev/null 2>&1 || true
GNUPGHOME=/tmp/.sim5_gpg gpg --armor --export "repo@sim5.local" > /var/tmp/sim5/sim5.asc 2>/dev/null || true
rm -rf /tmp/.sim5_gpg

echo "SIM5_PODMAN_OK" > /srv/sim5_cbuild/html/index.html
sudo modprobe dummy numdummies=2

cat <<'EOF' > /srv/sim5_backends/be.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (
            f"backend={name}\npath={self.path}\n"
            f"Host={self.headers.get('Host')}\n"
            f"X-Forwarded-For={self.headers.get('X-Forwarded-For')}\n"
            f"X-Forwarded-Proto={self.headers.get('X-Forwarded-Proto')}\n"
        )
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
python3 /srv/sim5_backends/be.py u1 9001 & echo $! > /var/tmp/sim5/.b1
python3 /srv/sim5_backends/be.py u2 9002 & echo $! > /var/tmp/sim5/.b2
python3 /srv/sim5_backends/be.py u3 9003 & echo $! > /var/tmp/sim5/.b3

sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim5/.meta
echo "ubuntu-node ready."
```

### Step B — Run on `rocky-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

for p in /var/tmp/sim5/.p*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim5_shared_bind 2>/dev/null || true
sudo swapoff /swap_sim5 2>/dev/null || true
sudo rm -rf /var/tmp/sim5 /srv/{sim5_shared,sim5_git,sim5_nfs_ro,sim5_secweb}
sudo mkdir -p /var/tmp/sim5 /srv/{sim5_shared,sim5_git,sim5_nfs_ro,sim5_secweb} /etc/haproxy/certs
sudo chmod 0777 /var/tmp/sim5 /srv/sim5_git

# T06 Git repo
git init --bare -b main /srv/sim5_git/configs.git >/dev/null
git clone /srv/sim5_git/configs.git /srv/sim5_git/configs >/dev/null 2>&1
(
    cd /srv/sim5_git/configs
    git config user.name "Sim5 Admin" && git config user.email "admin@sim5.local"
    printf 'workers = 2\nssl = off\n' > nginx.conf
    git add nginx.conf && git commit -m "Initial" >/dev/null
    echo "DEPRECATED=1" > deprecated.cfg
    git add deprecated.cfg && git commit -m "Bad deprecated commit" >/dev/null
    git push -u origin main >/dev/null 2>&1

    git switch -c branch-prod >/dev/null
    printf 'workers = 8\nssl = on\n' > nginx.conf
    git add nginx.conf && git commit -m "Prod tuning" >/dev/null

    git switch main >/dev/null
    printf 'workers = 4\nssl = off\n' > nginx.conf
    git add nginx.conf && git commit -m "Temp 4 workers" >/dev/null
    git push origin main >/dev/null 2>&1
)

# T09 disk + T12 accounts + T14/T19 NFS/iSCSI + T15 web
sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
sudo parted -s -a optimal "$EXAM_D1" mklabel gpt mkpart swp1 1MiB 512MiB set 1 swap on
sudo partprobe "$EXAM_D1" && sudo udevadm settle

sudo groupadd -f sre_adm
sudo useradd -m -s /bin/bash app_ro 2>/dev/null || true
sudo useradd -m -s /bin/bash app_rw 2>/dev/null || true

echo "SIM5_NFS_RO_OK" | sudo tee /srv/sim5_nfs_ro/ro_flag.txt >/dev/null
sudo dd if=/dev/zero of=/var/tmp/sim5/iscsi5.img bs=1M count=200 status=none

echo "SIM5_SEC_OK" > /tmp/sim5_sec.html
sudo mv /tmp/sim5_sec.html /srv/sim5_secweb/index.html
sudo chmod 0755 /srv/sim5_secweb && sudo chmod 0644 /srv/sim5_secweb/index.html
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim5/.httpd.bak 2>/dev/null || true

cat <<'EOF' > /var/tmp/sim5/rk_be.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200); self.end_headers(); self.wfile.write(b"OK\n"); return
        self.send_response(200); self.end_headers(); self.wfile.write(f"RK={name}\n".encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
python3 /var/tmp/sim5/rk_be.py tun9079 9079 >/dev/null 2>&1 & echo $! > /var/tmp/sim5/.p9079
python3 /var/tmp/sim5/rk_be.py s1 9011 >/dev/null 2>&1 & echo $! > /var/tmp/sim5/.p9011
python3 /var/tmp/sim5/rk_be.py s2 9012 >/dev/null 2>&1 & echo $! > /var/tmp/sim5/.p9012

openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/sim5/ha5.key -out /var/tmp/sim5/ha5.crt \
  -subj "/CN=ha5.sim5.local" -addext "subjectAltName=DNS:ha5.sim5.local,IP:127.0.0.1" 2>/dev/null

sudo modprobe dummy numdummies=2
printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim5/.meta
echo "rocky-node ready. Start your 120-minute timer."
```

---

## Sprint Tasks (20 Tasks × 5 Points = 100 Points Total)

### T01 (`ubuntu-node` — 5 Points)
Find the top 3 largest files above `2M` inside `/var/tmp/sim5/tree/` and write `<bytes> <full_path>` sorted descending into `/var/tmp/sim5/largest3.txt`. Extract unique sorted IP addresses with `401` or `403` status from `/var/tmp/sim5/events.log` into `/var/tmp/sim5/bad_ips.txt`.

### T02 (`rocky-node` — 5 Points)
Configure `/etc/rsyslog.d/97-sim5.conf` routing `local6.notice` to `/var/log/sim5_notice.log`, restart `rsyslog`, and log `SIM5_LOG` at `local6.notice`. Create `/etc/cron.d/sim5_cron` running as `root` every 15 minutes appending `/bin/date +%F` to `/var/tmp/sim5/cron5.log`. Enable and start `sim5-check.timer` (`OnBootSec=2min`, `OnUnitActiveSec=10min`) triggering `sim5-check.service` (`/usr/bin/touch /var/tmp/sim5/check_ran`), and run `.service` once now.

### T03 (`ubuntu-node` — 5 Points)
Create group `sre_team` (`GID 3500`), provision `sre_lead` (`UID 3501`, primary `sre_team`, `/bin/bash`) receiving `/etc/skel/SRE_WELCOME` (`SRE Onboarding`), then delete `/etc/skel/SRE_WELCOME`. Set `sre_lead` aging to `min=7`, `max=90`, `warn=14`, `inactive=30`, expiry `2028-01-31`. Grant `sre_lead` passwordless `sudo` strictly for `/usr/bin/systemctl restart nginx`.

### T04 (`ubuntu-node` — 5 Points)
Partition `EXAM_D1` aligned GPT (`1G` LVM, `1G` LVM, `512M` `ext4` labeled `SIM5_DATA` with `1%` reserved space mounted persistently by `UUID` at `/mnt/sim5_data` with `noexec,nosuid,nodev,nofail`). Create VG `vg_sim5` (`PE 4M`) on Parts 1+2, RAID1 mirrored LV `lv_mirror` (`256M`, `XFS`, mounted persistently by `UUID` at `/mnt/sim5_mirror`), and write `MIRROR_OK` to `/mnt/sim5_mirror/ok.txt`.

### T05 (`ubuntu-node` + `rocky-node` — 5 Points)
Assign persistent static dual-stack IPs on `<PRIV_IF>`: `192.168.56.11/24` + `2001:db8:56::51/64` (`ubuntu-node`) and `.12/24` + `::52/64` (`rocky-node`), map `sim5-rk.local` and `sim5-ub.local` in `/etc/hosts`, configure `rocky-node` Chrony server (`allow 192.168.56.0/24`, `local stratum 10` if offline, NTP allowed in firewall), and sync `ubuntu-node` Chrony to `192.168.56.12`.

### T06 (`rocky-node` — 5 Points)
Inside `/srv/sim5_git/configs`, revert the pushed `deprecated.cfg` commit safely without rewriting pushed commits, merge `branch-prod` into `main` keeping `workers = 8` and `ssl = on`, create annotated tag `v5.0`, and push `main` and all tags to `origin`.

### T07 (`ubuntu-node` — 5 Points)
Persist `net.ipv4.ip_forward = 1` and `fs.nr_open = 1048576` in `/etc/sysctl.d/99-sim5-net.conf` and apply live. Configure `dummy` (`numdummies=2`) persistent auto-load, unconditionally block `udf` in `/etc/modprobe.d/`, and add `/etc/udev/rules.d/88-sim5.rules` matching `udev5.img` (`ATTR{size}=="24576"`) to create `/dev/sim5_udev` (attach `udev5.img` via `losetup -f` and trigger udev).

### T08 (`rocky-node` + `ubuntu-node` — 5 Points)
On `rocky-node`, harden OpenSSH (`PermitRootLogin no`, `PasswordAuthentication no`, `AllowUsers <your_user> sftp5`, chrooted SFTP `sftp5` under `/srv/sftp5/%u` with writable `drop/`). On `ubuntu-node`, define `~/.ssh/config` (`0600`) stanza `Host sim5-rk` (`IdentitiesOnly yes`) and maintain local tunnel `-L 127.0.0.1:8079:127.0.0.1:9079 sim5-rk`.

### T09 (`rocky-node` — 5 Points)
Initialize `EXAM_D1` Partition 1 as swap (`pri=80`) and create zero-filled `256M` `/swap_sim5` (`0600`, `pri=40`), persisting both in `/etc/fstab` (`swapon -a`). Persist `vm.swappiness = 5` and `vm.vfs_cache_pressure = 50` in `/etc/sysctl.d/99-sim5-vm.conf`. Add a persistent bind mount exposing `/srv/sim5_shared` at `/mnt/sim5_shared_bind`.

### T10 (`ubuntu-node` — 5 Points)
Create, enable, and start `sim5-collector.service` running `/usr/local/bin/sim5_collector.sh` (`Type=exec`, `User=sim5col`, `RuntimeDirectory=sim5col`, `StateDirectory=sim5col`, `UMask=0027`, `EnvironmentFile=-/etc/sim5col/env`, `ExecReload=/bin/kill -HUP $MAINPID`), enforcing `CPUQuota=15%`, `MemoryHigh=32M`, `MemoryMax=48M`, `TasksMax=6`, `ProtectSystem=full`, `ProtectHome=yes`, `PrivateTmp=yes`, and `NoNewPrivileges=yes`.

### T11 (`ubuntu-node` + `rocky-node` — 5 Points)
On `ubuntu-node`, install and hold `socat`, dearmor `/var/tmp/sim5/sim5.asc` into `/etc/apt/keyrings/sim5.gpg` (`0644`), and write disabled DEB822 `/etc/apt/sources.list.d/sim5.sources` (`Suites: resolute`). On `rocky-node`, install and `versionlock` `socat`, and write the package name owning `/etc/nsswitch.conf` to `/var/tmp/sim5/nss_pkg.txt`.

### T12 (`rocky-node` — 5 Points)
Configure `/srv/sim5_shared` (`3770`, `root:sre_adm`) with access and default ACLs granting `app_rw` `rwx` (`rw-` files) and `app_ro` `r-x` (`r--` files), no access to others, and create `/srv/sim5_shared/live.cfg` (`CONF=1`). Persist PAM limits for `@sre_adm` in `/etc/security/limits.d/96-sim5.conf`: `soft nproc 256`, `hard nproc 512`, `soft memlock 65536`, `hard memlock 65536`.

### T13 (`ubuntu-node` — 5 Points)
Disable `ufw`, enable persistent `/etc/nftables.conf` (`table inet filter` drop policy allowing `22,80,443,8094` + `ipv6-icmp`, `table inet nat` `REDIRECT` TCP `8080` -> `:8094` in **both** `prerouting` for remote clients and **`output` (`dstnat`)** for local `127.0.0.1` loopback tests!), persist static route `172.26.0.0/24` via `192.168.56.1` (`metric 150`), and bridge `dummy0` inside persistent `br0` (`10.251.1.11/24`, `stp: false`).

### T14 (`rocky-node` + `ubuntu-node` — 5 Points)
On `rocky-node`, export `/srv/sim5_nfs_ro` strictly to `192.168.56.11` (`ro,sync,root_squash`, firewall open). On `ubuntu-node`, mount `192.168.56.12:/srv/sim5_nfs_ro` at `/mnt/sim5_nfs` using an `autofs` direct map (`--timeout=25`).

### T15 (`rocky-node` — 5 Points)
Configure `httpd` serving `/srv/sim5_secweb` (`SIM5_SEC_OK`) on TCP `8181` persistently (SELinux `Enforcing`, `firewalld` open), and persist kernel boot argument `sim5_tag=prod` via `grubby`.

### T16 (`ubuntu-node` — 5 Points)
Inside `/etc/sim5_pki/`, generate self-signed SAN cert `internal.crt` + `internal.key` (`0600`, `CN=svc5.sim5.local`, SAN `DNS:svc5.sim5.local,IP:192.168.56.11`, 365 days), and export both into password-protected PKCS#12 `/etc/sim5_pki/internal.p12` (passphrase `Sim5Bundle!`).

### T17 (`rocky-node` — 5 Points)
Add `firewalld` rich rules allowing `8181/tcp` from `192.168.56.11` and `127.0.0.1`, create cross-zone policy `sim5-pol` (`internal` -> `external`, `ACCEPT`), configure persistent `bond0` (`active-backup`, `miimon=100`, `10.251.2.12/24`) over `dummy0`/`dummy1`, and prove failover (`Link Failure Count >= 1`).

### T18 (`ubuntu-node` — 5 Points)
Create 1G `qcow2` `/var/lib/libvirt/images/sim5.qcow2` and define persistent `libvirt` domain `sim5-guest` (`1` vCPU, `1024M`, `default` network active). Build `localhost/sim5img:1.0` using **`sudo podman build`** (rootful store!) from `/srv/sim5_cbuild/Containerfile` (`FROM docker.io/library/nginx:latest`) and deploy persistently via `/etc/containers/systemd/sim5-web.container` (`TimeoutStartSec=180`) on `8094:80` serving `SIM5_PODMAN_OK`.

### T19 (`rocky-node` + `ubuntu-node` — 5 Points)
On `rocky-node`, export `/var/tmp/sim5/iscsi5.img` via iSCSI as `iqn.2026-12.local.sim5:disk0` (ACL `iqn.2026-12.local.sim5:ub-node`, `3260/tcp` open). On `ubuntu-node`, connect (`node.startup = automatic`), format `XFS`, mount persistently by `UUID` + `_netdev,nofail` at `/mnt/sim5_iscsi`, and write `ISCSI5_OK` to `/mnt/sim5_iscsi/flag.txt`.

### T20 (`ubuntu-node` + `rocky-node` — 5 Points)
On `ubuntu-node`, configure Nginx HTTPS `443` (`/etc/sim5_pki/internal.crt` + `internal.key`, `http2 on;`) balancing `127.0.0.1:9001` (`weight=2`), `9002`, `9003` (`backup`), `/svc/` preserving prefix, `/raw/` stripping prefix, passing `X-Forwarded-Proto`. On `rocky-node`, configure HAProxy `8443` HTTPS (`/etc/haproxy/certs/sim5.pem` `0600`) + `8480` `301` redirect with `leastconn`, `httpchk`, `/stats` (`127.0.0.1:8404`), **SELinux `http_port_t` labels added persistently for `8404/tcp` and `8480/tcp`**, `haproxy_connect_any on`, targeting `9011` and `9012`.

---

## Grading Scripts

### Grader A — Run on `ubuntu-node` (55 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim5_ubuntu.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim5/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim5/.meta)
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

check 5 "T01: largest3.txt (3 lines, f_big1 top) & bad_ips.txt exact" bash -c '
    [ "$(wc -l < /var/tmp/sim5/largest3.txt)" -eq 3 ] &&
    head -n1 /var/tmp/sim5/largest3.txt | grep -q "f_big1.bin" &&
    [ "$(cat /var/tmp/sim5/bad_ips.txt)" = "$(printf "198.51.100.7\n203.0.113.9")" ]
'
check 5 "T03: sre_lead UID 3501/GID 3500, SRE_WELCOME copied+skel clean, chage, sudoers" bash -c '
    [ "$(id -u sre_lead)" = "3501" ] && [ "$(id -g sre_lead)" = "3500" ] &&
    [ -f /home/sre_lead/SRE_WELCOME ] && [ ! -e /etc/skel/SRE_WELCOME ] &&
    exp_days=$(( $(date -u -d "2028-01-31" +%s) / 86400 )) &&
    f8=$(sudo grep "^sre_lead:" /etc/shadow | cut -d: -f8) &&
    { [ "$f8" -eq "$exp_days" ] || [ "$f8" -eq "$((exp_days + 1))" ]; } &&
    sudo visudo -c &&
    sudo -l -U sre_lead | grep -q "NOPASSWD: /usr/bin/systemctl restart nginx"
'
check 5 "T04: SIM5_DATA (<=2% res) + vg_sim5 lv_mirror (raid1, XFS) UUID in fstab" bash -c '
    [ "$(blkid -s LABEL -o value "$D1P3")" = "SIM5_DATA" ] &&
    tot=$(sudo tune2fs -l "$D1P3" | awk -F: "/^Block count:/{gsub(/ /,\"\",\$2); print \$2}") &&
    res=$(sudo tune2fs -l "$D1P3" | awk -F: "/^Reserved block count:/{gsub(/ /,\"\",\$2); print \$2}") &&
    [ "$(( res * 100 / tot ))" -le 2 ] &&
    findmnt -no OPTIONS /mnt/sim5_data | grep -q "noexec" &&
    sudo lvs --noheadings -o segtype vg_sim5/lv_mirror | grep -qw "raid1" &&
    grep -qx "MIRROR_OK" /mnt/sim5_mirror/ok.txt &&
    u=$(sudo blkid -s UUID -o value /dev/vg_sim5/lv_mirror) && grep -q "UUID=$u" /etc/fstab
'
check 2 "T05_u: dual-stack ::51/64, /etc/hosts sim5-rk.local, Chrony Normal" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::51/64" &&
    getent hosts sim5-rk.local | grep -q "^192\.168\.56\.12" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal"
'
check 5 "T07: ip_forward/nr_open persisted, dummy0/1, udf blocked, /dev/sim5_udev" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    [ "$(sysctl -n fs.nr_open)" = "1048576" ] &&
    ip link show dummy0 && ! sudo modprobe udf 2>/dev/null &&
    [ -L /dev/sim5_udev ] && [ -b /dev/sim5_udev ]
'
check 2 "T08_u: tunnel 8079->9079 returns RK=tun9079" \
    bash -c 'curl -s http://127.0.0.1:8079/ | grep -qx "RK=tun9079"'
check 5 "T10: sim5-collector enabled/active, cgroups v2, ProtectSystem=full, data.log" bash -c '
    systemctl is-enabled sim5-collector.service | grep -qx "enabled" &&
    systemctl is-active sim5-collector.service | grep -qx "active" &&
    [ "$(systemctl show -p MemoryMax --value sim5-collector.service)" = "50331648" ] &&
    [ "$(systemctl show -p TasksMax --value sim5-collector.service)" = "6" ] &&
    systemctl show -p ProtectSystem --value sim5-collector.service | grep -qx "full" &&
    [ -s /var/lib/sim5col/data.log ]
'
check 2 "T11_u: socat held & DEB822 sim5.sources + 0644 keyring" bash -c '
    apt-mark showhold | grep -qx "socat" &&
    [ "$(stat -c %a /etc/apt/keyrings/sim5.gpg)" = "644" ] &&
    grep -q "Signed-By: /etc/apt/keyrings/sim5.gpg" /etc/apt/sources.list.d/sim5.sources
'
check 5 "T13: nftables enabled/active (output+prerouting 8080->8094), route 172.26.0.0/24, br0 on dummy0" bash -c '
    systemctl is-enabled nftables | grep -qx "enabled" &&
    systemctl is-active nftables | grep -qx "active" &&
    curl -s http://127.0.0.1:8080/ | grep -qx "SIM5_PODMAN_OK" &&
    ip route show 172.26.0.0/24 | grep -q "metric 150" &&
    ip -br addr show br0 | grep -q "10.251.1.11/24" &&
    ip link show master br0 | grep -q "dummy0"
'
check 3 "T14_u: autofs direct /mnt/sim5_nfs mounts SIM5_NFS_RO_OK" bash -c '
    systemctl is-enabled autofs | grep -qx "enabled" &&
    grep -qx "SIM5_NFS_RO_OK" /mnt/sim5_nfs/ro_flag.txt
'
check 5 "T16: internal.{crt,key,p12} valid and matching public keys" bash -c '
    [ "$(stat -c %a /etc/sim5_pki/internal.key)" = "600" ] &&
    openssl pkcs12 -in /etc/sim5_pki/internal.p12 -passin pass:Sim5Bundle! -noout &&
    [ "$(openssl x509 -in /etc/sim5_pki/internal.crt -pubkey -noout | openssl sha256)" = "$(openssl pkey -in /etc/sim5_pki/internal.key -pubout | openssl sha256)" ]
'
check 5 "T18: sim5-guest defined, sim5img built (sudo), sim5-web Quadlet active on 8094" bash -c '
    sudo virsh list --all | grep -qw "sim5-guest" &&
    sudo podman images | grep -q "sim5img" &&
    systemctl is-active sim5-web.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8094/ | grep -qx "SIM5_PODMAN_OK"
'
check 3 "T19_u: iSCSI /mnt/sim5_iscsi XFS by UUID + _netdev" bash -c '
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.sim5:disk0" &&
    grep -qx "ISCSI5_OK" /mnt/sim5_iscsi/flag.txt &&
    findmnt -no FSTYPE /mnt/sim5_iscsi | grep -qx "xfs" &&
    grep -q "_netdev" /etc/fstab
'
check 3 "T20_u: Nginx HTTPS /svc/ (full) vs /raw/ (stripped) with X-Forwarded-Proto=https" bash -c '
    systemctl is-enabled nginx | grep -qx "enabled" &&
    sudo nginx -t &&
    r1=$(curl -sk https://127.0.0.1/svc/ping) &&
    r2=$(curl -sk https://127.0.0.1/raw/ping) &&
    echo "$r1" | grep -qx "path=/svc/ping" &&
    echo "$r2" | grep -qx "path=/ping" &&
    echo "$r1" | grep -qx "X-Forwarded-Proto=https"
'

echo "----------------------------------------"
echo "UBUNTU-NODE SCORE: $score / 55"
EOF
chmod +x /var/tmp/verify_sim5_ubuntu.sh
/var/tmp/verify_sim5_ubuntu.sh
```

### Grader B — Run on `rocky-node` (45 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim5_rocky.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim5/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim5/.meta)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T02: rsyslog SIM5_LOG, cron.d escaped \\%, sim5-check.timer enabled + ran" bash -c '
    grep -q "SIM5_LOG" /var/log/sim5_notice.log &&
    grep -qE "\*/15\s+\*\s+\*\s+\*\s+\*\s+root\s+.*date\s+\+\\%F" /etc/cron.d/sim5_cron &&
    systemctl is-enabled sim5-check.timer | grep -qx "enabled" &&
    [ -f /var/tmp/sim5/check_ran ]
'
check 3 "T05_r: dual-stack ::52/64 and Chrony allows .56.0/24 + ntp open" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::52/64" &&
    grep -q "192.168.56.0/24" /etc/chrony.conf &&
    sudo firewall-cmd --permanent --list-services | grep -qw "ntp"
'
check 5 "T06: Git configs reverted deprecated.cfg, workers=8, v5.0 pushed" bash -c '
    cd /srv/sim5_git/configs && [ ! -e deprecated.cfg ] &&
    grep -qx "workers = 8" nginx.conf && grep -qx "ssl = on" nginx.conf &&
    [ "$(git rev-parse main)" = "$(git rev-parse origin/main)" ] &&
    git ls-remote --tags origin | grep -q "refs/tags/v5.0"
'
check 3 "T08_r: sshd hardened and sftp5 chroot valid" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T -C user=sftp5,addr=127.0.0.1 | grep -qx "forcecommand internal-sftp" &&
    [ "$(stat -c "%a %U %G" /srv/sftp5/sftp5)" = "755 root root" ]
'
check 5 "T09: swappiness=5, swap D1P1 (pri=80) + /swap_sim5 (pri=40), persistent bind mount" bash -c '
    [ "$(sysctl -n vm.swappiness)" = "5" ] &&
    [ "$(sysctl -n vm.vfs_cache_pressure)" = "50" ] &&
    swapon --show --noheadings | grep -qE "^${D1P1}\s+.*\s80$" &&
    swapon --show --noheadings | grep -qE "^/swap_sim5\s+file\s+.*\s40$" &&
    [ -f /mnt/sim5_shared_bind/live.cfg ] && grep -q "/mnt/sim5_shared_bind" /etc/fstab
'
check 3 "T11_r: socat versionlocked & nss_pkg.txt accurate" bash -c '
    rpm -q socat && dnf versionlock list | grep -q "socat" &&
    [ "$(tr -d "[:space:]" < /var/tmp/sim5/nss_pkg.txt)" = "$(rpm -qf --qf "%{NAME}" /etc/nsswitch.conf)" ]
'
check 5 "T12: /srv/sim5_shared 3770 + default ACLs, live.cfg app_rw only, limits.d" bash -c '
    [ "$(stat -c "%a %U %G" /srv/sim5_shared)" = "3770 root sre_adm" ] &&
    sudo -u app_rw test -w /srv/sim5_shared/live.cfg &&
    ! sudo -u app_ro test -w /srv/sim5_shared/live.cfg &&
    grep -rqE "@sre_adm\s+hard\s+nproc\s+512" /etc/security/limits.d/
'
check 2 "T14_r: NFS ro export with root_squash to .11 & nfs firewall open" bash -c '
    sudo exportfs -v | grep "/srv/sim5_nfs_ro" | grep -q "192.168.56.11" &&
    sudo exportfs -v | grep "/srv/sim5_nfs_ro" | grep -qE "(^|,|\()root_squash(,|\))" &&
    ! sudo exportfs -v | grep "/srv/sim5_nfs_ro" | grep -q "no_root_squash" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "nfs"
'
check 5 "T15: SELinux Enforcing, httpd 8181 serves SIM5_SEC_OK, sim5_tag=prod configured" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    systemctl is-enabled httpd | grep -qx "enabled" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8181" &&
    curl -s http://127.0.0.1:8181/ | grep -qx "SIM5_SEC_OK" &&
    sudo grubby --info=ALL | grep -q "sim5_tag=prod"
'
check 5 "T17: rich rules 8181, sim5-pol policy, bond0 failover >=1" bash -c '
    sudo firewall-cmd --permanent --list-rich-rules | grep -q "8181" &&
    sudo firewall-cmd --info-policy sim5-pol | grep -q "ACCEPT" &&
    ip -br addr show bond0 | grep -q "10.251.2.12/24" &&
    awk "/Link Failure Count:/{s+=\$NF} END{exit !(s>=1)}" /proc/net/bonding/bond0
'
check 2 "T19_r: iSCSI target open in firewalld" \
    bash -c 'sudo firewall-cmd --permanent --list-services | grep -qw "iscsi-target"'
check 2 "T20_r: HAProxy 8443 active (sim5.pem 0600, SELinux 8404/8480, haproxy_connect_any)" bash -c '
    systemctl is-enabled haproxy | grep -qx "enabled" &&
    [ "$(stat -c %a /etc/haproxy/certs/sim5.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8404" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8480" &&
    [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ] &&
    curl -sk https://127.0.0.1:8443/ | grep -qE "RK=(s1|s2)"
'

echo "----------------------------------------"
echo "ROCKY-NODE SCORE: $score / 45"
EOF
chmod +x /var/tmp/verify_sim5_rocky.sh
/var/tmp/verify_sim5_rocky.sh
```

Combined score: `UBUNTU-NODE SCORE + ROCKY-NODE SCORE = TOTAL / 100` (`>= 67` = pass).

---

## Cleanup

Roll both VMs back to your pre-exam `pre-mocks` snapshots after recording your score.