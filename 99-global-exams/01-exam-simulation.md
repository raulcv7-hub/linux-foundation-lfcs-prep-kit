# Global Exam Simulation 02: Dual-Node Incident Recovery

- Format: Brownfield outage-recovery exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Nodes:
  - `ubuntu-node`: Ubuntu 26.04 LTS, Adapter 1 NAT + Adapter 2 `<PRIV_IF>` (`192.168.56.11/24`)
  - `rocky-node`: Rocky / AlmaLinux 10, Adapter 1 NAT + Adapter 2 `<PRIV_IF>` (`192.168.56.12/24`), one unused 5 GiB disk (`EXAM_D1`)
- Rules:
  - Restore your `pre-mocks` snapshots (see `99-global-exams/README.md`) before running setup.
  - **Execution order warning (GRUB reboot):** **Complete `T02` (`rocky-node` kernel argument + offline password reset reboot) FIRST** before executing `T09_u` (reverse SSH tunnel) and `T14_r` (`bond0` failover count).
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and CLI diagnostic utilities.
  - Diagnose every outage from the system itself, apply persistent fixes, and leave unaffected services intact.

---

## Pre-Exam Setup

### Step A — Run on `rocky-node`

```bash
export EXAM_D1=/dev/sdb
export PRIV_IF=enp0s8

part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)

[ -b "$EXAM_D1" ] || { echo "ABORT: $EXAM_D1 missing"; exit 1; }
lsblk -no MOUNTPOINT "$EXAM_D1" | grep -qE '.+' && { echo "ABORT: $EXAM_D1 mounted!"; exit 1; }

sudo systemctl stop sim2-be.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/sim2-be.service
[ -f /var/tmp/sim2/.p9001 ] && kill "$(cat /var/tmp/sim2/.p9001)" 2>/dev/null || true
sudo rm -rf /var/tmp/sim2 /srv/sim2_nfs /srv/sim2_portal /srv/sim2_quad
sudo mkdir -p /var/tmp/sim2/tls /srv/sim2_nfs /srv/sim2_portal /srv/sim2_quad /etc/haproxy/certs
sudo chmod 0777 /var/tmp/sim2 /var/tmp/sim2/tls

# T01 unexpanded LVM + snapshot
sudo wipefs -a "$EXAM_D1" >/dev/null 2>&1 || true
sudo parted -s -a optimal "$EXAM_D1" mklabel gpt mkpart lvm1 1MiB 2048MiB set 1 lvm on
sudo partprobe "$EXAM_D1" && sudo udevadm settle
sudo pvcreate -f "$D1P1" >/dev/null
sudo vgcreate vg_sim2 "$D1P1" >/dev/null
sudo lvcreate -n lv_store -L 500M vg_sim2 >/dev/null
sudo mkfs.xfs -f /dev/vg_sim2/lv_store >/dev/null
sudo mkdir -p /mnt/sim2_store /mnt/sim2_snap
u_lvm=$(sudo blkid -s UUID -o value /dev/vg_sim2/lv_store)
echo "UUID=$u_lvm /mnt/sim2_store xfs defaults,nofail 0 0" | sudo tee -a /etc/fstab >/dev/null
sudo systemctl daemon-reload && sudo mount -a
echo "STORE_V1" | sudo tee /mnt/sim2_store/seed.txt >/dev/null
sudo lvextend -L +500M /dev/vg_sim2/lv_store >/dev/null
sudo lvcreate -s -n lv_store_snap -L 100M /dev/vg_sim2/lv_store >/dev/null

# T02 unapplied sysctl + unknown password account + kernel arg
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-sim2-router.conf >/dev/null
sudo sysctl -w net.ipv4.ip_forward=0 >/dev/null
sudo useradd -m -s /bin/bash sim2_rescue 2>/dev/null || true
printf 'sim2_rescue:%s\n' "Rand$(date +%s)!" | sudo chpasswd
sudo grubby --update-kernel ALL --args="sim2_debug=0" >/dev/null 2>&1 || true

# T04 chrony server blocked in firewalld
sudo cp /etc/chrony.conf /var/tmp/sim2/.chrony.bak
sudo firewall-cmd --permanent --remove-service=ntp >/dev/null 2>&1 || true
sudo firewall-cmd --reload >/dev/null 2>&1 || true

# T05 broken sudoers & stripped group
sudo groupadd -f devs
sudo groupadd -f ops_only
sudo useradd -m -s /bin/bash -G ops_only deploy 2>/dev/null || sudo usermod -G ops_only deploy
echo 'deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl status sshd' | sudo tee /etc/sudoers.d/deploy.conf >/dev/null
echo 'deploy ALL=(ALL) PASSWD: ALL' | sudo tee /etc/sudoers.d/zzz_override >/dev/null
sudo chmod 0440 /etc/sudoers.d/deploy.conf /etc/sudoers.d/zzz_override

# T07 broken systemd unit + drop-in
sudo tee /usr/local/bin/sim2_api.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do sleep 10; done
EOF
sudo chmod 0644 /usr/local/bin/sim2_api.sh
sudo tee /etc/systemd/system/sim2-api.service >/dev/null <<'EOF'
[Unit]
Description=Sim2 Broken API
StartLimitIntervalSec=30
StartLimitBurst=2

[Service]
Type=exec
WorkingDirectory=/nonexistent_sim2
ExecStart=/usr/local/bin/sim2_api.sh
Restart=always
RestartSec=0

[Install]
WantedBy=multi-user.target
EOF
sudo mkdir -p /etc/systemd/system/sim2-api.service.d
sudo tee /etc/systemd/system/sim2-api.service.d/override.conf >/dev/null <<'EOF'
[Service]
ExecStart=/usr/local/bin/sim2_api.sh --serve
EOF
sudo systemctl daemon-reload
sudo systemctl start sim2-api.service 2>/dev/null || true

# T09 SSH precedence break
echo "PasswordAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/40-legacy.conf >/dev/null
printf 'PermitRootLogin no\nPasswordAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/99-sim2.conf >/dev/null
sudo systemctl reload sshd

# T10 broken repo
cat <<'EOF' | sudo tee /etc/yum.repos.d/sim2-broken.repo >/dev/null
[sim2-broken]
name=Broken Local Repo
baseurl=file:///nonexistent_sim2_repo
enabled=1
gpgcheck=0
EOF

# T13 & T18 backend wrapped in a persistent unit so T02 reboot never kills port 9001
cat <<'EOF' > /var/tmp/sim2/srv.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
port = int(sys.argv[1])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200); self.end_headers(); self.wfile.write(b"OK\n"); return
        body = f"BACKEND_{port}\npath={self.path}\nX-Forwarded-For={self.headers.get('X-Forwarded-For')}\n"
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF
sudo tee /etc/systemd/system/sim2-be.service >/dev/null <<'EOF'
[Unit]
Description=Sim2 Persistent Test Backend (9001)
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /var/tmp/sim2/srv.py 9001
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now sim2-be.service

echo "SIM2_PORTAL_OK" > /tmp/sim2_portal.html
sudo mv /tmp/sim2_portal.html /srv/sim2_portal/index.html
sudo chmod 0755 /srv/sim2_portal && sudo chmod 0644 /srv/sim2_portal/index.html
sudo setsebool -P httpd_can_network_connect off >/dev/null 2>&1 || true
sudo setsebool -P haproxy_connect_any off >/dev/null 2>&1 || true
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim2/.httpd.bak 2>/dev/null || true
sudo sed -i 's/^Listen 80$/Listen 8096/' /etc/httpd/conf/httpd.conf 2>/dev/null || true
cat <<'EOF' | sudo tee /etc/httpd/conf.d/sim2_portal.conf >/dev/null
<VirtualHost *:8096>
    DocumentRoot /srv/sim2_portal
    <Directory /srv/sim2_portal>
        Require all granted
    </Directory>
    ProxyPass /backend http://127.0.0.1:9001/
    ProxyPassReverse /backend http://127.0.0.1:9001/
</VirtualHost>
EOF
sudo systemctl restart httpd 2>/dev/null || true

# T14 disconnected bond0 ports
sudo modprobe dummy numdummies=2
sudo nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup,miimon=100,primary=dummy0" ipv4.method manual ipv4.addresses 10.230.1.12/24 connection.autoconnect-ports 0 >/dev/null
sudo nmcli con add type ethernet con-name bond0-p1 ifname dummy0 controller bond0 port-type bond autoconnect no >/dev/null
sudo nmcli con add type ethernet con-name bond0-p2 ifname dummy1 controller bond0 port-type bond autoconnect no >/dev/null
sudo nmcli con up bond0 >/dev/null 2>&1 || true

# T15 broken NFS export & iSCSI target
echo "SIM2_NFS_OK" | sudo tee /srv/sim2_nfs/data.txt >/dev/null
sudo chmod 0777 /srv/sim2_nfs
echo '/srv/sim2_nfs 192.168.56.11 (rw,sync,no_subtree_check)' | sudo tee /etc/exports.d/sim2.exports >/dev/null
sudo exportfs -rav >/dev/null 2>&1 || true
sudo systemctl enable --now nfs-server >/dev/null 2>&1 || true

sudo dd if=/dev/zero of=/var/tmp/sim2/lun1.img bs=1M count=200 status=none
sudo systemctl enable --now target >/dev/null 2>&1 || true
sudo targetcli /backstores/fileio create bs_sim2 /var/tmp/sim2/lun1.img >/dev/null 2>&1 || true
sudo targetcli /iscsi create iqn.2026-12.local.sim2:lun1 >/dev/null 2>&1 || true
sudo targetcli /iscsi/iqn.2026-12.local.sim2:lun1/tpg1/luns create /backstores/fileio/bs_sim2 >/dev/null 2>&1 || true
sudo targetcli /iscsi/iqn.2026-12.local.sim2:lun1/tpg1/acls create iqn.2026-12.local.sim2:ubuntu-cli >/dev/null 2>&1 || true
sudo targetcli saveconfig >/dev/null 2>&1 || true

# T17 broken Quadlet & stopped libvirt default net
echo "SIM2_QUAD_OK" | sudo tee /srv/sim2_quad/index.html >/dev/null
sudo chmod 0755 /srv/sim2_quad && sudo chmod 0644 /srv/sim2_quad/index.html
cat <<'EOF' | sudo tee /etc/containers/systemd/sim2-web.container >/dev/null
[Container]
Image=nginx
PublishPort=8086:80
Volume=/srv/sim2_quad:/usr/share/nginx/html:ro
[Install]
WantedBy=multi-user.target
EOF
sudo virsh net-destroy default >/dev/null 2>&1 || true

# T18 broken HAProxy (cert-only without private key)
openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/sim2/tls/ha.key -out /var/tmp/sim2/tls/cert_only.pem \
  -subj "/CN=ha.sim2.local" -addext "subjectAltName=DNS:ha.sim2.local,IP:127.0.0.1" 2>/dev/null
sudo cp /etc/haproxy/haproxy.cfg /var/tmp/sim2/.haproxy.bak 2>/dev/null || true
cat <<'EOF' | sudo tee /etc/haproxy/haproxy.cfg >/dev/null
global
    daemon
    maxconn 256
defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s
frontend sim2_ha
    bind *:8443 ssl crt /var/tmp/sim2/tls/cert_only.pem
    default_backend sim2_be
backend sim2_be
    server s1 127.0.0.1:9001 check
EOF
sudo systemctl restart haproxy 2>/dev/null || true

printf '%s\n%s\n' "$EXAM_D1" "$PRIV_IF" > /var/tmp/sim2/.meta
echo "rocky-node outages injected. Complete T02 reboot FIRST."
```

