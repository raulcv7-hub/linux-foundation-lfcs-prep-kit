# IPv4/IPv6 Configuration, Name Resolution, `systemd-networkd`, and Time Sync (`chrony` + NTS)

## 1. IPv4 CIDR, IPv6 Fundamentals, ARP/NDP, and Volatile `iproute2`

An IPv4 CIDR prefix `/n` locks the leftmost `n` network bits and leaves `32 - n` host bits, yielding $2^{32-n} - 2$ usable unicast host addresses (excluding network ID and broadcast):

| CIDR | Netmask | Step in active octet | Total IPs | Usable hosts |
| :---: | :--- | :---: | :---: | :---: |
| `/24` | `255.255.255.0` | `1` (full 4th octet) | 256 | 254 |
| `/25` | `255.255.255.128` | `128` | 128 | 126 |
| `/26` | `255.255.255.192` | `64` | 64 | 62 |
| `/27` | `255.255.255.224` | `32` | 32 | 30 |
| `/28` | `255.255.255.240` | `16` | 16 | 14 |
| `/29` | `255.255.255.248` | `8` | 8 | 6 |
| `/30` | `255.255.255.252` | `4` | 4 | 2 (point-to-point) |

Reserved IPv4 ranges: RFC 1918 private (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), loopback (`127.0.0.0/8`), link-local APIPA (`169.254.0.0/16`).

### 1.1 IPv6 Compression, Link-Local Scope, and ARP vs. NDP

IPv6 addresses are 128 bits written as eight 16-bit hex hextets. Strip leading zeros inside each hextet (`0db8` -> `db8`) and replace **at most one** contiguous run of all-zero hextets with `::` (`2001:0db8:0000:0000:0000:0000:0000:0010` -> `2001:db8::10`).

- `::1/128`: loopback.
- **`fe80::/64`:** link-local (auto-configured on every active NIC, non-routable). **Scope trap:** `ping` and `ssh` targeting `fe80::` require `%<iface>` to choose the egress interface (`ping -6 fe80::1%enp1s0`).
- `fc00::/7` (`fd00::/8`): Unique Local Addresses (private routable).
- `2000::/3`: Global Unicast (`2001:db8::/32` reserved for documentation/labs).

**Under the Hood — ARP (IPv4) vs. NDP (IPv6):**
- IPv4 resolves IP-to-MAC addresses using **ARP** broadcast (`ff:ff:ff:ff:ff:ff`), flooding every host on the Ethernet LAN.
- IPv6 replaces ARP broadcasts with **NDP** (*Neighbor Discovery Protocol*) carried inside **ICMPv6**: `Neighbor Solicitation` (type `135`) targets a quiet **solicited-node multicast** group (`ff02::1:ff<last_24_bits>`), answered by `Neighbor Advertisement` (type `136`). Routers also send `Router Advertisements` (`RA`, type `134`) enabling **`SLAAC`** (stateless auto-configuration). Because NDP runs over ICMPv6, **dropping all `ipv6-icmp` in a firewall breaks IPv6 networking completely** (zero MAC resolution).

### 1.2 Volatile Runtime Configuration (`ip`)

Edits via `ip` apply instantly in kernel memory and vanish on reboot or interface reload:

```bash
ip -br link                                   # UP/DOWN/LOWER_UP/NO-CARRIER + MAC
ip -br addr                                   # Compact dual-stack view (-4 / -6 filter)
ip neigh show                                 # ARP / IPv6 NDP neighbor cache
sudo ethtool enp1s0                           # Physical link speed, duplex, carrier

sudo ip addr add 192.168.56.50/24 dev enp2s0
sudo ip addr add 2001:db8:56::50/64 dev enp2s0
sudo ip addr del 192.168.56.50/24 dev enp2s0
sudo ip link set dev enp2s0 up                # Or 'down' / 'mtu 1400'
```

*(Never run `ip addr flush` over an SSH session connected through that same interface.)*

---

## 2. Persistent Network Configuration (`nmcli`, `netplan`, `systemd-networkd`)

### 2.1 Rocky / AlmaLinux 10: NetworkManager (`nmcli` Keyfiles)

Legacy `ifcfg-*` scripts under `/etc/sysconfig/network-scripts/` are gone in EL9–10. NetworkManager persists profiles as mode `0600` keyfiles inside `/etc/NetworkManager/system-connections/*.nmconnection`. Always keep the **device** (kernel interface `enp2s0`) distinct from the **connection profile** (`static-lan`):

