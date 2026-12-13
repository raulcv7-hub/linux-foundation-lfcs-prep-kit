# Lab: Static Routing, Policy Routing (`RPDB`), Linux Bridges (`br0`), and NIC Bonding (`bond0`)

Take snapshots of both `ubuntu-node` (`192.168.56.11`, Ubuntu 26.04 LTS) and `rocky-node` (`192.168.56.12`, Rocky / AlmaLinux 10) before starting. Never enslave Adapter 1 (NAT/SSH) into `br0` or `bond0`. For Parts 2–4, load harmless kernel dummy interfaces (`sudo modprobe dummy numdummies=2`) unless extra virtual NICs are attached.

---

## Part 1 — Static Routing, Longest-Prefix Match, Metrics, Return Routes, and RPDB

1. On `ubuntu-node`, add three competing volatile routes for unused subnet `172.16.50.0/24`:
   - `172.16.50.0/24 via 192.168.56.12 metric 200`
   - `172.16.50.0/24 via 192.168.56.1 metric 100`
   - `172.16.50.0/28 via 192.168.56.12 metric 500`
   Run `ip route get 172.16.50.5` (`/28` beats `/24` despite metric `500 > 100`!) and `ip route get 172.16.50.100` (`metric 100` beats `metric 200`). Replace the `/28` route via `ip route replace`, test `ip -6 route add 2001:db8:200::/64 via 2001:db8:56::12`, then delete all scratch routes.
2. Attempt `sudo ip route add 172.16.99.0/24 via 10.99.99.1` observing `Nexthop has invalid gateway`.
3. **Cross-node return-route drill:** add `10.200.200.1/24` on `rocky-node`'s `lo` and `10.100.100.1/24` on `ubuntu-node`'s `lo`. On `ubuntu-node`, add `10.200.200.0/24 via 192.168.56.12 dev <PRIV_IF>` and run `ping -c 3 -I 10.100.100.1 10.200.200.1` while running `sudo tcpdump -i <PRIV_IF> -nn icmp` on `rocky-node` (requests arrive, zero replies return!). Add the return route on `rocky-node` (`10.100.100.0/24 via 192.168.56.11 dev <PRIV_IF>`) confirming replies succeed immediately. Clean up both `lo` IPs and routes.
4. **Routing Policy Database (`RPDB`) drill:** inspect `ip rule show`, `ip route show table local | head -n 10`, and `ip route show table main`. Temporarily configure source-based table `100` on `ubuntu-node`:
   ```bash
   sudo ip route add 192.168.56.0/24 dev <PRIV_IF> scope link table 100
   sudo ip route add default via 192.168.56.1 dev <PRIV_IF> table 100
   sudo ip rule add from 192.168.56.11/32 table 100 priority 1000
   ip route get 8.8.8.8                        # Still uses main table (Adapter 1 NAT!)
   ip route get 8.8.8.8 from 192.168.56.11     # Uses table 100 -> via 192.168.56.1 dev <PRIV_IF>!
   ```
   Verify `sysctl net.ipv4.conf.all.rp_filter`, then immediately clean up rule `priority 1000` (`sudo ip rule del priority 1000`) and flush `sudo ip route flush table 100`.
5. **Persistent static routes:**
   - `rocky-node` (`nmcli`): append `+ipv4.routes "172.16.50.0/24 192.168.56.11 250"` onto `lab-priv`, `sudo nmcli con up lab-priv`, verify `metric 250`, then remove with `-ipv4.routes`.
   - `ubuntu-node` (`netplan`): add `172.16.50.0/24` (`via: 192.168.56.12`, `metric: 250`) under `routes:` in `/etc/netplan/99-lab-priv.yaml` (`0600`), run `sudo netplan generate && sudo netplan try`, confirm in `ip route show`, then remove.

---

## Part 2 — Linux Bridges (`br0`) and Quick `802.1Q` VLAN Check

*(Load `sudo modprobe dummy numdummies=2`; substitute `<PORT1>`/`<PORT2>` with `dummy0`/`dummy1` or spare NICs.)*