### Step B — Run on `ubuntu-node`

```bash
export PRIV_IF=enp0s8

[ -f /var/tmp/sim2/.leak_pid ] && sudo kill -9 "$(cat /var/tmp/sim2/.leak_pid)" 2>/dev/null || true
[ -f /var/tmp/sim2/.p9001 ] && kill "$(cat /var/tmp/sim2/.p9001)" 2>/dev/null || true
sudo umount /var/tmp/sim2/mnt_logs /var/tmp/sim2/mnt_spool 2>/dev/null || true
sudo rm -rf /var/tmp/sim2 /srv/sim2_acl /srv/prod_git /etc/sim2_tls
sudo mkdir -p /var/tmp/sim2/{tls,mnt_logs,mnt_spool} /srv/{sim2_acl,prod_git} /etc/sim2_tls
sudo chmod 0777 /var/tmp/sim2 /var/tmp/sim2/tls

# T03 root-owned Git repo with lost commit & stashed change
sudo git init -b main /srv/prod_git >/dev/null
(
    cd /srv/prod_git
    sudo git config user.name "Root" && sudo git config user.email "root@local"
    echo "base=1" | sudo tee base.conf >/dev/null
    sudo git add base.conf && sudo git commit -m "Base" >/dev/null
    echo "HOTFIX=1" | sudo tee hotfix.conf >/dev/null
    sudo git add hotfix.conf && sudo git commit -m "Critical hotfix" >/dev/null
    sudo git reset --hard HEAD~1 >/dev/null
    echo "STASH_FEATURE=1" | sudo tee -a base.conf >/dev/null
    sudo git stash push -m "WIP feature" >/dev/null
)

# T04 broken Netplan
cat <<EOF | sudo tee /etc/netplan/99-sim2-priv.yaml >/dev/null
network:
  version: 2
  renderer: networkd
  ethernets:
    $PRIV_IF:
      dhcp4: false
      addresses: [192.168.56.11/24]
      gateway4: 192.168.56.1
EOF
sudo chmod 0644 /etc/netplan/99-sim2-priv.yaml

# T06 skipped cron.daily, broken cron.d, wrong enabled unit
echo -e '#!/bin/sh\necho BACKUP_OK > /var/tmp/sim2/cron_daily_ok' | sudo tee /etc/cron.daily/sim2_backup.sh >/dev/null
sudo chmod +x /etc/cron.daily/sim2_backup.sh
echo '*/5 * * * * /bin/date +%F >> /var/tmp/sim2/cron_sim2.log' | sudo tee /etc/cron.d/sim2_job >/dev/null
sudo tee /etc/systemd/system/sim2-sync.service >/dev/null <<'EOF'
[Unit]
Description=Sim2 Sync Task
[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo SYNC_OK > /var/tmp/sim2/sync_ok'
[Install]
WantedBy=multi-user.target
EOF
sudo tee /etc/systemd/system/sim2-sync.timer >/dev/null <<'EOF'
[Unit]
Description=Sim2 Sync Timer
[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable sim2-sync.service >/dev/null 2>&1 || true

# T08 broken fstab swap line + 0644 swapfile + unapplied sysctl
sudo cp /etc/fstab /var/tmp/sim2/.fstab.bak
sudo dd if=/dev/zero of=/swap_sim2 bs=1M count=256 status=none
sudo chmod 0644 /swap_sim2
echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-sim2.conf >/dev/null
sudo sysctl -w vm.swappiness=60 >/dev/null
echo "/swap_sim2 none swap defaults, pri=20 0 0" | sudo tee -a /etc/fstab >/dev/null

# T10 conflicting Signed-By APT entries
sudo cp /etc/ssl/certs/ca-certificates.crt /etc/apt/keyrings/sim2_a.crt 2>/dev/null || true
echo 'deb [signed-by=/etc/apt/keyrings/sim2_a.crt] http://127.0.0.1:9999/dummy resolute main' | sudo tee /etc/apt/sources.list.d/sim2_dup.list >/dev/null
cat <<'EOF' | sudo tee /etc/apt/sources.list.d/sim2_dup.sources >/dev/null
Types: deb
URIs: http://127.0.0.1:9999/dummy
Suites: resolute
Components: main
Signed-By: /etc/apt/keyrings/other_missing.gpg
EOF

# T11 disk leaks (open deleted FD + 64 exhausted inodes)
dd if=/dev/zero of=/var/tmp/sim2/logs.img bs=1M count=50 status=none
sudo mkfs.ext4 -q -F /var/tmp/sim2/logs.img
sudo mount -o loop /var/tmp/sim2/logs.img /var/tmp/sim2/mnt_logs
sudo dd if=/dev/zero of=/var/tmp/sim2/mnt_logs/app.log bs=1M count=32 status=none
sudo bash -c 'exec 8<>/var/tmp/sim2/mnt_logs/app.log; echo $$ > /var/tmp/sim2/.leak_pid; exec sleep 7200' >/dev/null 2>&1 &
sleep 1
sudo rm -f /var/tmp/sim2/mnt_logs/app.log

dd if=/dev/zero of=/var/tmp/sim2/spool.img bs=1M count=30 status=none
sudo mkfs.ext4 -q -F -N 64 /var/tmp/sim2/spool.img
sudo mount -o loop /var/tmp/sim2/spool.img /var/tmp/sim2/mnt_spool
sudo mkdir -p /var/tmp/sim2/mnt_spool/queue
for i in $(seq 1 80); do sudo touch "/var/tmp/sim2/mnt_spool/queue/q_$i" 2>/dev/null || break; done

# T12 expired user + broken SSH perms + choked ACL mask
sudo useradd -m -s /bin/bash -e 1970-01-02 ops_user 2>/dev/null || sudo usermod -e 1970-01-02 ops_user
sudo mkdir -p /home/ops_user/.ssh
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAISim2DummyKeyForPermissionsCheck123456 ops@ws' | sudo tee /home/ops_user/.ssh/authorized_keys >/dev/null
sudo chown -R ops_user:ops_user /home/ops_user/.ssh
sudo chmod 0755 /home/ops_user/.ssh
sudo chmod 0666 /home/ops_user/.ssh/authorized_keys
echo "ACL_SECRET" | sudo tee /srv/sim2_acl/secret.txt >/dev/null
sudo setfacl -m u:ops_user:rw /srv/sim2_acl/secret.txt
sudo chmod 0600 /srv/sim2_acl/secret.txt

# T14 broken nftables config
cat <<'EOF' > /var/tmp/sim2/broken_nft.conf
#!/usr/sbin/nft -f
table inet filter {
    chain input {
        type filter hook input priority filter; policy accept;
        oifname "lo" masquerade
    }
}
table inet nat {
    chain prerouting {
        type nat hook prerouting priority dstnat;
        tcp dport 8080 dnat to 127.0.0.1:9001
    }
}
EOF
sudo modprobe dummy numdummies=2

# T15 mismatched iSCSI IQN
echo "InitiatorName=iqn.2026-12.local.sim2:wrong-client" | sudo tee /etc/iscsi/initiatorname.iscsi >/dev/null 2>&1 || true
sudo systemctl restart iscsid 2>/dev/null || true

# T16 SAN-stripped cert + ignored CA filename
(
    cd /etc/sim2_tls
    sudo openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca.key 2>/dev/null
    sudo openssl req -x509 -new -key ca.key -days 3650 -out ca.crt -subj "/CN=Sim2 Root CA" \
      -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" 2>/dev/null
    sudo openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out web.key 2>/dev/null
    sudo openssl req -new -key web.key -out web.csr -subj "/CN=portal.sim2.local" \
      -addext "subjectAltName=DNS:portal.sim2.local,IP:127.0.0.1" 2>/dev/null
    sudo openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out web.crt -days 30 2>/dev/null
    sudo cp ca.crt /usr/local/share/ca-certificates/sim2-ca.pem
    sudo update-ca-certificates >/dev/null 2>&1
    sudo chmod 0600 ca.key web.key
)

# T18 broken Nginx config
cat <<'EOF' > /var/tmp/sim2/ub_srv.py
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = f"path={self.path}\nX-Forwarded-For={self.headers.get('X-Forwarded-For')}\nX-Forwarded-Proto={self.headers.get('X-Forwarded-Proto')}\n"
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())
    def log_message(self, *a): pass
ThreadingHTTPServer(("127.0.0.1", 9001), H).serve_forever()
EOF
python3 /var/tmp/sim2/ub_srv.py >/dev/null 2>&1 & echo $! > /var/tmp/sim2/.p9001
cat <<'EOF' | sudo tee /etc/nginx/conf.d/sim2-lb.conf >/dev/null
upstream sim2_pool {
    server 127.0.0.1:9001;
}
server {
    listen 443 ssl;
    http2 on;
    server_name portal.sim2.local;
    ssl_certificate /etc/sim2_tls/web.crt;
    ssl_certificate_key /etc/sim2_tls/web.key;
    location /api/ {
        proxy_pass http://sim2_pool/;
    }
}
EOF
sudo systemctl restart nginx 2>/dev/null || true

echo "$PRIV_IF" > /var/tmp/sim2/.priv_if
echo "ubuntu-node outages injected. Start your 120-minute timer (do rocky T02 reboot FIRST)."
```

