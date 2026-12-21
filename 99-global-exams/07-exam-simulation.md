# Global Exam Simulation 08: Reboot-Mandatory Persistence Audit

- Format: Full-stack persistence exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Nodes:
  - `ubuntu-node`: Ubuntu 26.04 LTS, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, one unused 5 GiB disk (`EXAM_D1`)
  - `rocky-node`: Rocky / AlmaLinux 10, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, one unused 5 GiB disk (`EXAM_D1`)
- Rules:
  - Restore your `pre-mocks` snapshots (see `99-global-exams/README.md`, ensuring `sysstat` is installed for `T05`!) before running setup.
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and CLI utilities.
  - **Mandatory reboot test:** after completing all 18 tasks, execute `sudo reboot` on **both** VMs before running the grading scripts. Every score depends on post-reboot state.

---

## Pre-Exam Setup

### Step A — Run on `ubuntu-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

sudo systemctl stop sim8-be.service 2>/dev/null || true
sudo umount /var/tmp/sim8/outer/sub /var/tmp/sim8/outer /mnt/sim8_xfs /mnt/sim8_web /mnt/sim8_iscsi /sim8_nfs/* 2>/dev/null || true
sudo lvremove -f vg_sim8 2>/dev/null || true
sudo vgremove -f vg_sim8 2>/dev/null || true
sudo rm -rf /var/tmp/sim8 /srv/{sim8_data,sim8_git,sim8_cbuild} /opt/sim8 /etc/sim8

sudo mkdir -p /var/tmp/sim8/{outer,tls} /srv/{sim8_data,sim8_git,sim8_cbuild/html} /opt/sim8
sudo chmod 0777 /var/tmp/sim8 /var/tmp/sim8/tls /srv/sim8_git /srv/sim8_cbuild

# T02 stale account + ACL target
sudo useradd -m -s /bin/bash stale_acct 2>/dev/null || true
sudo useradd -m -s /bin/bash db_ro 2>/dev/null || true
printf 'stale_acct:Stale8!\ndb_ro:DbRo8!\n' | sudo chpasswd
sudo mkdir -p /home/stale_acct/.ssh
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAISim8DummyKeyOnlyForLockTest123456789 stale@ws' | sudo tee /home/stale_acct/.ssh/authorized_keys >/dev/null
sudo chmod 700 /home/stale_acct/.ssh && sudo chmod 600 /home/stale_acct/.ssh/authorized_keys
sudo chown -R stale_acct:stale_acct /home/stale_acct/.ssh
sudo chmod 0750 /srv/sim8_data && sudo chown root:root /srv/sim8_data

# T03 Git repo
git init --bare -b main /srv/sim8_git/app.git >/dev/null
git clone /srv/sim8_git/app.git /srv/sim8_git/app >/dev/null 2>&1
(
    cd /srv/sim8_git/app
    git config user.name "Sim8" && git config user.email "sim8@local"
    echo "MAX_POOL_99" > pool.conf
    git add pool.conf && git commit -m "Introduce pool 99" >/dev/null
    echo "# default pool" > pool.conf
    git add pool.conf && git commit -m "Reset pool" >/dev/null
    echo "timeout = 10" > http.conf
    git add http.conf && git commit -m "Add http.conf" >/dev/null
    git push -u origin main >/dev/null 2>&1

    git switch -c branch-cfg >/dev/null
    echo "timeout = 30" > http.conf
    git add http.conf && git commit -m "Bump timeout to 30" >/dev/null

    git switch main >/dev/null
    echo "timeout = 15" > http.conf
    git add http.conf && git commit -m "Temp 15" >/dev/null
    echo "HOT=8" > hot.conf && git add hot.conf && git stash push -m "Hot conf" >/dev/null
)

# T05 persistent masked mounts (survives reboot!) + silent check_app
dd if=/dev/zero of=/var/tmp/sim8/outer8.img bs=1M count=50 status=none
dd if=/dev/zero of=/var/tmp/sim8/inner8.img bs=1M count=10 status=none
sudo mkfs.ext4 -q -F /var/tmp/sim8/outer8.img
sudo mkfs.ext4 -q -F /var/tmp/sim8/inner8.img
sudo mount -o loop /var/tmp/sim8/outer8.img /var/tmp/sim8/outer
sudo mkdir -p /var/tmp/sim8/outer/sub
sudo dd if=/dev/zero of=/var/tmp/sim8/outer/sub/masked.bin bs=1M count=25 status=none
sudo mount -o loop /var/tmp/sim8/inner8.img /var/tmp/sim8/outer/sub
sudo cp /etc/fstab /var/tmp/sim8/.fstab.bak
cat <<'EOF' | sudo tee -a /etc/fstab >/dev/null
/var/tmp/sim8/outer8.img  /var/tmp/sim8/outer      ext4  loop,nofail  0  0
/var/tmp/sim8/inner8.img  /var/tmp/sim8/outer/sub  ext4  loop,nofail  0  0
EOF
sudo systemctl daemon-reload

cat <<'EOF' > /opt/sim8/check_app
#!/usr/bin/env python3
import sys
try:
    with open("/etc/sim8/auth.token") as f:
        if "ALLOW=YES" in f.read():
            with open("/var/tmp/sim8/auth_ok", "w") as out:
                out.write("AUTH8_OK\n")
            sys.exit(0)
except Exception:
    pass
sys.exit(1)
EOF
sudo chmod 0755 /opt/sim8/check_app

# T12 broken mandb + GPG key
sudo find /var/cache/man -name 'index.db*' -delete 2>/dev/null || true
mkdir -p /tmp/.sim8_gpg && chmod 700 /tmp/.sim8_gpg
GNUPGHOME=/tmp/.sim8_gpg gpg --batch --passphrase '' --quick-generate-key "Sim8 Repo <r@sim8.local>" default default never >/dev/null 2>&1 || true
GNUPGHOME=/tmp/.sim8_gpg gpg --armor --export "r@sim8.local" > /var/tmp/sim8/sim8.asc 2>/dev/null || true
rm -rf /tmp/.sim8_gpg

# T14 Containerfile fixtures + T18 persistent backend service + TLS cert
echo "SIM8_CONT_OK" > /srv/sim8_cbuild/html/index.html
echo "JUNK" > /srv/sim8_cbuild/temp.bak
cat <<'EOF' > /var/tmp/sim8/be.py
#!/usr/bin/env python3
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
def serve(name, port):
    class H(BaseHTTPRequestHandler):
        def do_GET(self):
            self.send_response(200); self.end_headers()
            self.wfile.write(f"BE={name}\nPATH={self.path}\nXFP={self.headers.get('X-Forwarded-Proto')}\n".encode())
        def log_message(self, *a): pass
    ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
for n, p in [("n1", 9001), ("n2", 9002), ("n3", 9003)]:
    threading.Thread(target=serve, args=(n, p), daemon=True).start()
threading.Event().wait()
EOF
sudo tee /etc/systemd/system/sim8-be.service >/dev/null <<'EOF'
[Unit]
Description=Sim8 Persistent Test Backends
After=network.target
[Service]
Type=simple
ExecStart=/usr/bin/python3 /var/tmp/sim8/be.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now sim8-be.service

openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/sim8/tls/ub8.key -out /var/tmp/sim8/tls/ub8.crt \
  -subj "/CN=ub8.sim8.local" -addext "subjectAltName=DNS:ub8.sim8.local,IP:127.0.0.1" 2>/dev/null
sudo chmod 0600 /var/tmp/sim8/tls/ub8.key

sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim8/.meta
echo "ubuntu-node ready."
```

### Step B — Run on `rocky-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

sudo systemctl stop sim8-rk-be.service 2>/dev/null || true
sudo umount /mnt/sim8_ram 2>/dev/null || true
sudo swapoff /swap_sim8 2>/dev/null || true
sudo rm -rf /var/tmp/sim8 /etc/sim8_pki /srv/{sim8_nfs,sim8_web}

sudo mkdir -p /var/tmp/sim8/tls /etc/sim8_pki /srv/{sim8_nfs,sim8_web} /etc/haproxy/certs
sudo chmod 0777 /var/tmp/sim8 /var/tmp/sim8/tls /etc/sim8_pki

sudo useradd -r -s /sbin/nologin sim8svc 2>/dev/null || true
sudo tee /usr/local/bin/sim8_svc.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do date -Is >> /var/lib/sim8/run.log; sleep 10; done
EOF
sudo chmod 0755 /usr/local/bin/sim8_svc.sh
command -v restorecon >/dev/null && sudo restorecon -v /usr/local/bin/sim8_svc.sh >/dev/null 2>&1 || true

(
    cd /etc/sim8_pki
    sudo openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca8.key 2>/dev/null
    sudo openssl req -x509 -new -key ca8.key -days 3650 -out ca8.crt -subj "/CN=Sim8 Root CA" \
      -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" 2>/dev/null
    sudo chmod 0600 ca8.key
)

sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
sudo parted -s -a optimal "$EXAM_D1" mklabel gpt mkpart swp8 1MiB 512MiB set 1 swap on
sudo partprobe "$EXAM_D1" && sudo udevadm settle
echo "LOCKED_SIM8" | sudo tee /var/tmp/sim8/immutable.cfg >/dev/null

echo "SIM8_NFS_OK" | sudo tee /srv/sim8_nfs/ok.txt >/dev/null
sudo dd if=/dev/zero of=/var/tmp/sim8/iscsi8.img bs=1M count=200 status=none
sudo useradd -m -s /bin/bash no_cron8 2>/dev/null || true

echo "SIM8_WEB_OK" > /tmp/sim8_w.html
sudo mv /tmp/sim8_w.html /srv/sim8_web/index.html
sudo chmod 0755 /srv/sim8_web && sudo chmod 0644 /srv/sim8_web/index.html
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim8/.httpd.bak 2>/dev/null || true

cat <<'EOF' > /var/tmp/sim8/ha8_be.py
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200); self.end_headers()
        self.wfile.write(f"HA8_OK XFF={self.headers.get('X-Forwarded-For')}\n".encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", 9011), H).serve_forever()
EOF
sudo tee /etc/systemd/system/sim8-rk-be.service >/dev/null <<'EOF'
[Unit]
Description=Sim8 Rocky Persistent Backend
After=network.target
[Service]
Type=simple
ExecStart=/usr/bin/python3 /var/tmp/sim8/ha8_be.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now sim8-rk-be.service

openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/sim8/tls/ha8.key -out /var/tmp/sim8/tls/ha8.crt \
  -subj "/CN=ha8.sim8.local" -addext "subjectAltName=DNS:ha8.sim8.local,IP:127.0.0.1" 2>/dev/null

printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim8/.meta
echo "rocky-node ready. Start your 120-minute timer."
```

---

## Tasks (18 Tasks — 100 Points Total)

### T01 (`rocky-node` — 5 Points)
Create group `dbgrp` (`GID 3800`) and user `db_admin` (`UID 3800`, primary group `dbgrp`, `/bin/bash`, home created), expiry `2028-03-31`, password `DbAdm!28` forced to change on next login. Grant `db_admin` passwordless `NOEXEC:` `sudo` strictly for `/usr/bin/less /var/log/messages` and `/usr/bin/systemctl reload chronyd ""`.

### T02 (`ubuntu-node` — 5 Points)
Completely shut down all interactive logins for `stale_acct` (locked password, expired `1970-01-02`, `nologin`, cleared `authorized_keys`). Grant `db_ro` access and default ACLs (`r-x` dir, `r--` files) on `/srv/sim8_data`, and create `/srv/sim8_data/test.dat`. Set static `SIM8_ENV=active` in `/etc/environment`.

### T03 (`ubuntu-node` — 5 Points)
Inside `/srv/sim8_git/app`, find the 40-character SHA introducing `MAX_POOL_99` and save it to `/var/tmp/sim8/pool_sha.txt`, apply the stashed `hot.conf`, merge `branch-cfg` into `main` keeping `timeout = 30`, commit cleanly, create annotated tag `v8.0`, and push `main` and all tags to `origin`.

### T04 (`rocky-node` — 5 Points)
1. Create, enable, and start `sim8-job.service` (`Type=oneshot`, `RemainAfterExit=yes`) executing two sequential commands writing `STEP1` then `STEP2` into `/var/tmp/sim8/job8.log`.
2. Create, enable, and start `sim8-svc.service` (`Type=exec`, `User=sim8svc`, `StateDirectory=sim8`, `WorkingDirectory=/var/lib/sim8`, `ExecStart=/usr/local/bin/sim8_svc.sh`, `Nice=-8`, `LimitNOFILE=4096`, `CPUQuota=25%`, `MemoryMax=80M`, `MemorySwapMax=0`, `ProtectSystem=strict`, `ReadWritePaths=/var/lib/sim8`).

### T05 (`ubuntu-node` — 5 Points)
Uncover and delete the hidden 25 MiB `masked.bin` beneath `/var/tmp/sim8/outer/sub` without unmounting `inner8.img` (cleaning any temporary bind mount afterward). Diagnose `/opt/sim8/check_app` and fix its missing dependency so it exits `0` writing `AUTH8_OK` to `/var/tmp/sim8/auth_ok`. Save `/var/tmp/sim8/sys_audit.txt` (`key=value`): `sysstat_history_days=<value>` and `mem_available_mib=<integer_from_free_-m>`.

### T06 (`rocky-node` — 5 Points)
Generate `api8.key` (`0600`) and CSR (`CN=api8.sim8.local`, SAN `DNS:api8.sim8.local,IP:192.168.56.12,IP:127.0.0.1`), sign `/etc/sim8_pki/api8.crt` using `ca8.crt`/`ca8.key` (`CA:FALSE`, `serverAuth`, 365 days), convert `api8.crt` to binary DER `/etc/sim8_pki/api8.der`, and install `ca8.crt` into the OS trust store so `api8.crt` validates without `-CAfile`.

### T07 (`ubuntu-node` — 7 Points)
Partition `EXAM_D1` aligned GPT (`1G` LVM, `1G` LVM, `512M` `XFS` labeled `SIM8_XFS` mounted persistently by `UUID` at `/mnt/sim8_xfs`). Create VG `vg_sim8` (`PE 16M`) on Part 1, LV `lv_web8` (`512M`, `XFS`, mounted persistently by `UUID` at `/mnt/sim8_web` with `WEB8_OK` in `ok.txt`), extend `vg_sim8` onto Part 2, grow `lv_web8` online to `1024M`, then live-migrate `lv_web8` off Part 1 onto Part 2 removing Part 1 cleanly.

### T08 (`rocky-node` — 6 Points)
Format `EXAM_D1` Partition 1 as swap (`pri=75`) and create zero-filled `256M` `/swap_sim8` (`0600`, `pri=25`), both persisted in `/etc/fstab`. Apply immutable attribute (`+i`) to `/var/tmp/sim8/immutable.cfg`. Mount a persistent `tmpfs` at `/mnt/sim8_ram` (`size=64M,mode=1777,noexec,nosuid,nodev`).

### T09 (`rocky-node` [3 pts] + `ubuntu-node` [4 pts] — 7 Points)
On `rocky-node`, persistently export `/srv/sim8_nfs` (`rw,sync,no_subtree_check,root_squash` strictly to `192.168.56.11`, NFSv4 enabled + firewall open) and export `iscsi8.img` as persistent target `iqn.2026-12.local.sim8:vol0` (ACL `iqn.2026-12.local.sim8:ub8`, firewall open). On `ubuntu-node`, configure persistent `autofs` indirect map `/sim8_nfs` (`data -fstype=nfs,rw 192.168.56.12:/srv/sim8_nfs`, `--timeout=20 --ghost`), connect iSCSI (`node.startup = automatic`, `open-iscsi` enabled), format `ext4`, mount persistently by `UUID` + `_netdev,nofail` at `/mnt/sim8_iscsi` with `I8_OK` in `ok.txt`, and run a 32 MiB `oflag=direct` test cleaning up the temp file.

### T10 (`ubuntu-node` — 5 Points)
Persist `net.ipv4.ip_forward = 1` and `vm.swappiness = 10` in `/etc/sysctl.d/99-sim8.conf`, configure persistent `dummy` (`numdummies=2`), and block kernel module `cramfs` unconditionally in `/etc/modprobe.d/`.

### T11 (`rocky-node` — 5 Points)
Configure `/etc/cron.allow` permitting `root` and `db_admin` while blocking `no_cron8`. Queue an `at` job touching `/var/tmp/sim8/at8_ok` (`now + 60 minutes`). Enable and start `sim8-rep.timer` (`OnCalendar=*:0/30`, `Persistent=true`) triggering `sim8-rep.service` writing `REP8_OK` to `/var/tmp/sim8/rep8.txt`, and run `.service` once. Configure `/etc/rsyslog.d/98-sim8.conf` routing `local1.warning` to `/var/log/sim8_warn.log`, restart `rsyslog`, and log `SIM8_W` at `local1.warn`.

### T12 (`ubuntu-node` [2 pts] + `rocky-node` [3 pts] — 5 Points)
On `ubuntu-node`, rebuild `mandb`, dearmor `/var/tmp/sim8/sim8.asc` into `/etc/apt/keyrings/sim8.gpg` (`0644`), and write disabled DEB822 `/etc/apt/sources.list.d/sim8.sources` (`Suites: resolute`). On `rocky-node`, save `rpm -qc openssh-server` into `/var/tmp/sim8/sshd_cfg_list.txt`, install and `versionlock` `tree`, and verify `dnf makecache` succeeds.

### T13 (`rocky-node` — 5 Points)
Serve `/srv/sim8_web` (`SIM8_WEB_OK`) via `httpd` on TCP `8585` persistently (enabled, SELinux `Enforcing`, `firewalld` open), and persist kernel boot argument `sim8_mark=1` via `grubby`.

### T14 (`ubuntu-node` — 5 Points)
Create 1G `qcow2` `/var/lib/libvirt/images/sim8.qcow2`, define persistent `libvirt` domain `sim8-vm` (`1` vCPU, `1024M`, `default` network active and autostarted), build `localhost/sim8web:1.0` using **`sudo podman build`** (rootful store!) from `/srv/sim8_cbuild/Containerfile` (excluding `*.bak` via `.containerignore`), and deploy persistently via Quadlet `/etc/containers/systemd/sim8-web.container` (`TimeoutStartSec=180`) on `8098:80` serving `SIM8_CONT_OK`.

### T15 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
Configure persistent static dual-stack IPs on `<PRIV_IF>`: `192.168.56.11/24` + `2001:db8:56::81/64` (`ubuntu-node`) and `.12/24` + `::82/64` (`rocky-node`), map `sim8-rk.local` and `sim8-ub.local` in `/etc/hosts`, configure `rocky-node` Chrony server (`allow 192.168.56.0/24`, `local stratum 10` if offline, NTP allowed in firewall), and sync `ubuntu-node` Chrony to `192.168.56.12`.

### T16 (`rocky-node` [3 pts] + `ubuntu-node` [3 pts] — 6 Points)
On `rocky-node`, harden OpenSSH persistently (`PermitRootLogin no`, `PasswordAuthentication no`, `GatewayPorts yes`, `Banner /etc/issue.net`), and configure chrooted SFTP-only `sftp8` (group `sftp8g`, `nologin`, `/srv/sftp8/%u`, writable `upload/`). On `ubuntu-node`, configure Ed25519 key auth and `~/.ssh/config` (`0600`) stanza `Host sim8-rk` (`IdentitiesOnly yes`) so `ssh sim8-rk hostname` works cleanly without a password prompt.

### T17 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
On `ubuntu-node`, disable `ufw`, enable persistent `/etc/nftables.conf` (`table inet filter` drop policy allowing `22,80,443,8098` + `ipv6-icmp`, `table inet nat`), persist static route `172.28.0.0/24` via `192.168.56.1` (`metric 180`), and configure persistent `bond0` (`active-backup`, `mii-monitor-interval: 100`, `up-delay: 200`, `10.254.1.11/24`) over `dummy0`/`dummy1` (loading `dummy` persistently!). On `rocky-node`, create custom `firewalld` service `/etc/firewalld/services/sim8-app.xml` (`8585/tcp`), cross-zone policy `sim8-pol` (`internal` -> `external`, `ACCEPT`), **persist kernel module `dummy` (`numdummies=2`) via `/etc/modules-load.d/` + `/etc/modprobe.d/`** so `dummy0`/`dummy1` survive the mandatory reboot, and configure persistent stacked `NIC` -> `bond0` (no IP) -> `br0` (`10.254.2.12/24`, `bridge.stp no`) over `dummy0`/`dummy1`.

### T18 (`ubuntu-node` [4 pts] + `rocky-node` [3 pts] — 7 Points)
On `ubuntu-node`, configure Nginx persistently (`enabled`, HTTP `80` -> `301` HTTPS, HTTPS `443` with HTTP/2 using `ub8.crt`/`ub8.key`), `upstream sim8_pool` (`least_conn;`, `9001`, `9002`, `9003 backup`), `/api/` intact vs `/strip/` stripped, passing `X-Forwarded-Proto`. On `rocky-node`, configure HAProxy persistently (`enabled`, `/etc/haproxy/certs/sim8.pem` `0600`, `8480` -> `301`, `8443` HTTPS, `option forwardfor`, `mode tcp` `9443` -> `127.0.0.1:9011`, **SELinux `http_port_t` labels added persistently for `8480/tcp` and `9443/tcp`**, `haproxy_connect_any` enabled persistently).

---

**Mandatory check step:** Execute `sudo reboot` on both `ubuntu-node` and `rocky-node`, wait for both VMs to finish booting, log back in, and **only then** run the grading scripts below.

---

## Grading Scripts (Run Only After Rebooting Both VMs)

### Grader A — Run on `ubuntu-node` (51 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim8_ubuntu.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim8/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim8/.meta)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)
D1P3=$(part_dev "$EXAM_D1" 3)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T02: stale_acct locked, db_ro ACL on /srv/sim8_data, /etc/environment SIM8_ENV=active" bash -c '
    sh=$(sudo grep "^stale_acct:" /etc/shadow) &&
    echo "$sh" | cut -d: -f2 | grep -q "^!" &&
    getent passwd stale_acct | cut -d: -f7 | grep -qE "/nologin$" &&
    [ ! -s /home/stale_acct/.ssh/authorized_keys ] &&
    sudo -u db_ro test -r /srv/sim8_data/test.dat &&
    ! sudo -u db_ro test -w /srv/sim8_data/test.dat &&
    grep -qE "^SIM8_ENV=\"?active\"?$" /etc/environment
'
check 5 "T03: Git pool_sha.txt valid, hot.conf applied, timeout=30, v8.0 pushed" bash -c '
    cd /srv/sim8_git/app &&
    sha=$(tr -d "[:space:]" < /var/tmp/sim8/pool_sha.txt) &&
    git show "$sha" | grep -q "MAX_POOL_99" &&
    grep -qx "HOT=8" hot.conf && grep -qx "timeout = 30" http.conf &&
    [ "$(git cat-file -t refs/tags/v8.0)" = "tag" ] &&
    git ls-remote --tags origin | grep -q "refs/tags/v8.0"
'
check 5 "T05: outer/sub <15M, check_app AUTH8_OK, sys_audit.txt valid" bash -c '
    mountpoint -q /var/tmp/sim8/outer/sub &&
    [ "$(df -Pm /var/tmp/sim8/outer | awk "NR==2{print \$3}")" -lt 15 ] &&
    grep -qx "AUTH8_OK" /var/tmp/sim8/auth_ok &&
    grep -qE "^sysstat_history_days=[0-9]+" /var/tmp/sim8/sys_audit.txt &&
    grep -qE "^mem_available_mib=[0-9]+" /var/tmp/sim8/sys_audit.txt
'
check 7 "T07: SIM8_XFS + lv_web8 grown >=900M & migrated off D1P1 after reboot" bash -c '
    [ "$(blkid -s LABEL -o value "$D1P3")" = "SIM8_XFS" ] &&
    findmnt -no FSTYPE /mnt/sim8_xfs | grep -qx "xfs" &&
    [ "$(df -Pm /mnt/sim8_web | awk "NR==2{print \$2}")" -ge 900 ] &&
    grep -qx "WEB8_OK" /mnt/sim8_web/ok.txt &&
    ! sudo pvs --noheadings -o pv_name | awk "{print \$1}" | grep -qx "$D1P1"
'
check 4 "T09_u: autofs /sim8_nfs/data & iSCSI /mnt/sim8_iscsi auto-connected after reboot" bash -c '
    grep -qx "SIM8_NFS_OK" /sim8_nfs/data/ok.txt &&
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.sim8:vol0" &&
    grep -qx "I8_OK" /mnt/sim8_iscsi/ok.txt &&
    grep -q "_netdev" /etc/fstab
'
check 5 "T10: ip_forward=1, swappiness=10, dummy0/1 persistent, cramfs blocked after reboot" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    [ "$(sysctl -n vm.swappiness)" = "10" ] &&
    ip link show dummy0 && ip link show dummy1 &&
    ! sudo modprobe cramfs 2>/dev/null
'
check 2 "T12_u: mandb intact & DEB822 sim8.sources + 0644 keyring" bash -c '
    man -k crontab &&
    [ "$(stat -c %a /etc/apt/keyrings/sim8.gpg)" = "644" ] &&
    grep -q "Signed-By: /etc/apt/keyrings/sim8.gpg" /etc/apt/sources.list.d/sim8.sources
'
check 5 "T14: sim8-vm defined, default net up, sim8web built (sudo, no .bak), Quadlet 8098 live" bash -c '
    sudo virsh list --all | grep -qw "sim8-vm" &&
    sudo virsh net-list | grep -qw "default" &&
    sudo podman images | grep -q "sim8web" &&
    systemctl is-active sim8-web.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8098/ | grep -qx "SIM8_CONT_OK" &&
    ! sudo podman exec sim8-web ls /usr/share/nginx/html/temp.bak 2>/dev/null
'
check 3 "T15_u: dual-stack ::81/64, sim8-rk.local, Chrony synced Normal after reboot" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::81/64" &&
    getent hosts sim8-rk.local | grep -q "^192\.168\.56\.12" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal"
'
check 3 "T16_u: ~/.ssh/config sim8-rk key auth succeeds passwordlessly" bash -c '
    [ "$(stat -c %a ~/.ssh/config)" = "600" ] &&
    grep -q "IdentitiesOnly yes" ~/.ssh/config &&
    ssh -o BatchMode=yes sim8-rk hostname >/dev/null
'
check 3 "T17_u: nftables active, route 172.28.0.0/24 metric 180, bond0 active after reboot" bash -c '
    systemctl is-active nftables | grep -qx "active" &&
    ip route show 172.28.0.0/24 | grep -q "metric 180" &&
    ip -br addr show bond0 | grep -q "10.254.1.11/24" &&
    grep -q "active-backup" /proc/net/bonding/bond0
'
check 4 "T18_u: Nginx HTTPS least_conn, /api/ vs /strip/, 80->301, XFP=https after reboot" bash -c '
    systemctl is-active nginx | grep -qx "active" &&
    grep -rq "least_conn" /etc/nginx/ &&
    curl -Ik http://127.0.0.1/x 2>/dev/null | grep -qi "301" &&
    r1=$(curl -sk https://127.0.0.1/api/z) &&
    r2=$(curl -sk https://127.0.0.1/strip/z) &&
    echo "$r1" | grep -qx "PATH=/api/z" &&
    echo "$r2" | grep -qx "PATH=/z" &&
    echo "$r1" | grep -qx "XFP=https"
'

echo "----------------------------------------"
echo "UBUNTU-NODE SCORE: $score / 51"
EOF
chmod +x /var/tmp/verify_sim8_ubuntu.sh
/var/tmp/verify_sim8_ubuntu.sh
```

### Grader B — Run on `rocky-node` (49 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim8_rocky.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim8/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim8/.meta)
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

check 5 "T01: db_admin UID/GID 3800, expiry 2028-03-31, lastchg=0, NOEXEC sudoers" bash -c '
    [ "$(id -u db_admin)" = "3800" ] && [ "$(id -g db_admin)" = "3800" ] &&
    [ "$(sudo grep "^db_admin:" /etc/shadow | cut -d: -f3)" = "0" ] &&
    exp_days=$(( $(date -u -d "2028-03-31" +%s) / 86400 )) &&
    f8=$(sudo grep "^db_admin:" /etc/shadow | cut -d: -f8) &&
    { [ "$f8" -eq "$exp_days" ] || [ "$f8" -eq "$((exp_days + 1))" ]; } &&
    sudo visudo -c &&
    sudo -l -U db_admin | grep -q "NOEXEC:"
'
check 5 "T04: sim8-job (STEP1+STEP2) & sim8-svc (Nice=-8, NOFILE=4096, ProtectSystem=strict) after reboot" bash -c '
    systemctl is-active sim8-job.service | grep -qx "active" &&
    grep -qx "STEP1" /var/tmp/sim8/job8.log && grep -qx "STEP2" /var/tmp/sim8/job8.log &&
    systemctl is-active sim8-svc.service | grep -qx "active" &&
    pid=$(systemctl show -p MainPID --value sim8-svc.service) &&
    [ "$(ps -p "$pid" -o ni= | tr -d " ")" = "-8" ] &&
    [ "$(systemctl show -p MemoryMax --value sim8-svc.service)" = "83886080" ] &&
    grep -qE "Max open files\s+4096\s+4096" "/proc/$pid/limits" &&
    systemctl show -p ProtectSystem --value sim8-svc.service | grep -qx "strict"
'
check 5 "T06: api8.crt SAN trusted (no -CAfile) & api8.der valid DER" bash -c '
    openssl verify -verify_hostname api8.sim8.local -verify_ip 192.168.56.12 /etc/sim8_pki/api8.crt &&
    openssl x509 -in /etc/sim8_pki/api8.der -inform DER -noout
'
check 6 "T08: swap D1P1 (75) + /swap_sim8 (25), immutable.cfg +i, tmpfs /mnt/sim8_ram after reboot" bash -c '
    swapon --show --noheadings | grep -qE "^${D1P1}\s+.*\s75$" &&
    swapon --show --noheadings | grep -qE "^/swap_sim8\s+file\s+.*\s25$" &&
    lsattr /var/tmp/sim8/immutable.cfg | awk "{print \$1}" | grep -q "i" &&
    findmnt -no FSTYPE /mnt/sim8_ram | grep -qx "tmpfs"
'
check 3 "T09_r: NFS export & iSCSI target active & open after reboot" bash -c '
    sudo exportfs -v | grep "/srv/sim8_nfs" | grep -q "192.168.56.11" &&
    sudo firewall-cmd --list-services | grep -qw "nfs" &&
    sudo firewall-cmd --list-services | grep -qw "iscsi-target"
'
check 5 "T11: cron.allow blocks no_cron8, at queued, sim8-rep.timer enabled, rsyslog SIM8_W" bash -c '
    [ -f /etc/cron.allow ] && ! sudo -u no_cron8 crontab -l 2>/dev/null &&
    [ "$(atq | wc -l)" -ge 1 ] &&
    systemctl is-enabled sim8-rep.timer | grep -qx "enabled" &&
    grep -qx "REP8_OK" /var/tmp/sim8/rep8.txt &&
    grep -q "SIM8_W" /var/log/sim8_warn.log
'
check 3 "T12_r: sshd_cfg_list.txt, tree versionlocked, dnf makecache clean" bash -c '
    grep -q "/etc/ssh/sshd_config" /var/tmp/sim8/sshd_cfg_list.txt &&
    rpm -q tree && dnf versionlock list | grep -q "tree" && sudo dnf makecache -q
'
check 5 "T13: SELinux Enforcing httpd 8585 serves SIM8_WEB_OK & sim8_mark=1 in /proc/cmdline after reboot" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8585" &&
    curl -s http://127.0.0.1:8585/ | grep -qx "SIM8_WEB_OK" &&
    grep -qw "sim8_mark=1" /proc/cmdline
'
check 3 "T15_r: dual-stack ::82/64, Chrony allows .56.0/24 & ntp open after reboot" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::82/64" &&
    grep -q "192.168.56.0/24" /etc/chrony.conf &&
    sudo firewall-cmd --list-services | grep -qw "ntp"
'
check 3 "T16_r: sshd hardened (GatewayPorts yes, Banner) & sftp8 chroot valid after reboot" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T | grep -qx "gatewayports yes" &&
    sudo sshd -T -C user=sftp8,addr=127.0.0.1 | grep -qx "forcecommand internal-sftp" &&
    [ "$(stat -c "%a %U %G" /srv/sftp8/sftp8)" = "755 root root" ]
'
check 3 "T17_r: sim8-app.xml, sim8-pol, dummy persisted & stacked bond0->br0 (10.254.2.12/24) after reboot" bash -c '
    [ -f /etc/firewalld/services/sim8-app.xml ] &&
    sudo firewall-cmd --info-policy sim8-pol | grep -q "ACCEPT" &&
    ip link show dummy0 && ip link show dummy1 &&
    ip -br addr show br0 | grep -q "10.254.2.12/24" &&
    ! ip -4 addr show bond0 | grep -q "inet " &&
    ip link show master br0 | grep -q "bond0"
'
check 3 "T18_r: HAProxy 8443 (0600 PEM, XFF), SELinux 8480/9443, 8480->301, mode tcp 9443 after reboot" bash -c '
    systemctl is-active haproxy | grep -qx "active" &&
    [ "$(stat -c %a /etc/haproxy/certs/sim8.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8480" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "9443" &&
    [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ] &&
    curl -sk https://127.0.0.1:8443/ | grep -q "HA8_OK XFF=" &&
    curl -Ik http://127.0.0.1:8480/ 2>/dev/null | grep -qi "301" &&
    curl -s http://127.0.0.1:9443/ | grep -q "HA8_OK"
'

echo "----------------------------------------"
echo "ROCKY-NODE SCORE: $score / 49"
EOF
chmod +x /var/tmp/verify_sim8_rocky.sh
/var/tmp/verify_sim8_rocky.sh
```

Combined score: `UBUNTU-NODE SCORE + ROCKY-NODE SCORE = TOTAL / 100` (`>= 67` = pass).

---

## Cleanup

Roll both VMs back to your pre-exam `pre-mocks` snapshots after recording your score.