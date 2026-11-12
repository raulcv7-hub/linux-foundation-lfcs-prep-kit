# Mandatory Access Control (`SELinux`, `auditd`, and `AppArmor`)

## 1. Why Mandatory Access Control Exists (`LSM` Framework)

Discretionary Access Control (`UGO` permissions and POSIX ACLs) trusts file owners and processes running as `UID 0`. If a compromised web server or misconfigured daemon reads `/etc/shadow` or writes into `/home`, DAC alone stops nothing once permissions are broad or `euid == 0`.

Linux adds **Mandatory Access Control (MAC)** through the kernel's **Linux Security Modules (`LSM`)** hook framework (`cat /sys/kernel/security/lsm`). Every security-sensitive syscall evaluates DAC **first**, and checks MAC **second**:

```text
Syscall (e.g. openat / bind / connect)
  │
  ▼
1. DAC Check (UGO + POSIX ACLs) ──► DENIED ──► Stop immediately (EACCES; no MAC log)
  │
ALLOWED
  ▼
2. LSM MAC Hook (SELinux on Rocky 10 | AppArmor on Ubuntu 26.04)
  │
  ├─► DENIED ──► Stop (EACCES) + log denial (auditd AVC or kernel apparmor="DENIED")
  │
  └─► ALLOWED ─► Succeeds
```

Even mode `0777` on `/srv/www/page.html` fails with `Permission denied` (`403 Forbidden`) if MAC policy forbids the web server's confinement label from reading that target.

---

## 2. SELinux Architecture and Modes (`Rocky / AlmaLinux 10`)

Rocky and AlmaLinux 10 enforce **`SELinux`** (`targeted` policy) out of the box.

### 2.1 Modes, Single-Domain Permissive, and Disabling Properly

- **`Enforcing`:** blocks unauthorized operations and records `AVC` denials (`sudo setenforce 1`).
- **`Permissive`:** permits operations while logging every `AVC` denial that *would* have been blocked (`sudo setenforce 0`). Useful strictly for temporary debugging.
- **`Disabled`:** no SELinux policy loaded in kernel (requires reboot).

Check state with `getenforce` and `sestatus`. To troubleshoot one daemon without exposing the entire host in global Permissive mode, put strictly that domain into permissive mode:

```bash
sudo semanage permissive -a httpd_t
sudo semanage permissive -l
sudo semanage permissive -d httpd_t
```

**EL9–10 disablement trap:** writing `SELINUX=disabled` inside `/etc/selinux/config` alone is deprecated and no longer cleanly unloads SELinux kernel hooks at boot. To disable SELinux completely on EL10, pass **`selinux=0`** on the kernel command line (`sudo grubby --update-kernel ALL --args selinux=0 && sudo reboot`). If re-enabling SELinux later, always run **`sudo touch /.autorelabel && sudo reboot`** so files created while disabled receive labels.

### 2.2 Under the Hood: Contexts, Type Enforcement, Transitions, and MCS

Inspect contexts on files (`ls -lZ`), processes (`ps -eZ`), listening sockets (`ss -tulnpZ`), and your shell (`id -Z`):

```text
unconfined_u:object_r:httpd_sys_content_t:s0
     │          │              │          │
   user       role           type       level (sensitivity:categories)
```

In `targeted` policy, nearly every policy decision depends on the third field (**type**, ending in `_t`):

1. **Where file labels live (`security.selinux` `xattr`):** the kernel stores each file's context string inside extended attribute `security.selinux` on the **inode** (inspectable via `ls -Z` or `getfattr -n security.selinux`).
2. **Type Enforcement (`allow`):** policy rules specify `allow <source_domain> <target_type>:<object_class> { <permissions> };`. For example, `httpd_t` may read `httpd_sys_content_t:file`, never `user_home_t:file` or `shadow_t:file`.
3. **Domain transitions:** `/usr/sbin/httpd` carries disk type `httpd_exec_t`. When `init_t` (`systemd`) executes it, a policy transition rule shifts the running process into **`httpd_t`**. When *you* run a script interactively from SSH (`unconfined_t`), it stays `unconfined_t` — explaining why a script may work interactively yet fail with `203/EXEC` (`Permission denied`) when launched by `systemd` if mislabeled under `/home` or `/tmp` instead of `/usr/local/bin/` (`bin_t`).
4. **MCS isolation (`s0:c1,c2`):** Multi-Category Security appends random category pairs to container processes (`container_t:s0:c12,c45`) and `:Z` bind-mounted directories (`container_file_t:s0:c12,c45`) so one compromised container cannot read another container's files even though both share `container_t`.