---

## Incident Tickets (18 Tasks — 100 Points Total)

### T01 (`rocky-node` — 7 Points)
`lv_store` reports `1000M` in `lvs` while `df -h /mnt/sim2_store` still shows `500M`. Expand the mounted `XFS` filesystem online to consume the full LV, and mount the existing snapshot `lv_store_snap` read-only at `/mnt/sim2_snap` so `/mnt/sim2_snap/seed.txt` reads `STORE_V1`.

### T02 (`rocky-node` — 5 Points)
*(Recommended: complete this reboot task FIRST.)* Apply `/etc/sysctl.d/99-sim2-router.conf` (`ip_forward = 1`) live, block kernel module `cramfs` unconditionally, change persistent kernel argument `sim2_debug=0` to `sim2_debug=1`, and reset `sim2_rescue`'s forgotten password to `RescueSim2!` during boot recovery while keeping SELinux enforcing and `/etc/shadow` labeled properly.

### T03 (`ubuntu-node` — 5 Points)
Inside `/srv/prod_git`, resolve repository ownership/trust cleanly, recover the discarded commit containing `hotfix.conf` (`HOTFIX=1`) onto `main`, apply the stashed change (`STASH_FEATURE=1` in `base.conf`), and commit cleanly leaving zero uncommitted changes.

