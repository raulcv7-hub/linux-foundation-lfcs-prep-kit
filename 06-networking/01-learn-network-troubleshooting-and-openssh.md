# Network Troubleshooting, TCP Internals, `tcpdump`, and OpenSSH

## 1. Bottom-Up Network Troubleshooting and TCP State Internals

Restarting daemons or disabling firewalls blindly wastes precious exam and outage-recovery time. Walk the network stack bottom-up from the wire to the application until the first failing layer reveals itself:

```text
Layer 1–2 (Link / ARP / NDP)      ──► ip -br link | ethtool <if> | ip neigh
Layer 3   (IP / Route / MTU)      ──► ip -br addr | ip route get <dst> | ping / tracepath / mtr
Layer 4   (Sockets / TCP / FW)    ──► ss -tulnp | ss -tan | nc -zv | tcpdump -nn
Layer 7   (HTTP / TLS / DNS / SSH)──► curl -Iv | getent / dig | ssh -vvv | journalctl
```

### 1.1 Layers 1–3 (`ip`, `ethtool`, `ping`, `tracepath`, `mtr`)

- **Link and neighbors:** `UP,LOWER_UP` indicates live Layer 1 carrier; `NO-CARRIER` indicates a disconnected virtual cable or missing bridge link. `ip neigh` displays ARP/IPv6 NDP entries (`REACHABLE`, `STALE`, `DELAY`, `PROBE`, or `INCOMPLETE`/`FAILED` when Layer 2 resolution failed). Flush stale cache entries via `sudo ip neigh flush dev <if>`. Check link speed and duplex with `sudo ethtool <if>`.
- **Kernel route proof:** instead of parsing long routing tables manually, ask the kernel directly which route, interface, and source IP it will pick:
  ```bash
  ip route get 10.20.30.40
  # 10.20.30.40 via 192.168.56.1 dev enp2s0 src 192.168.56.11 uid 0
  ```
- **ICMP reachability and Path MTU (`DF` bit):** `1472` payload + `20` IPv4 header + `8` ICMP header = standard `1500`-byte Ethernet MTU:
  ```bash
  ping -c 4 -W 2 192.168.56.12
  ping -c 4 -I enp2s0 10.0.0.5
  ping -6 -c 4 fe80::1%enp2s0               # Link-local IPv6 requires %<iface>
  ping -c 2 -M do -s 1472 192.168.56.12     # Detects VPN/tunnel Path MTU black holes
  ```
- **Hop-by-hop diagnostics:** `tracepath -n <dst>` (unprivileged, displays `pmtu`), `traceroute -n -T -p 443 <dst>` (TCP probes pass routers that drop UDP), and `mtr -rw -c 20 <dst>`. Intermediate router loss that clears to `0%` at the destination reflects harmless ICMP control-plane rate-limiting, not transit packet loss.

### 1.2 Under the Hood: TCP State Machine, `CLOSE_WAIT` vs `TIME_WAIT`, and Socket Queues

Reading **`ss`** (`Socket Statistics`, replacing deprecated `netstat`) accurately requires understanding what kernel TCP states and queue counters actually mean:

```bash
sudo ss -tulnp                                  # Listening TCP/UDP, numeric, PID/process
sudo ss -tan state established
sudo ss -tln sport = :22
sudo ss -tan '( dport = :443 or sport = :443 )' # Quote parens so Bash keeps them literal
sudo ss -i -t state established                 # Live RTT, cwnd, retransmits
ss -s                                           # Host-wide socket summary
```

