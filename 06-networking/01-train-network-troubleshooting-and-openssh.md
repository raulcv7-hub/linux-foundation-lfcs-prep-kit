# Lab: Network Troubleshooting, TCP Internals, `tcpdump`, and OpenSSH

Run across `ubuntu-node` (`192.168.56.11`, Ubuntu 26.04 LTS, `ssh.socket`, OpenSSH `10.2p1`) and `rocky-node` (`192.168.56.12`, Rocky / AlmaLinux 10, `sshd.service` + SELinux). Take snapshots of both VMs and keep a hypervisor console or lifeline SSH session open throughout Part 2.

---

## Part 1 — Bottom-Up Triage, TCP States, `ss`, `nc`, `curl`, and `tcpdump`

1. On both VMs, inspect `ip -br link`, `sudo ethtool <PRIV_IF>`, and `ip neigh show` (ping peer -> `sudo ip neigh flush dev <PRIV_IF>` -> re-ping -> watch re-resolution). Run `ip route get 192.168.56.12` and `ip route get 8.8.8.8`.
2. Test Path MTU with DF bit (`ping -c 2 -M do -s 1472 192.168.56.12` vs `-s 1500`). If online, check `tracepath -n 8.8.8.8`, `traceroute -n -T -p 443 8.8.8.8`, and `mtr -rw -c 10 8.8.8.8`.
3. Inspect `sudo ss -tulnp`, `ss -s`, `sudo ss -i -t state established`, `sudo ss -tln sport = :22`, and `sudo ss -tan '( dport = :22 or sport = :22 )'`.
4. **TCP `TIME_WAIT` vs `CLOSE_WAIT` and `Recv-Q`/`Send-Q` observation:**
   - Start a short Python HTTP server (`python3 -m http.server --bind 127.0.0.1 8081 &`), make a request with `curl -s http://127.0.0.1:8081/ >/dev/null`, and run `ss -tan '( dport = :8081 or sport = :8081 )'` confirming `TIME_WAIT` on the client side that closed first. Stop the server.
   - Launch a paused listener holding backlog `1` without calling `accept()`:
     `python3 -c 'import socket,time; s=socket.socket(); s.bind(("127.0.0.1",8082)); s.listen(1); time.sleep(30)' &`
     Connect twice with `nc -w 1 127.0.0.1 8082 &` and inspect `ss -tln sport = :8082` to observe non-zero `Recv-Q` waiting in the `accept` queue!
5. **Loopback bind trap:** run `python3 -m http.server --bind 127.0.0.1 8080 &` on `rocky-node`. Confirm `127.0.0.1:8080` works locally while `ubuntu-node` hitting `192.168.56.12:8080` receives `Connection refused`. Rebind to `0.0.0.0` (open `8080/tcp` temporarily in `firewalld`), verify `ubuntu-node` connects, then stop listener and close `8080/tcp`.
6. Probe ports via `nc -zv -w 3 192.168.56.12 22`, closed port `2299`, `nc -zvu -w 2`, and Bash `timeout 2 bash -c 'exec 3<>/dev/tcp/192.168.56.12/22' && echo OPEN || echo CLOSED`.
7. Practice `curl -Iv`, `curl -sS -o /dev/null -w 'HTTP=%{http_code} TIME=%{time_total}s IP=%{remote_ip}\n'`, `curl -H "Host: api.lab.local"`, and `curl --resolve api.lab.local:8080:127.0.0.1`.
8. Run `sudo tcpdump -i <PRIV_IF> -nn -c 12 port 22`, `sudo tcpdump -i any -nn -e -c 6 icmp`, and BPF flag filter `sudo tcpdump -i lo -nn -c 6 'tcp[tcpflags] & (tcp-syn|tcp-rst|tcp-fin) != 0'`. Capture all three TCP signatures (`[S]`->`[S.]`->`[.]`, `[S]`->`[R.]`, dropped `[S]` retries), save 15 packets (`-w /var/tmp/lab06.pcap`), replay without root (`-r`), inspect ASCII HTTP payload (`-A`), and delete `/var/tmp/lab06.pcap`.

---

## Part 2 — OpenSSH Hardening, Precedence, Ports, and SFTP Chroot