### T04 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
Fix `/etc/netplan/99-sim2-priv.yaml` (`0600`, remove deprecated `gateway4:` while preserving `192.168.56.11/24` on `<PRIV_IF>`). On `rocky-node`, configure Chrony to serve `192.168.56.0/24` (`local stratum 10` if air-gapped) with NTP open persistently in the firewall. Sync `ubuntu-node` Chrony cleanly against `192.168.56.12`.

### T05 (`rocky-node` — 5 Points)
Restore user `deploy` into both supplementary groups `devs` and `ops_only`. Repair `/etc/sudoers.d/` so `deploy` can run `/usr/bin/systemctl status sshd` without a password, winning over any conflicting catch-all override, with full `sudoers` validation passing.

### T06 (`ubuntu-node` — 5 Points)
Fix `/etc/cron.daily/sim2_backup.sh` so `run-parts --test /etc/cron.daily` selects it, repair `/etc/cron.d/sim2_job` so it parses and formats dates cleanly as `root`, disable `sim2-sync.service`, enable and start `sim2-sync.timer`, and run `sim2-sync.service` once so `/var/tmp/sim2/sync_ok` exists.

### T07 (`rocky-node` — 5 Points)
Diagnose and repair `sim2-api.service` so it runs cleanly (`active (running)`), enforcing `MemoryMax=128M` and `CPUQuota=30%`.

