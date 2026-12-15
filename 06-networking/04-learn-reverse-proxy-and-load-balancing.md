# Reverse Proxies and Load Balancers (`Nginx`, `HAProxy`, and `Apache`)

## 1. Reverse Proxy and Load Balancing Architecture

A forward proxy sits in front of *clients* making outbound requests. A **reverse proxy** sits in front of *origin backend servers*: clients connect only to the proxy, and the proxy terminates TCP/TLS connections, routes requests across internal backends, and returns responses. A **load balancer** distributes traffic across redundant backends while routing around unhealthy nodes automatically.

### 1.1 Layer 4 (TCP) vs. Layer 7 (HTTP)

| Property | Layer 4 (`tcp` / `stream`) | Layer 7 (`http`) |
| :--- | :--- | :--- |
| Visibility | IP addresses, ports, plus unencrypted TLS `SNI` | Full HTTP URI, `Host`, headers, cookies, methods |
| Routing capability | Port or SNI hostname | Path (`/api/`), `Host`, headers, ACL expressions |
| Header rewriting | Impossible (raw TCP forwarding) | Native (`X-Forwarded-For`, `X-Forwarded-Proto`) |
| Protocols | Any TCP stream (PostgreSQL, Redis, SSH, passthrough TLS) | HTTP/1.1, HTTP/2, WebSockets, gRPC |
| Health checks | TCP connect / banner check | Deep HTTP probes (`GET /health` expecting `200`) |
| Overhead | Lowest | Moderate (HTTP parsing, buffering, TLS offload) |

### 1.2 TLS Modes and Balancing Algorithms

- **TLS termination:** proxy decrypts HTTPS on `443` and forwards plain HTTP over a trusted internal LAN (centralizes certs and offloads TLS CPU).
- **TLS passthrough (Layer 4):** proxy inspects only the plaintext `SNI` extension inside the client's `ClientHello` and forwards raw encrypted bytes untouched to backends (requires no private keys on the proxy).
- **Re-encryption:** proxy terminates TLS, applies Layer 7 routing/WAF checks, and opens a fresh TLS session toward backends.

Balancing algorithms:
- `round-robin` / `roundrobin`: cycles sequentially across healthy backends (`weight` sends proportionally more traffic to larger nodes).
- `least_conn` / `leastconn`: picks the backend with the fewest active connections (best when request durations vary widely).
- `ip_hash` / `source`: hashes client IP for session stickiness (caveat: users behind a shared corporate NAT collapse onto one backend).

---

## 2. Nginx Reverse Proxy and Load Balancer

### 2.1 Under the Hood: Event Loop (`epoll`), `keepalive`, and Buffering

Nginx uses a lightweight master process plus non-blocking worker processes (`worker_processes auto;`) multiplexing thousands of sockets inside one **`epoll(7)`** event loop per worker (`worker_connections`). Three details prevent subtle production stalls:

1. **Upstream `keepalive` framing:** setting `keepalive 32;` in `upstream` does nothing unless locations also specify `proxy_http_version 1.1;` and `proxy_set_header Connection "";` — default `proxy_http_version 1.0` closes the backend TCP socket after every request, exhausting ephemeral ports under load.
2. **`proxy_buffering on` (default) vs `off`:** buffering reads responses rapidly from fast internal backends into memory/temp buffers so slow mobile clients do not tie up backend app workers. Disable (`proxy_buffering off;`) strictly for Server-Sent Events (SSE) or real-time streaming endpoints.
3. **Configuration paths:** Ubuntu 26.04 LTS loads `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`; Rocky/AlmaLinux 10 loads `/etc/nginx/conf.d/*.conf` only. Writing vhosts in **`/etc/nginx/conf.d/*.conf`** works identically on both distributions (disable conflicting `/etc/nginx/sites-enabled/default` on Ubuntu).

### 2.2 `upstream` Pools and Passive Health Checks

```nginx
# /etc/nginx/conf.d/app-pool.conf
upstream backend_app {
    least_conn;

    server 192.168.56.21:8080 weight=3 max_fails=3 fail_timeout=30s;
    server 192.168.56.22:8080 weight=1 max_fails=3 fail_timeout=30s;
    server 192.168.56.23:8080 backup;    # Used ONLY when all primary nodes are unavailable
    server 192.168.56.24:8080 down;      # Maintenance mode: receives zero requests

    keepalive 32;
}
```

Open-source Nginx evaluates backend health **passively**: if real client traffic hits `max_fails` errors inside `fail_timeout`, that server is bypassed for `fail_timeout` seconds (`proxy_next_upstream error timeout http_502 http_503;` also retries failed idempotent GETs seamlessly onto the next upstream node).

### 2.3 The `proxy_pass` Trailing-Slash Trap

