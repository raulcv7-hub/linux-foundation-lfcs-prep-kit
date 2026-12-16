# Lab: Reverse Proxies and Load Balancers (`Nginx`, `HAProxy`, and `Apache`)

Take snapshots of `ubuntu-node` (Ubuntu 26.04 LTS, Nginx `1.28.3`) and `rocky-node` (Rocky / AlmaLinux 10, SELinux `Enforcing`). Always stop the previously tested web proxy (`nginx`, `haproxy`, or `apache2`/`httpd`) before binding ports `80`/`443` with the next one. Never disable SELinux.

---

## Setup Fixture

Run on the proxy test VM (launches three Python backends + self-signed SAN certificate):

```bash
cat <<'EOF' > /var/tmp/lab_backend.py
#!/usr/bin/env python3
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

name, port = sys.argv[1], int(sys.argv[2])

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(f"OK {name}\n".encode())
            return
        body = (
            f"backend={name}\n"
            f"path={self.path}\n"
            f"Host={self.headers.get('Host')}\n"
            f"X-Real-IP={self.headers.get('X-Real-IP')}\n"
            f"X-Forwarded-For={self.headers.get('X-Forwarded-For')}\n"
            f"X-Forwarded-Proto={self.headers.get('X-Forwarded-Proto')}\n"
        )
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.end_headers()
        self.wfile.write(body.encode())
    def log_message(self, *args):
        pass

ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
EOF

python3 /var/tmp/lab_backend.py app1 9001 & echo $! > /var/tmp/b1.pid
python3 /var/tmp/lab_backend.py app2 9002 & echo $! > /var/tmp/b2.pid
python3 /var/tmp/lab_backend.py app3 9003 & echo $! > /var/tmp/b3.pid

mkdir -p /var/tmp/lab06_tls
openssl req -x509 -noenc -days 30 -newkey rsa:2048 \
  -keyout /var/tmp/lab06_tls/server.key \
  -out /var/tmp/lab06_tls/fullchain.pem \
  -subj "/CN=lb.lab.local" \
  -addext "subjectAltName=DNS:lb.lab.local,IP:127.0.0.1,IP:192.168.56.11,IP:192.168.56.12"
sudo chmod 0600 /var/tmp/lab06_tls/server.key
curl -s http://127.0.0.1:9001/ping
```

---

## Part 1 — Nginx Reverse Proxy and Load Balancer

Install `nginx` and ensure `apache2`/`httpd` and `haproxy` are stopped.