### T08 (`ubuntu-node` — 6 Points)
Repair the malformed swap line in `/etc/fstab`, secure and activate `/swap_sim2` (`256M`, `0600`, priority `20`), and apply `/etc/sysctl.d/99-sim2.conf` (`vm.swappiness = 10`) so `findmnt --verify`, `mount -a`, and `swapon -a` all pass.

### T09 (`rocky-node` [4 pts] + `ubuntu-node` [2 pts] — 6 Points)
On `rocky-node`, override `/etc/ssh/sshd_config.d/40-legacy.conf` so effective OpenSSH config enforces `PermitRootLogin no`, `PasswordAuthentication no`, and `GatewayPorts yes`. On `ubuntu-node`, run a loopback HTTP server on `127.0.0.1:3078` and maintain a background reverse tunnel forwarding `rocky-node` `0.0.0.0:9078` -> `ubuntu-node` `127.0.0.1:3078`.

### T10 (`ubuntu-node` [2 pts] + `rocky-node` [3 pts] — 5 Points)
On `ubuntu-node`, remove the conflicting duplicate APT sources (`sim2_dup.list` / `sim2_dup.sources`) so `sudo apt-get update` finishes cleanly with zero conflict errors. On `rocky-node`, remove or disable `sim2-broken.repo` so `sudo dnf makecache` succeeds, and install `socat`.

### T11 (`ubuntu-node` — 5 Points)
Reclaim the ~32 MiB stranded inside `/var/tmp/sim2/mnt_logs` without unmounting it (`< 10` MiB used), and clear the inode exhaustion on `/var/tmp/sim2/mnt_spool` so `/var/tmp/sim2/mnt_spool/healthy.flag` containing `READY` exists.

### T12 (`ubuntu-node` — 5 Points)
Clear `ops_user`'s expiration date, repair its `~/.ssh` and `authorized_keys` permissions for valid key login, and restore `ops_user`'s effective read/write permission on `/srv/sim2_acl/secret.txt`.

