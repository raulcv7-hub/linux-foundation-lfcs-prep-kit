# Global Exam Simulation 01: Full Dual-Node Greenfield Build

- Format: Performance-based exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Nodes:
  - `ubuntu-node`: Ubuntu 26.04 LTS, Adapter 1 NAT + Adapter 2 `<PRIV_IF>` (`192.168.56.11/24`)
  - `rocky-node`: Rocky / AlmaLinux 10, Adapter 1 NAT + Adapter 2 `<PRIV_IF>` (`192.168.56.12/24`), two unused 5 GiB disks (`EXAM_D1`, `EXAM_D2`)
- Rules:
  - Restore your `pre-mocks` snapshots (see `99-global-exams/README.md`) before running setup.
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and OS utilities.
  - All changes must persist across reboots unless a task explicitly says otherwise.

---

## Pre-Exam Setup

### Step A — Run on `rocky-node`

Set `EXAM_D1`, `EXAM_D2`, and `PRIV_IF` (Adapter 2), then execute:

```bash
export EXAM_D1=/dev/sdb
export EXAM_D2=/dev/sdc
export PRIV_IF=enp0s8

for d in "$EXAM_D1" "$EXAM_D2"; do
    [ -b "$d" ] || { echo "ABORT: $d missing"; exit 1; }
    lsblk -no MOUNTPOINT "$d" | grep -qE '.+' && { echo "ABORT: $d mounted!"; exit 1; }
done

[ -f /var/tmp/sim1/.p9077 ] && kill "$(cat /var/tmp/sim1/.p9077)" 2>/dev/null || true
sudo rm -rf /var/tmp/sim1 /srv/nfs_prod /srv/web_selinux /srv/quad_html
sudo mkdir -p /var/tmp/sim1 /usr/local/bin /srv/nfs_prod /srv/web_selinux /srv/quad_html
sudo chmod 0777 /var/tmp/sim1

sudo tee /usr/local/bin/metrics_agent.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do
    date -Is >> /var/lib/metrics-agent/metrics.log
    sleep 10
done
EOF
sudo chmod 0755 /usr/local/bin/metrics_agent.sh
command -v restorecon >/dev/null && sudo restorecon -v /usr/local/bin/metrics_agent.sh >/dev/null 2>&1 || true

echo "NFS_PROD_SIM1_OK" | sudo tee /srv/nfs_prod/prod_flag.txt >/dev/null

sudo tee /usr/local/bin/audit_job.sh >/dev/null <<'EOF'
#!/bin/bash
echo "AUDIT_RUN $(date -Is)" >> /var/tmp/sim1/audit_timer.log
EOF
sudo chmod 0755 /usr/local/bin/audit_job.sh

echo "SELINUX_SIM1_OK" > /tmp/sim1_idx.html
sudo mv /tmp/sim1_idx.html /srv/web_selinux/index.html
sudo chmod 0755 /srv/web_selinux && sudo chmod 0644 /srv/web_selinux/index.html
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim1/.httpd.conf.bak 2>/dev/null || true

echo "QUADLET_SIM1_OK" | sudo tee /srv/quad_html/index.html >/dev/null
sudo chmod 0755 /srv/quad_html && sudo chmod 0644 /srv/quad_html/index.html
sudo modprobe dummy numdummies=2

cat <<'EOF' > /var/tmp/sim1/loop9077.py
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200); self.end_headers(); self.wfile.write(b"TUNNEL_9077_OK\n")
    def log_message(self, *a): pass
HTTPServer(("127.0.0.1", 9077), H).serve_forever()
EOF
python3 /var/tmp/sim1/loop9077.py >/dev/null 2>&1 &
echo $! > /var/tmp/sim1/.p9077

sudo wipefs -a "$EXAM_D1" "$EXAM_D2" >/dev/null 2>&1 || true
printf '%s\n%s\n%s\n' "$EXAM_D1" "$EXAM_D2" "$PRIV_IF" > /var/tmp/sim1/.meta
echo "rocky-node ready."
```

