# Lab: Mandatory Access Control (`SELinux`, `auditd`, and `AppArmor`)

Take clean snapshots of `rocky-node` (Rocky / AlmaLinux 10) and `ubuntu-node` (Ubuntu 26.04 LTS) before starting. Never leave SELinux disabled or create blanket `audit2allow` modules during these labs.

---

## Part 1 — LSM Inspection and SELinux Modes (`rocky-node`)

Ensure `policycoreutils-python-utils`, `audit`, `selinux-policy-doc` (optional), and `httpd` are installed on `rocky-node`.

1. Inspect `cat /sys/kernel/security/lsm` on both VMs (`selinux` vs `apparmor`), plus `getenforce` and `sestatus` on `rocky-node`.
2. Toggle global mode temporarily (`sudo setenforce 0` -> `getenforce` -> `sudo setenforce 1`), and practice single-domain permissive mode (`sudo semanage permissive -a httpd_t` -> `sudo semanage permissive -l` -> `sudo semanage permissive -d httpd_t`).
3. Inspect `/etc/selinux/config` and `man 7 kernel-command-line` for `selinux=0`.

---

## Part 2 — Domain Transitions, `cp` vs `mv`, and Persistent File Contexts (`rocky-node`)

1. Enable/start `httpd`. Compare `ls -Z /usr/sbin/httpd` (`httpd_exec_t`), `ps -eZ | grep httpd` (`httpd_t`), `ss -tulnpZ | grep :80`, and `ls -ldZ /var/www/html`.
2. Create `~/from_cp.html` (`CP_OK`) and `~/from_mv.html` (`MV_OK`). Run `sudo cp ~/from_cp.html /var/www/html/` and `sudo mv ~/from_mv.html /var/www/html/` (`chmod 0644` both). Compare `ls -lZ /var/www/html/` (`httpd_sys_content_t` vs `user_home_t`), `curl` both (`200` vs `403`), inspect **both** raw `AVC` records (`sudo ausearch -m avc -ts recent`) and `audit2why` (note `scontext`, `tcontext`, `tclass`, and `permissive=0`!). Fix `from_mv.html` with `sudo restorecon -v /var/www/html/from_mv.html` and re-curl (`200 OK`).
3. Create `/srv/lab_web/index.html` (`CUSTOM_ROOT`, `0755`/`0644`) and `/etc/httpd/conf.d/lab_web.conf` setting `DocumentRoot /srv/lab_web` (`Require all granted`). Reload `httpd` and verify `curl http://127.0.0.1/` returns `403`.
4. Run `sudo chcon -t httpd_sys_content_t /srv/lab_web /srv/lab_web/index.html` (`200 OK`), then run `sudo restorecon -Rv /srv/lab_web` proving `chcon` reverted back to `403`!
5. Apply the persistent fix: `sudo semanage fcontext -a -t httpd_sys_content_t "/srv/lab_web(/.*)?"` + `sudo restorecon -Rv /srv/lab_web`, verify with `sudo semanage fcontext -l -C`, and confirm `curl` stays `200 OK` even after running `restorecon -Rv` again.

---

## Part 3 — SELinux Ports, Booleans, and `auditd` Inspection (`rocky-node`)

1. Back up `/etc/httpd/conf/httpd.conf` to `/var/tmp/httpd.conf.bak`, change `Listen 80` to `Listen 8088`. Confirm `sudo apachectl configtest` passes while `sudo systemctl restart httpd` fails (`Permission denied`).
2. Diagnose with `sudo ausearch -m avc -ts recent | audit2why` and `sudo semanage port -l | grep http_port_t`, add `sudo semanage port -a -t http_port_t -p tcp 8088`, restart `httpd`, and confirm `ss -tlnpZ sport = :8088` plus `curl http://127.0.0.1:8088/` succeed.
3. Inspect `getsebool -a | grep httpd` and `sudo semanage boolean -l | grep httpd_can_network_connect`. Toggle `sudo setsebool httpd_can_network_connect on` (verify absent from `semanage boolean -l -C`), then run `sudo setsebool -P httpd_can_network_connect on` (verify listed in `semanage boolean -l -C`). Revert `-P ... off`.
4. Inspect `sudo auditctl -l`, `sudo aureport --summary | head -n 25`, and `man -k _selinux | head -n 20`.