### T13 (`rocky-node` — 5 Points)
Repair Apache `httpd` on TCP port `8096` keeping SELinux `Enforcing` and firewall open persistently so `http://192.168.56.12:8096/` returns `SIM2_PORTAL_OK` and `http://192.168.56.12:8096/backend` returns `BACKEND_9001`.

### T14 (`ubuntu-node` [3 pts] + `rocky-node` [3 pts] — 6 Points)
On `ubuntu-node`, repair `/var/tmp/sim2/broken_nft.conf` into `/var/tmp/sim2/fixed_nft.conf` so `sudo nft -c -f` succeeds, and configure persistent `bond0` (`active-backup`, `mii-monitor-interval: 100`, `up-delay: 200`, `10.230.1.11/24`) over `dummy0` and `dummy1`. On `rocky-node`, activate `bond0`'s slave port connections persistently, prove live failover (`Link Failure Count >= 1`), and add cross-zone `firewalld` policy `sim2-policy` (`internal` -> `external`, target `ACCEPT`).

### T15 (`rocky-node` [3 pts] + `ubuntu-node` [4 pts] — 7 Points)
On `rocky-node`, repair `/etc/exports.d/sim2.exports` for `192.168.56.11` (`rw`, no space before `(`) and open NFSv4 and iSCSI target ports persistently in `firewalld`. On `ubuntu-node`, mount `192.168.56.12:/srv/sim2_nfs` persistently at `/mnt/sim2_nfs` (`_netdev,nofail`, writing `WRITE_OK` into `write_ok.txt`), fix the iSCSI initiator IQN mismatch, log in to `iqn.2026-12.local.sim2:lun1` (`node.startup = automatic`), format `ext4`, mount persistently by `UUID` + `_netdev,nofail` at `/mnt/sim2_iscsi`, and create `/mnt/sim2_iscsi/ok.txt`.

### T16 (`ubuntu-node` — 5 Points)
Re-sign `/etc/sim2_tls/web.csr` with `ca.crt`/`ca.key` into `/etc/sim2_tls/web.crt` (`CA:FALSE`, `serverAuth`, preserving `DNS:portal.sim2.local,IP:127.0.0.1`), install `ca.crt` cleanly into the OS trust store (removing the ignored `.pem` copy), and verify `openssl verify -verify_hostname portal.sim2.local -verify_ip 127.0.0.1 /etc/sim2_tls/web.crt` passes with no `-CAfile`.

### T17 (`rocky-node` — 5 Points)
Repair `/etc/containers/systemd/sim2-web.container` (fully qualified `docker.io/library/nginx:latest`, SELinux `:ro,Z`, `TimeoutStartSec=180`) so the Quadlet serves `SIM2_QUAD_OK` on `127.0.0.1:8086`. Start and enable autostart on `libvirt`'s `default` virtual network.

### T18 (`ubuntu-node` [4 pts] + `rocky-node` [3 pts] — 7 Points)
On `ubuntu-node`, repair `/etc/nginx/conf.d/sim2-lb.conf` so `GET /api/test` forwards `/api/test` intact with `X-Forwarded-For` and `X-Forwarded-Proto=https` using the repaired cert from T16 (trusted with no `-k`). On `rocky-node`, build valid concatenated `/etc/haproxy/certs/sim2.pem` (`0600`), add `option forwardfor`, enable `haproxy_connect_any` persistently (`8443/tcp` is already in `http_port_t`; label any extra ports you add), open `8443/tcp` in `firewalld`, and run HAProxy serving `https://127.0.0.1:8443/`.

---

## Grading Scripts

### Grader A — Run on `ubuntu-node` (49 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim2_ubuntu.sh
#!/usr/bin/env bash
score=0

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 5 "T03: /srv/prod_git ownership/trust clean, hotfix.conf and STASH_FEATURE=1 committed" bash -c '
    cd /srv/prod_git &&
    [ -z "$(git status --porcelain)" ] &&
    grep -qx "HOTFIX=1" hotfix.conf &&
    grep -qx "STASH_FEATURE=1" base.conf
'
check 3 "T04_u: Netplan 0600 valid (no gateway4) and chrony synced to .12" bash -c '
    [ "$(stat -c %a /etc/netplan/99-sim2-priv.yaml)" = "600" ] &&
    ! grep -q "gateway4:" /etc/netplan/99-sim2-priv.yaml &&
    sudo netplan generate &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal" &&
    chronyc -N sources | grep -qE "^\^\*"
'
check 5 "T06: run-parts picks sim2_backup, cron.d fixed, sim2-sync.timer active" bash -c '
    run-parts --test /etc/cron.daily | grep -q "sim2_backup" &&
    [ ! -e /etc/cron.daily/sim2_backup.sh ] &&
    grep -qE "^\*/5\s+\*\s+\*\s+\*\s+\*\s+root\s+.*date\s+\+\\%F" /etc/cron.d/sim2_job &&
    ! systemctl is-enabled sim2-sync.service 2>/dev/null &&
    systemctl is-enabled sim2-sync.timer | grep -qx "enabled" &&
    grep -qx "SYNC_OK" /var/tmp/sim2/sync_ok
