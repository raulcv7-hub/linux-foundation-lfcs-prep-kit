# Static Routing, Policy Routing (`RPDB`), Linux Bridges (`br0`), and NIC Bonding (`bond0`)

## 1. Static Routing Fundamentals and Persistence

Whenever the Linux kernel transmits or forwards an IP packet, it chooses the winning entry in a routing table strictly in two steps:

1. **Longest-prefix match:** the most specific CIDR prefix always wins (`/28` beats `/24`, `/24` beats `/16`, and any prefix beats `default` `0.0.0.0/0` or `::/0`), completely ignoring `metric`.
2. **Lowest `metric` tie-breaker:** when two routes share the exact same prefix length, the smallest numeric `metric` wins (`metric 100` beats `metric 200`).

```bash
ip route show                     # IPv4 'main' table (ip -6 route show for IPv6)
ip route get 172.16.5.25          # Exact winning route, egress NIC, and source IP chosen by kernel
ip route get 172.16.5.25 from 192.168.56.11   # Test source-based policy routing
ip rule show                      # Routing Policy Database (RPDB) table evaluation order
```

### 1.1 Volatile Runtime Routes (`ip route`)

Routes added directly via `ip route` exist solely in RAM and vanish at reboot or interface restart:

```bash
sudo ip route add 172.16.5.0/24 via 192.168.56.1 dev enp2s0 metric 200
sudo ip route replace 172.16.5.0/24 via 192.168.56.254 dev enp2s0
sudo ip route del 172.16.5.0/24
sudo ip route add 198.51.100.10/32 dev enp2s0 scope link       # Direct on-link host route
sudo ip -6 route add 2001:db8:2::/64 via 2001:db8:56::1 dev enp2s0
```

Two common static-routing failures:

- **`Nexthop has invalid gateway`:** Linux refuses `via 10.99.99.1` unless a local NIC holds an IP inside `10.99.99.x` (use `onlink` / `on-link: true` only when intentionally targeting an off-subnet adjacent L2 peer).
- **Asymmetric / missing return route:** adding a route on Host A only guides outbound packets. Every intermediate hop needs `net.ipv4.ip_forward = 1` + permitting `forward` firewall rules, and the destination host needs a valid return route back to Host A.

### 1.2 Persistent Static Routes (`nmcli` and `netplan`)

Rocky / AlmaLinux 10 (`nmcli`):

```bash
sudo nmcli con mod "static-lan" +ipv4.routes "172.16.5.0/24 192.168.56.1 200"
sudo nmcli con mod "static-lan" +ipv6.routes "2001:db8:2::/64 2001:db8:56::1"
sudo nmcli con mod "static-lan" -ipv4.routes "172.16.5.0/24 192.168.56.1 200"
sudo nmcli con mod "mgmt-dhcp" ipv4.never-default yes    # Stops secondary DHCP NIC stealing default route
sudo nmcli con up "static-lan"
```

Ubuntu 26.04 LTS (`netplan`, mode `0600`):

```yaml
# /etc/netplan/99-routes.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      dhcp4: false
      addresses: [192.168.56.11/24]
      routes:
        - to: 172.16.5.0/24
          via: 192.168.56.12
          metric: 200
        # Optional off-subnet next hop:
        # - to: 198.51.100.0/24
        #   via: 10.99.99.1
        #   on-link: true
```

Validate safely with `sudo netplan generate && sudo netplan try`.

### 1.3 Under the Hood: Routing Policy Database (`RPDB`) and `rp_filter`

One single `main` routing table cannot support two default gateways on a dual-homed server cleanly: replies arriving on NIC B would leave via NIC A's default gateway and get dropped upstream or fail strict **Reverse Path Filtering (`rp_filter`)**.

Linux solves this with the **Routing Policy Database (`RPDB`)** (`ip rule`), evaluating rules top-down by priority (`0`, `32766`, `32767`) to select which routing table (`local` `255`, `main` `254`, `default` `253`, or custom tables `1–252` optionally named in `/etc/iproute2/rt_tables` or `/etc/iproute2/rt_tables.d/*.conf`) handles the packet:

```bash
# Send replies sourced from 192.168.56.11 out NIC2's own gateway using custom table 100
sudo ip route add 192.168.56.0/24 dev enp2s0 scope link table 100
sudo ip route add default via 192.168.56.1 dev enp2s0 table 100
sudo ip rule add from 192.168.56.11/32 table 100 priority 1000

ip rule show
ip route show table 100
ip route get 8.8.8.8 from 192.168.56.11
```