### Step B — Run on `ubuntu-node`

Set `PRIV_IF` (Adapter 2), then execute:

```bash
export PRIV_IF=enp0s8

[ -f /var/tmp/sim1/.leak_pid ] && sudo kill -9 "$(cat /var/tmp/sim1/.leak_pid)" 2>/dev/null || true
for p in /var/tmp/sim1/.b*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /mnt/sim1_leak 2>/dev/null || true
sudo rm -rf /var/tmp/sim1 /srv/team_drop /srv/git /opt/sim1 /mnt/sim1_leak /etc/sim1_pki /srv/sim1_backends
sudo mkdir -p /var/tmp/sim1 /srv/team_drop /srv/git /opt/sim1/bin /mnt/sim1_leak /etc/sim1_pki /srv/sim1_backends
sudo chmod 0777 /var/tmp/sim1 /srv/git /etc/sim1_pki

sudo groupadd -f auditors
sudo useradd -m -s /bin/bash -G auditors auditor_ro 2>/dev/null || true
sudo useradd -m -s /bin/bash -G auditors auditor_rw 2>/dev/null || true
printf 'auditor_ro:Sim1Pass!\nauditor_rw:Sim1Pass!\n' | sudo chpasswd

git init --bare -b main /srv/git/infra.git >/dev/null
git clone /srv/git/infra.git /srv/git/infra >/dev/null 2>&1
(
    cd /srv/git/infra
    git config user.name "Sim1 Admin"
    git config user.email "admin@exam.local"
    printf 'tls = 1.2\nport = 443\n' > proxy.conf
    printf 'DB_PASS=leak123\n' > db.secret
    git add proxy.conf db.secret && git commit -m "Base config" >/dev/null
    git push -u origin main >/dev/null 2>&1
    git switch -c branch-tls >/dev/null
    printf 'tls = 1.3\nport = 443\n' > proxy.conf
    git add proxy.conf && git commit -m "Enable TLS 1.3" >/dev/null
    git switch main >/dev/null
    printf 'tls = 1.1\nport = 443\n' > proxy.conf
    git add proxy.conf && git commit -m "Legacy fallback on main" >/dev/null
)

cat <<'EOF' > /opt/sim1/bin/diag_agent
#!/usr/bin/env python3
import sys
try:
    with open("/etc/sim1_agent/token.conf") as f:
        if "TOKEN=OK" in f.read():
            with open("/var/tmp/sim1/agent_ok", "w") as out:
                out.write("OK\n")
            sys.exit(0)
except Exception:
    pass
sys.exit(1)
EOF
sudo chmod 0755 /opt/sim1/bin/diag_agent

dd if=/dev/zero of=/var/tmp/sim1/leak_disk.img bs=1M count=50 status=none
sudo mkfs.ext4 -q -F /var/tmp/sim1/leak_disk.img
sudo mount -o loop /var/tmp/sim1/leak_disk.img /mnt/sim1_leak
sudo dd if=/dev/zero of=/mnt/sim1_leak/leak.log bs=1M count=30 status=none
sudo bash -c 'exec 9<>/mnt/sim1_leak/leak.log; echo $$ > /var/tmp/sim1/.leak_pid; exec sleep 7200' >/dev/null 2>&1 &
sleep 1
sudo rm -f /mnt/sim1_leak/leak.log

mkdir -p /tmp/.sim1_gpg && chmod 700 /tmp/.sim1_gpg
GNUPGHOME=/tmp/.sim1_gpg gpg --batch --passphrase '' --quick-generate-key "Sim1 Repo <repo@exam.local>" default default never >/dev/null 2>&1 || true
GNUPGHOME=/tmp/.sim1_gpg gpg --armor --export "repo@exam.local" > /var/tmp/sim1/sim1_repo.asc 2>/dev/null || true
rm -rf /tmp/.sim1_gpg

cat <<'EOF' > /srv/sim1_backends/srv.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (
            f"backend={name}\npath={self.path}\n"
            f"Host={self.headers.get('Host')}\n"
            f"X-Real-IP={self.headers.get('X-Real-IP')}\n"
            f"X-Forwarded-For={self.headers.get('X-Forwarded-For')}\n"
            f"X-Forwarded-Proto={self.headers.get('X-Forwarded-Proto')}\n"
        )
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
python3 /srv/sim1_backends/srv.py b1 9001 & echo $! > /var/tmp/sim1/.b1
python3 /srv/sim1_backends/srv.py b2 9002 & echo $! > /var/tmp/sim1/.b2
python3 /srv/sim1_backends/srv.py b3 9003 & echo $! > /var/tmp/sim1/.b3

echo "$PRIV_IF" > /var/tmp/sim1/.priv_if
echo "ubuntu-node ready. Start your 120-minute timer."
```