1. **Observe `first-match-wins` (`ubuntu-node`):** inspect `/etc/ssh/sshd_config` top `Include` and `/etc/ssh/sshd_config.d/` (drop temporary `50-lab-cloud.conf` containing `PasswordAuthentication yes` if absent). Write `PasswordAuthentication no` inside `99-hardening.conf`. Confirm `sudo sshd -t` passes yet `sudo sshd -T | grep -i '^passwordauthentication'` still outputs **`yes`**. Rename `99-hardening.conf` -> `00-hardening.conf` and verify `sudo sshd -T` now outputs **`no`**.
2. **Changing SSH port (`2222`):**
   - `ubuntu-node` (`ssh.socket`): put `Port 2222` in `/etc/ssh/sshd_config.d/00-port.conf`. Run `sudo systemctl restart ssh` (skipping `daemon-reload` and `ssh.socket`) confirming `sudo ss -tlnp | grep -E ':(22|2222)'` still listens strictly on `22`! Run `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`, confirm `2222` opens, and verify `ssh -p 2222`.
   - `rocky-node` (`sshd.service` + SELinux): inspect host key permissions (`ls -l /etc/ssh/ssh_host_*_key`, verifying `0600`), add `Port 2222` in `00-port.conf`, verify `sudo sshd -t` passes while `sudo systemctl restart sshd` fails (`Permission denied`). Diagnose via `sudo ausearch -m avc -ts recent | audit2why`, run `sudo semanage port -a -t ssh_port_t -p tcp 2222`, open `2222/tcp` in `firewalld`, restart `sshd`, check `ss -tlnpZ sport = :2222`, and connect from `ubuntu-node`.
3. Inspect `ssh -V` and `sudo sshd -T | grep kexalgorithms` on `ubuntu-node` (`mlkem768x25519-sha256` default, zero DSA), plus `systemctl status ssh` / `ps aux | grep sshd` (`sshd-session` / `sshd-auth` on `10.2p1`). On `rocky-node`, inspect `update-crypto-policies --show` and `/etc/ssh/sshd_config.d/50-redhat.conf`.
4. Add `PermitRootLogin no`, `PermitEmptyPasswords no`, `KbdInteractiveAuthentication no`, `MaxAuthTries 3`, `LoginGraceTime 30`, `ClientAliveInterval 300`, `ClientAliveCountMax 2`, `X11Forwarding no`, `LogLevel VERBOSE`, and `Banner /etc/issue.net` (`Authorized lab access only`) in `00-hardening.conf`. Validate via `sudo sshd -t && sudo sshd -T` and test a second terminal login.
5. **Chrooted SFTP-only account:** create group `sftpusers` and `sftp_lab` (`-m -s /usr/sbin/nologin`, in `sftpusers`). Add `Match Group sftpusers` inside `/etc/ssh/sshd_config.d/99-sftp.conf` (`ChrootDirectory /srv/sftp/%u`, `ForceCommand internal-sftp`, forwarding disabled, temporary `PasswordAuthentication yes`).
   - First `chown sftp_lab:sftpusers /srv/sftp/sftp_lab`, try `sftp -P 2222 sftp_lab@127.0.0.1`, and check `journalctl` for `bad ownership or modes for chroot directory`.
   - Fix `/srv/sftp` and `/srv/sftp/sftp_lab` to `root:root 0755` with child `/srv/sftp/sftp_lab/upload` (`sftp_lab:sftpusers 0750`), inspect via `sudo sshd -T -C user=sftp_lab,addr=127.0.0.1`, confirm SSH shell is refused (`sftp connections only`), and confirm `sftp` writes inside `/upload/`.

---

## Part 3 — Keys, `StrictModes`, `~/.ssh/config`, `ControlMaster`, and Transfers