Given client request `GET /api/v1/users`:

- **Without trailing slash** (`proxy_pass http://backend_app;`): forwards the **full original URI** -> backend receives `GET /api/v1/users`.
- **With trailing slash** (`proxy_pass http://backend_app/;`): replaces the matched `location` prefix (`/api/`) with `/` -> backend receives `GET /v1/users`.

### 2.4 TLS Termination, Forwarding Headers, and WebSockets

Both Ubuntu 26.04 LTS (`nginx 1.28.3`) and Rocky/AlmaLinux 10 (`nginx >= 1.25.1`) use standalone **`http2 on;`** *(legacy Ubuntu 24.04 `nginx 1.24.0` used `listen 443 ssl http2;`)*:

```nginx
# /etc/nginx/conf.d/reverse-proxy.conf
server {
    listen 80;
    server_name app.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate /etc/ssl/certs/fullchain.pem;
    ssl_certificate_key /etc/ssl/private/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://backend_app;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        proxy_http_version 1.1;
        proxy_set_header Connection "";

        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
        client_max_body_size 20M;
    }

    location /ws/ {
        proxy_pass http://backend_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
    }
}
```

Validate before graceful `SIGHUP` reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

On SELinux-enforcing **Rocky/AlmaLinux 10**, `httpd_t` cannot initiate outbound TCP connections to upstreams by default (`502 Bad Gateway` with `13: Permission denied` in `/var/log/nginx/error.log`):

```bash
sudo setsebool -P httpd_can_network_connect on
```

---

## 3. HAProxy Layer 4/7 Load Balancing (`/etc/haproxy/haproxy.cfg`)

HAProxy structures config across four sections: `global` (process parameters, user/group, admin socket), `defaults` (timeouts, mode, logging), `frontend` (public binds, TLS, ACLs), and `backend` (balancing algorithm, servers, active health probes). `listen` merges one frontend and backend compactly (ideal for stats dashboards).

### 3.1 HTTP Load Balancing, Stick-Tables, and Concatenated PEM

Unlike Nginx's separate cert/key lines, HAProxy's `crt` requires **one single concatenated PEM file** holding leaf cert + intermediate chain + private key (`0600 root:haproxy`):

```bash
sudo mkdir -p /etc/haproxy/certs
cat /etc/ssl/certs/fullchain.pem /etc/ssl/private/server.key | sudo tee /etc/haproxy/certs/site.pem >/dev/null
sudo chown root:haproxy /etc/haproxy/certs/site.pem
sudo chmod 0600 /etc/haproxy/certs/site.pem
```

```haproxy
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon
    maxconn 4096
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners

defaults
    log global
    mode http
    option httplog
    option dontlognull
    option forwardfor
    retries 3
    timeout connect 5s
    timeout client 50s
    timeout server 50s
    timeout http-request 10s
    timeout check 3s

frontend http_front
    bind *:80
    bind *:443 ssl crt /etc/haproxy/certs/site.pem alpn h2,http/1.1
    http-request redirect scheme https code 301 unless { ssl_fc }
    http-request set-header X-Forwarded-Proto https if { ssl_fc }

    # Optional in-memory stick-table rate limiting (>100 req / 10s -> HTTP 429)
    stick-table type ip size 100k expire 30s store http_req_rate(10s)
    http-request track-sc0 src
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }

    acl is_api path_beg /api/
    use_backend api_cluster if is_api
    default_backend web_cluster

backend web_cluster
    balance roundrobin
    option httpchk GET /health HTTP/1.1\r\nHost:\ app.example.com
    http-check expect status 200
    server web1 192.168.56.21:8080 check inter 2000ms fall 3 rise 2 weight 3
    server web2 192.168.56.22:8080 check inter 2000ms fall 3 rise 2 weight 1
    server web3 192.168.56.23:8080 check inter 2000ms backup

backend api_cluster
    balance leastconn
    option httpchk GET /health
    http-check expect status 200
    server api1 192.168.56.31:9000 check inter 3000ms
    server api2 192.168.56.32:9000 check inter 3000ms

listen stats
    bind 127.0.0.1:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:StrongStatsPass!
    stats admin if TRUE
```

### 3.2 Layer 4 TCP Mode and TLS SNI Passthrough

```haproxy
frontend db_front
    bind *:5432
    mode tcp
    option tcplog
    default_backend db_cluster

backend db_cluster
    mode tcp
    balance leastconn
    server db_primary 192.168.56.41:5432 check
    server db_replica 192.168.56.42:5432 check backup

frontend tls_passthrough
    bind *:443
    mode tcp
    option tcplog
    tcp-request inspect-delay 5s
    tcp-request content accept if { req.ssl_hello_type 1 }
    use_backend app_tls_backend if { req.ssl_sni -i secure.example.com }

backend app_tls_backend
    mode tcp
    server app_node 192.168.56.40:443 check
```

