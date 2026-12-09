# Lab: Packet Filtering, `conntrack`, Port Forwarding, and NAT (`nftables`, `firewalld`, `ufw`)

Run **strictly one** firewall manager per VM at a time (`nftables` OR `ufw` OR `firewalld`). Never run `nft flush ruleset` on a host managed by `firewalld`, `ufw`, Docker, or `libvirt`. Take snapshots of `ubuntu-node` (`192.168.56.11`) and `rocky-node` (`192.168.56.12`) and keep direct VM console access open throughout.

---

## Part 1 — Persistent Kernel Forwarding and `conntrack` Telemetry

1. On both VMs, inspect `sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding`, persist both set to `1` in `/etc/sysctl.d/99-lab-forward.conf`, apply via `sudo sysctl --system`, and verify.
2. Inspect live connection tracking counters on both VMs (`sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max` and `sudo head -n 10 /proc/net/nf_conntrack` if loaded).

---

## Part 2 — Native `nftables`, `output` vs `prerouting` Redirect, and `nft monitor trace` (`ubuntu-node`)

Confirm `sudo ufw status` prints `inactive` before starting.

1. Run `sudo nft list tables` and `sudo nft -a list ruleset`.
2. Create temporary table `inet lab_tmp`, base chain `input` (`policy accept`), rule counting `tcp dport 8080`, and named IPv4 set `block_src`. Launch `python3 -m http.server 8080` on `ubuntu-node`, verify `rocky-node` connects (`curl http://192.168.56.11:8080/`), insert a `drop` rule matching `@block_src`, add `192.168.56.12` (`nft add element`), confirm `rocky-node` drops while `127.0.0.1` works, remove `192.168.56.12` (`nft delete element`), delete rule by `# handle`, and delete `table inet lab_tmp`.
3. **Live packet tracing (`nft monitor trace`):** create a brief drop rule inside a scratch chain (`meta nftrace set 1` on `ip saddr 192.168.56.12 tcp dport 9998`), watch `sudo nft monitor trace` in Pane 1 while probing `nc -zv -w 2 192.168.56.11 9998` from `rocky-node`, observing the exact table, chain, and verdict handle printed live, then remove the scratch table.
4. Dry-run two invalid snippets with `sudo nft -c -f` to see parser rejections:
   - `masquerade` inside a `type filter` chain.
   - `tcp dport 8088 dnat to 192.168.56.12:80` (missing `ip`) inside `table inet nat`.
5. Back up `/etc/nftables.conf`, write a persistent dual-stack ruleset:
   - `table inet filter` (`input` policy `drop`: `lo`, `established,related`, `invalid drop`, IPv4 ICMP + all `ipv6-icmp`, named set allowing `22, 80, 443, 8080, 8088`, rate-limited log `nft-drop-in: `; `forward` policy `drop`: `established,related`, `invalid drop`, `ct status dnat accept`, `<PRIV_IF>` -> `<WAN_IF>`).
   - `table inet nat`:
     - `prerouting`: `REDIRECT` `<PRIV_IF>` TCP `80` -> `:8080`, `DNAT` `<PRIV_IF>` TCP `8088` -> `dnat ip to 192.168.56.12:8090`
     - `postrouting`: `masquerade` outbound toward `192.168.56.12`
   Validate via `sudo nft -c -f /etc/nftables.conf`, commit (`sudo nft -f /etc/nftables.conf`), and enable `nftables`.
6. **Prove the `prerouting` vs `output` NAT hook trap:** start HTTP on `ubuntu-node:8080` and `rocky-node:8090` (open `8090` temporarily on `rocky-node`).
   - From **`rocky-node`**, confirm `curl http://192.168.56.11:80/` hits `8080` (`REDIRECT`) and `curl http://192.168.56.11:8088/` hits `rocky-node:8090` (`DNAT` + `masquerade`).
   - From **`ubuntu-node` itself**, run `curl -m 2 http://127.0.0.1:80/` and prove it **fails** (`Connection refused`) because local-origin packets skip `prerouting`! Now add `chain output { type nat hook output priority dstnat; policy accept; ip daddr 127.0.0.1 tcp dport 80 redirect to :8080; }`, reload `/etc/nftables.conf`, and confirm `curl http://127.0.0.1:80/` now succeeds!
7. Disable `nftables` (`sudo systemctl disable --now nftables`) before Part 4 (`ufw`).

---

## Part 3 — `firewalld` Zones, Source Precedence, Rich Rules, NAT, and Policies (`rocky-node`)