```bash
nmcli device status
nmcli connection show --active

sudo nmcli con add type ethernet con-name "static-lan" ifname enp2s0 \
  ipv4.method manual ipv4.addresses "192.168.56.12/24" ipv4.gateway "192.168.56.1" \
  ipv4.dns "1.1.1.1,8.8.8.8" ipv4.dns-search "example.local" \
  ipv6.method manual ipv6.addresses "2001:db8:56::12/64" ipv6.gateway "2001:db8:56::1" \
  autoconnect yes

sudo nmcli con mod "static-lan" +ipv4.dns "9.9.9.9"   # '+' appends; omitting '+' overwrites!
sudo nmcli con up "static-lan"                         # Mandatory to activate live (or: nmcli device reapply enp2s0)
```

After hand-editing a `0600` `.nmconnection` file, run `sudo nmcli con reload && sudo nmcli con up "<name>"`.

### 2.2 Ubuntu 26.04 LTS: Netplan (`/etc/netplan/*.yaml`)

Netplan merges YAML configs alphabetically (`00-*` through `99-*`) and generates backend files under `/run/systemd/network/` (`renderer: networkd`, server default) or `/run/NetworkManager/` (desktop default).

- Enforce mode **`0600`** on every YAML file (`sudo chmod 0600 /etc/netplan/*.yaml`).
- Inspect `netplan status --all` and `netplan status --diff` to detect conflicts with `50-cloud-init.yaml`.
- Never use deprecated `gateway4:` or `gateway6:` — always define default routes under `routes:`.

```yaml
# /etc/netplan/99-static.yaml  (sudo chmod 0600)
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.56.11/24
        - "2001:db8:56::11/64"
      routes:
        - to: default
          via: 192.168.56.1
        - to: "::/0"
          via: "2001:db8:56::1"
      nameservers:
        search: [example.local]
        addresses: [1.1.1.1, 8.8.8.8]
```

Always validate safely over SSH: `sudo netplan generate` (syntax check only) -> `sudo netplan try` (120s auto-rollback if SSH drops) -> `sudo netplan apply`.

### 2.3 Native `systemd-networkd` (`.network` Files Without Netplan)

Minimal servers, containers, and hosts running `systemd-networkd` directly use INI files under `/etc/systemd/network/` (highest priority, overriding `/run/systemd/network/` and `/usr/lib/systemd/network/`). Three file types exist: `.link` (interface naming/MAC), `.netdev` (virtual bridges/bonds/VLANs), and `.network` (IPs/routes/DNS). Prefix manual `.network` files below `70` (e.g., `10-enp2s0.network`) so they override generated defaults:

```ini
# /etc/systemd/network/10-enp2s0.network
[Match]
Name=enp2s0

[Network]
Address=192.168.56.11/24
Address=2001:db8:56::11/64
DNS=1.1.1.1
Domains=example.local

[Route]
Gateway=192.168.56.1
```

Apply live with `sudo networkctl reload && sudo networkctl reconfigure enp2s0`, and inspect with `networkctl list` and `networkctl status enp2s0`. `systemd-resolved` consumes `DNS=` and `Domains=` fields directly. Never manage the exact same NIC with both `NetworkManager` and `systemd-networkd` concurrently.

---

## 3. Hostnames, NSS, `systemd-resolved`, and DNS Diagnostics

```bash
hostnamectl
sudo hostnamectl set-hostname web01.example.com    # Persists into /etc/hostname
```

Keep local loopback mappings intact in `/etc/hosts` (`127.0.0.1 localhost`; Ubuntu adds `127.0.1.1 web01.example.com web01`).

### 3.1 `/etc/nsswitch.conf`, `/etc/gai.conf`, and `getent` vs. `dig`

The `hosts:` line in `/etc/nsswitch.conf` governs application lookup precedence (`hosts: files dns` or `files resolve [!UNAVAIL=return] dns`): `files` checks `/etc/hosts` before querying DNS.

- **`getent` vs `dig` trap:** `dig`, `host`, and `nslookup` query DNS resolvers directly and **bypass `/etc/hosts` and `/etc/nsswitch.conf`**. Test real application name resolution via `getent hosts <name>` or `getent ahosts <name>`.
- **`getaddrinfo(3)` IPv6 vs IPv4 selection (`/etc/gai.conf`):** when a host resolves both `AAAA` (IPv6) and `A` (IPv4) records, RFC 6724 defaults to trying IPv6 first. If dual-stack apps stall on a host lacking IPv6 internet reachability, uncomment `precedence ::ffff:0:0/96  100` inside `/etc/gai.conf` to prefer IPv4 cleanly without disabling IPv6 in the kernel.