1. Check `nginx -v` (`1.28.3` on Ubuntu 26.04 LTS) and compare `/etc/nginx/nginx.conf` includes (`sites-enabled/` + `conf.d/` on Ubuntu vs `conf.d/` only on Rocky 10). Disable Ubuntu's default site if it binds `:80`.
2. Create `/etc/nginx/conf.d/lab-proxy.conf` defining `upstream backend_app`: `127.0.0.1:9001` (`weight=3 max_fails=2 fail_timeout=15s`), `127.0.0.1:9002` (`weight=1 max_fails=2 fail_timeout=15s`), `127.0.0.1:9003` (`backup`), and `keepalive 16;`. Add a port `80` `server` block forwarding `location /` to `http://backend_app` (`proxy_http_version 1.1; proxy_set_header Connection "";`). Validate (`sudo nginx -t`) and reload.
3. Run `for i in $(seq 1 12); do curl -s http://127.0.0.1/ | grep '^backend='; done` verifying `app1` takes ~3× more hits than `app2` and `app3` takes `0`. Kill `app1` and `app2` (`b1.pid`, `b2.pid`), send 4 requests proving failover to `app3`, then restart `app1` and `app2`.
4. **Trailing-slash trap:** add `location /api/ { proxy_pass http://backend_app; }`, reload, verify `curl -s http://127.0.0.1/api/v1/users` outputs `path=/api/v1/users`. Add trailing `/` (`proxy_pass http://backend_app/;`), reload, and confirm it prints `path=/v1/users`.
5. Add forwarding headers (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`), WebSocket `location /ws/` (`Upgrade`, `Connection "upgrade"`, `proxy_read_timeout 3600s;`), and `client_max_body_size 20M;`.
6. Copy `fullchain.pem` and `server.key` to `/etc/ssl/certs/` and `/etc/ssl/private/` (`0600` key; `restorecon` on Rocky). Add HTTPS `listen 443 ssl; http2 on;` plus `return 301 https://$host$request_uri;` on port `80`. Test `sudo nginx -t && sudo systemctl reload nginx`, confirm `curl -Ik http://127.0.0.1/test` returns `301`, and verify `curl -k --resolve lb.lab.local:443:127.0.0.1 https://lb.lab.local/` prints `X-Forwarded-Proto=https`.
7. **SELinux check (`rocky-node`):** ensure `sudo setsebool -P httpd_can_network_connect off`, hit `curl -i http://127.0.0.1/` observing `502 Bad Gateway` and `sudo ausearch -m avc -ts recent | audit2why`, then fix persistently via `sudo setsebool -P httpd_can_network_connect on` and verify `200 OK`.

---

## Part 2 — HAProxy Layer 4/7 Load Balancer and SELinux Port Labels

Stop `nginx` (`sudo systemctl stop nginx`) and confirm ports `80`/`443` are free (`sudo ss -tlnp`). Install `haproxy` and `socat`.

1. **Concatenated PEM trap:** temporarily configure `bind *:443 ssl crt /var/tmp/lab06_tls/fullchain.pem` (missing private key!) and run `sudo haproxy -c -f /etc/haproxy/haproxy.cfg` observing `unable to load SSL private key`. Build `/etc/haproxy/certs/site.pem` concatenating `fullchain.pem` + `server.key` (`chown root:haproxy`, `chmod 0600`).
2. Back up `/etc/haproxy/haproxy.cfg`, then configure:
   - `global`: `stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners`, `user haproxy`, `group haproxy`, `daemon`, `maxconn 4096`.
   - `defaults`: `mode http`, `option httplog`, `option dontlognull`, `option forwardfor`, `retries 3`, timeouts (`connect 5s`, `client 50s`, `server 50s`, `http-request 10s`, `check 3s`).
   - `frontend http_front`: `bind *:80`, `bind *:443 ssl crt /etc/haproxy/certs/site.pem alpn h2,http/1.1`, `301` redirect unless `{ ssl_fc }`, `X-Forwarded-Proto https`, ACL `is_api path_beg /api/` -> `api_cluster`, default `web_cluster`.
   - `backend web_cluster`: `roundrobin`, `option httpchk GET /health HTTP/1.1\r\nHost:\ lb.lab.local`, `http-check expect status 200`, `web1` (`9001`, `weight 3`, `check inter 2000ms fall 2 rise 2`), `web2` (`9002`, `weight 1`), `web3` (`9003`, `backup`).
   - `backend api_cluster`: `leastconn`, `option httpchk GET /health`, `9002`.
   - `listen stats`: `bind 127.0.0.1:8404`, `stats enable`, `stats uri /stats`, `stats auth admin:LabStats123!`, `stats admin if TRUE`.
   - Also add `frontend tcp_front` (`bind *:9443`, `mode tcp`) -> `backend tcp_pool` (`mode tcp`, `127.0.0.1:9001 check`) for Layer 4 testing (and test `:8480` briefly if desired).
3. Validate syntax (`sudo haproxy -c -f /etc/haproxy/haproxy.cfg`).
4. **SELinux port & boolean trap (`rocky-node`):**
   - Attempt `sudo systemctl start haproxy` before adding ports `8404` and `9443` (`8480` if bound): observe `cannot bind socket` in `journalctl -u haproxy` and `sudo ausearch -m avc -ts recent | audit2why`!
   - Label the missing HAProxy ports persistently:
     ```bash
     sudo semanage port -a -t http_port_t -p tcp 8404
     sudo semanage port -a -t http_port_t -p tcp 9443
     ```
   - Start `haproxy` cleanly (`systemctl start haproxy`). With `haproxy_connect_any` still `off`, run `echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | cut -d',' -f1,2,18` confirming backends report `DOWN` (`Permission denied`). Enable `sudo setsebool -P haproxy_connect_any on`, wait 4s, and verify backends flip `UP`!
5. Verify Layer 7 routing (`curl -k --resolve lb.lab.local:443:127.0.0.1 https://lb.lab.local/` and `.../api/items`), kill `app1` (`b1.pid`) and confirm active health check drops `web1` automatically without requests, restart `app1`, test live draining via `set server web_cluster/web1 state drain` / `state ready`, and verify Layer 4 `curl -s http://127.0.0.1:9443/raw` prints `X-Forwarded-For=None`.
6. Validate standalone TLS SNI passthrough config `/var/tmp/sni_test.cfg` (`req.ssl_hello_type 1`, `req.ssl_sni -i secure.example.com`) with `sudo haproxy -c -f /var/tmp/sni_test.cfg`.

---

## Part 3 — Apache (`apache2` / `httpd`) HTTPS VirtualHost and `mod_proxy_balancer`

Stop `haproxy` (`sudo systemctl stop haproxy`) so ports `80` and `443` are free. Install Apache (`apache2` on `ubuntu-node`; `httpd mod_ssl` on `rocky-node`).

1. Enable required modules and prepare site config:
   - **`ubuntu-node`:** enable modules `sudo a2enmod ssl proxy proxy_http proxy_balancer lbmethod_byrequests headers`, disable default site (`sudo a2dissite 000-default`), create `/etc/apache2/sites-available/lab-tls.conf`, and run `sudo a2ensite lab-tls`.
   - **`rocky-node`:** back up `/etc/httpd/conf.d/ssl.conf` (or avoid duplicate `:443` VirtualHost conflict by moving `ssl.conf` aside temporarily or editing cleanly), create `/etc/httpd/conf.d/lab-tls.conf`, and ensure `sudo setsebool -P httpd_can_network_connect on`.
2. Configure `lab-tls.conf` with:
   - `<VirtualHost *:80>` redirecting (`Redirect permanent / https://lb.lab.local/`)
   - `<VirtualHost *:443>` with `SSLEngine on`, `SSLCertificateFile /etc/ssl/certs/fullchain.pem`, `SSLCertificateKeyFile /etc/ssl/private/server.key`, `ProxyRequests Off`, `ProxyPreserveHost On`, `RequestHeader set X-Forwarded-Proto "https"`, `<Proxy "balancer://lab_pool">` balancing `9001` (`loadfactor=2`) and `9002` (`loadfactor=1`), `ProxyPass / balancer://lab_pool/`, and `ProxyPassReverse`.
3. Validate (`sudo apache2ctl configtest` / `sudo apachectl configtest`), start/reload Apache, test `curl -Ik http://127.0.0.1/` (`301`) and `for i in $(seq 1 6); do curl -sk https://127.0.0.1/test | grep -E '^(backend|X-Forwarded-Proto)='; done`, then stop Apache when done.

---

## Part 4 — HTTPS Load Balancer Integration Drill

Re-enable either Nginx or HAProxy on port `443` (`80` -> `301` HTTPS) balancing `9001` (`weight=2`), `9002` (`weight=1`), and `9003` (`backup`) with forwarding headers preserved and SELinux `Enforcing` (on `rocky-node`). Confirm `app3` takes over when `app1` and `app2` stop.

---

## Cleanup Checklist

```bash
for p in /var/tmp/b*.pid; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo systemctl stop nginx haproxy apache2 httpd 2>/dev/null || true
command -v a2dissite >/dev/null && sudo a2dissite lab-tls 2>/dev/null || true
sudo rm -f /var/tmp/lab_backend.py /var/tmp/b*.pid /var/tmp/sni_test.cfg \
  /etc/nginx/conf.d/lab-proxy.conf /etc/ssl/certs/fullchain.pem /etc/ssl/private/server.key \
  /etc/haproxy/certs/site.pem /etc/apache2/sites-available/lab-tls.conf /etc/httpd/conf.d/lab-tls.conf
sudo rm -rf /var/tmp/lab06_tls
if command -v semanage >/dev/null 2>&1; then
    sudo semanage port -d -t http_port_t -p tcp 8404 2>/dev/null || true
    sudo semanage port -d -t http_port_t -p tcp 9443 2>/dev/null || true
    sudo setsebool -P httpd_can_network_connect off 2>/dev/null || true
    sudo setsebool -P haproxy_connect_any off 2>/dev/null || true
fi
```