1. Confirm `FirewallBackend=nftables` in `/etc/firewalld/firewalld.conf`, check `--state`, `--get-default-zone`, `--get-active-zones`, and `--zone=public --list-all`.
2. Start `python3 -m http.server 8089`. Run `sudo firewall-cmd --permanent --zone=public --add-port=8089/tcp` **without** `--reload`, confirm `nc -zv -w 2 192.168.56.12 8089` from `ubuntu-node` stays blocked, then run `sudo firewall-cmd --reload` and confirm it opens.
3. Add `8091/tcp` at runtime only, watch `--reload` drop it, re-add runtime `8091/tcp`, run `sudo firewall-cmd --runtime-to-permanent`, and confirm `--reload` retains it.
4. Copy `/usr/lib/firewalld/services/ssh.xml` -> `/etc/firewalld/services/lab-http.xml` (`8090/tcp`), reload, and enable `lab-http` in `public`. Add rich rules allowing `8092/tcp` strictly from `192.168.56.11` and rejecting `8093/tcp` (`log prefix="fw-rej: " level="warning" limit value="3/m" reject`), test both from `ubuntu-node`, and inspect `journalctl -k | grep fw-rej`.
5. Forward local `80/tcp` -> `toport=8090` (`curl http://192.168.56.12:80/` from `ubuntu-node`, AND check `curl http://127.0.0.1:80/` locally on `rocky-node`!). Enable `--add-masquerade` and forward `8095/tcp` -> `toport=8080:toaddr=192.168.56.11`.
6. Check `firewall-cmd --zone=public --query-forward`, then build persistent cross-zone policy `lab-int-to-ext` (`--add-ingress-zone internal`, `--add-egress-zone external`, `--set-target ACCEPT`, `--add-masquerade`, `--reload`, `sudo firewall-cmd --info-policy lab-int-to-ext`).

---

## Part 4 — `ufw` Rules, Routing, and NAT (`ubuntu-node`)

Ensure `nftables.service` is stopped/disabled first.

1. Set defaults (`deny incoming`, `allow outgoing`, `deny routed`), **allow `OpenSSH` first**, enable `ufw`, and inspect `sudo ufw status verbose` and `numbered`.
2. Add `allow 80,443/tcp`, `allow from 192.168.56.0/24 to any port 8080 proto tcp`, `allow in on <PRIV_IF> to any port 8090 proto tcp`, preview `--dry-run allow http`, add `limit 22/tcp`, add `reject 8094/tcp`, insert at slot `1`, and delete by number. Inspect `ufw app list` and `ufw app info OpenSSH`.
3. Add routed forwarding (`sudo ufw route allow in on <PRIV_IF> out on <WAN_IF>` and scoped DNAT `route allow` to `192.168.56.12 port 8090 proto tcp`). Back up `/etc/ufw/before.rules` to `/var/tmp/before.rules.bak`, prepend `*nat ... COMMIT` above `*filter` (`PREROUTING` `DNAT` `<PRIV_IF>` `8088` -> `192.168.56.12:8090`; `POSTROUTING` `MASQUERADE`), run `sudo ufw disable && sudo ufw enable`, inspect `sudo iptables -t nat -L -n -v`, and test `curl http://192.168.56.11:8088/` from `rocky-node`.

---

## Part 5 — Legacy `iptables-nft` Translation Check

Inspect `sudo iptables -L -n -v --line-numbers`, `sudo iptables -t nat -L -n -v`, and translate two rules via `iptables-translate`:
- `iptables-translate -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT`
- `iptables-translate -t nat -A POSTROUTING -o eth0 -j MASQUERADE`

---

## Part 6 — Gateway Policy Drill (`rocky-node`)

Configure `firewalld` persistently so `192.168.56.11` reaches TCP `8888` forwarded locally to `8090` while TCP `9999` is rejected with rate-limited kernel logging. Reload `firewalld` and prove both results from `ubuntu-node`.

---

## Cleanup Checklist

```bash
pkill -f 'http\.server' 2>/dev/null || true
# On ubuntu-node:
sudo cp /var/tmp/before.rules.bak /etc/ufw/before.rules 2>/dev/null || true
sudo ufw --force reset && sudo ufw allow OpenSSH
sudo rm -f /etc/sysctl.d/99-lab-forward.conf /var/tmp/before.rules.bak
sudo sysctl --system >/dev/null

# On rocky-node:
sudo firewall-cmd --permanent --delete-policy=lab-int-to-ext 2>/dev/null || true
sudo firewall-cmd --permanent --remove-masquerade 2>/dev/null || true
sudo rm -f /etc/firewalld/services/lab-http.xml /etc/sysctl.d/99-lab-forward.conf
# Remove temporary ports (8089, 8091, 8090), forward-ports, and rich rules, then:
sudo firewall-cmd --reload
sudo sysctl --system >/dev/null
```