### 3.2 `systemd-resolved` Internals (`127.0.0.53` vs `127.0.0.54`)

- **Ubuntu 26.04 LTS:** `/etc/resolv.conf` symlinks to `../run/systemd/resolve/stub-resolv.conf` (`nameserver 127.0.0.53`, served by `systemd-resolved`). Configure DNS in Netplan (or `/etc/systemd/resolved.conf`, supporting `DNSOverTLS=` and `DNSSEC=`), never by editing `/etc/resolv.conf`.
  - **`127.0.0.53`:** local caching stub resolver enforcing split-DNS (`~domain` per-link routing) and DNSSEC.
  - **`127.0.0.54`:** proxy stub forwarding straight to upstream DNS servers (visible in `ss -tulnp`).
  - **`/run/systemd/resolve/resolv.conf`:** holds the actual upstream DNS server IPs (useful for containers that cannot talk to `127.0.0.53` inside separate network namespaces).
- **Rocky / AlmaLinux 10:** NetworkManager regenerates `/etc/resolv.conf` from active profiles (`ipv4.dns`).

```bash
resolvectl status                         # Replaces removed 'systemd-resolve'
resolvectl query web01.example.com
sudo resolvectl flush-caches

dig example.com A                         # AAAA, MX, TXT, NS also supported
dig +short example.com
dig @8.8.8.8 example.com
dig -x 192.168.56.12
dig +trace example.com
host example.com && nslookup example.com 1.1.1.1
```

In `/etc/resolv.conf`, `search` suffixes append only to non-FQDN queries lacking a trailing dot `.`.

---

## 4. Time Synchronization (`timedatectl`, `chrony`, and NTS)

Accurate clocks are essential for TLS (`notBefore`/`notAfter`), Kerberos/LDAP, distributed log correlation, and `systemd` timers. Linux maintains UTC in the hardware RTC (`sudo hwclock --show` / `--systohc`), reads it at boot, and disciplines the system clock continuously over NTP (`UDP 123`). Strata run from `0` (atomic/GPS) and `1` (primary) through `15`; stratum `16` means unsynchronized.

```bash
timedatectl status
timedatectl list-timezones | grep -i madrid
sudo timedatectl set-timezone Europe/Madrid
sudo timedatectl set-ntp true
timedatectl show -p NTPSynchronized --value
```

### 4.1 Under the Hood: NTPv4 Discipline (`adjtimex`) and NTS-KE (`4460/tcp`)

- **How NTP measures time across latency:** `chrony` exchanges four timestamps (`T1` client send, `T2` server receive, `T3` server reply, `T4` client receive). Round-trip delay equals `(T4 - T1) - (T3 - T2)`, and clock offset equals `((T2 - T1) + (T3 - T4)) / 2`.
- **Slewing vs stepping:** normally `chronyd` adjusts clock drift smoothly (*slewing* via kernel `adjtimex(2)`) so timestamps stay strictly monotonic without jumping backward during database commits. `makestep 1.0 3` permits instantaneous jumping only during startup if offset exceeds 1.0s.
- **NTS (`Network Time Security`):** fresh **Ubuntu 26.04 LTS** installs enable `nts` by default inside `/etc/chrony/sources.d/ubuntu-ntp-pools.sources` (`chrony.service`; upgraded 24.04 hosts may keep `systemd-timesyncd` until `sudo apt install chrony` replaces it). **Rocky / AlmaLinux 10** runs `chronyd.service` (`/etc/chrony.conf`).
  - Before exchanging NTP packets on **UDP `123`**, an `nts`-configured client opens a **TLS 1.3 handshake (`NTS-KE`) on TCP port `4460`** to obtain AEAD authentication cookies. If outbound TCP `4460` is blocked, `chrony` will **never** silently fall back to unauthenticated plain NTP for that source.

```text
# /etc/chrony.conf (EL10) or /etc/chrony/chrony.conf (Ubuntu 26.04)
pool pool.ntp.org iburst
server 192.168.56.12 iburst prefer
# For NTS-capable upstream servers: server time.cloudflare.com iburst nts

makestep 1.0 3
driftfile /var/lib/chrony/drift
rtcsync

# Internal NTP server mode (also open UDP 123 in firewall!):
allow 192.168.56.0/24
# local stratum 10              # Enable ONLY on isolated air-gapped networks!
```

Reloading and diagnostics:

```bash
sudo chronyc reload sources     # Reload sources.d/ changes without restarting chronyd
chronyc -N sources -v           # ^* synced, ^+ combined good, ^- outlier, ^? UNREACHABLE
chronyc -N tracking             # Reference ID, Stratum, offset, Leap status ('Normal'!)
sudo chronyc -N authdata        # Confirm NTS Mode=NTS and non-zero KeyID/Type/KLen
sudo chronyc clients            # Downstream peers synced to this host
sudo chronyc makestep           # Immediate clock step
```

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Primary persistent net config | `/etc/netplan/*.yaml` (`0600`) | `/etc/NetworkManager/system-connections/*.nmconnection` (`0600`, `nmcli`) |
| Native `systemd-networkd` | Backed by Netplan (`renderer: networkd`) or `/etc/systemd/network/*.network` | Not default (NetworkManager used) |
| Local DNS stub / CLI | `systemd-resolved` (`resolvectl`, `127.0.0.53`/`54`) | NetworkManager-managed `/etc/resolv.conf` |
| Default time daemon & conf | `chrony` (`chrony.service`, `/etc/chrony/chrony.conf` + `sources.d/`, NTS on) | `chrony` (`chronyd.service`, `/etc/chrony.conf`) |
| Outbound ports for NTS | UDP `123` + TCP `4460` | UDP `123` + TCP `4460` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `nmcli con mod` ran yet `ip a` shows old IP | Profile saved on disk, not activated | Run `sudo nmcli con up "<name>"` (or `nmcli device reapply`) |
| `netplan apply` warns permissions open or overlaps | YAML != `0600`, or conflicts with `50-cloud-init.yaml` | `chmod 0600 /etc/netplan/*.yaml`, check `netplan status --diff`, test via `netplan try` |
| Direct edits to `/etc/resolv.conf` disappear | Overwritten by `systemd-resolved` or `NetworkManager` | Configure DNS in Netplan YAML / `nmcli con mod ... ipv4.dns` |
| `dig app.internal` prints `NXDOMAIN` despite `/etc/hosts` | `dig` bypasses `nsswitch.conf` and `/etc/hosts` | Test real NSS lookup with `getent hosts app.internal` |
| `chronyc sources` shows `^?` behind strict firewall on Ubuntu 26.04 | Outbound TCP `4460` (NTS-KE) or UDP `123` blocked | Permit TCP `4460` + UDP `123`, or point to internal plain NTP server |
| `ping -6 fe80::1` fails (`Invalid argument`) | Link-local IPv6 needs egress interface scope | Append `%<iface>`: `ping -6 fe80::1%enp2s0` |

---

## 6. Worked End-to-End Scenario

**Situation:** Synchronize an air-gapped Ubuntu 26.04 LTS host (`192.168.56.11/24`) against a local Rocky/AlmaLinux 10 NTP server (`192.168.56.12/24`, no internet), resolve `ntp-rk.internal` via `/etc/hosts`, and also inspect `systemd-resolved`'s real upstream file vs stub symlink.

```bash
# On rocky-node (192.168.56.12 — internal NTP server):
cat <<'EOF' | sudo tee -a /etc/chrony.conf >/dev/null
allow 192.168.56.0/24
local stratum 10
EOF
sudo firewall-cmd --permanent --add-service=ntp && sudo firewall-cmd --reload
sudo systemctl enable --now chronyd && sudo systemctl restart chronyd

# On ubuntu-node (192.168.56.11 — replace default NTS pool cleanly on isolated net):
sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources /etc/chrony/sources.d/ubuntu-ntp-pools.sources.disabled 2>/dev/null || true
cat <<'EOF' | sudo tee /etc/chrony/sources.d/internal-ntp.sources >/dev/null
server 192.168.56.12 iburst prefer
EOF
sudo chronyc reload sources && sudo chronyc makestep
chronyc -N sources -v
chronyc -N tracking

# Verify NSS resolution & systemd-resolved files
echo '192.168.56.12 ntp-rk.internal ntp-rk' | sudo tee -a /etc/hosts >/dev/null
getent hosts ntp-rk.internal
ls -l /etc/resolv.conf /run/systemd/resolve/{stub-resolv.conf,resolv.conf}
```

---

## 7. Offline Manual References

- `man 8 ip`, `man 8 ip-address`, `man 8 ip-neighbour`, `man 8 ethtool`
- `man 1 nmcli`, `man 5 nm-settings-nmcli`, `man 5 netplan`, `man 5 systemd.network`, `man 1 networkctl`
- `man 1 resolvectl`, `man 5 resolved.conf`, `man 5 gai.conf`, `man 1 dig`, `man 1 getent`
- `man 8 chronyd`, `man 5 chrony.conf`, `man 1 chronyc`, `man 1 timedatectl`, `man 8 hwclock`