---

## Tasks (18 Tasks — 100 Points Total)

### T01 (`rocky-node` — 5 Points)
Create a persistent `systemd` timer `sim1-audit.timer` triggering `sim1-audit.service` (`/usr/local/bin/audit_job.sh`, `Type=oneshot`) on weekdays at `02:30:00` with `Persistent=true`, enable and start the timer, and run the service once manually so `/var/tmp/sim1/audit_timer.log` populates. Also create `/etc/cron.d/sim1_cron` running as `root` every 10 minutes appending `/bin/date +%F` cleanly to `/var/tmp/sim1/cron_sim1.log`.

### T02 (`ubuntu-node` — 5 Points)
Inside `/srv/git/infra`: stop tracking `db.secret` while keeping it on disk, ignore `*.secret` via `.gitignore`, merge `branch-tls` into `main` keeping `tls = 1.3` and `port = 443` with zero conflict markers, create annotated tag `rel-2.0` (`TLS 1.3 release`), and push `main` and all tags to `origin`.

### T03 (`rocky-node` [3 pts] + `ubuntu-node` [3 pts] — 6 Points)
Configure persistent static dual-stack addressing on `<PRIV_IF>` (leaving Adapter 1 untouched): `192.168.56.12/24` + `2001:db8:56::12/64` on `rocky-node`, and `192.168.56.11/24` + `2001:db8:56::11/64` on `ubuntu-node` (with `/etc/hosts` mapping `192.168.56.12 rocky01.exam.local rocky01`). Configure `rocky-node` as a Chrony server allowing `192.168.56.0/24` (`local stratum 10` if air-gapped, NTP open in firewall), and sync `ubuntu-node` Chrony against `192.168.56.12` (`Leap status : Normal`, active `^*` source).

### T04 (`rocky-node` — 7 Points)
Create aligned GPT tables on `EXAM_D1` and `EXAM_D2` (at least one `1.5G`+ LVM partition on each). Build VG `vg_app` with `16M` Physical Extents on `EXAM_D1` Partition 1, create `640M` LV `lv_web` formatted `XFS`, mount persistently by `UUID` at `/var/www/app`, write `SIM1_WEB` into `/var/www/app/index.html`, extend `vg_app` onto `EXAM_D2` Partition 1, and grow `lv_web` and its filesystem online to `1024M`.

### T05 (`ubuntu-node` — 5 Points)
Persist `net.ipv4.ip_forward = 1` in `/etc/sysctl.d/99-sim1-net.conf` and apply live. Configure `dummy` to load persistently at boot with `numdummies=2` and load it now. Unconditionally block kernel module `cramfs` in `/etc/modprobe.d/` so manual `sudo modprobe cramfs` fails.

### T06 (`rocky-node` — 5 Points)
Create account `karen`: UID `2400`, `/bin/bash`, `/home/karen` created, supplementary group `wheel`, account expiry `2028-11-30`, password `KarenInit!26` with forced reset on next login. Grant `karen` passwordless `sudo` strictly for `/usr/bin/systemctl restart httpd` overriding any broader group password prompt.

