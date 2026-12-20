# Global Exam Simulation 04: Single-Node Rocky / AlmaLinux 10 Comprehensive

- Format: Single-node performance-based exam simulation (18 tasks, 100 points total)
- Time limit: 120 minutes
- Passing score: 67 / 100
- Domain balance: Operations Deployment 25, Networking 25, Storage 20, Essential Commands 20, Users and Groups 10
- Node: `rocky-node` (Rocky / AlmaLinux 10, Adapter 1 NAT + Adapter 2 `<PRIV_IF>`, two unused 5 GiB disks `EXAM_D1` and `EXAM_D2`)
- Rules:
  - Restore your `pre-mocks` snapshot (see `99-global-exams/README.md`) before running setup.
  - **Execution order warning (GRUB reboot):** **Complete `T09` (kernel arg + `rd.break` password reset reboot) FIRST** before executing `T08` (background `-L 8074` tunnel) and `T11` (`at` job).
  - Offline only: use locally installed `man`, `info`, `help`, `--help`, `/usr/share/doc/`, and CLI utilities.
  - All changes must persist across reboots unless stated otherwise.

---

## Pre-Exam Setup

Set `EXAM_D1`, `EXAM_D2`, and `PRIV_IF` (Adapter 2), then execute:

```bash
export EXAM_D1=/dev/sdb
export EXAM_D2=/dev/sdc
export PRIV_IF=enp0s8

part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)
D2P1=$(part_dev "$EXAM_D2" 1)

for d in "$EXAM_D1" "$EXAM_D2"; do
    [ -b "$d" ] || { echo "ABORT: $d missing"; exit 1; }
    lsblk -no MOUNTPOINT "$d" | grep -qE '.+' && { echo "ABORT: $d mounted!"; exit 1; }
done

sudo systemctl stop sim4-be.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/sim4-be.service
for p in /var/tmp/sim4/.p9011 /var/tmp/sim4/.p9012; do [ -f "$p" ] && kill "$(cat "$p")" 2>/dev/null || true; done
sudo umount /var/tmp/sim4/outer_mnt/sub_hide /var/tmp/sim4/outer_mnt /mnt/sim4_live /mnt/sim4_snap_vol /mnt/sim4_sysd_nfs 2>/dev/null || true
sudo lvremove -f vg_mig vg_sim4 2>/dev/null || true
sudo vgremove -f vg_mig vg_sim4 2>/dev/null || true
sudo rm -rf /var/tmp/sim4 /srv/{sim4_git,sim4_nfs,sim4_web,sim4_quad} /etc/sim4_pki

sudo mkdir -p /var/tmp/sim4/{outer_mnt,tls} /srv/{sim4_git,sim4_nfs,sim4_web,sim4_quad} /etc/sim4_pki /etc/haproxy/certs
sudo chmod 0777 /var/tmp/sim4 /var/tmp/sim4/tls /srv/sim4_git /etc/sim4_pki

# T02 persistent masked mountpoint (survives T09 reboot!) + ECDSA matching target
dd if=/dev/zero of=/var/tmp/sim4/outer.img bs=1M count=50 status=none
dd if=/dev/zero of=/var/tmp/sim4/inner.img bs=1M count=12 status=none
sudo mkfs.ext4 -q -F /var/tmp/sim4/outer.img
sudo mkfs.ext4 -q -F /var/tmp/sim4/inner.img
sudo mount -o loop /var/tmp/sim4/outer.img /var/tmp/sim4/outer_mnt
sudo mkdir -p /var/tmp/sim4/outer_mnt/sub_hide
sudo dd if=/dev/zero of=/var/tmp/sim4/outer_mnt/sub_hide/hidden_25m.bin bs=1M count=25 status=none
sudo mount -o loop /var/tmp/sim4/inner.img /var/tmp/sim4/outer_mnt/sub_hide
sudo cp /etc/fstab /var/tmp/sim4/.fstab.bak
cat <<'EOF' | sudo tee -a /etc/fstab >/dev/null
/var/tmp/sim4/outer.img  /var/tmp/sim4/outer_mnt           ext4  loop,nofail  0  0
/var/tmp/sim4/inner.img  /var/tmp/sim4/outer_mnt/sub_hide  ext4  loop,nofail  0  0
EOF

(
    cd /var/tmp/sim4/tls
    openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out k1.key 2>/dev/null
    openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out k2.key 2>/dev/null
    openssl req -x509 -new -key k2.key -days 30 -out target.crt -subj "/CN=t.sim4" 2>/dev/null
    chmod 0600 k1.key k2.key
)

# T03 & T07 LVM fixtures
sudo wipefs -a "$EXAM_D1" "$EXAM_D2" >/dev/null 2>&1 || true
sudo parted -s -a optimal "$EXAM_D1" mklabel gpt mkpart p1 1MiB 1536MiB set 1 lvm on mkpart p2 1536MiB 2560MiB set 2 swap on
sudo parted -s -a optimal "$EXAM_D2" mklabel gpt mkpart p1 1MiB 2048MiB set 1 lvm on mkpart p2 2048MiB 3584MiB set 2 lvm on
sudo partprobe "$EXAM_D1" "$EXAM_D2" && sudo udevadm settle
D2P2=$(part_dev "$EXAM_D2" 2)

sudo pvcreate -f "$D1P1" "$D2P1" "$D2P2" >/dev/null
sudo vgcreate vg_mig "$D1P1" "$D2P1" >/dev/null
sudo lvcreate -n lv_live -L 400M vg_mig "$D1P1" >/dev/null
sudo mkfs.xfs -f /dev/vg_mig/lv_live >/dev/null
sudo mkdir -p /mnt/sim4_live
u_mig=$(sudo blkid -s UUID -o value /dev/vg_mig/lv_live)
echo "UUID=$u_mig /mnt/sim4_live xfs defaults,nofail 0 0" | sudo tee -a /etc/fstab >/dev/null

sudo vgcreate vg_sim4 "$D2P2" >/dev/null
sudo lvcreate -n lv_snap_src -L 400M vg_sim4 >/dev/null
sudo mkfs.xfs -f /dev/vg_sim4/lv_snap_src >/dev/null
sudo mkdir -p /mnt/sim4_snap_vol
u_sn=$(sudo blkid -s UUID -o value /dev/vg_sim4/lv_snap_src)
echo "UUID=$u_sn /mnt/sim4_snap_vol xfs defaults,nofail 0 0" | sudo tee -a /etc/fstab >/dev/null
sudo systemctl daemon-reload && sudo mount -a
echo "LIVE_MIG_OK"        | sudo tee /mnt/sim4_live/live.dat >/dev/null
echo "ORIGINAL_GOOD_DATA" | sudo tee /mnt/sim4_snap_vol/app.dat >/dev/null
sudo lvcreate -s -n lv_snap_good -L 128M /dev/vg_sim4/lv_snap_src >/dev/null
echo "CORRUPTED_BY_UPDATE" | sudo tee /mnt/sim4_snap_vol/app.dat >/dev/null

# T04 accounts + faillock
sudo useradd -m -s /bin/bash testlock 2>/dev/null || true
sudo useradd -m -s /bin/bash sec_lock 2>/dev/null || true
printf 'testlock:Lock123!\nsec_lock:Lock123!\n' | sudo chpasswd
sudo mkdir -p /home/sec_lock/.ssh
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAISim4DummyKeyCheckOnly1234567890 sec@ws' | sudo tee /home/sec_lock/.ssh/authorized_keys >/dev/null
sudo chmod 700 /home/sec_lock/.ssh && sudo chmod 600 /home/sec_lock/.ssh/authorized_keys
sudo chown -R sec_lock:sec_lock /home/sec_lock/.ssh
sudo authselect enable-feature with-faillock >/dev/null 2>&1 || true
sudo authselect apply-changes >/dev/null 2>&1 || true
sudo -u nobody python3 - <<'PY' >/dev/null 2>&1 || true
import os, pty, select, time
for _ in range(5):
    pid, fd = pty.fork()
    if pid == 0:
        os.environ["LC_ALL"] = "C"
        os.execv("/bin/su", ["/bin/su", "-c", "true", "testlock"])
    buf, sent, dl = b"", False, time.time() + 3
    while time.time() < dl:
        r, _, _ = select.select([fd], [], [], 0.2)
        if not r: continue
        try: c = os.read(fd, 512)
        except OSError: break
        if not c: break
        buf += c
        if not sent and b"assword:" in buf:
            os.write(fd, b"WrongPass!\n"); sent = True
    os.waitpid(pid, 0)
PY

# T05 SELinux web + T06 Git repo
echo "SIM4_WEB_9999_OK" | sudo tee /srv/sim4_web/index.html >/dev/null
sudo chmod 0755 /srv/sim4_web && sudo chmod 0644 /srv/sim4_web/index.html
sudo cp /etc/httpd/conf/httpd.conf /var/tmp/sim4/.httpd.bak 2>/dev/null || true

git init --bare -b main /srv/sim4_git/app.git >/dev/null
git clone /srv/sim4_git/app.git /srv/sim4_git/app >/dev/null 2>&1
(
    cd /srv/sim4_git/app
    git config user.name "Sim4" && git config user.email "sim4@local"
    echo "v1" > app.conf && git add app.conf && git commit -m "Initial" >/dev/null
    git push -u origin main >/dev/null 2>&1
    git switch --detach HEAD >/dev/null 2>&1
    echo "DETACHED_FIX=1" > detached.conf
    git add detached.conf && git commit -m "Detached work" >/dev/null
    git switch main >/dev/null
    echo "JUNK_STAGED" > mistake.tmp && git add mistake.tmp
)

# T08, T09, T10, T11, T13, T14, T15, T17, T18 fixtures
sudo useradd -m -s /bin/bash keyuser4 2>/dev/null || true
sudo useradd -m -s /bin/bash cron_blocked 2>/dev/null || true
sudo useradd -m -s /bin/bash rescue_rk 2>/dev/null || true
printf 'rescue_rk:%s\n' "Rand4$(date +%s)!" | sudo chpasswd
sudo useradd -r -s /sbin/nologin sim4svc 2>/dev/null || true
sudo tee /usr/local/bin/sim4_svc.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do date -Is >> /var/lib/sim4/run.log; sleep 10; done
EOF
sudo chmod 0755 /usr/local/bin/sim4_svc.sh
command -v restorecon >/dev/null && sudo restorecon -v /usr/local/bin/sim4_svc.sh >/dev/null 2>&1 || true

echo "SIM4_SYSD_NFS_OK" | sudo tee /srv/sim4_nfs/flag.txt >/dev/null
echo "SIM4_POD_OK" | sudo tee /srv/sim4_quad/index.html >/dev/null
sudo chmod 0755 /srv/sim4_quad && sudo chmod 0644 /srv/sim4_quad/index.html
sudo modprobe dummy numdummies=2

sudo cp /etc/chrony.conf /var/tmp/sim4/.chrony.bak
echo "# TAMPERED_SIM4" | sudo tee -a /etc/chrony.conf >/dev/null

# T08 & T18 backends wrapped in persistent unit so T09 reboot never kills 9011/9012
cat <<'EOF' > /var/tmp/sim4/ha_be.py
#!/usr/bin/env python3
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
def serve(name, port):
    class H(BaseHTTPRequestHandler):
        def do_GET(self):
            if self.path == "/health":
                self.send_response(200); self.end_headers(); self.wfile.write(b"OK\n"); return
            self.send_response(200); self.end_headers(); self.wfile.write(f"RK_BE={name} HOST={self.headers.get('Host')}\n".encode())
        def log_message(self, *a): pass
    ThreadingHTTPServer(("127.0.0.1", port), H).serve_forever()
for n, p in [("app4_main", 9011), ("api4_sub", 9012)]:
    threading.Thread(target=serve, args=(n, p), daemon=True).start()
threading.Event().wait()
EOF
sudo tee /etc/systemd/system/sim4-be.service >/dev/null <<'EOF'
[Unit]
Description=Sim4 Persistent Test Backends (9011, 9012)
After=network.target
[Service]
Type=simple
ExecStart=/usr/bin/python3 /var/tmp/sim4/ha_be.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now sim4-be.service

printf '%s\n%s\n%s\n' "$EXAM_D1" "$EXAM_D2" "$PRIV_IF" > /var/tmp/sim4/.meta
echo "rocky-node ready. Complete T09 reboot FIRST, then Tasks 01-08 & 10-18."
```