1. **`rocky-node` (`nmcli`):** create `br0` (`bridge.stp no`, `10.150.1.12/24`, `connection.autoconnect-ports 1`), attach `<PORT1>` (`controller br0 port-type bridge`), activate `br0-port1` and `br0`. Verify `bridge link show`, `bridge fdb show br br0`, `ip link show master br0`, and confirm `<PORT1>` holds zero IPv4 address.
2. **`ubuntu-node` (`netplan`):** author `/etc/netplan/99-lab-bridge.yaml` (`0600`) bridging `<PORT1>` (`dhcp4: false, dhcp6: false`) into `br0` (`10.150.1.11/24`, `stp: false`, `forward-delay: 0`). Run `sudo netplan generate && sudo netplan try`, inspect `bridge link show`, `ip link show master br0`, and `ip -br addr show br0 <PORT1>`.
3. Load `sudo modprobe br_netfilter` and check `sysctl net.bridge.bridge-nf-call-iptables`. Remove `br0` before Part 3.
4. **Quick `802.1Q` VLAN check:** on either VM, create volatile `sudo ip link add link dummy0 name dummy0.20 type vlan id 20`, inspect `ip -d link show dummy0.20` (`vlan protocol 802.1Q id 20`), then delete `sudo ip link del dummy0.20`.

---

## Part 3 — NIC Bonding (`bond0`) and Failover Proof

1. Confirm `teamd` is absent on `rocky-node` (`command -v teamd || echo "REMOVED"`).
2. **`rocky-node` (`nmcli` activation trap):** create `bond0` (`mode=active-backup,miimon=100,primary=<PORT1>,updelay=200,downdelay=200`, `10.150.2.12/24`, initially `connection.autoconnect-ports 0`). Create `bond0-p1` and `bond0-p2` (`controller bond0 port-type bond`). Run **only** `sudo nmcli con up bond0` and check `cat /proc/net/bonding/bond0` (zero slaves attached!). Bring up `bond0-p1` and `bond0-p2` and set `connection.autoconnect-ports 1`; verify both report `MII Status: up`.
3. **`ubuntu-node` (`netplan` `up-delay` trap):** write `/etc/netplan/99-lab-bond.yaml` (`0600`) with `mii-monitor-interval: 100` and invalid `up-delay: 150`. Confirm `sudo netplan generate` rejects `150`. Fix both `up-delay` and `down-delay` to `200`, apply via `sudo netplan generate && sudo netplan try`, and confirm `lsmod | grep bonding`.
4. **Live failover proof:** inspect `cat /proc/net/bonding/bond0`, take `<PORT1>` down (`sudo ip link set <PORT1> down`), re-check `/proc/net/bonding/bond0` confirming `Currently Active Slave` flipped to `<PORT2>` and `Link Failure Count` became `1`, then restore `<PORT1>` up and confirm failback after 300ms.

---

## Part 4 — Stacked `NIC` -> `bond0` -> `br0`

On `rocky-node` (or `ubuntu-node`), configure `bond0` with zero IP (`ipv4.method disabled` / `dhcp4: false`), attach `bond0` under `br0` holding `10.199.1.12/24` (`bridge.stp no`), confirm via `ip -br addr show br0 bond0 <PORT1> <PORT2>` that **only** `br0` carries an IP, and verify `ip link show master br0` lists `bond0`.

---

## Part 5 — Integrated Multi-Link and Routing Drill

Maintain a persistent `active-backup` `bond0` (`miimon=100`, `primary=<PORT1>`, `10.199.2.X/24`) paired with a persistent static route `172.20.0.0/16` via `192.168.56.1` (`metric 300`). Trigger a failure on `<PORT1>`, confirm failover to `<PORT2>` in `/proc/net/bonding/bond0`, and verify `ip route get 172.20.1.1` selects `192.168.56.1`.

---

## Cleanup Checklist

```bash
# On rocky-node:
for c in bond0 bond0-p1 bond0-p2 br0 br0-port1; do sudo nmcli con del "$c" 2>/dev/null || true; done
sudo nmcli con mod lab-priv -ipv4.routes "172.20.0.0/16 192.168.56.1 300" 2>/dev/null || true
sudo nmcli con up lab-priv 2>/dev/null || true
sudo modprobe -r dummy 2>/dev/null || true

# On ubuntu-node:
sudo ip rule del priority 1000 2>/dev/null || true
sudo ip route flush table 100 2>/dev/null || true
sudo rm -f /etc/netplan/99-lab-bridge.yaml /etc/netplan/99-lab-bond.yaml
sudo netplan apply
sudo modprobe -r dummy 2>/dev/null || true
```