'
check 6 "T08: fstab valid, /swap_sim2 (0600, pri=20) active, vm.swappiness=10" bash -c '
    sudo findmnt --verify &&
    [ "$(stat -c %a /swap_sim2)" = "600" ] &&
    swapon --show --noheadings | grep -qE "^/swap_sim2\s+file\s+.*\s20$" &&
    [ "$(sysctl -n vm.swappiness)" = "10" ]
'
check 2 "T09_u: Reverse tunnel -R 9078 active from ubuntu-node" \
    pgrep -af "ssh .*-R .*9078"
check 2 "T10_u: APT Signed-By conflict removed and apt-get update exits 0" bash -c '
    [ ! -e /etc/apt/sources.list.d/sim2_dup.list ] || [ ! -e /etc/apt/sources.list.d/sim2_dup.sources ] &&
    out=$(sudo apt-get update 2>&1) &&
    ! echo "$out" | grep -qi "Conflicting values set for option Signed-By"
'
check 5 "T11: mnt_logs reclaimed (<10M used) and mnt_spool/healthy.flag = READY" bash -c '
    mountpoint -q /var/tmp/sim2/mnt_logs &&
    [ "$(df -Pm /var/tmp/sim2/mnt_logs | awk "NR==2{print \$3}")" -lt 10 ] &&
    grep -qx "READY" /var/tmp/sim2/mnt_spool/healthy.flag
'
check 5 "T12: ops_user unexpired, SSH perms 700/600, ACL secret.txt writable" bash -c '
    f8=$(sudo grep "^ops_user:" /etc/shadow | cut -d: -f8) &&
    { [ -z "$f8" ] || [ "$f8" = "-1" ]; } &&
    [ "$(stat -c %a /home/ops_user/.ssh)" = "700" ] &&
    [ "$(stat -c %a /home/ops_user/.ssh/authorized_keys)" = "600" ] &&
    sudo -u ops_user test -w /srv/sim2_acl/secret.txt
'
check 3 "T14_u: fixed_nft.conf passes nft -c -f and bond0 active (10.230.1.11/24)" bash -c '
    sudo nft -c -f /var/tmp/sim2/fixed_nft.conf &&
    ip -br addr show bond0 | grep -q "10.230.1.11/24" &&
    grep -q "active-backup" /proc/net/bonding/bond0
'
check 4 "T15_u: NFS /mnt/sim2_nfs writable and iSCSI /mnt/sim2_iscsi mounted by UUID + _netdev" bash -c '
    grep -qx "WRITE_OK" /mnt/sim2_nfs/write_ok.txt &&
    mountpoint -q /mnt/sim2_iscsi &&
    [ -f /mnt/sim2_iscsi/ok.txt ] &&
    iscsi_dev=$(findmnt -no SOURCE /mnt/sim2_iscsi) &&
    u=$(blkid -s UUID -o value "$iscsi_dev") &&
    grep -q "UUID=$u" /etc/fstab &&
    grep -q "_netdev" /etc/fstab &&
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.sim2:lun1"
'
check 5 "T16: web.crt SAN and ca.crt trusted in OS store without -CAfile" bash -c '
    [ ! -e /usr/local/share/ca-certificates/sim2-ca.pem ] &&
    openssl verify -verify_hostname portal.sim2.local -verify_ip 127.0.0.1 /etc/sim2_tls/web.crt