**Listen-socket queues (`ss -tln`):**
1. **SYN backlog** (half-open handshakes in **`SYN_RECV`** awaiting the client's final `ACK`, sized by `net.ipv4.tcp_max_syn_backlog` and protected by `tcp_syncookies`).
2. **`accept` queue** (completed 3-way handshakes waiting for the server process to call `accept(2)`): on `LISTEN` sockets, **`Recv-Q`** is the number of connections currently waiting in that queue, and **`Send-Q`** is the configured backlog cap (`min(app_backlog, net.core.somaxconn)`). When `Recv-Q` reaches `Send-Q`, the application's worker pool cannot keep up and new connections stall or drop.
*(On `ESTAB` sockets, `Recv-Q` is unread received bytes waiting for the app and `Send-Q` is transmitted bytes awaiting remote `ACK`.)*

**Key TCP teardown states (`ss -tan`):**
- **`CLOSE_WAIT`:** the remote client already closed its side (`FIN`), the kernel acknowledged it (`ACK`), and **the local application still has not called `close(fd)`**. Mounting `CLOSE_WAIT` sockets always point to a local **application file-descriptor leak bug** — never a kernel tuning problem.
- **`TIME_WAIT`:** the side that initiated the active `close()` intentionally keeps the 4-tuple reserved for **`2 × MSL` (`60` seconds on Linux)** so stray delayed packets from the network cannot corrupt a recycled port. Large volumes on busy outbound proxies are normal (and `net.ipv4.tcp_tw_reuse=1` safely allows client outbound sockets using TCP timestamps to reuse `TIME_WAIT` slots).

**Loopback binding trap:** `127.0.0.1:8080` or `[::1]:8080` accepts local connections exclusively — remote peers hit `Connection refused` even with all firewalls off. `0.0.0.0:8080` or `[::]:8080` binds all interfaces (with `net.ipv6.bindv6only = 0`, `[::]:22` accepts both IPv6 and IPv4-mapped peers).

### 1.3 Active Probing (`nc`, `/dev/tcp`, `curl`)

Ubuntu 26.04 LTS ships OpenBSD `netcat` (`nc -l 8080`); Rocky/AlmaLinux 10 ships `nmap-ncat` (`nc -l 8080` or `-l -p 8080`).

```bash
nc -zv -w 3 192.168.56.12 22 80 443
nc -zvu -w 3 192.168.56.12 123                  # Silent firewalls can make UDP falsely look 'succeeded'
timeout 2 bash -c 'exec 3<>/dev/tcp/192.168.56.12/22' && echo OPEN || echo CLOSED

curl -Iv http://192.168.56.12:8080
curl -sS -o /dev/null -w 'HTTP=%{http_code} TIME=%{time_total}s IP=%{remote_ip}\n' http://example.com
curl -H "Host: api.example.com" http://127.0.0.1:8080/health
curl --resolve api.example.com:443:127.0.0.1 https://api.example.com/
```

### 1.4 Packet Capture (`tcpdump`) and BPF Filters

Always pass **`-nn`** to skip slow DNS/port-name lookups and inspect raw numeric IPs and ports. `tcpdump` installs a Berkeley Packet Filter (**BPF**) straight inside the kernel so irrelevant traffic is discarded before copying packets to user space:

```bash
sudo tcpdump -i enp2s0 -nn -c 20 port 22
sudo tcpdump -i any -nn host 192.168.56.11 and tcp port 443
sudo tcpdump -i enp2s0 -nn -e arp or icmp6      # -e prints L2 Ethernet MAC addresses
sudo tcpdump -i enp2s0 -nn -A port 80           # -A prints ASCII payload (-X prints hex + ASCII)
sudo tcpdump -i enp2s0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-rst|tcp-fin) != 0'
sudo tcpdump -i enp2s0 -nn -w /tmp/diag.pcap port 53
tcpdump -nn -r /tmp/diag.pcap                   # Replay offline without root
```

*(Note: `tcp[13]` is byte 13 of the TCP header holding the control flags bitmask `FIN=1`, `SYN=2`, `RST=4`, `PSH=8`, `ACK=16`, `URG=32`, which `tcp[tcpflags]` accesses cleanly by name.)*

Decoding handshake patterns:
- Healthy TCP 3-way handshake: `[S]` -> `[S.]` -> `[.]`.
- Closed port or active firewall `REJECT`: `[S]` -> immediate `[R.]` (or ICMP `port unreachable`).
- Silent firewall `DROP` or broken route: repeated `[S]` retransmissions with zero replies.
- Asymmetric routing: server captures incoming `[S]` and sends `[S.]`, while client sees nothing and keeps retransmitting `[S]`.

---

## 2. OpenSSH Server Internals, Precedence, Hardening, and SFTP Chroots

### 2.1 Protocol Architecture and 2026 Distribution Differences

An SSH connection proceeds strictly in phases: TCP handshake -> version banner (`SSH-2.0-...`) -> Key Exchange (**KEX**, negotiating ephemeral shared secret and verifying the server's host key) -> User Authentication (`publickey`, `password`, `keyboard-interactive`) -> Multiplexed encrypted **Channels** (interactive PTY shell, `exec`, `sftp` subsystem, TCP port forwarding).

| Distribution | OpenSSH & daemon model | Extra steps when moving `Port 2222` |
| :--- | :--- | :--- |
| **Ubuntu 26.04 LTS** | **OpenSSH `10.2p1`**, socket activation (`ssh.socket`) | `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket` *(re-invokes `sshd-socket-generator`; plain `restart ssh` leaves port `22` open!)* |
| **Rocky / AlmaLinux 10** | **OpenSSH `9.9`**, standalone `sshd.service` | `sudo semanage port -a -t ssh_port_t -p tcp 2222` + firewall rule + `sudo systemctl restart sshd` |

Modern security shifts:
- **OpenSSH `10.2p1` (Ubuntu 26.04 LTS):** removes legacy DSA (`ssh-dss`) completely, defaults to hybrid post-quantum key exchange **`mlkem768x25519-sha256`**, and isolates privilege separation even further across **`sshd-session`** and **`sshd-auth`** (so unauthenticated pre-auth parsing executes inside an isolated process sandbox).
- **OpenSSH `9.9` (Rocky/AlmaLinux 10):** host private keys in `/etc/ssh/ssh_host_*_key` require strict mode **`0600` (`root:root`)** (tightened from legacy `0640`), and `/etc/ssh/sshd_config.d/50-redhat.conf` pulls host-wide crypto defaults from `/etc/crypto-policies/back-ends/opensshserver.config`.

### 2.2 The `first-match-wins` Drop-In Precedence Trap

Unlike `sysctl.d`, `sudoers.d`, and `systemd` drop-ins (`last-match-wins`), `sshd_config` obeys **`first-match-wins`**. Stock Ubuntu includes `Include /etc/ssh/sshd_config.d/*.conf` at the **very top** of `/etc/ssh/sshd_config` and ships `50-cloud-init.conf` containing `PasswordAuthentication yes`:

- Putting `PasswordAuthentication no` at the bottom of `/etc/ssh/sshd_config` or inside `99-hardening.conf` is **silently overridden by `50-cloud-init.conf`**!
- Place hardening overrides inside a low-numbered drop-in such as `/etc/ssh/sshd_config.d/00-hardening.conf`.

*(Multi-value accumulating exceptions: `Port`, `ListenAddress`, `AllowUsers`, `DenyUsers`, `AllowGroups`, `DenyGroups`, `HostKey`, `AcceptEnv`, `Match`.)*

```text
# /etc/ssh/sshd_config.d/00-hardening.conf
Port 2222
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no      # Replaces deprecated ChallengeResponseAuthentication
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding yes
PermitTunnel no
AllowAgentForwarding no
UsePAM yes
LogLevel VERBOSE                     # Logs exact public-key SHA-256 fingerprint per login
Banner /etc/issue.net                # Pre-login warning banner (distinct from post-login /etc/motd)
AllowUsers alice deploy@192.168.56.*
```

Access evaluation order: `DenyUsers` -> `AllowUsers` -> `DenyGroups` -> `AllowGroups`. Defining any `Allow*` directive rejects all unlisted users/groups.

**Zero-lockout rollout sequence:** keep an active root/console lifeline open -> run `sudo sshd -t` (syntax validation) -> run **`sudo sshd -T | grep -iE '^(port|permitrootlogin|passwordauthentication|allowusers|kbdinteractive)'`** (prints effective resolved policy, catching shadowed drop-ins!) -> reload -> test logging in from a **second** terminal before closing the lifeline.

### 2.3 Conditional `Match` Blocks and Chrooted SFTP

Place `Match` blocks at the end of configuration (`/etc/ssh/sshd_config.d/99-sftp.conf`); never write global directives below a `Match` line.

```text
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PermitTunnel no
    AllowAgentForwarding no
```

**`ChrootDirectory` ownership trap:** `/srv/sftp/bob` and **every ancestor directory all the way up to `/`** must be owned by **`root:root`** and **not writable by group or others (`0755`)**. Create a writable child folder inside for uploads:

```bash
sudo mkdir -p /srv/sftp/bob/upload
sudo chown root:root /srv/sftp /srv/sftp/bob
sudo chmod 0755 /srv/sftp /srv/sftp/bob
sudo chown bob:sftpusers /srv/sftp/bob/upload
sudo chmod 0750 /srv/sftp/bob/upload
sudo sshd -T -C user=bob,host=client.local,addr=192.168.56.11 | grep -iE 'chroot|forcecommand|allowtcp'
```

---

## 3. Keys, `StrictModes`, Multiplexing, Client Config, and File Transfers

```bash
ssh-keygen -t ed25519 -C "alice@admin-ws"
ssh-keygen -p -f ~/.ssh/id_ed25519             # Rotate private-key passphrase
ssh-keygen -y -f ~/.ssh/id_ed25519             # Re-derive .pub from private key
ssh-keygen -lf ~/.ssh/id_ed25519.pub           # View SHA-256 fingerprint
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 alice@192.168.56.12
```

Restricting a single key in `~/.ssh/authorized_keys`:

```text
from="192.168.56.0/24",command="/usr/local/bin/backup.sh",no-pty,no-port-forwarding,no-X11-forwarding ssh-ed25519 AAAA... alice@backup
```

Mandatory `StrictModes` permissions (any looser mode causes `sshd` to reject keys silently):

| Path | Required mode | Owner |
| :--- | :---: | :--- |
| `~` (`/home/alice`) | `0755`, `0750`, or `0700` | `alice:alice` (never group/world writable!) |
| `~/.ssh` | `0700` | `alice:alice` |
| `~/.ssh/authorized_keys` | `0600` | `alice:alice` |
| `~/.ssh/id_ed25519` | `0600` | `alice:alice` |
| `~/.ssh/config` | `0600` | `alice:alice` |

On SELinux-enforcing Rocky/AlmaLinux 10, fix mislabeled `.ssh` directories with `sudo restorecon -Rv /home/alice/.ssh` (`ssh_home_t`).

*(Fleet architecture note: large infrastructures replace per-user `authorized_keys` files and host TOFU prompts with **SSH Certificates**: a central CA key signs short-lived user and host certs via `ssh-keygen -s ca_key -I id -n alice user.pub`, verified by `TrustedUserCAKeys` on servers and `@cert-authority` in `known_hosts`.)*

### 3.1 `~/.ssh/config`, `ControlMaster`, `ssh-agent`, and Transfers

Like `sshd_config`, `~/.ssh/config` follows **`first-match-wins`** — keep specific `Host` stanzas above `Host *`:

```text
Host bastion
    HostName 203.0.113.10
    User ops
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host app01
    HostName 10.20.30.40
    User deploy
    ProxyJump bastion                          # CLI: ssh -J bastion app01
    IdentityFile ~/.ssh/app01_ed25519
    IdentitiesOnly yes                         # Prevents ssh-agent offering extra keys -> MaxAuthTries!

Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ForwardAgent no
    ControlMaster auto                         # Reuses one authenticated TCP+KEX socket for fast bursts
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

- Control socket management: `ssh -O check app01`, `ssh -O exit app01`.
- Agent: `eval "$(ssh-agent -s)"`, `ssh-add -t 3600 ~/.ssh/id_ed25519`, `ssh-add -l` (`-d`/`-D`).
- Host-key reset after rebuilding a VM: `ssh-keygen -R 192.168.56.12` (custom port: `ssh-keygen -R '[192.168.56.12]:2222'`).
- Troubleshooting: `ssh -vvv -p 2222 user@host` alongside `journalctl -u ssh -f` (Ubuntu) or `journalctl -u sshd -f` (Rocky 10). Disconnect a frozen SSH session by pressing `Enter`, then `~` followed immediately by `.`.
- Transfers: modern `scp` speaks SFTP by default (pass `-O` for legacy SCP fallback), `sftp -P 2222 user@host`, or `rsync -aHAX -e "ssh -p 2222"`.

---

## 4. SSH Port Forwarding (Tunnels)

Standard tunnel options: `-f` (background), `-N` (no remote command/shell), `-o ExitOnForwardFailure=yes` (aborts if bind fails instead of staying silent), `-o ServerAliveInterval=30`.

- **Local (`-L`):** pull a remote service onto your local port (`db.internal:5432` resolves from the **SSH server**):
  ```bash
  ssh -fN -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:db.internal:5432 alice@bastion
  ```
- **Remote / reverse (`-R`):** expose a local service on the remote server (`127.0.0.1:3000` resolves from the **SSH client**). By default (`GatewayPorts no`), `sshd` clamps remote binds strictly to `127.0.0.1:9000` even when `0.0.0.0:9000` is requested — set **`GatewayPorts yes`** (or `clientspecified`) in `sshd_config` if remote peers must connect:
  ```bash
  ssh -fN -o ExitOnForwardFailure=yes -R 0.0.0.0:9000:127.0.0.1:3000 alice@ssh-server
  ```
- **Dynamic (`-D`):** local SOCKS5 proxy forwarding TCP and remote DNS (`--socks5-hostname`):
  ```bash
  ssh -fN -o ExitOnForwardFailure=yes -D 127.0.0.1:1080 alice@bastion
  curl --socks5-hostname 127.0.0.1:1080 http://intranet.internal/
  ```

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| OpenSSH release & KEX | `10.2p1` (no DSA, `mlkem768x25519-sha256`, `sshd-auth`) | `9.9` (`/etc/crypto-policies/`, host keys `0600`) |
| Activation model | `ssh.socket` (`daemon-reload && restart ssh.socket`) | Standalone `sshd.service` (`semanage port` + `restart sshd`) |
| Stock drop-in overriding bottom edits | `/etc/ssh/sshd_config.d/50-cloud-init.conf` | `/etc/ssh/sshd_config.d/50-redhat.conf` |
| Auth log | `/var/log/auth.log` (`journalctl -u ssh`) | `/var/log/secure` (`journalctl -u sshd`) |
| Default `nc` | OpenBSD `netcat` | `nmap-ncat` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `PasswordAuthentication no` ignored despite `sshd -t` OK | Earlier drop-in (`50-cloud-init.conf`) matched first | Put overrides in `00-hardening.conf`; confirm via `sudo sshd -T` |
| `Port 2222` on Ubuntu 26.04 still listens on `22` only | `ssh.socket` holds the old listening socket | `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket` |
| SSH key silently skipped despite valid `authorized_keys` | `StrictModes` perms (`~`, `.ssh`, file) or SELinux label | `chmod 755 ~ && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`; `restorecon -Rv ~/.ssh` on EL10 |
| `Too many authentication failures` under `MaxAuthTries 3` | `ssh-agent` offers multiple cached keys first | Set `IdentitiesOnly yes` in `~/.ssh/config` |
| SFTP chroot drops (`bad ownership or modes`) | Chroot path or ancestor not `root:root 0755` | `chown root:root` + `chmod 0755` every parent; put writes in child dir |
| `-R 0.0.0.0:9000:...` binds `127.0.0.1:9000` only | `GatewayPorts no` default | Set `GatewayPorts yes` (or `clientspecified`) and reload |
| Remote `Connection refused` while `127.0.0.1` works locally | App bound to `127.0.0.1` only | Inspect `sudo ss -tlnp`; rebind to `0.0.0.0` or NIC IP |
| Rising `CLOSE_WAIT` connections in `ss -tan` | Local app fails to `close()` finished sockets | Fix app FD leak (kernel tuning will not clear `CLOSE_WAIT`) |

---

## 6. Worked End-to-End Scenario

**Situation:** Hosts on `192.168.56.11` fail connecting to port `8082` on `rocky-node` (`192.168.56.12`). Meanwhile, harden SSH on `rocky-node` to key-only on port `2224` while keeping a safe lifeline session open.

```bash
# 1. Bottom-up triage
ip route get 192.168.56.12
nc -zv -w 2 192.168.56.12 8082
# On rocky-node: check listen IP/queue and capture inbound probes
sudo ss -tlnp sport = :8082        # Shows 127.0.0.1:8082 -> loopback-only bind!
sudo tcpdump -i any -nn -c 6 'port 8082 and (tcp[tcpflags] & (tcp-syn|tcp-rst) != 0)'

# Securely reach loopback-only 8082 from ubuntu-node via SSH tunnel:
ssh -fN -o ExitOnForwardFailure=yes -L 127.0.0.1:18082:127.0.0.1:8082 ops@192.168.56.12
curl -I http://127.0.0.1:18082/

# 2. Harden SSH on rocky-node onto port 2224 (keep lifeline open!)
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null <<'EOF'
Port 2224
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
LogLevel VERBOSE
EOF

sudo semanage port -a -t ssh_port_t -p tcp 2224
sudo firewall-cmd --permanent --add-port=2224/tcp && sudo firewall-cmd --reload
sudo sshd -t
sudo sshd -T | grep -iE '^(port|permitrootlogin|passwordauthentication)'
sudo systemctl restart sshd
sudo ss -tlnpZ sport = :2224

# 3. Verify from SECOND terminal before closing original lifeline:
ssh -p 2224 -i ~/.ssh/id_ed25519 ops@192.168.56.12
```

---

## 7. Offline Manual References

- `man 8 ss`, `man 8 ip-route`, `man 8 ethtool`, `man 1 tracepath`, `man 8 tcpdump`, `man 7 pcap-filter`, `man 7 tcp`
- `man 5 sshd_config`, `man 8 sshd`, `man 5 ssh_config`, `man 1 ssh`, `man 1 ssh-keygen`, `man 1 ssh-copy-id`, `man 1 sftp`