---

## Tasks (18 Tasks — 100 Points Total)

### T01 — Networking: Hostname, `nmcli`, and Chrony (6 Points)
Set persistent hostname `core-rk.sim4.local`, assign persistent static dual-stack addresses on `<PRIV_IF>` (`192.168.56.12/24`, `2001:db8:56::42/64`), configure Chrony to allow `192.168.56.0/24` (`local stratum 10` if air-gapped) with NTP open persistently in `firewalld`, and verify `chronyc -N tracking` reports `Leap status : Normal`.

### T02 — Essential: Masked Mount and ECDSA Match (5 Points)
Locate and delete the hidden 25 MiB file masked underneath `/var/tmp/sim4/outer_mnt/sub_hide` without unmounting `inner.img`, and remove any temporary bind mount afterward. Identify whether `k1.key` or `k2.key` in `/var/tmp/sim4/tls/` matches `target.crt` and write strictly that filename into `/var/tmp/sim4/tls/winner.txt`.

### T03 — Storage: Live `pvmove` and Prioritized Swap (6 Points)
Migrate all active extents of `lv_live` off `EXAM_D1` Partition 1 onto `EXAM_D2` Partition 1 while `/mnt/sim4_live` remains mounted, remove `EXAM_D1` Partition 1 from `vg_mig`, and wipe its PV metadata. Format `EXAM_D1` Partition 2 as swap (`pri=100`), create a `256M` zero-filled swap file `/swap_sim4` (`0600`, `pri=50`), persist both in `/etc/fstab`, and activate all swap devices.

