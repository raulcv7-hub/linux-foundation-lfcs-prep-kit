# Exam 06: Networking — Dual-Stack IP, DNS, `chrony`, `tcpdump`, OpenSSH, Firewalls/NAT, Routing, Bonding, and Proxies

- Format: Live performance-based assessment (8 tasks, 100 points total)
- Time limit: 60 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (`192.168.56.11`, Ubuntu 26.04 LTS) and `rocky-node` (`192.168.56.12`, Rocky / AlmaLinux 10) linked on second private interface `<PRIV_IF>`
- Rules:
  - Take VM snapshots and keep a direct hypervisor console open before modifying SSH, firewalls, or network profiles.
  - Offline only: use locally installed `man`, `help`, `/usr/share/doc/`, and CLI utilities.
  - Keep `nginx` on ports `80`/`443` and `haproxy` on ports `8480`/`8443` running simultaneously so both are graded together.
  - Ensure `nginx`, `haproxy`, `socat`, `chrony`, `tcpdump`, and `python3` are installed before starting (stop `apache2`/`httpd` if running so ports `80`/`443` are free).

---

## Pre-Exam Setup

Set `PEER_IP` to the peer VM (`192.168.56.12` on `ubuntu-node`, or `192.168.56.11` on `rocky-node`), then run once on the graded VM:

```bash
export PEER_IP=192.168.56.12

for p in /var/tmp/exam06/.p*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo systemctl stop apache2 httpd 2>/dev/null || true
sudo rm -rf /var/tmp/exam06
sudo mkdir -p /var/tmp/exam06/tls /etc/haproxy/certs
sudo chmod 0777 /var/tmp/exam06 /var/tmp/exam06/tls
echo "$PEER_IP" > /var/tmp/exam06/.peer_ip

sudo modprobe dummy numdummies=3

cat <<'EOF' > /var/tmp/exam06/backend.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
name, port = sys.argv[1], int(sys.argv[2])
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200); self.end_headers(); self.wfile.write(b"OK\n"); return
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

python3 /var/tmp/exam06/backend.py loop9077 9077 & echo $! > /var/tmp/exam06/.p9077
python3 /var/tmp/exam06/backend.py app1 9001 & echo $! > /var/tmp/exam06/.p9001
python3 /var/tmp/exam06/backend.py app2 9002 & echo $! > /var/tmp/exam06/.p9002
python3 /var/tmp/exam06/backend.py app3 9003 & echo $! > /var/tmp/exam06/.p9003

openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/exam06/tls/lb.key \
  -out /var/tmp/exam06/tls/lb.crt \
  -subj "/CN=lb.exam06.local" \
  -addext "subjectAltName=DNS:lb.exam06.local,IP:127.0.0.1" 2>/dev/null
sudo chmod 0600 /var/tmp/exam06/tls/lb.key

sudo cp /etc/hosts /var/tmp/exam06/.hosts.bak
sudo cp /etc/ssh/sshd_config /var/tmp/exam06/.sshd.bak

echo "Exam 06 setup complete. Start your 60-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — Dual-Stack Static IP, Host Lookup, and `chrony` (15 Points)

1. Persist static dual-stack addresses on `<PRIV_IF>` (leaving Adapter 1 NAT untouched):
   - `ubuntu-node`: `192.168.56.11/24`, `2001:db8:56::11/64`, DNS `1.1.1.1`, search `exam06.local`.
   - `rocky-node`: `192.168.56.12/24`, `2001:db8:56::12/64`, DNS `1.1.1.1`, search `exam06.local`.
2. Add the peer mapping for `peer06.exam06.local` (`peer06`) into `/etc/hosts` so `getent hosts peer06.exam06.local` resolves cleanly.
3. Configure `chrony` persistently (enabled and active):
   - `rocky-node`: allow `192.168.56.0/24` (with `local stratum 10` if air-gapped) and permit NTP UDP `123` persistently in `firewalld`.
   - `ubuntu-node`: sync cleanly against `192.168.56.12` (showing `Leap status : Normal` and an active `^*` source).

### Task 2 — Network Triage Report (10 Points)

Without modifying port `9077`, inspect the running host and write `/var/tmp/exam06/net_triage.txt` in exact `key=value` format:

- `listen_9077_bind=<exact_bind_IP_for_TCP_9077>`
- `route_to_peer_dev=<egress_NIC_name_for_PEER_IP>`
- `mtu_1472_df_ok=<yes|no>`
- `tcpdump_numeric_flag=<flag_disabling_both_DNS_and_port_name_resolution>`

### Task 3 — OpenSSH Hardening, Chrooted SFTP, and Local Tunnel (15 Points)

1. Ensure the resolved effective OpenSSH server policy enforces `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, and `MaxAuthTries 3` persistently (keeping SSH active).
2. Create group `exam06_sftpg` and account `exam06_sftp` (`-m`, `nologin` shell, in `exam06_sftpg`). Configure SFTP-only chroot access rooted at `/srv/exam06_sftp/%u` with forwarding disabled and writable subdirectory `/srv/exam06_sftp/exam06_sftp/upload`.
3. Create an Ed25519 keypair `~/.ssh/exam06_ed25519` (`0600`) authorized for your normal user on localhost (or peer), add a `~/.ssh/config` (`0600`) stanza named `loop06` using that key exclusively, and run a background local tunnel forwarding `127.0.0.1:8077` -> remote `127.0.0.1:9077` so `curl -s http://127.0.0.1:8077/` returns `backend=loop9077`.