### 3.3 Admin Socket, Validation, and Critical Rocky 10 SELinux Port Rules

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg && sudo systemctl reload haproxy

# Runtime health & zero-downtime draining via socat:
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | cut -d',' -f1,2,18,19
echo "set server web_cluster/web1 state drain" | sudo socat stdio /run/haproxy/admin.sock
echo "set server web_cluster/web1 state ready" | sudo socat stdio /run/haproxy/admin.sock
```

**Two mandatory SELinux steps on Rocky / AlmaLinux 10 (`Enforcing`):**
1. **Outbound backend connects:** enable `haproxy_connect_any` persistently or every backend reports `DOWN` (`General socket error (Permission denied)`):
   ```bash
   sudo setsebool -P haproxy_connect_any on
   ```
2. **Non-default HAProxy bind ports (`8404`, `8480`, `9443`):** `8443/tcp` already belongs to `http_port_t` by default, whereas **`8404` (stats), `8480` (HTTP redirect), and `9443` (TCP frontend) do NOT**. HAProxy fails to start (`cannot bind socket`) until labeled in `http_port_t`:
   ```bash
   sudo semanage port -a -t http_port_t -p tcp 8404
   sudo semanage port -a -t http_port_t -p tcp 8480
   sudo semanage port -a -t http_port_t -p tcp 9443
   ```

---

## 4. Apache HTTP Server (`apache2` / `httpd`): TLS VirtualHosts and `mod_proxy`

Apache remains widely deployed in enterprise environments (especially alongside `mod_ssl` and `httpd` SELinux profiles). Layout and management differ across distributions:

| Component | Ubuntu 26.04 LTS (`apache2`) | Rocky / AlmaLinux 10 (`httpd`) |
| :--- | :--- | :--- |
| Service & config test | `apache2.service` / `sudo apache2ctl configtest` | `httpd.service` / `sudo apachectl configtest` |
| Main & site configs | `/etc/apache2/apache2.conf`, `ports.conf`, `sites-available/*.conf` -> `sites-enabled/` | `/etc/httpd/conf/httpd.conf`, `/etc/httpd/conf.d/*.conf` |
| Enable site / module | `sudo a2ensite myvhost && sudo a2enmod ssl proxy proxy_http proxy_balancer lbmethod_byrequests headers` | Modules in `/etc/httpd/conf.modules.d/`; install **`mod_ssl`** pkg |
| MPM concurrency model | `mpm_event` (modern async threads + `epoll` event loop, vs legacy `mpm_prefork`) | `mpm_event` (default on EL10) |
| SELinux context & proxy bool | AppArmor (optional profile) | `httpd_sys_content_t`, `http_port_t`, `setsebool -P httpd_can_network_connect on` |

### 4.1 Complete HTTPS VirtualHost + Reverse-Proxy Load Balancer Snippet

Apache 2.4.8+ reads concatenated fullchains directly via `SSLCertificateFile` (obsoleting `SSLCertificateChainFile`) and controls access via **`Require all granted`** (replacing deprecated Apache 2.2 `Order allow,deny`):

```apache
# Ubuntu: /etc/apache2/sites-available/app-tls.conf (+ a2ensite app-tls)
# Rocky:  /etc/httpd/conf.d/app-tls.conf

<VirtualHost *:80>
    ServerName app.example.com
    Redirect permanent / https://app.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName app.example.com
    DocumentRoot /srv/app_static

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/fullchain.pem
    SSLCertificateKeyFile /etc/ssl/private/server.key
    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1

    <Directory /srv/app_static>
        Require all granted
    </Directory>

    ProxyRequests Off
    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"

    <Proxy "balancer://app_pool">
        BalancerMember http://127.0.0.1:9001 loadfactor=2
        BalancerMember http://127.0.0.1:9002 loadfactor=1
        ProxySet lbmethod=byrequests
    </Proxy>

    ProxyPass        /api/ balancer://app_pool/api/
    ProxyPassReverse /api/ balancer://app_pool/api/
</VirtualHost>
```

---

## 5. Comparison Matrix and Common Failures

| Dimension | Nginx | HAProxy | Apache (`httpd` / `apache2`) |
| :--- | :--- | :--- | :--- |
| Primary role | Web server, cache, reverse proxy | High-scale Layer 4/7 load balancer | Modular web server, `.htaccess`, TLS proxy |
| Active health probes | Passive only (`max_fails`) | Native active checks (`option httpchk`) | Health checks via `mod_proxy_hcheck` |
| TLS cert layout | Separate cert + key lines | Single concatenated PEM (`cert + key`) | Separate `SSLCertificateFile` + `KeyFile` |
| Live drain / stats | Reload (`SIGHUP`) | Admin socket (`set server ... state drain`) | `balancer-manager` or reload |
| Syntax validation | `sudo nginx -t` | `sudo haproxy -c -f /etc/haproxy/haproxy.cfg` | `sudo apachectl configtest` (`apache2ctl`) |
| EL10 SELinux boolean | `httpd_can_network_connect` | `haproxy_connect_any` (+ `http_port_t`) | `httpd_can_network_connect` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Nginx/Apache returns `502` on EL10 while `curl` works | `httpd_can_network_connect` boolean is `off` | `sudo setsebool -P httpd_can_network_connect on` |
| HAProxy fails starting on `8404`, `8480`, or `9443` on EL10 | Ports absent from SELinux `http_port_t` | `sudo semanage port -a -t http_port_t -p tcp <port>` |
| HAProxy marks all backends `DOWN` (`Permission denied`) on EL10 | `haproxy_connect_any` boolean is `off` | `sudo setsebool -P haproxy_connect_any on` |
| `GET /api/users` reaches backend as `GET /users` (`404`) | Trailing `/` in `proxy_pass http://backend/;` stripped `/api/` | Drop trailing `/`: `proxy_pass http://backend;` |
| `nginx -t` rejects `http2 on;` | Running on legacy `nginx 1.24.0` (Ubuntu 24.04) | Use `listen 443 ssl http2;` on `1.24.0` |
| `haproxy -c` says `unable to load SSL private key` | `crt` PEM lacks appended private key | Concatenate `fullchain.pem` + `server.key` (`0600`) |
| Both proxies fail (`Address already in use` on `:80`) | Another web server already holds port `80` | Locate PID with `sudo ss -tulnp sport = :80` and stop/reconfigure |

---

## 6. Worked End-to-End Scenario

**Situation:** Deploy an HTTPS HAProxy edge on Rocky / AlmaLinux 10 (`8443/tcp` HTTPS, `8480/tcp` redirecting `301` -> HTTPS, stats on `127.0.0.1:8404/stats`, admin socket `/run/haproxy/admin.sock`) routing `Host: api.corp.local` to a `leastconn` API pool (`10.0.2.11:9000`, `10.0.2.12:9000`) and other hosts to `10.0.2.21:8080`, keeping SELinux `Enforcing`, then drain `api1` gracefully.

```bash
# 1. Build single concatenated 0600 PEM
sudo mkdir -p /etc/haproxy/certs
cat /etc/pki/tls/certs/fullchain.pem /etc/pki/tls/private/corp.key | sudo tee /etc/haproxy/certs/corp.pem >/dev/null
sudo chown root:haproxy /etc/haproxy/certs/corp.pem && sudo chmod 0600 /etc/haproxy/certs/corp.pem

# 2. SELinux ports + boolean + firewalld
sudo semanage port -a -t http_port_t -p tcp 8404
sudo semanage port -a -t http_port_t -p tcp 8480
sudo setsebool -P haproxy_connect_any on
sudo firewall-cmd --permanent --add-port=8443/tcp --add-port=8480/tcp && sudo firewall-cmd --reload

# 3. Validate config and start
sudo tee /etc/haproxy/haproxy.cfg >/dev/null <<'EOF'
global
    daemon
    user haproxy
    group haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners

defaults
    mode http
    option forwardfor
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend edge_in
    bind *:8480
    bind *:8443 ssl crt /etc/haproxy/certs/corp.pem alpn h2,http/1.1
    http-request redirect scheme https code 301 unless { ssl_fc }
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    use_backend api_pool if { hdr(host) -i api.corp.local }
    default_backend web_pool

backend api_pool
    balance leastconn
    option httpchk GET /health
    http-check expect status 200
    server api1 10.0.2.11:9000 check inter 2s fall 2 rise 2
    server api2 10.0.2.12:9000 check inter 2s fall 2 rise 2

backend web_pool
    server web1 10.0.2.21:8080 check

listen stats
    bind 127.0.0.1:8404
    stats enable
    stats uri /stats
EOF

sudo haproxy -c -f /etc/haproxy/haproxy.cfg && sudo systemctl enable --now haproxy

# 4. Graceful drain via admin socket
echo "set server api_pool/api1 state drain" | sudo socat stdio /run/haproxy/admin.sock
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | cut -d',' -f1,2,18
```

---

## 7. Offline Manual References

- `man 8 nginx`, `man 1 haproxy`, `man 1 socat`
- `man 8 httpd` / `man 8 apache2`, `man 8 apachectl` / `man 8 apache2ctl`
- `man 8 semanage-port`, `man 8 setsebool`, `man 8 ausearch`