### T07 (`rocky-node` — 5 Points)
Create and enable/start `metrics-agent.service` running `/usr/local/bin/metrics_agent.sh` as dedicated non-login account `metrics`, using `StateDirectory=metrics-agent`, `Restart=on-failure`, `RestartSec=3s`, `CPUQuota=20%`, `MemoryMax=64M`, `TasksMax=8`, `LimitNOFILE=2048`, `ProtectSystem=strict` (write allowed only in `/var/lib/metrics-agent`), `ProtectHome=yes`, `PrivateTmp=yes`, and `NoNewPrivileges=yes`.

### T08 (`rocky-node` [4 pts] + `ubuntu-node` [2 pts] — 6 Points)
On `rocky-node`, enforce OpenSSH `PermitRootLogin no` and `PasswordAuthentication no` persistently, and create `sftp_sim1` (group `sftp_sim1g`, `nologin`) restricted to chrooted `internal-sftp` under `/srv/sftp_sim1/%u` with writable `upload/`. On `ubuntu-node`, deploy an Ed25519 key to `rocky-node`, define `~/.ssh/config` (`0600`) stanza `Host rocky01` (`IdentitiesOnly yes`), and run a background local tunnel forwarding `127.0.0.1:8077` -> `rocky-node` `127.0.0.1:9077`.

### T09 (`rocky-node` — 5 Points)
Serve `/srv/web_selinux` (`SELINUX_SIM1_OK`) via `httpd` on TCP port `8888` persistently (enabled, active, firewall permitted) keeping SELinux strictly `Enforcing`.

### T10 (`ubuntu-node` — 5 Points)
1. Diagnose why `/opt/sim1/bin/diag_agent` exits `1` silently, create the missing config containing `TOKEN=OK`, and run it so `/var/tmp/sim1/agent_ok` contains `OK`.
2. Reclaim the ~30 MiB stranded inside `/mnt/sim1_leak` without unmounting it so `df -m` drops below 10 MiB used.

### T11 (`ubuntu-node` — 6 Points)
Create a persistent `256M` zero-filled swap file `/swap_sim1` (`0600`, priority `50` in `/etc/fstab`, active now), persist `vm.swappiness = 10` in `/etc/sysctl.d/99-sim1-swap.conf`, and mount a persistent `tmpfs` at `/mnt/fast_cache` (`size=128M`, options `noexec,nosuid,nodev`).

### T12 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
1. On `ubuntu-node`: enable `ufw` allowing SSH (`limit 22/tcp`) and `80,443,8090/tcp`, configure `/etc/ufw/before.rules` NAT redirecting `<PRIV_IF>` TCP `8090` -> `9001`, and add persistent static route `172.24.0.0/24` via `192.168.56.1` (`metric 200`).
2. On `rocky-node`: configure `firewalld` rich rules allowing `8888/tcp` from `192.168.56.11` and `127.0.0.1`, create cross-zone policy `sim1-policy` (`internal` -> `external`, target `ACCEPT`, masquerade), and configure persistent `bond0` (`active-backup`, `miimon=100`, `primary=dummy0`, `10.210.1.12/24`) over `dummy0`/`dummy1`.

### T13 (`ubuntu-node` [3 pts] + `rocky-node` [2 pts] — 5 Points)
1. On `ubuntu-node`: install and hold `tree`, dearmor `/var/tmp/sim1/sim1_repo.asc` into `/etc/apt/keyrings/sim1.gpg` (`0644`), and author disabled (`Enabled: no`) DEB822 `/etc/apt/sources.list.d/sim1.sources` (`Suites: resolute`, `Components: main`, `Signed-By: /etc/apt/keyrings/sim1.gpg`).
2. On `rocky-node`: write the package name owning `/usr/sbin/semanage` to `/var/tmp/sim1/semanage_pkg.txt`, populate `/var/tmp/sim1/local_repo` with a downloaded `tree` RPM indexed as a repository, and enable it in `/etc/yum.repos.d/sim1-local.repo`.

### T14 (`ubuntu-node` — 5 Points)
Set `/srv/team_drop` to `root:auditors`, mode `3770`, with access and default ACLs giving `auditor_rw` read/write (`rwx` dir, `rw-` files) and `auditor_ro` read-only (`r-x` dir, `r--` files), no access to others. Create `/srv/team_drop/probe.txt` afterward. Persist PAM limits for `@auditors`: `soft nofile 4096`, `hard nofile 8192`.