### Task 4 — Host Firewalls, Forwarding, NAT, and `nftables` (15 Points)

1. Persist `net.ipv4.ip_forward = 1` in `/etc/sysctl.d/99-exam06-fwd.conf` and apply live.
2. Complete the firewall section matching your active VM:
   - `ubuntu-node`: enable `ufw` (`default deny incoming`, allow `OpenSSH`, rate-limit `22/tcp`, allow `80,443,8080,8443,8480/tcp`, allow routed traffic inbound on `<PRIV_IF>`), configure `/etc/ufw/before.rules` NAT redirecting `8088` -> `9077` with masquerade, and save a valid dual-stack ruleset file `/var/tmp/exam06/exam06_nft.conf` (`inet filter` + `inet nat` with DNAT and ICMPv6 permitted) passing syntax validation.
   - `rocky-node`: configure persistent and active `firewalld` rules opening `80/tcp`, `443/tcp`, `8443/tcp`, `8480/tcp`, adding a rich rule allowing `8092/tcp` strictly from `192.168.56.11`, enabling masquerade, forwarding `8088/tcp` to local `9077`, and creating cross-zone forwarding policy `exam06-policy` (`internal` -> `external`, target `ACCEPT`, masquerade).

### Task 5 — Persistent Static Route (10 Points)

Configure a persistent static route to `172.30.10.0/24` via `192.168.56.1` with metric `250` on `<PRIV_IF>` and activate it live.

### Task 6 — NIC Bonding (`bond0`) and Linux Bridge (`br0`) (15 Points)

Using `dummy0`, `dummy1`, and `dummy2`:

1. Configure persistent `bond0` (`active-backup`, `miimon=100`, `primary=dummy0`, `updelay=200`, `downdelay=200`, IP `10.220.1.10/24`) over `dummy0` and `dummy1` with zero IP addresses on `dummy0`/`dummy1`. Trigger a failover by bringing `dummy0` down, confirm `dummy1` becomes active and failure count increments, then bring `dummy0` back up.
2. Configure persistent `br0` (`stp` disabled, `forward-delay 0`, IP `10.220.2.10/24`) bridging `dummy2` with zero IP address on `dummy2`.

### Task 7 — Nginx HTTPS Reverse Proxy and Load Balancer (10 Points)

Create `/etc/nginx/conf.d/exam06-lb.conf` (enabled and active on `80` and `443`, disabling conflicting default sites; on `rocky-node`, ensure SELinux allows outbound proxy connections):