*(Persistence: in Netplan, place `table: 100` under `routes:` and add `routing-policy: [{ from: 192.168.56.11/32, table: 100, priority: 1000 }]`; in `nmcli`, append `table=100` to `ipv4.routes` and add `ipv4.routing-rules "priority 1000 from 192.168.56.11/32 table 100"`. If legitimate asymmetric routing occurs, inspect `sysctl net.ipv4.conf.all.rp_filter` — `1` strict mode drops packets arriving on an unexpected interface, whereas `2` loose mode allows any reachable return route.)*

---

## 2. Linux Bridges (`br0`) and VLAN `802.1Q` Tagging

A Linux bridge operates as a software Layer 2 Ethernet switch inside the kernel, forwarding frames across attached ports — physical NICs, KVM tap interfaces (`vnet0`), or container `veth` pairs.

### 2.1 Under the Hood: Bridge FDB, STP Timers, and `br_netfilter`

- **Forwarding Database (`FDB`):** as frames arrive on a port, the bridge records `<source_MAC, ingress_port>` inside its FDB (`bridge fdb show br br0`, aged out after ~300s by default). Known unicast destinations forward strictly out the learned port; unknown unicast, broadcast, and multicast frames flood every other port in the bridge.
- **STP (`Spanning Tree Protocol`):** prevents L2 broadcast storms across redundant multi-switch loops, yet transitions ports through `listening` and `learning` (`forward-delay`, typically `15`s each) before forwarding. Disable STP (`bridge.stp no` / `stp: false`, `forward-delay: 0`) on single-uplink hosts so VMs and DHCP clients get instant link forwarding.
- **Golden IP rule:** assign IP addresses, gateways, and DNS **exclusively to `br0`**. Attached member ports stay purely Layer 2 with zero IP addresses; leaving an IP on a bridged NIC breaks ARP and routing.
- **`br_netfilter` trap:** when `br_netfilter` loads (common on Docker/Kubernetes nodes), `net.bridge.bridge-nf-call-iptables = 1` routes L2 bridged frames up through L3 Netfilter `FORWARD` chains — unexpectedly blocking VM/bridge traffic unless permitted in the host firewall.

### 2.2 Configuring `br0` (`nmcli` and `netplan`)

Rocky / AlmaLinux 10 (`nmcli` uses `controller` / `port-type`, replacing older `master` / `bridge-slave` aliases):

```bash
# Disable standalone NIC profile so it never pulls conflicting DHCP on reboot
sudo nmcli con mod "enp2s0" autoconnect no && sudo nmcli con down "enp2s0"

sudo nmcli con add type bridge con-name br0 ifname br0 \
  bridge.stp no ipv4.method manual ipv4.addresses "192.168.56.12/24" \
  connection.autoconnect-ports 1

sudo nmcli con add type ethernet con-name br0-port1 ifname enp2s0 controller br0 port-type bridge
sudo nmcli con up br0-port1
sudo nmcli con up br0
```

Ubuntu 26.04 LTS (`netplan`, mode `0600`):

```yaml
# /etc/netplan/99-bridge.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      dhcp4: false
      dhcp6: false
  bridges:
    br0:
      interfaces: [enp2s0]
      dhcp4: false
      addresses: [192.168.56.11/24]
      parameters:
        stp: false
        forward-delay: 0
```

Inspect bridges using `iproute2` (replaces removed/deprecated `brctl`):

```bash
bridge link show                  # Attached ports and STP forwarding states
bridge fdb show br br0            # Learned MAC forwarding database
bridge vlan show                  # VLAN filtering table (if enabled)
ip link show master br0           # Member interfaces attached to br0
ip -br addr show br0              # Confirms IP sits exclusively on br0
```

*(Quick 802.1Q VLAN sub-interface reference: tag VLAN ID `20` on a trunk port with `sudo ip link add link enp2s0 name enp2s0.20 type vlan id 20`, persisted in `nmcli` via `con add type vlan dev enp2s0 id 20` or in Netplan under `vlans:` -> `link: enp2s0`, `id: 20`. Note: VRF and WireGuard tunnels remain optional topics outside official LFCS objectives.)*

---

## 3. NIC Bonding (`bond0`)

NIC bonding combines two or more Ethernet ports under one logical interface (`bond0`) sharing one IP address for link redundancy and/or multi-flow bandwidth aggregation. **`teamd` was deprecated in RHEL 9 and removed completely in Rocky/AlmaLinux 10** — kernel bonding (`bonding.ko`) is the universal standard across both distributions.