### T15 (`rocky-node` [3 pts] + `ubuntu-node` [4 pts] — 7 Points)
On `rocky-node`, export `/srv/nfs_prod` strictly to `192.168.56.11` (`rw,sync,no_subtree_check,root_squash`), enabling `nfs-server` and allowing NFSv4 through the firewall. On `ubuntu-node`, mount `192.168.56.12:/srv/nfs_prod` on demand at `/mnt/prod_nfs` (timeout `30`s) and verify `/mnt/prod_nfs/prod_flag.txt` is readable.

### T16 (`rocky-node` — 5 Points)
Create a 1 GiB `qcow2` disk `/var/lib/libvirt/images/sim1.qcow2` and define persistent `libvirt` domain `sim1-vm` (`1` vCPU, `1024M` RAM, `default` network). Deploy a persistent rootful Podman Quadlet at `/etc/containers/systemd/sim1-nginx.container` (`docker.io/library/nginx:latest`, port `8085:80`, `/srv/quad_html:/usr/share/nginx/html:ro,Z`, `Restart=always`, `TimeoutStartSec=180`, `WantedBy=multi-user.target`) serving `QUADLET_SIM1_OK` on `127.0.0.1:8085`.

### T17 (`ubuntu-node` — 5 Points)
Inside `/etc/sim1_pki/`, create a Root CA (`ca.key` `0600`, `ca.crt`, `CA:TRUE`, 3650 days), server key `api.key` (`0600`), and CSR, then sign `api.crt` (`CA:FALSE`, `serverAuth`, `CN=api.exam.local`, SAN `DNS:api.exam.local,IP:192.168.56.11,IP:127.0.0.1`, 365 days). Install `ca.crt` into the host OS trust store so `api.crt` verifies cleanly without `-CAfile`.

### T18 (`ubuntu-node` — 7 Points)
Configure Nginx (`/etc/nginx/conf.d/sim1-lb.conf`, enabled and active, stopping conflicting web servers) using `/etc/sim1_pki/api.crt` and `api.key` from T17:

- Port `80` redirects `301` to `https://$host$request_uri`.
- Port `443` terminates TLS with HTTP/2 enabled (`server_name api.exam.local`).
- Upstream `sim1_pool`: `127.0.0.1:9001` (`weight=2`), `127.0.0.1:9002` (`weight=1`), `127.0.0.1:9003` (`backup`), `max_fails=2 fail_timeout=15s`.
- `location /api/` preserves `/api/...`; `location /v2/` strips `/v2/`. Both pass `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.

---

## Grading Scripts

### Grader A — Run on `ubuntu-node` (53 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim1_ubuntu.sh
#!/usr/bin/env bash
score=0
PRIV_IF=$(cat /var/tmp/sim1/.priv_if)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T02: Git db.secret untracked+ignored, TLS 1.3 merged, annotated rel-2.0 pushed" bash -c '
    cd /srv/git/infra &&
    [ -f db.secret ] && ! git ls-files --error-unmatch db.secret 2>/dev/null &&
    git check-ignore -q db.secret &&
    grep -qx "tls = 1.3" proxy.conf && grep -qx "port = 443" proxy.conf &&
    ! grep -qE "^(<<<|===|>>>)" proxy.conf &&
    [ "$(git cat-file -t refs/tags/rel-2.0)" = "tag" ] &&
    [ "$(git rev-parse main)" = "$(git rev-parse origin/main)" ] &&
    git ls-remote --tags origin | grep -q "refs/tags/rel-2.0"
'
check 3 "T03_u: dual-stack .11/24 + ::11/64, /etc/hosts rocky01, chrony synced" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "192.168.56.11/24" &&
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::11/64" &&
    getent hosts rocky01.exam.local | grep -q "^192\.168\.56\.12" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal" &&
    chronyc -N sources | grep -qE "^\^\*.*192\.168\.56\.12"
'
check 5 "T05: ip_forward=1, dummy numdummies=2 persistent, cramfs blocked" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    grep -rqE "^\s*net\.ipv4\.ip_forward\s*=\s*1" /etc/sysctl.d/ &&
    ip link show dummy0 && ip link show dummy1 &&
    ! sudo modprobe cramfs 2>/dev/null
'
check 2 "T08_u: ~/.ssh/config rocky01 (0600) and -L 8077 tunnel ok" bash -c '
    [ "$(stat -c %a ~/.ssh/config)" = "600" ] &&
    grep -q "IdentitiesOnly yes" ~/.ssh/config &&
    curl -s http://127.0.0.1:8077/ | grep -qx "TUNNEL_9077_OK"
'
check 5 "T10: diag_agent solved and /mnt/sim1_leak reclaimed (<10M used)" bash -c '
    grep -qx "OK" /var/tmp/sim1/agent_ok &&
    mountpoint -q /mnt/sim1_leak &&
    [ "$(df -Pm /mnt/sim1_leak | awk "NR==2{print \$3}")" -lt 10 ]
'
check 6 "T11: /swap_sim1 (0600, pri=50), swappiness=10, /mnt/fast_cache hardened tmpfs" bash -c '
    swapon --show --noheadings | grep -qE "^/swap_sim1\s+file\s+.*\s50$" &&
    [ "$(stat -c %a /swap_sim1)" = "600" ] &&
    [ "$(sysctl -n vm.swappiness)" = "10" ] &&
    opts=$(findmnt -no OPTIONS /mnt/fast_cache) &&
    findmnt -no FSTYPE /mnt/fast_cache | grep -qx "tmpfs" &&
    echo "$opts" | grep -q "noexec" && echo "$opts" | grep -q "nosuid" && echo "$opts" | grep -q "nodev"
'
check 3 "T12_u: ufw active + limit + before.rules 8090 + route 172.24.0.0/24 metric 200" bash -c '
    sudo ufw status | grep -q "Status: active" &&
    sudo ufw status | grep -q "LIMIT" &&
    sudo grep -q "8090" /etc/ufw/before.rules &&
    ip route show 172.24.0.0/24 | grep -q "metric 200"
'
check 3 "T13_u: tree held, 0644 keyring, valid DEB822 sim1.sources" bash -c '
    apt-mark showhold | grep -qx "tree" &&
    [ "$(stat -c %a /etc/apt/keyrings/sim1.gpg)" = "644" ] &&
    grep -q "Signed-By: /etc/apt/keyrings/sim1.gpg" /etc/apt/sources.list.d/sim1.sources &&
    grep -q "Enabled: no" /etc/apt/sources.list.d/sim1.sources &&
    sudo apt-get update -qq
'
check 5 "T14: /srv/team_drop 3770 + default ACLs + probe.txt + limits.d @auditors" bash -c '
    [ "$(stat -c "%a %U %G" /srv/team_drop)" = "3770 root auditors" ] &&
    getfacl -p /srv/team_drop | grep -q "default:user:auditor_rw:rwx" &&
    getfacl -p /srv/team_drop | grep -q "default:user:auditor_ro:r-x" &&
    [ -f /srv/team_drop/probe.txt ] &&
    sudo -u auditor_rw test -w /srv/team_drop/probe.txt &&
    ! sudo -u auditor_ro test -w /srv/team_drop/probe.txt &&
    grep -rqE "@auditors\s+soft\s+nofile\s+4096" /etc/security/limits.d/ &&
    grep -rqE "@auditors\s+hard\s+nofile\s+8192" /etc/security/limits.d/
'
check 4 "T15_u: /mnt/prod_nfs automounted exposing prod_flag.txt" \
    grep -qx "NFS_PROD_SIM1_OK" /mnt/prod_nfs/prod_flag.txt
check 5 "T17: /etc/sim1_pki/api.crt trusted by OS CA without -CAfile" bash -c '
    [ "$(stat -c %a /etc/sim1_pki/api.key)" = "600" ] &&
    [ "$(openssl x509 -in /etc/sim1_pki/api.crt -pubkey -noout | openssl sha256)" = "$(openssl pkey -in /etc/sim1_pki/api.key -pubout | openssl sha256)" ] &&
    openssl verify -verify_hostname api.exam.local -verify_ip 192.168.56.11 /etc/sim1_pki/api.crt
'
check 7 "T18: Nginx enabled, HTTPS trusted (no -k), 301 redirect, /api/ vs /v2/ & headers" bash -c '
    systemctl is-enabled nginx | grep -qx "enabled" &&
    sudo nginx -t &&
    curl -Ik http://127.0.0.1/ping 2>/dev/null | grep -qi "301" &&
    r1=$(curl -s --resolve api.exam.local:443:127.0.0.1 https://api.exam.local/api/ping) &&
    r2=$(curl -s --resolve api.exam.local:443:127.0.0.1 https://api.exam.local/v2/ping) &&
    echo "$r1" | grep -qx "path=/api/ping" &&
    echo "$r2" | grep -qx "path=/ping" &&
    echo "$r1" | grep -qx "X-Forwarded-Proto=https"
'

echo "----------------------------------------"
echo "UBUNTU-NODE SCORE: $score / 53"
EOF
chmod +x /var/tmp/verify_sim1_ubuntu.sh
/var/tmp/verify_sim1_ubuntu.sh
```