- Upstream `exam06_pool`: `127.0.0.1:9001` (`weight=2 max_fails=2 fail_timeout=15s`), `127.0.0.1:9002` (`weight=1 max_fails=2 fail_timeout=15s`), `127.0.0.1:9003` (`backup`), `keepalive 16`.
- Port `80` (`server_name lb.exam06.local`) redirects `301` to `https://$host$request_uri`.
- Port `443` terminates TLS with `/var/tmp/exam06/tls/lb.crt` and `/var/tmp/exam06/tls/lb.key` with HTTP/2 enabled:
  - `location /api/` preserves `/api/...` intact.
  - `location /strip/` strips `/strip/` before forwarding.
  - Both pass `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.

### Task 8 — HAProxy HTTPS Load Balancer and Admin Socket (10 Points)

Run HAProxy concurrently alongside Nginx on ports `8480` and `8443` (enabled and active):

- Create `/etc/haproxy/certs/exam06.pem` (`0600`) containing certificate and private key combined.
- Configure `/etc/haproxy/haproxy.cfg` with admin socket `/run/haproxy/admin.sock` (`mode 660 level admin expose-fd listeners`), `option forwardfor`, frontend `exam06_front` binding `*:8480` (`301` redirect to HTTPS) and `*:8443` TLS, backend `exam06_backend` (`balance leastconn`, `option httpchk GET /health`, `http-check expect status 200`, `9001`, `9002`, and `9003 backup`), and stats page on `127.0.0.1:8404/stats`.
- On SELinux-enforcing `rocky-node`, ensure `8480/tcp` and `8404/tcp` are labeled persistently under `http_port_t` and `haproxy_connect_any` is enabled persistently.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam06.sh
#!/usr/bin/env bash
score=0
PEER_IP=$(cat /var/tmp/exam06/.peer_ip)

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
check 5 "T1.1: Dual-stack 192.168.56.x/24 and 2001:db8:56::x/64 active" bash -c '
    ip -br addr | grep -qE "192\.168\.56\.(11|12)/24" &&
    ip -br addr | grep -qE "2001:db8:56::(11|12)/64"
'
check 5 "T1.2: /etc/hosts resolves peer06.exam06.local via getent" bash -c '
    getent hosts peer06.exam06.local | grep -qE "^192\.168\.56\.(11|12)"
'
check 5 "T1.3: chrony enabled, Leap status Normal, synced source active" bash -c '
    { systemctl is-enabled chrony >/dev/null 2>&1 || systemctl is-enabled chronyd >/dev/null 2>&1; } &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal" &&
    chronyc -N sources | grep -qE "^\^\*"
'

# Task 2 (10 pts)
check 10 "T2: net_triage.txt matches live bind IP, route dev, MTU check, and -nn" bash -c '
    f=/var/tmp/exam06/net_triage.txt
    exp_dev=$(ip -o route get "$PEER_IP" | awk "{for(i=1;i<=NF;i++) if(\$i==\"dev\"){print \$(i+1); exit}}")
    grep -qx "listen_9077_bind=127.0.0.1" "$f" &&
    grep -qx "route_to_peer_dev=$exp_dev" "$f" &&
    grep -qE "^mtu_1472_df_ok=(yes|no)$" "$f" &&
    grep -qx "tcpdump_numeric_flag=nn" "$f"
'

# Task 3 (15 pts)
check 8 "T3.1: Effective sshd -T hardened and SFTP chroot valid" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo sshd -T | grep -qx "kbdinteractiveauthentication no" &&
    sudo sshd -T | grep -qx "maxauthtries 3" &&
    sudo sshd -T -C user=exam06_sftp,addr=127.0.0.1 | grep -qx "forcecommand internal-sftp" &&
    sudo sshd -T -C user=exam06_sftp,addr=127.0.0.1 | grep -qx "chrootdirectory /srv/exam06_sftp/%u" &&
    [ "$(stat -c "%a %U %G" /srv/exam06_sftp)" = "755 root root" ] &&
    [ "$(stat -c "%a %U %G" /srv/exam06_sftp/exam06_sftp)" = "755 root root" ] &&
    [ "$(stat -c "%U" /srv/exam06_sftp/exam06_sftp/upload)" = "exam06_sftp" ]
'
check 7 "T3.2: ~/.ssh/config loop06 (0600) and -L 8077->9077 active" bash -c '
    [ "$(stat -c %a ~/.ssh/config)" = "600" ] &&
    grep -q "IdentitiesOnly yes" ~/.ssh/config &&
    curl -s http://127.0.0.1:8077/ | grep -qx "backend=loop9077"
'

# Task 4 (15 pts)
check 5 "T4.1: net.ipv4.ip_forward=1 active and persisted" bash -c '
    [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] &&
    grep -rqE "^\s*net\.ipv4\.ip_forward\s*=\s*1" /etc/sysctl.d/
'
if command -v apt >/dev/null 2>&1; then
    check 10 "T4.2 (Ubuntu): ufw active + limit + before.rules NAT + valid exam06_nft.conf" bash -c '
        sudo ufw status | grep -q "Status: active" &&
        sudo ufw status | grep -q "LIMIT" &&
        sudo ufw status | grep -q "ALLOW FWD" &&
        sudo grep -q "8088" /etc/ufw/before.rules &&
        sudo nft -c -f /var/tmp/exam06/exam06_nft.conf
    '
else
    check 10 "T4.2 (Rocky): firewalld permanent + runtime ports, rich rule, masquerade, forward, policy" bash -c '
        sudo firewall-cmd --list-ports | grep -qw "80/tcp" &&
        sudo firewall-cmd --permanent --list-ports | grep -qw "80/tcp" &&
        sudo firewall-cmd --permanent --list-ports | grep -qw "8443/tcp" &&
        sudo firewall-cmd --permanent --list-ports | grep -qw "8480/tcp" &&
        sudo firewall-cmd --list-rich-rules | grep -q "8092" &&
        sudo firewall-cmd --permanent --list-rich-rules | grep -q "8092" &&
        sudo firewall-cmd --query-masquerade &&
        sudo firewall-cmd --list-forward-ports | grep -q "port=8088:proto=tcp:toport=9077" &&
        sudo firewall-cmd --permanent --list-forward-ports | grep -q "port=8088:proto=tcp:toport=9077" &&
        sudo firewall-cmd --info-policy exam06-policy | grep -q "ACCEPT" &&
        sudo firewall-cmd --info-policy exam06-policy | grep -q "masquerade: yes"
    '
fi

# Task 5 (10 pts)
check 10 "T5: Persistent static route 172.30.10.0/24 metric 250 active" bash -c '
    ip route show 172.30.10.0/24 | grep -q "metric 250" &&
    { grep -rq "172.30.10.0/24" /etc/netplan/ 2>/dev/null ||
      sudo grep -rq "172.30.10.0/24" /etc/NetworkManager/system-connections/ 2>/dev/null; }
'

# Task 6 (15 pts)
check 8 "T6.1: bond0 active-backup (10.220.1.10/24), zero IPs on slaves, failover >=1" bash -c '
    ip -br addr show bond0 | grep -q "10.220.1.10/24" &&
    ! ip -4 addr show dummy0 | grep -q "inet " &&
    ! ip -4 addr show dummy1 | grep -q "inet " &&
    grep -q "active-backup" /proc/net/bonding/bond0 &&
    awk "/Link Failure Count:/{s+=\$NF} END{exit !(s>=1)}" /proc/net/bonding/bond0
'
check 7 "T6.2: br0 (10.220.2.10/24) bridges dummy2 with zero IP on dummy2" bash -c '
    ip -br addr show br0 | grep -q "10.220.2.10/24" &&
    ip link show master br0 | grep -q "dummy2" &&
    ! ip -4 addr show dummy2 | grep -q "inet "
'

# Task 7 (10 pts)
check 10 "T7: Nginx enabled/active, HTTPS 443 HTTP/2, 301 redirect, /api vs /strip, headers" bash -c '
    systemctl is-enabled nginx | grep -qx "enabled" &&
    sudo nginx -t &&
    curl -Ik http://127.0.0.1/test 2>/dev/null | grep -qi "301" &&
    api_out=$(curl -sk --resolve lb.exam06.local:443:127.0.0.1 https://lb.exam06.local/api/users) &&
    strip_out=$(curl -sk --resolve lb.exam06.local:443:127.0.0.1 https://lb.exam06.local/strip/users) &&
    echo "$api_out" | grep -qx "path=/api/users" &&
    echo "$strip_out" | grep -qx "path=/users" &&
    echo "$api_out" | grep -qx "X-Forwarded-Proto=https" &&
    echo "$api_out" | grep -qE "^X-Forwarded-For=.+"
'

# Task 8 (10 pts)
check 10 "T8: HAProxy enabled/active, 0600 PEM, SELinux ports, 8443 TLS, stats 8404, socket UP" bash -c '
    systemctl is-enabled haproxy | grep -qx "enabled" &&
    [ "$(stat -c %a /etc/haproxy/certs/exam06.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" = "Enforcing" ]; then
        sudo semanage port -l | grep "http_port_t" | grep -qw "8480" &&
        sudo semanage port -l | grep "http_port_t" | grep -qw "8404" &&
        [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ]
    fi &&
    curl -Ik http://127.0.0.1:8480/ 2>/dev/null | grep -qi "301" &&
    curl -sk https://127.0.0.1:8443/ | grep -qE "X-Forwarded-For=.+" &&
    curl -s http://127.0.0.1:8404/stats | grep -qi "HAProxy" &&
    echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | grep "exam06_backend" | grep -q "UP"
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam06.sh
/var/tmp/verify_exam06.sh
```

