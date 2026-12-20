# Global Exam Simulation 07: Security, PKI, Identity, and Network Edge

- Format: Performance-based exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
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

for p in /var/tmp/sim7/.b*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim7_logs /mnt/sim7_data /mnt/sim7_snap /mnt/sim7_nfs /mnt/sim7_iscsi 2>/dev/null || true
sudo lvremove -f vg_sim7 2>/dev/null || true
sudo vgremove -f vg_sim7 2>/dev/null || true
sudo rm -rf /var/tmp/sim7 /srv/{sim7_drop,sim7_quad,sim7_be} /etc/sim7_pki

sudo mkdir -p /var/tmp/sim7 /srv/{sim7_drop,sim7_quad,sim7_be} /etc/sim7_pki
sudo chmod 0777 /var/tmp/sim7 /etc/sim7_pki

cat <<'EOF' > /var/tmp/sim7/roles.txt
alice Platform
bob Security
carol Platform
dave Network
EOF
cat <<'EOF' > /var/tmp/sim7/events.csv
alice::ok:200
bob::warn:401
carol:x:ok:200
dave::err:500
alice:x:err:502
EOF

echo '*/10 * * * * /bin/date +%F >> /var/tmp/sim7/cron7.log' | sudo tee /etc/cron.d/sim7_job >/dev/null

sudo groupadd -f webops
sudo useradd -m -s /bin/bash -G webops webop1 2>/dev/null || true
sudo useradd -m -s /bin/bash webop_ro 2>/dev/null || true

sudo useradd -r -s /usr/sbin/nologin sim7svc 2>/dev/null || true
sudo tee /usr/local/bin/sim7_daemon.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do
    echo "SIM7_BEAT $(date -Is)"
    sleep 10
done
EOF
sudo chmod 0755 /usr/local/bin/sim7_daemon.sh

echo "SIM7_QUAD_OK" > /srv/sim7_quad/index.html
openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /etc/sim7_pki/sim7_self.key -out /etc/sim7_pki/sim7_self.crt \
  -subj "/CN=ub7.sim7.local" -addext "subjectAltName=DNS:ub7.sim7.local,IP:127.0.0.1" 2>/dev/null
sudo chmod 0600 /etc/sim7_pki/sim7_self.key

cat <<'EOF' > /srv/sim7_be/be.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (
            f"be={name}\npath={self.path}\nHost={self.headers.get('Host')}\n"
            f"X-Real-IP={self.headers.get('X-Real-IP')}\n"
            f"X-Forwarded-For={self.headers.get('X-Forwarded-For')}\n"
            f"X-Forwarded-Proto={self.headers.get('X-Forwarded-Proto')}\n"
        )
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
python3 /srv/sim7_be/be.py b1 9001 & echo $! > /var/tmp/sim7/.b1
python3 /srv/sim7_be/be.py b2 9002 & echo $! > /var/tmp/sim7/.b2

sudo modprobe dummy numdummies=1
sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim7/.meta
echo "ubuntu-node ready."
```

### Step B — Run on `rocky-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

for p in /var/tmp/sim7/.p*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim7_tmp /mnt/sim7_bind 2>/dev/null || true
sudo swapoff /swap_sim7 2>/dev/null || true
sudo rm -rf /var/tmp/sim7 /srv/{sim7_git,sim7_drop_src,sim7_nfs,sim7_web} /etc/sim7_pki

sudo mkdir -p /var/tmp/sim7/repo7 /srv/{sim7_git,sim7_drop_src,sim7_nfs,sim7_web/uploads} /etc/sim7_pki /etc/haproxy/certs
sudo chmod 0777 /var/tmp/sim7 /srv/sim7_git /etc/sim7_pki

git init --bare -b main /srv/sim7_git/net.git >/dev/null
git clone /srv/sim7_git/net.git /srv/sim7_git/net >/dev/null 2>&1
(
    cd /srv/sim7_git/net
    git config user.name "Sim7" && git config user.email "sim7@local"
    echo "policy = accept" > old_fw.conf
    echo "TOKEN=secret7" > token.secret
    git add old_fw.conf token.secret && git commit -m "Base" >/dev/null
    git push -u origin main >/dev/null 2>&1
    git switch -c feat-fw >/dev/null
    echo "policy = drop" > old_fw.conf
    git add old_fw.conf && git commit -m "Enforce drop" >/dev/null
    git switch main >/dev/null
    echo "policy = reject" > old_fw.conf
    git add old_fw.conf && git commit -m "Temp reject" >/dev/null
)