### 3.1 Bonding Modes, Hash Policies, and LACP Internals

| Mode | Name | Failover | Load balance | Switch config needed? | Operational notes |
| :---: | :--- | :---: | :---: | :--- | :--- |
| `0` | `balance-rr` | Yes | TX + RX (round-robin) | Static trunk | Risk of out-of-order TCP delivery |
| `1` | `active-backup` | Yes | None (1 active slave) | **No** | Simplest failover default; works on unmanaged switches & VMs |
| `2` | `balance-xor` | Yes | TX (hash) | Static trunk | Preserves per-flow packet order |
| `3` | `broadcast` | Yes | None (duplicates all) | Specialized | Sends every frame on every link |
| `4` | `802.3ad` (LACP) | Yes | TX + RX (multi-flow) | **Yes — LACP port-channel** | Negotiates `LACPDU` (`Actor`/`Partner`); use `layer3+4` hash for multi-flow spread |
| `5` | `balance-tlb` | Yes | Adaptive TX | No | Balances egress only |
| `6` | `balance-alb` | Yes | Adaptive TX + RX | No | Rewrites ARP replies for ingress load sharing |

**Why a single TCP stream stays capped at 1 NIC's speed under `802.3ad`:** to prevent out-of-order TCP packet arrivals (which trigger spurious fast retransmits), bonding assigns all packets of a flow to one slave using `xmit_hash_policy` (`layer2` hashes MACs only — bad when talking through one router MAC; `layer2+3` adds IP; **`layer3+4`** adds TCP/UDP ports so concurrent flows spread across links while single streams stay ordered).

Essential parameters:
- `miimon=100` (`mii-monitor-interval: 100`): polls link carrier every 100 ms.
- `primary=enp2s0`: preferred active slave in `active-backup` (`primary_reselect`: `always`, `better`, `failure`).
- `updelay=200` / `downdelay=200` (`up-delay` / `down-delay`): stabilization wait in ms — **must be exact integer multiples of `miimon`**!
- `lacp_rate=fast` (`lacp-rate: fast`): 1s LACPDU keepalives instead of 30s (`slow`) in `802.3ad`.

### 3.2 Configuring `bond0` (`nmcli` and `netplan`)

Rocky / AlmaLinux 10 (`nmcli`):

```bash
sudo nmcli con add type bond con-name bond0 ifname bond0 \
  bond.options "mode=active-backup,miimon=100,primary=enp2s0,updelay=200,downdelay=200" \
  ipv4.method manual ipv4.addresses "10.150.2.12/24" \
  connection.autoconnect-ports 1

sudo nmcli con add type ethernet con-name bond0-p1 ifname enp2s0 controller bond0 port-type bond
sudo nmcli con add type ethernet con-name bond0-p2 ifname enp3s0 controller bond0 port-type bond

# Starting the controller alone does NOT start port profiles unless brought up explicitly!
sudo nmcli con up bond0-p1
sudo nmcli con up bond0-p2
sudo nmcli con up bond0
```

Ubuntu 26.04 LTS (`netplan`, mode `0600` — kernel `bonding` loads automatically without legacy `ifenslave`):

```yaml
# /etc/netplan/99-bond.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0: { dhcp4: false, dhcp6: false }
    enp3s0: { dhcp4: false, dhcp6: false }
  bonds:
    bond0:
      interfaces: [enp2s0, enp3s0]
      addresses: [10.150.2.11/24]
      parameters:
        mode: active-backup
        primary: enp2s0
        mii-monitor-interval: 100
        up-delay: 200
        down-delay: 200
```

### 3.3 Verification, Failover, and Stacking (`NIC` -> `bond0` -> `br0`)

Inspect kernel bond status inside `/proc/net/bonding/bond0`:
- Confirm `Bonding Mode`, `Currently Active Slave`, `MII Status: up`, and `Link Failure Count`.
- Under `802.3ad`, confirm every active slave shares the **exact same `Aggregator ID`** (different Aggregator IDs prove LACP negotiation with the switch failed!).
- Test failover live: keep `ping` running while taking `sudo ip link set enp2s0 down`, watch `Currently Active Slave` flip to `enp3s0` and `Link Failure Count` increment, then restore `enp2s0` up.

When stacking a bond under a bridge (typical KVM hypervisor pattern), IP config, routes, and DNS belong **strictly on `br0`** (the topmost Layer 3 interface):