### T04 — Users & Groups: Lockout, `faillock`, and SSSD (5 Points)
Completely shut down all interactive login paths for `sec_lock` (locked password, expired `1970-01-02`, `nologin`, cleared `authorized_keys`). Reset `testlock`'s failure counter. Configure `/etc/sssd/sssd.conf` (`0600 root:root`) for LDAP domain `corp.sim4.local` (`id_provider = ldap`, `auth_provider = ldap`, `ldap_uri = ldap://ldap.corp.sim4.local`, `ldap_search_base = dc=corp,dc=sim4,dc=local`), verify syntax check passes, and enable `sssd` with automatic homedir creation via `authselect` (`oddjobd` enabled and active).

### T05 — Operations: SELinux Port Reassignment and `httpd` (5 Points)
Serve `/srv/sim4_web` (`SIM4_WEB_9999_OK`) via `httpd` on TCP port `9999` persistently (`firewalld` open, `httpd` enabled/active) with SELinux strictly `Enforcing`.

### T06 — Essential: Git Index Cleanup and Detached `HEAD` Rescue (5 Points)
Inside `/srv/sim4_git/app`, unstage `mistake.tmp` and delete it from disk, recover the detached-HEAD commit creating `detached.conf` (`DETACHED_FIX=1`) onto `main`, commit `final.txt` containing `READY`, and push `main` to `origin`.