---

## 3. Managing SELinux Labels, Ports, Booleans, and `auditd` Denials

*(Install `policycoreutils-python-utils` for `semanage`, and optionally `selinux-policy-doc` for `man -k _selinux`.)*

### 3.1 The `cp` vs. `mv` Trap and Persistent File Contexts

- **`cp ~/page.html /var/www/html/`** creates a **brand-new inode** inside `/var/www/html/`, inheriting the destination directory's default policy label (`httpd_sys_content_t`) -> works immediately.
- **`mv ~/page.html /var/www/html/`** keeps the **original inode** and its `security.selinux` `xattr` (`user_home_t`) -> fails with `403 Forbidden` despite mode `0644`!
- **`chcon` vs `semanage fcontext`:** `chcon -t httpd_sys_content_t file` alters only the `xattr` on disk without updating policy rules, so `restorecon` or a filesystem relabel silently wipes it out. Always register persistent rules with `semanage fcontext` (stored in `/etc/selinux/targeted/contexts/files/file_contexts.local`) and apply them via `restorecon`:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"
sudo restorecon -Rv /srv/www          # Add -F to force resetting even customizable types
sudo semanage fcontext -l -C          # View local overrides (-m modifies, -d deletes)
```

*(Note: Rocky / AlmaLinux 10 stores path equivalency `/var/run = /run` internally — inverted from older releases — handled automatically by `restorecon` and `semanage`.)*

High-frequency types: `httpd_sys_content_t` (read-only web), `httpd_sys_rw_content_t` (web uploads), `public_content_t` / `public_content_rw_t`, `samba_share_t`, `ssh_home_t`, `shadow_t`, `cert_t`, `bin_t`, `container_file_t`.

### 3.2 Port Labeling (`semanage port`) and Booleans (`setsebool`)

SELinux restricts which TCP/UDP ports each daemon domain may bind or connect to:

```bash
sudo semanage port -l | grep -E 'ssh_port_t|http_port_t'
sudo semanage port -a -t ssh_port_t -p tcp 2222     # -a adds an UNASSIGNED port
sudo semanage port -m -t http_port_t -p tcp 9999    # -m RELABELS a port already owned by another type!
sudo semanage port -d -t ssh_port_t -p tcp 2222
```

*(Important for HAProxy on Rocky 10: port `8443/tcp` belongs to `http_port_t` by default, while `8404`, `8480`, and `9443` do **not** and require `semanage port -a -t http_port_t -p tcp <port>`.)*

Booleans toggle predefined policy branches without editing policy source:

```bash
getsebool -a | grep httpd
sudo semanage boolean -l -C                         # List customized booleans only
sudo setsebool httpd_can_network_connect on         # Temporary (lost on reboot!)
sudo setsebool -P httpd_can_network_connect on      # Persistent (-P commits to policy store)
```

### 3.3 Decoding Raw `AVC` Denials and `auditd` Basics

Every kernel MAC block writes a structured `AVC` line to `/var/log/audit/audit.log` via **`auditd`**:

```text
type=AVC msg=audit(...): avc:  denied  { read } for  pid=2110 comm="httpd"
  name="index.html" dev="dm-0" ino=1048599
  scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0