echo "BIND7_OK" | sudo tee /srv/sim7_drop_src/item.txt >/dev/null
sudo chmod 0777 /srv/sim7_nfs
echo "NFS7_OK" | sudo tee /srv/sim7_nfs/hello.txt >/dev/null
sudo dd if=/dev/zero of=/var/tmp/sim7/iscsi7.img bs=1M count=200 status=none
dd if=/dev/zero of=/var/tmp/sim7/udev7.img bs=1M count=10 status=none

echo "SIM7_WEB_OK" > /tmp/sim7_w.html
sudo mv /tmp/sim7_w.html /srv/sim7_web/index.html
sudo chmod 0755 /srv/sim7_web /srv/sim7_web/uploads && sudo chmod 0644 /srv/sim7_web/index.html
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim7/.httpd.bak 2>/dev/null || true

cat <<'EOF' > /var/tmp/sim7/rk_be.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200); self.end_headers(); self.wfile.write(b"OK\n"); return
        self.send_response(200); self.end_headers()
        self.wfile.write(f"RK_BE={name} PATH={self.path} XFF={self.headers.get('X-Forwarded-For')}\n".encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
python3 /var/tmp/sim7/rk_be.py t9071 9071 >/dev/null 2>&1 & echo $! > /var/tmp/sim7/.p9071
python3 /var/tmp/sim7/rk_be.py main 9011 >/dev/null 2>&1 & echo $! > /var/tmp/sim7/.p9011
python3 /var/tmp/sim7/rk_be.py api  9012 >/dev/null 2>&1 & echo $! > /var/tmp/sim7/.p9012

sudo modprobe dummy numdummies=2
sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim7/.meta
echo "rocky-node ready. Start your 120-minute timer."
```

---

## Tasks (18 Tasks — 100 Points Total)

### T01 (`rocky-node` — 5 Points)
Create group `sec_team` (`GID 3700`) and user `sec_auditor` (`UID 3700`, primary group `sec_team`, `/bin/bash`, home `/srv/users/sec_auditor` created). Set password `SecAud!27`, aging `min=10`, `max=90`, `warn=14`, `inactive=7`, expiry `2028-06-30`, and force password reset on next login. Grant `sec_auditor` passwordless `sudo` strictly for `/usr/sbin/ausearch` with **no arguments allowed** (`""`).

### T02 (`rocky-node` — 5 Points)
Persist `net.ipv4.ip_forward = 1` and `net.ipv4.icmp_echo_ignore_all = 0` under `/etc/sysctl.d/` and apply live. Configure `dummy` (`numdummies=3`) persistent auto-load, block `cramfs` unconditionally, and create `/etc/udev/rules.d/87-sim7.rules` matching `udev7.img` (`ATTR{size}=="20480"`) creating `/dev/sim7_blk` owned by `root:disk` mode `0660` (attach `udev7.img` via `losetup -f` and trigger udev).

### T03 (`ubuntu-node` — 7 Points)
Create aligned GPT partitions on `EXAM_D1`: Part 1 (`1G`, LVM) and Part 2 (`512M`, `ext4`, label `SIM7_LOG`, `0%` reserved blocks, mounted persistently by `UUID` at `/mnt/sim7_logs` with `noexec,nosuid,nodev,nofail`). Create VG `vg_sim7` (`PE 8M`) on Part 1, LV `lv_data7` (`400M`, `ext4`, mounted persistently by `UUID` at `/mnt/sim7_data`), write `GOOD_V1` into `/mnt/sim7_data/v1.txt`, create `100M` snapshot `lv_data7_s`, overwrite `/mnt/sim7_data/v1.txt` with `BAD_V2`, and mount `lv_data7_s` read-only at `/mnt/sim7_snap`.

### T04 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
Assign persistent static dual-stack IPs on `<PRIV_IF>`: `192.168.56.11/24` + `2001:db8:56::71/64` (`ubuntu-node`) and `.12/24` + `::72/64` (`rocky-node`), map `sim7-rk.local` and `sim7-ub.local` in `/etc/hosts`, configure `rocky-node` Chrony server (`allow 192.168.56.0/24`, `local stratum 10` if offline, NTP allowed in firewall), and sync `ubuntu-node` Chrony to `192.168.56.12`.

### T05 (`ubuntu-node` — 5 Points)
Write executable `/usr/local/bin/sim7_logreport.sh` (`#!/bin/bash`, strict mode `set -euo pipefail`, `mktemp -d` + `trap cleanup EXIT INT TERM`) correlating `/var/tmp/sim7/roles.txt` and `/var/tmp/sim7/events.csv` to write sorted `<ROLE> <COUNT>` totals into `/var/tmp/sim7/role_counts.txt`, then execute it.

### T06 (`ubuntu-node` — 5 Points)
Repair `/etc/cron.d/sim7_job` (`root` field and date formatting). Enable and start `sim7-audit.timer` (`OnCalendar=daily`, `RandomizedDelaySec=5min`, `Persistent=true`) triggering `sim7-audit.service` writing `AUDIT7_OK` to `/var/tmp/sim7/audit7.txt`, and run `.service` once. Configure `/etc/rsyslog.d/97-sim7.conf` routing strictly `local2.=err` to `/var/log/sim7_err.log`, restart `rsyslog`, and inject both `local2.err` (`SIM7_ERR`) and `local2.info` (`SIM7_INFO`).

### T07 (`rocky-node` — 5 Points)
Inside `/srv/sim7_git/net`, untrack `token.secret` keeping it on disk and ignoring `*.secret`, resolve the conflict merging `feat-fw` into `main` keeping `policy = drop`, rename `old_fw.conf` to `nft.conf`, commit, create annotated tag `sim7-v1`, and push `main` and all tags to `origin`.

### T08 (`rocky-node` — 6 Points)
Mount a persistent `tmpfs` at `/mnt/sim7_tmp` (`size=96M,mode=1777`), create a `384M` zero-filled swap file `/swap_sim7` (`0600`, priority `60`), persist `vm.swappiness = 15` and `vm.vfs_cache_pressure = 40` in `/etc/sysctl.d/99-sim7-vm.conf`, and create a persistent bind mount `/srv/sim7_drop_src` -> `/mnt/sim7_bind`.

### T09 (`rocky-node` [3 pts] + `ubuntu-node` [3 pts] — 6 Points)
Harden OpenSSH on `rocky-node` on `Port 2222` (`PermitRootLogin no`, `PasswordAuthentication no`, `MaxAuthTries 3`, `Banner /etc/issue.net`, firewall open). On `ubuntu-node`, define `~/.ssh/config` (`0600`) stanza `Host sim7-rk` (`Port 2222`, `IdentitiesOnly yes`), maintain local tunnel `-L 127.0.0.1:8071:127.0.0.1:9071 sim7-rk`, confirm `curl http://127.0.0.1:8071/` reaches `RK_BE=t9071`, and save 5 captured packets to `/var/tmp/sim7/t09.pcap`.

### T10 (`ubuntu-node` [2 pts] + `rocky-node` [3 pts] — 5 Points)
On `ubuntu-node`, install and hold `bc` and save the package owning `/etc/fstab` into `/var/tmp/sim7/fstab_owner.txt`. On `rocky-node`, download `tree` RPM into `/var/tmp/sim7/repo7/`, index it as repository `sim7-local` in `/etc/yum.repos.d/sim7-local.repo` (`gpgcheck=1` with OS GPG key, `enabled=1`), and confirm `sim7-local` is enabled.

### T11 (`ubuntu-node` — 5 Points)
Persist PAM limits in `/etc/security/limits.d/97-sim7.conf` (`@webops soft nofile 8192`, `@webops hard nofile 16384`, `@webops hard maxlogins 3`, `* soft core 0`). Export `SIM7_STAGE=prod` globally in `/etc/profile.d/sim7_env.sh` (`0644`), set `webop1` interactive `umask 0027`, and set `/srv/sim7_drop` (`root:webops`, `2775`) with default ACL granting `webop_ro` read/traverse (`r-x` dir, `r--` files).

### T12 (`ubuntu-node` — 5 Points)
Create, enable, and start `sim7-daemon.service` running `/usr/local/bin/sim7_daemon.sh` as `sim7svc`, `LogsDirectory=sim7`, `StandardOutput=append:/var/log/sim7/daemon.log`, `ExecStartPre=+/usr/bin/true`, `Restart=on-failure`, `RestartSec=3s`, `StartLimitIntervalSec=60`, `StartLimitBurst=3`, `CPUQuota=10%`, `MemoryMax=48M`, `TasksMax=5`, `NoNewPrivileges=yes`, and `PrivateTmp=yes`.

### T13 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
On `ubuntu-node`, enable `ufw` (`deny incoming`, allow `OpenSSH`, `limit 22/tcp`, allow `80,443,8097/tcp`, `route allow in on <PRIV_IF>`), persist static route `172.27.0.0/24` via `192.168.56.12` (`metric 120`), and bridge `dummy0` into persistent `br0` (`10.253.1.11/24`, `stp: false`). On `rocky-node`, configure `firewalld` rich rules allowing `8383/tcp` from `192.168.56.11` and `127.0.0.1`, cross-zone policy `sim7-pol` (`internal` -> `external`, `ACCEPT`), and persistent `bond0` (`active-backup`, `miimon=100`, `10.253.2.12/24`, `dummy0`/`dummy1`, failover verified).

### T14 (`rocky-node` — 5 Points)
Serve `/srv/sim7_web` (`SIM7_WEB_OK`) via `httpd` on TCP `8383` keeping SELinux `Enforcing` (persistent `httpd_sys_content_t` on `/srv/sim7_web(/.*)?`, persistent `httpd_sys_rw_content_t` on `/srv/sim7_web/uploads(/.*)?`, `http_port_t 8383`, persistent `httpd_can_network_connect` enabled, firewall open).

### T15 (`rocky-node` [3 pts] + `ubuntu-node` [4 pts] — 7 Points)
On `rocky-node`, export `/srv/sim7_nfs` (`rw,sync,no_subtree_check,all_squash` strictly to `192.168.56.11`) and export `/var/tmp/sim7/iscsi7.img` as iSCSI target `iqn.2026-12.local.sim7:san0` (ACL `iqn.2026-12.local.sim7:ub7`, CHAP `chap7`/`Chap7Pass!`, firewall open). On `ubuntu-node`, configure a `systemd.automount` at `/mnt/sim7_nfs` (`x-systemd.idle-timeout=25,_netdev,nofail`, write `ub_ok.txt`), connect the CHAP iSCSI target (`automatic`), format `ext4`, mount persistently by `UUID` + `_netdev,nofail` at `/mnt/sim7_iscsi`, and write `SAN7_OK` into `/mnt/sim7_iscsi/san.txt`.

### T16 (`rocky-node` — 5 Points)
Inside `/etc/sim7_pki/`, build a 3-tier PKI (`root.crt`/`root.key` `CA:TRUE` -> `inter.crt`/`inter.key` `CA:TRUE` -> `leaf.crt`/`leaf.key` `CA:FALSE`, `serverAuth`, `CN=edge7.sim7.local`, SAN `DNS:edge7.sim7.local,IP:192.168.56.12`), assemble `/etc/sim7_pki/fullchain.pem` (leaf first, intermediate second, no private key), and install `root.crt` into the OS trust store so `leaf.crt` verifies with `-untrusted /etc/sim7_pki/inter.crt` and no `-CAfile`.

### T17 (`ubuntu-node` — 5 Points)
Create 1G `qcow2` `/var/lib/libvirt/images/sim7.qcow2`, define persistent `libvirt` domain `sim7-vm` (`1` vCPU, `1024M`, `default` network active), and deploy rootful Quadlet `/etc/containers/systemd/sim7-app.container` (`docker.io/library/nginx:latest`, `8097:80`, `/srv/sim7_quad:/usr/share/nginx/html:ro,Z`, `Environment=APP_STAGE=sim7`, `TimeoutStartSec=180`) serving `SIM7_QUAD_OK`.

### T18 (`rocky-node` [4 pts] + `ubuntu-node` [3 pts] — 7 Points)
On `rocky-node`, build `/etc/haproxy/certs/sim7.pem` (`0600`) combining `/etc/sim7_pki/fullchain.pem` and `/etc/sim7_pki/leaf.key` from T16, configure HAProxy (`8480` -> `301`, `8443` HTTPS, `path_beg /api/` -> `9012`, default -> `9011`, `option forwardfor`, `option httpchk GET /health`, **SELinux `http_port_t` labels added persistently for `8404/tcp` and `8480/tcp`**, `haproxy_connect_any` enabled persistently, stats `127.0.0.1:8404/stats`, socket `/run/haproxy/admin.sock`). On `ubuntu-node`, configure Nginx HTTPS `443` with HTTP/2 (`/etc/sim7_pki/sim7_self.{crt,key}`) balancing `9001` (`weight=3`) and `9002` (`weight=1`), `/v1/` preserving prefix, `/strip1/` stripping prefix, passing `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.

---

## Grading Scripts

### Grader A — Run on `ubuntu-node` (50 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim7_ubuntu.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim7/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim7/.meta)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P2=$(part_dev "$EXAM_D1" 2)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 7 "T03: SIM7_LOG (0% res, hardened), lv_data7 (BAD_V2), lv_data7_s (GOOD_V1)" bash -c '
    [ "$(blkid -s LABEL -o value "$D1P2")" = "SIM7_LOG" ] &&
    res=$(sudo tune2fs -l "$D1P2" | awk -F: "/^Reserved block count:/{gsub(/ /,\"\",\$2); print \$2}") &&
    [ "$res" -eq 0 ] &&
    findmnt -no OPTIONS /mnt/sim7_logs | grep -q "noexec" &&
    grep -qx "BAD_V2" /mnt/sim7_data/v1.txt &&
    grep -qx "GOOD_V1" /mnt/sim7_snap/v1.txt
'
check 3 "T04_u: dual-stack ::71/64, sim7-rk.local, Chrony Normal" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::71/64" &&
    getent hosts sim7-rk.local | grep -q "^192\.168\.56\.12" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal"
'
check 5 "T05: sim7_logreport.sh strict mode+trap & role_counts.txt exact" bash -c '
    s=/usr/local/bin/sim7_logreport.sh
    [ -x "$s" ] && grep -q "pipefail" "$s" && grep -q "trap" "$s" &&
    [ "$(cat /var/tmp/sim7/role_counts.txt)" = "$(printf "Network 1\nPlatform 3\nSecurity 1")" ]
'
check 5 "T06: cron.d escaped \\%, sim7-audit.timer enabled (AUDIT7_OK), rsyslog local2.=err only" bash -c '
    grep -qE "root\s+.*date\s+\+\\%F" /etc/cron.d/sim7_job &&
    systemctl is-enabled sim7-audit.timer | grep -qx "enabled" &&
    grep -qx "AUDIT7_OK" /var/tmp/sim7/audit7.txt &&
    grep -q "SIM7_ERR" /var/log/sim7_err.log &&
    ! grep -q "SIM7_INFO" /var/log/sim7_err.log
'
check 3 "T09_u: SSH -L 8071->9071 reaches RK_BE=t9071 & t09.pcap captured" bash -c '
    curl -s http://127.0.0.1:8071/ | grep -q "RK_BE=t9071" &&
    [ -s /var/tmp/sim7/t09.pcap ]
'
check 2 "T10_u: bc held & fstab_owner.txt matches dpkg -S" bash -c '
    apt-mark showhold | grep -qx "bc" &&
    dpkg -S /etc/fstab | grep -q "^$(tr -d "[:space:]" < /var/tmp/sim7/fstab_owner.txt):"
'
check 5 "T11: limits.d @webops, sim7_env.sh, webop1 umask 0027, /srv/sim7_drop SGID+default ACL" bash -c '
    grep -rqE "@webops\s+hard\s+nofile\s+16384" /etc/security/limits.d/ &&
    [ "$(sudo su - webop1 -c "echo \$SIM7_STAGE" </dev/null)" = "prod" ] &&
    [ "$(sudo su - webop1 -c "umask" </dev/null)" = "0027" ] &&
    [ "$(stat -c %a /srv/sim7_drop)" = "2775" ] &&
    getfacl -p /srv/sim7_drop | grep -q "default:user:webop_ro:r-x"
'
check 5 "T12: sim7-daemon enabled/active with LogsDirectory, cgroups v2, NoNewPrivileges" bash -c '
    systemctl is-enabled sim7-daemon.service | grep -qx "enabled" &&
    systemctl is-active sim7-daemon.service | grep -qx "active" &&
    [ "$(systemctl show -p User --value sim7-daemon.service)" = "sim7svc" ] &&
    [ "$(systemctl show -p MemoryMax --value sim7-daemon.service)" = "50331648" ] &&
    [ "$(systemctl show -p TasksMax --value sim7-daemon.service)" = "5" ] &&
    [ -s /var/log/sim7/daemon.log ]
'
check 3 "T13_u: ufw active+limit, route 172.27.0.0/24 metric 120, br0 on dummy0" bash -c '
    sudo ufw status | grep -q "Status: active" &&
    sudo ufw status | grep -q "LIMIT" &&
    ip route show 172.27.0.0/24 | grep -q "metric 120" &&
    ip -br addr show br0 | grep -q "10.253.1.11/24" &&
    ip link show master br0 | grep -q "dummy0"
'
check 4 "T15_u: systemd.automount /mnt/sim7_nfs & CHAP iSCSI /mnt/sim7_iscsi active" bash -c '
    systemctl list-units --type=automount | grep -q "mnt-sim7_nfs.automount" &&
    [ -f /mnt/sim7_nfs/ub_ok.txt ] &&
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.sim7:san0" &&
    grep -qx "SAN7_OK" /mnt/sim7_iscsi/san.txt &&
    grep -q "_netdev" /etc/fstab
'
check 5 "T17: sim7-vm defined & sim7-app Quadlet serves SIM7_QUAD_OK on 8097" bash -c '
    sudo virsh list --all | grep -qw "sim7-vm" &&
    systemctl is-active sim7-app.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8097/ | grep -qx "SIM7_QUAD_OK"
'
check 3 "T18_u: Nginx enabled, /v1/ vs /strip1/, X-Forwarded-Proto=https" bash -c '
    systemctl is-enabled nginx | grep -qx "enabled" &&
    sudo nginx -t &&
    r1=$(curl -sk https://127.0.0.1/v1/item) &&
    r2=$(curl -sk https://127.0.0.1/strip1/item) &&
    echo "$r1" | grep -qx "path=/v1/item" &&
    echo "$r2" | grep -qx "path=/item" &&
    echo "$r1" | grep -qx "X-Forwarded-Proto=https"
'

echo "----------------------------------------"
echo "UBUNTU-NODE SCORE: $score / 50"
EOF
chmod +x /var/tmp/verify_sim7_ubuntu.sh
/var/tmp/verify_sim7_ubuntu.sh
```

### Grader B — Run on `rocky-node` (50 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim7_rocky.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim7/.meta
PRIV_IF=$(sed -n '2p' /var/tmp/sim7/.meta)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T01: sec_auditor UID/GID 3700, custom home, lastchg=0, strict ausearch sudo (no args)" bash -c '
    [ "$(id -u sec_auditor)" = "3700" ] && [ "$(id -g sec_auditor)" = "3700" ] &&
    [ "$(getent passwd sec_auditor | cut -d: -f6)" = "/srv/users/sec_auditor" ] &&
    [ "$(sudo grep "^sec_auditor:" /etc/shadow | cut -d: -f3)" = "0" ] &&
    sudo visudo -c &&
    sudo -l -U sec_auditor | grep -q "NOPASSWD: /usr/sbin/ausearch" &&
    ! sudo -u sec_auditor sudo -n /usr/sbin/ausearch -m avc 2>/dev/null
'
check 5 "T02: ip_forward=1, dummy numdummies=3, cramfs blocked, /dev/sim7_blk (0660 root:disk)" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    ip link show dummy2 && ! sudo modprobe cramfs 2>/dev/null &&
    [ -L /dev/sim7_blk ] && [ "$(stat -Lc "%a %U %G" /dev/sim7_blk)" = "660 root disk" ]
'
check 3 "T04_r: dual-stack ::72/64 & Chrony allows .56.0/24 + ntp open" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::72/64" &&
    grep -q "192.168.56.0/24" /etc/chrony.conf &&
    sudo firewall-cmd --permanent --list-services | grep -qw "ntp"
'
check 5 "T07: Git nft.conf renamed, token.secret untracked+ignored, policy=drop, sim7-v1 pushed" bash -c '
    cd /srv/sim7_git/net &&
    [ -f nft.conf ] && [ ! -e old_fw.conf ] &&
    [ -f token.secret ] && ! git ls-files --error-unmatch token.secret 2>/dev/null &&
    grep -qx "policy = drop" nft.conf &&
    git ls-remote --tags origin | grep -q "refs/tags/sim7-v1"
'
check 6 "T08: tmpfs /mnt/sim7_tmp (96M), /swap_sim7 (0600, pri=60), swappiness=15, bind mount" bash -c '
    findmnt -no FSTYPE /mnt/sim7_tmp | grep -qx "tmpfs" &&
    swapon --show --noheadings | grep -qE "^/swap_sim7\s+file\s+.*\s60$" &&
    [ "$(sysctl -n vm.swappiness)" = "15" ] &&
    grep -qx "BIND7_OK" /mnt/sim7_bind/item.txt
'
check 3 "T09_r: OpenSSH Port 2222 (ssh_port_t), hardened sshd -T, Banner configured" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "port 2222" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T | grep -qx "maxauthtries 3" &&
    sudo semanage port -l | grep "ssh_port_t" | grep -qw "2222"
'
check 3 "T10_r: sim7-local createrepo_c repo enabled with gpgcheck=1" bash -c '
    dnf repolist --enabled | grep -q "sim7-local" &&
    grep -q "gpgcheck=1" /etc/yum.repos.d/sim7-local.repo
'
check 3 "T13_r: rich rules 8383, sim7-pol policy, bond0 failover >=1" bash -c '
    sudo firewall-cmd --permanent --list-rich-rules | grep -q "8383" &&
    sudo firewall-cmd --info-policy sim7-pol | grep -q "ACCEPT" &&
    ip -br addr show bond0 | grep -q "10.253.2.12/24" &&
    awk "/Link Failure Count:/{s+=\$NF} END{exit !(s>=1)}" /proc/net/bonding/bond0
'
check 5 "T14: SELinux Enforcing, httpd 8383, httpd_sys_rw_content_t on uploads, boolean on" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    systemctl is-enabled httpd | grep -qx "enabled" &&
    sudo restorecon -Rv /srv/sim7_web >/dev/null &&
    ls -ldZ /srv/sim7_web/uploads | grep -q "httpd_sys_rw_content_t" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8383" &&
    [ "$(getsebool httpd_can_network_connect | awk "{print \$NF}")" = "on" ] &&
    curl -s http://127.0.0.1:8383/ | grep -qx "SIM7_WEB_OK"
'
check 3 "T15_r: NFS all_squash export (not no_all_squash) & CHAP iSCSI target open" bash -c '
    sudo exportfs -v | grep "/srv/sim7_nfs" | grep -qE "(^|,|\()all_squash(,|\))" &&
    ! sudo exportfs -v | grep "/srv/sim7_nfs" | grep -q "no_all_squash" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "nfs" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "iscsi-target"
'
check 5 "T16: 3-tier PKI fullchain.pem (no key) & OS trust store verifies leaf.crt" bash -c '
    ! grep -q "PRIVATE KEY" /etc/sim7_pki/fullchain.pem &&
    openssl verify -untrusted /etc/sim7_pki/inter.crt -verify_hostname edge7.sim7.local -verify_ip 192.168.56.12 /etc/sim7_pki/leaf.crt
'
check 4 "T18_r: HAProxy enabled, SELinux 8404/8480 + haproxy_connect_any, 8443 routing, stats, 8480->301" bash -c '
    systemctl is-enabled haproxy | grep -qx "enabled" &&
    [ "$(stat -c %a /etc/haproxy/certs/sim7.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8404" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8480" &&
    [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ] &&
    curl -sk https://127.0.0.1:8443/api/x | grep -q "RK_BE=api" &&
    curl -sk https://127.0.0.1:8443/ | grep -q "RK_BE=main" &&
    curl -Ik http://127.0.0.1:8480/ 2>/dev/null | grep -qi "301" &&
    curl -s http://127.0.0.1:8404/stats | grep -qi "HAProxy"
'

echo "----------------------------------------"
echo "ROCKY-NODE SCORE: $score / 50"
EOF
chmod +x /var/tmp/verify_sim7_rocky.sh
/var/tmp/verify_sim7_rocky.sh
```

Combined score: `UBUNTU-NODE SCORE + ROCKY-NODE SCORE = TOTAL / 100` (`>= 67` = pass).

---

## Cleanup

Roll both VMs back to your pre-exam `pre-mocks` snapshots after recording your score.