### T07 — Storage: Snapshot Rollback and XFS Labeling (7 Points)
Roll back `/mnt/sim4_snap_vol` (`lv_snap_src`) to `lv_snap_good` so `/mnt/sim4_snap_vol/app.dat` restores `ORIGINAL_GOOD_DATA`, verify XFS integrity read-only, label `/dev/vg_sim4/lv_snap_src` as `SIM4_RESTORED`, and leave `/mnt/sim4_snap_vol` mounted cleanly.

### T08 — Networking: OpenSSH Port, Key Restriction, and Tunnel (6 Points)
Configure OpenSSH persistently on `Port 2222` (`PermitRootLogin no`, `PasswordAuthentication no`, `LogLevel VERBOSE`, firewall open). Configure `keyuser4`'s `authorized_keys` to allow a fresh Ed25519 key strictly from `127.0.0.1` running `/usr/bin/uptime` with no PTY. Authorize a second Ed25519 key for your primary user and maintain a background local tunnel forwarding `127.0.0.1:8074` -> `127.0.0.1:9011` on port `2222`.

### T09 — Operations: Boot Args, `rd.break` Reset, and Single-Domain SELinux (5 Points)
*(Complete this reboot task FIRST before starting `T08`'s background tunnel.)* Persist kernel boot argument `sim4_ok=1`, reboot via hypervisor console using `rd.break` to reset `rescue_rk`'s password to `RescueRk4!` preserving SELinux labels, and put `httpd_t` into single-domain permissive mode while keeping host SELinux `Enforcing`.

### T10 — Essential: Multi-Step `oneshot` and Hardened Daemon (5 Points)
1. Create and start `sim4-job.service` (`Type=oneshot`, `RemainAfterExit=yes`) executing two sequential commands writing `STEP1` then `STEP2` into `/var/tmp/sim4/job4.log`.
2. Create, enable, and start `sim4-svc.service` (`Type=exec`, `User=sim4svc`, `StateDirectory=sim4`, `WorkingDirectory=/var/lib/sim4`, `ExecStart=/usr/local/bin/sim4_svc.sh`, `LimitNOFILE=4096`, `CPUQuota=25%`, `MemoryMax=80M`, `MemorySwapMax=0`, `ProtectSystem=strict`, `ReadWritePaths=/var/lib/sim4`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`).

### T11 — Operations: `cron.allow`, `at`, `rsyslog`, and `systemd.timer` (5 Points)
Restrict `crontab` access via `/etc/cron.allow` allowing `root` and blocking `cron_blocked`. Queue an `at` job touching `/var/tmp/sim4/at4_ok` (`now + 60 minutes`). Route `local5.err` to `/var/log/sim4_err.log` via `/etc/rsyslog.d/96-sim4.conf`, restart `rsyslog`, and log `SIM4_LOG_TEST` at `local5.err`. Enable and start `sim4-rep.timer` (`OnCalendar=*:0/30`, `Persistent=true`) triggering `sim4-rep.service` writing `REP4_OK` to `/var/tmp/sim4/rep4.txt`, and run `.service` once.

### T12 — Users & Groups: Account Aging and `NOEXEC` `sudoers` (5 Points)
Create group `grp_sim4` (`GID 2600`) and user `bob_sim4` (`UID 2600`, primary group `grp_sim4`, `/bin/bash`, home created, password `BobSim4!26` with forced reset on next login). Grant `bob_sim4` in `/etc/sudoers.d/bob_sim4` (`0440`) passwordless `NOEXEC:` execution strictly for `/usr/bin/less /var/log/messages` and `/usr/bin/systemctl reload chronyd ""`.

### T13 — Storage: NFSv4 Export, `systemd.automount`, and Direct Write Test (7 Points)
Export `/srv/sim4_nfs` (`ro,sync,root_squash`) strictly to `127.0.0.1` (`nfs-server` enabled/active) and configure a `systemd` automount in `/etc/fstab` mounting `127.0.0.1:/srv/sim4_nfs` at `/mnt/sim4_sysd_nfs` (`noauto,x-systemd.automount,x-systemd.idle-timeout=30,_netdev,nofail`). Run a 32 MiB direct uncached write benchmark on `/mnt/sim4_live/direct.tmp`, delete `direct.tmp`, and save `DIRECT_OK` into `/var/tmp/sim4/bench.txt`.

### T14 — Networking: Stacked `bond0` -> `br0` and `firewalld` Service/Policy (6 Points)
Configure persistent `bond0` (`active-backup`, `miimon=100`, no IP) over `dummy0` and `dummy1`, enslaved into persistent `br0` (`10.250.1.12/24`, `bridge.stp no`). Create custom `firewalld` service `/etc/firewalld/services/sim4-app.xml` (`8443/tcp`), enable `sim4-app` permanently, and add cross-zone policy `sim4-pol` (`internal` -> `external`, target `ACCEPT`).

### T15 — Operations: DNF Locking and `rpm -V` Repair (5 Points)
Install and `versionlock` `jq`. Run `rpm -V chrony` to confirm the tampered config, restore `/var/tmp/sim4/.chrony.bak` to `/etc/chrony.conf` (keeping Chrony serving from T01 via `/etc/chrony.d/` or verifying `rpm -V chrony` is clean), save `rpm -qc openssh-server` into `/var/tmp/sim4/sshd_cfgs.txt`, and confirm `dnf makecache` passes cleanly.

### T16 — Essential: 3-Tier PKI Chain and Trust Store (5 Points)
Inside `/etc/sim4_pki/`, build a 3-tier RSA PKI (`root.crt`/`root.key` `CA:TRUE` -> `inter.crt`/`inter.key` `CA:TRUE` -> `leaf.crt`/`leaf.key` `CA:FALSE`, `serverAuth`, `CN=edge4.sim4.local`, SAN `DNS:edge4.sim4.local,DNS:api4.local,IP:127.0.0.1`), assemble `/etc/sim4_pki/fullchain.pem` (leaf then intermediate, no private key), and install `root.crt` permanently into the OS trust store so `leaf.crt` verifies with `-untrusted /etc/sim4_pki/inter.crt` and no `-CAfile`.

### T17 — Operations: `libvirt` Domain and Podman Quadlet (5 Points)
Create 1 GiB `qcow2` disk `/var/lib/libvirt/images/sim4.qcow2`, define persistent `libvirt` domain `sim4-vm` (`1` vCPU, `1024M`, `default` network active), and deploy rootful Quadlet `/etc/containers/systemd/sim4-web.container` (`docker.io/library/nginx:latest`, `8094:80`, `/srv/sim4_quad:/usr/share/nginx/html:ro,Z`, `TimeoutStartSec=180`, serving `SIM4_POD_OK`).

### T18 — Networking: HAProxy Host-Based TLS Load Balancing (7 Points)
Create `/etc/haproxy/certs/sim4.pem` (`0600`) combining `/etc/sim4_pki/fullchain.pem` and `/etc/sim4_pki/leaf.key` from T16. Configure HAProxy (enabled and active): `8480` redirects `301` to HTTPS `8443`, `option forwardfor`, `option httpchk GET /health`, `http-check expect status 200`, `hdr(host) -i api4.local` routes to `127.0.0.1:9012`, default backend routes to `127.0.0.1:9011`, stats on `127.0.0.1:8404/stats`, admin socket `/run/haproxy/admin.sock`, **SELinux `http_port_t` labels added persistently for `8404/tcp` and `8480/tcp`**, and SELinux `haproxy_connect_any` enabled persistently.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_sim4_rocky.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/sim4/.meta
EXAM_D2=$(sed -n '2p' /var/tmp/sim4/.meta)
PRIV_IF=$(sed -n '3p' /var/tmp/sim4/.meta)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }
D1P1=$(part_dev "$EXAM_D1" 1)
D1P2=$(part_dev "$EXAM_D1" 2)

check() {
    local pts=$1 desc=$2; shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"; score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

check 6 "T01: core-rk.sim4.local, dual-stack .12 + ::42/64, Chrony Normal + ntp open" bash -c '
    [ "$(hostname)" = "core-rk.sim4.local" ] &&
    ip -br addr show "$PRIV_IF" | grep -q "192.168.56.12/24" &&
    ip -br addr show "$PRIV_IF" | grep -q "2001:db8:56::42/64" &&
    sudo firewall-cmd --permanent --list-services | grep -qw "ntp" &&
    chronyc -N tracking | grep -qi "Leap status\s*:\s*Normal"
'
check 5 "T02: hidden_25m.bin purged without unmounting inner.img & winner.txt=k2.key" bash -c '
    mountpoint -q /var/tmp/sim4/outer_mnt/sub_hide &&
    [ "$(df -Pm /var/tmp/sim4/outer_mnt | awk "NR==2{print \$3}")" -lt 15 ] &&
    grep -qx "k2.key" /var/tmp/sim4/tls/winner.txt
'
check 6 "T03: lv_live migrated off D1P1, prioritized swap D1P2 (100) + /swap_sim4 (50)" bash -c '
    ! sudo pvs --noheadings -o pv_name | awk "{print \$1}" | grep -qx "$D1P1" &&
    grep -qx "LIVE_MIG_OK" /mnt/sim4_live/live.dat &&
    swapon --show --noheadings | grep -qE "^${D1P2}\s+.*\s100$" &&
    swapon --show --noheadings | grep -qE "^/swap_sim4\s+file\s+.*\s50$" &&
    [ "$(stat -c %a /swap_sim4)" = "600" ]
'
check 5 "T04: sec_lock disabled, testlock unlocked, sssd.conf 0600 valid, oddjobd active" bash -c '
    sh=$(sudo grep "^sec_lock:" /etc/shadow) &&
    echo "$sh" | cut -d: -f2 | grep -q "^!" &&
    getent passwd sec_lock | cut -d: -f7 | grep -qE "/nologin$" &&
    [ ! -s /home/sec_lock/.ssh/authorized_keys ] &&
    out=$(sudo faillock --user testlock) && ! echo "$out" | grep -qE "\bV\b" &&
    [ "$(stat -c %a /etc/sssd/sssd.conf)" = "600" ] &&
    sudo sssctl config-check &&
    systemctl is-enabled oddjobd | grep -qx "enabled" &&
    systemctl is-active oddjobd | grep -qx "active"
'
check 5 "T05: SELinux Enforcing, 9999/tcp http_port_t, httpd enabled & serving SIM4_WEB_9999_OK" bash -c '
    [ "$(getenforce)" = "Enforcing" ] &&
    systemctl is-enabled httpd | grep -qx "enabled" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "9999" &&
    sudo semanage fcontext -l -C | grep -q "/srv/sim4_web" &&
    sudo restorecon -Rv /srv/sim4_web >/dev/null &&
    sudo firewall-cmd --permanent --list-ports | grep -qw "9999/tcp" &&
    curl -s http://127.0.0.1:9999/ | grep -qx "SIM4_WEB_9999_OK"
'
check 5 "T06: Git mistake.tmp gone, detached.conf & final.txt on main & pushed" bash -c '
    cd /srv/sim4_git/app && [ ! -e mistake.tmp ] &&
    grep -qx "DETACHED_FIX=1" detached.conf && grep -qx "READY" final.txt &&
    [ "$(git rev-parse main)" = "$(git rev-parse origin/main)" ]
'
check 7 "T07: lv_snap_good merged (ORIGINAL_GOOD_DATA) & XFS labeled SIM4_RESTORED" bash -c '
    ! sudo lvs vg_sim4/lv_snap_good 2>/dev/null &&
    grep -qx "ORIGINAL_GOOD_DATA" /mnt/sim4_snap_vol/app.dat &&
    [ "$(blkid -s LABEL -o value /dev/vg_sim4/lv_snap_src)" = "SIM4_RESTORED" ]
'
check 6 "T08: sshd 2222 (ssh_port_t), forced uptime key on keyuser4, -L 8074->9011 active" bash -c '
    sudo sshd -t &&
    sudo sshd -T | grep -qx "port 2222" &&
    sudo sshd -T | grep -qx "permitrootlogin no" &&
    sudo sshd -T | grep -qx "passwordauthentication no" &&
    sudo semanage port -l | grep "ssh_port_t" | grep -qw "2222" &&
    sudo grep -qE "command=\"/usr/bin/uptime\".*no-pty" /home/keyuser4/.ssh/authorized_keys &&
    curl -s http://127.0.0.1:8074/ | grep -q "RK_BE=app4_main"
'
check 5 "T09: sim4_ok=1, rescue_rk auth + shadow_t, httpd_t permissive while Enforcing" bash -c '
    grep -qw "sim4_ok=1" /proc/cmdline &&
    [ "$(getenforce)" = "Enforcing" ] &&
    sudo semanage permissive -l | grep -qw "httpd_t" &&
    ls -Z /etc/shadow | grep -q "shadow_t" &&
    sudo -u nobody python3 - <<'\''PY'\''
import os, pty, select, time
pid, fd = pty.fork()
if pid == 0:
    os.environ["LC_ALL"] = "C"
    os.execv("/bin/su", ["/bin/su", "-s", "/bin/sh", "-c", "true", "rescue_rk"])
buf, sent, dl = b"", False, time.time() + 8
while time.time() < dl:
    r, _, _ = select.select([fd], [], [], 0.5)
    if not r: continue
    try: c = os.read(fd, 1024)
    except OSError: break
    if not c: break
    buf += c
    if not sent and b"assword:" in buf:
        os.write(fd, b"RescueRk4!\n"); sent = True
_, st = os.waitpid(pid, 0)
assert os.WIFEXITED(st) and os.WEXITSTATUS(st) == 0
PY
'
check 5 "T10: sim4-job (STEP1+STEP2) and sim4-svc (LimitNOFILE=4096, ProtectSystem=strict)" bash -c '
    grep -qx "STEP1" /var/tmp/sim4/job4.log && grep -qx "STEP2" /var/tmp/sim4/job4.log &&
    systemctl is-enabled sim4-svc.service | grep -qx "enabled" &&
    pid=$(systemctl show -p MainPID --value sim4-svc.service) &&
    [ "$(systemctl show -p MemoryMax --value sim4-svc.service)" = "83886080" ] &&
    grep -qE "Max open files\s+4096\s+4096" "/proc/$pid/limits" &&
    systemctl show -p ProtectSystem --value sim4-svc.service | grep -qx "strict"
'
check 5 "T11: cron.allow blocks cron_blocked, at job, rsyslog SIM4_LOG_TEST, sim4-rep.timer" bash -c '
    [ -f /etc/cron.allow ] && ! sudo -u cron_blocked crontab -l 2>/dev/null &&
    { [ -e /var/tmp/sim4/at4_ok ] || [ "$(atq | wc -l)" -ge 1 ]; } &&
    grep -q "SIM4_LOG_TEST" /var/log/sim4_err.log &&
    systemctl is-enabled sim4-rep.timer | grep -qx "enabled" &&
    grep -qx "REP4_OK" /var/tmp/sim4/rep4.txt
'
check 5 "T12: bob_sim4 UID/GID 2600, lastchg=0, NOEXEC sudoers" bash -c '
    [ "$(id -u bob_sim4)" = "2600" ] && [ "$(id -g bob_sim4)" = "2600" ] &&
    [ "$(sudo grep "^bob_sim4:" /etc/shadow | cut -d: -f3)" = "0" ] &&
    sudo visudo -c &&
    sudo -l -U bob_sim4 | grep -q "NOEXEC:"
'
check 7 "T13: NFS ro export, systemd.automount /mnt/sim4_sysd_nfs, bench.txt=DIRECT_OK" bash -c '
    sudo exportfs -v | grep "/srv/sim4_nfs" | grep -q "127.0.0.1" &&
    systemctl list-units --type=automount | grep -q "mnt-sim4_sysd_nfs.automount" &&
    grep -qx "SIM4_SYSD_NFS_OK" /mnt/sim4_sysd_nfs/flag.txt &&
    grep -qx "DIRECT_OK" /var/tmp/sim4/bench.txt &&
    [ ! -e /mnt/sim4_live/direct.tmp ]
'
check 6 "T14: NIC -> bond0 (no IP) -> br0 (10.250.1.12/24), sim4-app.xml, sim4-pol" bash -c '
    ip -br addr show br0 | grep -q "10.250.1.12/24" &&
    ! ip -4 addr show bond0 | grep -q "inet " &&
    ip link show master br0 | grep -q "bond0" &&
    [ -f /etc/firewalld/services/sim4-app.xml ] &&
    sudo firewall-cmd --permanent --list-services | grep -qw "sim4-app" &&
    sudo firewall-cmd --info-policy sim4-pol | grep -q "ACCEPT"
'
check 5 "T15: jq versionlocked, rpm -V chrony clean, sshd_cfgs.txt, dnf makecache" bash -c '
    rpm -q jq && dnf versionlock list | grep -q "jq" &&
    [ -z "$(sudo rpm -V chrony)" ] &&
    grep -q "/etc/ssh/sshd_config" /var/tmp/sim4/sshd_cfgs.txt &&
    sudo dnf makecache -q
'
check 5 "T16: 3-tier PKI fullchain.pem (no key) & OS trust store verifies leaf.crt" bash -c '
    ! grep -q "PRIVATE KEY" /etc/sim4_pki/fullchain.pem &&
    openssl verify -untrusted /etc/sim4_pki/inter.crt -verify_hostname edge4.sim4.local -verify_ip 127.0.0.1 /etc/sim4_pki/leaf.crt
'
check 5 "T17: sim4-vm defined (1G qcow2) and sim4-web Quadlet serves SIM4_POD_OK on 8094" bash -c '
    qemu-img info /var/lib/libvirt/images/sim4.qcow2 | grep -q "qcow2" &&
    sudo virsh list --all | grep -qw "sim4-vm" &&
    systemctl is-active sim4-web.service | grep -qx "active" &&
    curl -s http://127.0.0.1:8094/ | grep -qx "SIM4_POD_OK"
'
check 7 "T18: HAProxy enabled, 0600 PEM, SELinux 8404/8480, Host routing, stats, 8480->301" bash -c '
    systemctl is-enabled haproxy | grep -qx "enabled" &&
    [ "$(stat -c %a /etc/haproxy/certs/sim4.pem)" = "600" ] &&
    sudo haproxy -c -f /etc/haproxy/haproxy.cfg &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8404" &&
    sudo semanage port -l | grep "http_port_t" | grep -qw "8480" &&
    [ "$(getsebool haproxy_connect_any | awk "{print \$NF}")" = "on" ] &&
    curl -Ik http://127.0.0.1:8480/ 2>/dev/null | grep -qi "301" &&
    curl -sk -H "Host: api4.local" https://127.0.0.1:8443/ | grep -q "RK_BE=api4_sub" &&
    curl -sk -H "Host: app4.local" https://127.0.0.1:8443/ | grep -q "RK_BE=app4_main" &&
    curl -s http://127.0.0.1:8404/stats | grep -qi "HAProxy"
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_sim4_rocky.sh
/var/tmp/verify_sim4_rocky.sh
```

---

## Cleanup

Roll `rocky-node` back to your pre-exam `pre-mocks` snapshot after recording your score.