### Grader B — Run on `rocky-node` (47 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim1_rocky.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim1/.meta
EXAM_D2=$(sed -n '2p' /var/tmp/sim1/.meta)
PRIV_IF=$(sed -n '3p' /var/tmp/sim1/.meta)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T01: sim1-audit.timer enabled/active + Persistent=true + cron.d escaped \\%" bash -c '
    systemctl is-enabled sim1-audit.timer | grep -qx "enabled" &&
    grep -q "Persistent=true" /etc/systemd/system/sim1-audit.timer &&
    [ -s /var/tmp/sim1/audit_timer.log ] &&
    grep -qE "\*/10\s+\*\s+\*\s+\*\s+\*\s+root\s+.*date\s+\+\\%F" /etc/cron.d/sim1_cron
'
check 3 "T03_r: dual-stack .12/24 + ::12/64, chrony allowing .56.0/24, ntp open" bash -c '
    ip -br addr show "$PRIV_IF" | grep -q "192.168.56.12/24" &&
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::12/64" &&
    grep -q "192.168.56.0/24" /etc/chrony.conf &&
    sudo firewall-cmd --permanent --list-services | grep -qw "ntp"
'
check 7 "T04: vg_app PE=16M, lv_web XFS >=950M mounted at /var/www/app by UUID" bash -c '
    [ "$(sudo vgs --noheadings -o vg_extent_size --units m vg_app | tr -dc "0-9.")" = "16.00" ] &&
    findmnt -no FSTYPE /var/www/app | grep -qx "xfs" &&
    grep -qx "SIM1_WEB" /var/www/app/index.html &&
    [ "$(df -Pm /var/www/app | awk "NR==2{print \$2}")" -ge 950 ] &&
    u=$(sudo blkid -s UUID -o value /dev/vg_app/lv_web) &&
    grep -q "UUID=$u" /etc/fstab
'
check 5 "T06: karen UID 2400, wheel, expiry 2028-11-30, lastchg=0, NOPASSWD sudo verified" bash -c '
    [ "$(id -u karen)" = "2400" ] && id -nG karen | grep -qw wheel &&
    sh=$(sudo grep "^karen:" /etc/shadow) &&
    exp_days=$(( $(date -u -d "2028-11-30" +%s) / 86400 )) &&
    f8=$(echo "$sh" | cut -d: -f8) &&
    [ "$(echo "$sh" | cut -d: -f3)" = "0" ] &&
    { [ "$f8" -eq "$exp_days" ] || [ "$f8" -eq "$((exp_days + 1))" ]; } &&
    sudo visudo -c &&
    sudo -l -U karen | grep -q "NOPASSWD: /usr/bin/systemctl restart httpd"