1. On `ubuntu-node`, create passphrase-protected Ed25519 key `~/.ssh/lab_ed25519`, test `ssh-keygen -lf`, `-y -f`, and `-p`, then push to `rocky-node` (`ssh-copy-id -i ~/.ssh/lab_ed25519.pub -p 2222 <user>@192.168.56.12`).
2. On `rocky-node`, set `chmod 0666 ~/.ssh/authorized_keys`, test `ssh -vvv` from `ubuntu-node`, inspect `journalctl -u sshd` (`bad ownership or modes`), then fix `chmod 755 ~ && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` (and `sudo restorecon -Rv ~/.ssh` on `rocky-node`).
3. Test forced command `from="192.168.56.11",command="/usr/bin/date",no-pty,no-port-forwarding` on a disposable test key/user confirming strictly `date` executes.
4. Create `~/.ssh/config` (`0600`) on `ubuntu-node` with `Host rocky` above `Host *` (`HostName 192.168.56.12`, `User <user>`, `Port 2222`, `IdentityFile ~/.ssh/lab_ed25519`, `IdentitiesOnly yes`, `ForwardAgent no`; `Host *`: `ServerAliveInterval 60`, `ServerAliveCountMax 3`, `ControlMaster auto`, `ControlPath ~/.ssh/cm-%r@%h:%p`, `ControlPersist 5m`).
5. Test `ssh rocky hostname`, confirm multiplex master socket active (`ssh -O check rocky`), run three back-to-back `ssh rocky uptime` commands (instant reuse!), close socket (`ssh -O exit rocky`), test `ssh-agent`, `ssh -J rocky localhost`, `ssh-keygen -R '[192.168.56.12]:2222'`, and `scp -P 2222` / `sftp rocky` / `rsync -aHAX -e "ssh -p 2222"`.

---

## Part 4 — SSH Tunnels (`-L`, `-R`, `-D`)

Start loopback HTTP on `rocky-node` (`python3 -m http.server --bind 127.0.0.1 9090 &`).

1. **Local (`-L`):** from `ubuntu-node`, run `ssh -fN -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:9090 rocky` -> verify `curl -I http://127.0.0.1:8080/` returns `200 OK`.
2. **Remote (`-R`) + `GatewayPorts`:** start loopback HTTP on `ubuntu-node:3000`. With default `GatewayPorts no` on `rocky-node`, run `ssh -fN -o ExitOnForwardFailure=yes -R 0.0.0.0:9001:127.0.0.1:3000 rocky` confirming `sudo ss -tlnp sport = :9001` clamped to `127.0.0.1:9001`. Set `GatewayPorts yes` in `00-hardening.conf`, reload `sshd`, restart `-R`, and confirm `0.0.0.0:9001`.
3. **Dynamic SOCKS5 (`-D`):** open `ssh -fN -o ExitOnForwardFailure=yes -D 127.0.0.1:1080 rocky` and test `curl --socks5-hostname 127.0.0.1:1080 http://127.0.0.1:9090/`. Terminate all `-fN` tunnels and Python listeners afterward.

---

## Part 5 — Integrated Bastion Verification Drill

Leave `rocky-node` hardened (root and password auth off, `MaxAuthTries 3`, key-only via `~/.ssh/config` from `ubuntu-node`, `sshd -t` and `sshd -T` clean, `sftp_lab` locked in chrooted `/upload/` with shell login rejected), testing both `ssh` and `sftp` live before running cleanup.

---

## Cleanup Checklist

```bash
pkill -f 'ssh -fN|http\.server|socket\.socket' 2>/dev/null || true
sudo rm -f /etc/ssh/sshd_config.d/{00-hardening.conf,00-port.conf,99-sftp.conf,50-lab-cloud.conf} /etc/issue.net
sudo userdel -r sftp_lab 2>/dev/null || true
sudo groupdel sftpusers 2>/dev/null || true
sudo rm -rf /srv/sftp
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket 2>/dev/null || sudo systemctl restart sshd 2>/dev/null || true
command -v semanage >/dev/null && sudo semanage port -d -t ssh_port_t -p tcp 2222 2>/dev/null || true
command -v firewall-cmd >/dev/null && { sudo firewall-cmd --permanent --remove-port=2222/tcp --remove-port=8080/tcp; sudo firewall-cmd --reload; } 2>/dev/null || true
rm -f ~/.ssh/lab_ed25519* ~/.ssh/config ~/.ssh/cm-* /var/tmp/hosts_from_ubuntu
# Verify fresh SSH login on port 22 succeeds before closing your backup session!
```