```

Read the four decisive tokens:
- `{ read }` + `tclass=file`: exact syscall operation and object class denied.
- `scontext=...:httpd_t:s0`: domain of the calling process.
- `tcontext=...:user_home_t:s0`: label on the target file/port (`name=` / `ino=`).
- `permissive=0`: actually blocked (`1` means logged while in permissive mode).

Diagnostic workflow:

```bash
sudo ausearch -m avc -ts recent                    # Raw recent AVC records
sudo ausearch -m avc -ts recent | audit2why        # Translates denial into fcontext/port/boolean fix!
sudo sealert -a /var/log/audit/audit.log           # Human-readable hints (if setroubleshoot-server installed)
man -k _selinux                                    # Offline policy man pages (selinux-policy-doc)
```

**Avoid blind `audit2allow -M mypol`:** generating custom binary policy modules papers over broken file labels (`restorecon`), missing port labels (`semanage port`), or toggled booleans (`setsebool -P`), permanently weakening confinement. Reserve `audit2allow` solely for genuine third-party application bugs after ruling out labels, ports, and booleans.

*(Quick `auditd` reference: daemon config `/etc/audit/auditd.conf`, watch rules in `/etc/audit/rules.d/*.rules`, live rule list `sudo auditctl -l`, summary counts `sudo aureport --summary`, key search `sudo ausearch -k <key>`.)*

---

## 4. AppArmor Confinement (`Ubuntu 26.04 LTS`)

Ubuntu 26.04 LTS ships **`AppArmor`** rather than SELinux. AppArmor differs fundamentally from SELinux in **one major design principle**:

- SELinux stores labels in inode extended attributes (`security.selinux`), so moving a file keeps its old label (`user_home_t`).
- **AppArmor enforces rules strictly by file pathname.** Moving a file immediately changes which path rules apply — no `restorecon` exists or is needed.

### 4.1 Profile Syntax, Modes, and Management

Profiles live in `/etc/apparmor.d/` (compiled binary cache stored under `/etc/apparmor.d/cache/` or `/var/cache/apparmor/`):

```text
# /etc/apparmor.d/usr.local.bin.demo_app
include <tunables/global>

profile demo_app /usr/local/bin/demo_app flags=(enforce) {
  include <abstractions/base>

  /usr/local/bin/demo_app mr,
  /var/lib/demo_app/**    rw,
  deny /tmp/forbidden.txt w,
}
```

Key access flags: `r` (read), `w` (write/create/delete), `m` (mmap executable), `k` (file lock), `l` (hard link), `ix` (inherit caller's profile on `execve`), `Px`/`px` (transition to child profile, scrubbing/keeping env), `Ux`/`ux` (run unconfined). Modes:
- **`enforce`:** blocks violations and logs `apparmor="DENIED"` to kernel ring buffer (`dmesg` / `journalctl -k`).
- **`complain`:** allows violations while logging `apparmor="ALLOWED"` (ideal for building/tuning profiles).

```bash
sudo aa-status                                      # Loaded profiles in enforce vs complain + confined PIDs
ps auxZ | grep -v '^unconfined'                     # Confined processes and their profile labels
journalctl -k -g apparmor --no-pager -n 20          # Recent AppArmor ALLOW/DENY kernel events

# Requires apparmor-utils package:
sudo aa-complain /etc/apparmor.d/usr.sbin.tcpdump
sudo aa-enforce  /etc/apparmor.d/usr.sbin.tcpdump
sudo aa-logprof                                     # Interactive rule builder from complain logs

# Direct kernel parser (built in without apparmor-utils):
sudo apparmor_parser -r /etc/apparmor.d/myprofile   # Load or reload profile
sudo apparmor_parser -R /etc/apparmor.d/myprofile   # Unload profile from kernel
```

*(Ubuntu 26.04 LTS note: Ubuntu restricts unprivileged user namespaces via AppArmor (`kernel.apparmor_restrict_unprivileged_userns = 1`), explaining why tools like browsers or sandboxes ship dedicated AppArmor profiles under `/etc/apparmor.d/`.)*

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Default MAC engine | **AppArmor** (pathname-based) | **SELinux** `Enforcing` (inode `xattr` `security.selinux`) |
| Active LSM stack | `cat /sys/kernel/security/lsm` (`apparmor`) | `cat /sys/kernel/security/lsm` (`selinux`) |
| Policy / profile paths | `/etc/apparmor.d/` (`aa-status`, `apparmor_parser`) | `/etc/selinux/targeted/` (`semanage`, `restorecon`) |
| Path equivalency note | N/A (evaluates literal paths directly) | `/var/run = /run` path equivalency |
| Denial audit logs | `journalctl -k -g apparmor` / `/var/log/kern.log` | `sudo ausearch -m avc -ts recent \| audit2why` (`/var/log/audit/audit.log`) |
| Permanent disable | `apparmor=0` kernel arg (discouraged) | `selinux=0` kernel arg (`SELINUX=disabled` alone deprecated!) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| File moved into `/var/www/html` gives `403` despite `0644` | `mv` preserved `user_home_t` `xattr` | `sudo restorecon -v /var/www/html/<file>` |
| `chcon` fix reverts after reboot or relabel | `chcon` does not update persistent policy rules | `sudo semanage fcontext -a -t ... "/dir(/.*)?"` + `restorecon -Rv` |
| Daemon fails binding custom port (`8480`, `9999`, `2222`) | Port unassigned or assigned to wrong SELinux label | `semanage port -a` (or `-m` if already claimed) |
| Nginx/Apache/HAProxy returns `502` or marks backends `DOWN` on EL10 | Outbound connect boolean off (`httpd_can_network_connect` / `haproxy_connect_any`) | `sudo setsebool -P <boolean> on` |
| `systemd` service fails `203/EXEC` running `/home/ops/run.sh` on EL10 | `httpd_t`/`init_t` blocked from executing `user_home_t` | Place script in `/usr/local/bin/` and run `restorecon -v` (`bin_t`) |
| AppArmor blocks script after editing `/etc/apparmor.d/foo` | Forgot to reload profile into kernel | Run `sudo apparmor_parser -r /etc/apparmor.d/foo` |

---

## 6. Worked End-to-End Scenario

**Situation:** On Rocky / AlmaLinux 10 (`Enforcing`), Apache `httpd` moved from port `80` to `8448` serving moved assets from `/srv/assets` while proxying `/api/` to `127.0.0.1:9000` fails with port bind errors on start, `403 Forbidden` on `/`, and `502 Bad Gateway` on `/api/`. Meanwhile, an audit check asks for raw `AVC` verification and persistent fixes across `restorecon` and reboots.

```bash
# 1. Inspect raw AVC denial fields before touching anything
sudo ausearch -m avc -ts recent
sudo ausearch -m avc -ts recent | audit2why
ls -ldZ /srv/assets /srv/assets/index.html
sudo semanage port -l | grep -E '(http_port_t|8448)'

# 2. Apply strictly persistent SELinux fixes (no setenforce 0, no audit2allow shortcut!)
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/assets(/.*)?"
sudo restorecon -Rv /srv/assets
sudo semanage port -a -t http_port_t -p tcp 8448
sudo setsebool -P httpd_can_network_connect on

# 3. Allow firewall port and verify live behavior survives another restorecon
sudo firewall-cmd --permanent --add-port=8448/tcp && sudo firewall-cmd --reload
sudo systemctl restart httpd
sudo restorecon -Rv /srv/assets
curl -s http://127.0.0.1:8448/
curl -s http://127.0.0.1:8448/api/health
sudo semanage fcontext -l -C
sudo semanage boolean -l -C
```

---

## 7. Offline Manual References

- `man 8 selinux`, `man 8 getenforce`, `man 8 setenforce`, `man 8 sestatus`, `man 8 restorecon`, `man 8 chcon`
- `man 8 semanage`, `man 8 semanage-fcontext`, `man 8 semanage-port`, `man 8 semanage-boolean`, `man 8 setsebool`, `man 8 audit2why`
- `man 8 auditd`, `man 8 auditctl`, `man 8 ausearch`, `man 8 aureport`
- `man 7 apparmor`, `man 8 aa-status`, `man 8 apparmor_parser`, `man 5 apparmor.d`