---

## Part 4 — AppArmor Confinement and Custom Profile Drill (`ubuntu-node`)

1. Run `cat /sys/kernel/security/lsm`, `sudo aa-status | head -n 30`, `ps auxZ | grep -v '^unconfined' | head -n 20`, and `ls /etc/apparmor.d/`.
2. Create a scratch script `/usr/local/bin/aa_probe.sh` (`chmod 0755`, `#!/bin/bash`):
   ```bash
   #!/bin/bash
   echo "ALLOWED_OK" > /tmp/aa_allowed.txt
   echo "DENIED_LINE" > /tmp/aa_blocked.txt
   ```
   Run `/usr/local/bin/aa_probe.sh` unconfined and verify both `/tmp/aa_*.txt` files are created. Remove both `/tmp/aa_*.txt` files.
3. Write a temporary AppArmor profile at `/etc/apparmor.d/usr.local.bin.aa_probe.sh`:
   ```text
   include <tunables/global>

   /usr/local/bin/aa_probe.sh flags=(complain) {
     include <abstractions/base>

     /usr/local/bin/aa_probe.sh r,
     /bin/bash rix,
     /usr/bin/bash rix,
     /tmp/aa_allowed.txt rw,
     deny /tmp/aa_blocked.txt w,
   }
   ```
4. Load in `complain` mode via `sudo apparmor_parser -r /etc/apparmor.d/usr.local.bin.aa_probe.sh` and check `sudo aa-status | grep aa_probe`.
5. Switch `flags=(complain)` -> `flags=(enforce)` (or run `sudo aa-enforce /etc/apparmor.d/usr.local.bin.aa_probe.sh`), reload via `sudo apparmor_parser -r`, run `/usr/local/bin/aa_probe.sh`: verify `/tmp/aa_allowed.txt` succeeded while `/tmp/aa_blocked.txt` failed (`Permission denied`) and inspect `sudo journalctl -k -g apparmor --no-pager -n 10` (`apparmor="DENIED"`).
6. Unload the profile cleanly with `sudo apparmor_parser -R /etc/apparmor.d/usr.local.bin.aa_probe.sh` and remove `/etc/apparmor.d/usr.local.bin.aa_probe.sh`, `/usr/local/bin/aa_probe.sh`, and `/tmp/aa_*.txt`.

---

## Part 5 — Integrated Broken Web Portal Recovery (`rocky-node`)

Create `/tmp/portal_idx.html` (`PORTAL_OK`), `mv` it into `/srv/portal/index.html`, point `httpd` to `/srv/portal` on TCP port `8090`, and restore `http://127.0.0.1:8090/` to persistent `200 OK` keeping SELinux `Enforcing` (verified after running `sudo restorecon -Rv /srv/portal` and `sudo systemctl restart httpd`).

---

## Cleanup Checklist

```bash
# On rocky-node:
sudo cp /var/tmp/httpd.conf.bak /etc/httpd/conf/httpd.conf 2>/dev/null || true
sudo rm -f /var/tmp/httpd.conf.bak /etc/httpd/conf.d/lab_web.conf /var/www/html/from_*.html
sudo semanage fcontext -d "/srv/lab_web(/.*)?" 2>/dev/null || true
sudo semanage fcontext -d "/srv/portal(/.*)?" 2>/dev/null || true
sudo semanage port -d -t http_port_t -p tcp 8088 2>/dev/null || true
sudo semanage port -d -t http_port_t -p tcp 8090 2>/dev/null || true
sudo setsebool -P httpd_can_network_connect off
sudo rm -rf /srv/lab_web /srv/portal
sudo systemctl stop httpd 2>/dev/null || true
getenforce
```