'
check 4 "T18_u: Nginx HTTPS preserves /api/test with forwarding headers (no -k)" bash -c '
    sudo nginx -t &&
    out=$(curl -s --resolve portal.sim2.local:443:127.0.0.1 https://portal.sim2.local/api/test) &&
    echo "$out" | grep -qx "path=/api/test" &&
    echo "$out" | grep -qx "X-Forwarded-Proto=https" &&
    echo "$out" | grep -qE "^X-Forwarded-For=.+"
'

echo "----------------------------------------"
echo "UBUNTU-NODE SCORE: $score / 49"
EOF
chmod +x /var/tmp/verify_sim2_ubuntu.sh
/var/tmp/verify_sim2_ubuntu.sh
```

### Grader B — Run on `rocky-node` (51 Points)

```bash
cat <<'EOF' > /var/tmp/verify_sim2_rocky.sh
#!/usr/bin/env bash
score=0

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 7 "T01: lv_store XFS expanded online (>=900M) and lv_store_snap mounted at /mnt/sim2_snap" bash -c '
    [ "$(df -Pm /mnt/sim2_store | awk "NR==2{print \$2}")" -ge 900 ] &&
    grep -qx "STORE_V1" /mnt/sim2_snap/seed.txt
'
check 5 "T02: ip_forward=1, cramfs blocked, sim2_debug=1, sim2_rescue auth + shadow_t" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    ! sudo modprobe cramfs 2>/dev/null &&
    grep -qw "sim2_debug=1" /proc/cmdline &&
    ls -Z /etc/shadow | grep -q "shadow_t" &&
    sudo -u nobody python3 - <<'\''PY'\''
import os, pty, select, time
pid, fd = pty.fork()
if pid == 0:
    os.environ["LC_ALL"] = "C"
    os.execv("/bin/su", ["/bin/su", "-s", "/bin/sh", "-c", "true", "sim2_rescue"])
buf, sent, deadline = b"", False, time.time() + 8
while time.time() < deadline:
    r, _, _ = select.select([fd], [], [], 0.5)
    if not r: continue
    try: chunk = os.read(fd, 1024)
    except OSError: break
    if not chunk: break
    buf += chunk
    if not sent and b"assword:" in buf:
        os.write(fd, b"RescueSim2!\n"); sent = True
_, st = os.waitpid(pid, 0)
assert os.WIFEXITED(st) and os.WEXITSTATUS(st) == 0
PY
'
check 3 "T04_r: Chrony server allows .56.0/24 and ntp open permanently" bash -c '
    grep -q "192.168.56.0/24" /etc/chrony.conf &&
    sudo firewall-cmd --permanent --list-services | grep -qw "ntp"
'
check 5 "T05: deploy in devs & ops_only, valid sudoers, NOPASSWD systemctl status sshd" bash -c '
    id -nG deploy | grep -qw devs && id -nG deploy | grep -qw ops_only &&
    [ ! -e /etc/sudoers.d/deploy.conf ] &&
    sudo visudo -c &&
    sudo -l -U deploy | grep -q "NOPASSWD: /usr/bin/systemctl status sshd" &&
    sudo -u deploy sudo -n /usr/bin/systemctl status sshd
'
check 5 "T07: sim2-api.service active with MemoryMax=128M and CPUQuota=30%" bash -c '
    systemctl is-active sim2-api.service | grep -qx "active" &&
    [ "$(systemctl show -p MemoryMax --value sim2-api.service)" = "134217728" ] &&
    [ "$(systemctl show -p CPUQuotaPerSecUSec --value sim2-api.service)" = "300ms" ]
'
check 4 "T09_r: sshd -T enforces PermitRootLogin no, PasswordAuthentication no, GatewayPorts yes" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T | grep -qx "gatewayports yes"
'
check 3 "T10_r: sim2-broken.repo fixed (dnf makecache succeeds) and socat installed" bash -c '
    sudo dnf makecache -q && rpm -q socat
'
check 5 "T13: SELinux Enforcing, httpd 8096 serves SIM2_PORTAL_OK & BACKEND_9001" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    sudo restorecon -Rv /srv/sim2_portal >/dev/null &&
    curl -s http://127.0.0.1:8096/ | grep -qx "SIM2_PORTAL_OK" &&
    curl -s http://127.0.0.1:8096/backend | grep -qx "BACKEND_9001" &&
    sudo firewall-cmd --permanent --list-ports | grep -qw "8096/tcp"
'
check 3 "T14_r: bond0 has 2 active slaves (failover >=1) and sim2-policy configured" bash -c '
    [ "$(grep -c "MII Status: up" /proc/net/bonding/bond0)" -ge 3 ] &&
    awk "/Link Failure Count:/{s+=\$NF} END{exit !(s>=1)}" /proc/net/bonding/bond0 &&
    sudo firewall-cmd --info-policy sim2-policy | grep -q "ACCEPT"
'
check 3 "T15_r: /srv/sim2_nfs exported rw to .11 (no space bug) and nfs/iscsi-target open" bash -c '
    ! grep -qE "192\.168\.56\.11\s+\(" /etc/exports.d/sim2.exports &&
    sudo exportfs -v | grep "/srv/sim2_nfs" | grep -q "192.168.56.11" &&
    sudo exportfs -v | grep "/srv/sim2_nfs" | grep -qE "(^|,|\()rw(,|\))" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "nfs" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "iscsi-target"
'
check 5 "T17: sim2-web Quadlet serves SIM2_QUAD_OK on 8086 and libvirt default net active+autostart" bash -c '
    systemctl is-active sim2-web.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8086/ | grep -qx "SIM2_QUAD_OK" &&
    sudo virsh net-list | grep -qw "default" &&
    sudo virsh net-info default | grep -qiE "Autostart:\s+yes"
'
check 3 "T18_r: HAProxy 8443 active with 0600 PEM, X-Forwarded-For, and haproxy_connect_any on" bash -c '
    [ "$(stat -c %a /etc/haproxy/certs/sim2.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ] &&
    sudo firewall-cmd --permanent --list-ports | grep -qw "8443/tcp" &&
    curl -sk https://127.0.0.1:8443/ | grep -q "BACKEND_9001" &&
    curl -sk https://127.0.0.1:8443/ | grep -qE "X-Forwarded-For=127\.0\.0\.1"
'

echo "----------------------------------------"
echo "ROCKY-NODE SCORE: $score / 51"
EOF
chmod +x /var/tmp/verify_sim2_rocky.sh
/var/tmp/verify_sim2_rocky.sh
```

Combined score: `UBUNTU-NODE SCORE + ROCKY-NODE SCORE = TOTAL / 100` (`>= 67` = pass).

---

## Cleanup

Roll both VMs back to your pre-exam `pre-mocks` snapshots after recording your score.