```text
[enp2s0] ─┐
          ├──► [bond0 (no IP)] ──► [br0 (192.168.56.10/24 + routes + DNS)] ──► KVM guests
[enp3s0] ─┘
```

---

## 4. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS (`Netplan`) | Rocky / AlmaLinux 10 (`nmcli`) |
| :--- | :--- | :--- |
| Persistent static routes | `/etc/netplan/*.yaml` (`routes:`) | `nmcli con mod ... +ipv4.routes "..."` |
| Persistent policy routes | `routing-policy:` + `table:` | `ipv4.routing-rules` + `table=` |
| Persistent bridge | `bridges: br0:` (`stp`, `forward-delay`) | `type bridge` + `controller br0 port-type bridge` |
| Persistent bond | `bonds: bond0:` (`mii-monitor-interval`) | `type bond` + `controller bond0 port-type bond` |
| Teaming (`teamd`) | Unused | Removed completely in EL10 |
| Legacy `brctl` / `ifenslave` / `route` | Replaced by `bridge`, `netplan`, `ip route` | Replaced by `bridge`, `nmcli`, `ip route` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Erratic ARP or dropped SSH after bridging/bonding | Left an IP on member NIC alongside `br0`/`bond0` | Strip IP from members; assign IP strictly to topmost interface |
| `nmcli con up bond0` leaves zero slaves in `/proc/net/bonding/bond0` | Starting controller didn't start member port profiles | Run `nmcli con up bond0-p1 && nmcli con up bond0-p2` and set `autoconnect-ports 1` |
| `802.3ad` drops packets or shows split `Aggregator ID`s | Switch ports lack matching LACP port-channel | Configure switch LACP trunk or switch to `active-backup` |
| `ip route add ... via 10.99.99.1` errors (`Nexthop has invalid gateway`) | No local interface holds an IP inside `10.99.99.x` | Fix gateway IP (or add `onlink` only for directly reachable L2 peer) |
| `tcpdump` shows echo request arriving, zero replies returning | Missing return route, `ip_forward=0`, or strict `rp_filter` | Add return route / `ip_forward=1` (or `rp_filter=2` / RPDB table) |
| `netplan generate` rejects `up-delay: 150` | Not an integer multiple of `mii-monitor-interval: 100` | Use exact multiples (`200`) |

---

## 5. Worked End-to-End Scenario

**Situation:** Configure a Rocky / AlmaLinux 10 KVM host with two spare 10 GbE ports (`enp2s0`, `enp3s0`) on an LACP switch trunk. Guests attach to `br0`, the host holds `10.10.10.5/24` on `br0` with static route `10.99.0.0/16` via `10.10.10.1` (`metric 150`), and neither physical NIC nor `bond0` carries any IP address.

```bash
# 1. Create L2-only 802.3ad bond controller (zero IPv4/IPv6!)
sudo nmcli con add type bond con-name bond0 ifname bond0 \
  bond.options "mode=802.3ad,miimon=100,lacp_rate=fast,xmit_hash_policy=layer3+4" \
  ipv4.method disabled ipv6.method disabled connection.autoconnect-ports 1

# 2. Attach both physical NICs as bond ports
sudo nmcli con add type ethernet con-name bond0-p1 ifname enp2s0 controller bond0 port-type bond
sudo nmcli con add type ethernet con-name bond0-p2 ifname enp3s0 controller bond0 port-type bond

# 3. Create L3 bridge controller carrying IP + route, then enslave bond0 into br0
sudo nmcli con add type bridge con-name br0 ifname br0 \
  bridge.stp no ipv4.method manual ipv4.addresses "10.10.10.5/24" \
  +ipv4.routes "10.99.0.0/16 10.10.10.1 150" connection.autoconnect-ports 1
sudo nmcli con mod bond0 controller br0 port-type bridge

# 4. Activate bottom-up and verify
sudo nmcli con up bond0-p1
sudo nmcli con up bond0-p2
sudo nmcli con up bond0
sudo nmcli con up br0

cat /proc/net/bonding/bond0 | grep -E 'Mode|Slave Interface|MII Status|Aggregator ID'
bridge link show
ip -br addr show br0 bond0 enp2s0 enp3s0
ip route get 10.99.10.20
```

---

## 6. Offline Manual References

- `man 8 ip-route`, `man 8 ip-rule`, `man 8 ip-link`, `man 8 bridge`
- `man 1 nmcli`, `man 5 nm-settings-nmcli`, `man 5 netplan`, `man 5 rt_tables`