'
check 5 "T07: metrics-agent.service enabled/active with cgroups v2 & ProtectSystem=strict" bash -c '
    pid=$(systemctl show -p MainPID --value metrics-agent.service)
    systemctl is-enabled metrics-agent.service | grep -qx "enabled" &&
    systemctl is-active metrics-agent.service | grep -qx "active" &&
    [ "$(systemctl show -p User --value metrics-agent.service)" = "metrics" ] &&
    [ "$(systemctl show -p MemoryMax --value metrics-agent.service)" = "67108864" ] &&
    [ "$(systemctl show -p TasksMax --value metrics-agent.service)" = "8" ] &&
    grep -qE "Max open files\s+2048\s+2048" "/proc/$pid/limits" &&
    systemctl show -p ProtectSystem --value metrics-agent.service | grep -qx "strict" &&
    [ -s /var/lib/metrics-agent/metrics.log ]
'
check 4 "T08_r: sshd -T hardened and sftp_sim1 chroot root:root 0755" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T -C user=sftp_sim1,addr=127.0.0.1 | grep -qx "forcecommand internal-sftp" &&
    [ "$(stat -c "%a %U %G" /srv/sftp_sim1/sftp_sim1)" = "755 root root" ]
'
check 5 "T09: SELinux Enforcing, httpd enabled serving /srv/web_selinux on 8888" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    systemctl is-enabled httpd | grep -qx "enabled" &&
    sudo semanage fcontext -l -C | grep -q "/srv/web_selinux" &&
    sudo restorecon -Rv /srv/web_selinux >/dev/null &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8888" &&
    curl -s http://127.0.0.1:8888/ | grep -qx "SELINUX_SIM1_OK"
'
check 3 "T12_r: firewalld rich rules, sim1-policy, bond0 active-backup" bash -c '
    sudo firewall-cmd --permanent --list-rich-rules | grep -q "192.168.56.11" &&
    sudo firewall-cmd --info-policy sim1-policy | grep -q "ACCEPT" &&
    ip -br addr show bond0 | grep -q "10.210.1.12/24" &&
    grep -q "active-backup" /proc/net/bonding/bond0
'
check 2 "T13_r: semanage_pkg.txt accurate and sim1-local repo enabled" bash -c '
    grep -qi "policycoreutils-python-utils" /var/tmp/sim1/semanage_pkg.txt &&
    dnf repolist --enabled | grep -q "sim1-local"
'
check 3 "T15_r: NFSv4 enabled, /srv/nfs_prod exported to .11 with root_squash" bash -c '
    systemctl is-enabled nfs-server | grep -qxE "enabled|alias|indirect" &&
    sudo exportfs -v | grep "/srv/nfs_prod" | grep -q "192.168.56.11" &&
    sudo exportfs -v | grep "/srv/nfs_prod" | grep -qE "(^|,|\()root_squash(,|\))" &&
    ! sudo exportfs -v | grep "/srv/nfs_prod" | grep -q "no_root_squash" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "nfs"
'
check 5 "T16: libvirt sim1-vm defined (1G qcow2) and Quadlet serving 8085" bash -c '
    qemu-img info /var/lib/libvirt/images/sim1.qcow2 | grep -q "qcow2" &&
    sudo virsh list --all | grep -qw "sim1-vm" &&
    systemctl is-active sim1-nginx.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8085/ | grep -qx "QUADLET_SIM1_OK"
'

echo "----------------------------------------"
echo "ROCKY-NODE SCORE: $score / 47"
EOF
chmod +x /var/tmp/verify_sim1_rocky.sh
/var/tmp/verify_sim1_rocky.sh
```

Combined score: `UBUNTU-NODE SCORE + ROCKY-NODE SCORE = TOTAL / 100` (`>= 67` = pass).

---

## Cleanup

Roll both VMs back to your pre-exam `pre-mocks` snapshots after recording your score.