---

## Cleanup

```bash
for p in /var/tmp/exam06/.p*; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
pkill -f 'ssh -fN .*8077' 2>/dev/null || true

sudo rm -f /etc/ssh/sshd_config.d/00-exam06.conf /etc/sysctl.d/99-exam06-fwd.conf /etc/nginx/conf.d/exam06-lb.conf /etc/haproxy/certs/exam06.pem
sudo cp /var/tmp/exam06/.hosts.bak /etc/hosts 2>/dev/null || true
sudo cp /var/tmp/exam06/.sshd.bak /etc/ssh/sshd_config 2>/dev/null || true
sudo userdel -r exam06_sftp 2>/dev/null || true
sudo groupdel exam06_sftpg 2>/dev/null || true
sudo rm -rf /srv/exam06_sftp

sudo systemctl stop nginx haproxy 2>/dev/null || true
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket 2>/dev/null || sudo systemctl restart sshd 2>/dev/null || true
sudo sysctl --system >/dev/null

if command -v nmcli >/dev/null 2>&1 && systemctl is-active NetworkManager >/dev/null 2>&1; then
    for c in bond0 bond0-p1 bond0-p2 br0 br0-p1 br0-port1; do sudo nmcli con del "$c" 2>/dev/null || true; done
    sudo firewall-cmd --permanent --delete-policy=exam06-policy 2>/dev/null || true
    sudo firewall-cmd --permanent --remove-masquerade --remove-port=80/tcp --remove-port=443/tcp --remove-port=8443/tcp --remove-port=8480/tcp 2>/dev/null || true
    sudo firewall-cmd --reload 2>/dev/null || true
fi
if command -v semanage >/dev/null 2>&1; then
    sudo semanage port -d -t http_port_t -p tcp 8404 2>/dev/null || true
    sudo semanage port -d -t http_port_t -p tcp 8480 2>/dev/null || true
    sudo setsebool -P httpd_can_network_connect off 2>/dev/null || true
    sudo setsebool -P haproxy_connect_any off 2>/dev/null || true
fi
sudo rm -f /etc/netplan/99-exam06-*.yaml 2>/dev/null || true
command -v netplan >/dev/null && sudo netplan apply 2>/dev/null || true
sudo modprobe -r dummy 2>/dev/null || true
sudo rm -rf /var/tmp/exam06 /var/tmp/verify_exam06.sh
```