# Permissions, Special Bits, Linux Capabilities, POSIX ACLs, PAM, and LDAP/SSSD

## 1. Discretionary Access Control (UGO) and Special Mode Bits

Every file, directory, socket, and device in Linux stores one owner UID, one owning GID, and a 12-bit mode field (3 special bits + 9 owner/group/others bits) inside its inode. This layer is Discretionary Access Control (DAC): the object's owner chooses who may access it.

### 1.1 Kernel Permission Evaluation Order

When a process calls `openat(2)`, `read(2)`, `write(2)`, or `execve(2)`, the kernel walks strictly top-down and stops at the **first** matching category (`euid == 0` bypasses standard read/write DAC checks via capabilities, covered in Section 2):

```text
Process (eUID, eGID, supplementary GIDs) requests access to Inode (ownerUID, ownerGID, mode)
  │
  ├─ 1. eUID == ownerUID?  ── YES ──► Evaluate ONLY owner (u) bits and STOP
  │                                    (even if u=000 and g=rwx -> DENIED!)
  ├─ 2. eGID or any suppGID == ownerGID?
  │                        ── YES ──► Evaluate ONLY group (g) bits and STOP
  │
  └─ 3. Otherwise ─────────────────► Evaluate ONLY others (o) bits
```

Because evaluation stops at the first match, `chmod 070 file` locks the owner out of their own file even if the owner belongs to the file's owning group (`g=rwx`).

### 1.2 File vs. Directory Semantics

| Bit (octal) | Regular file | Directory |
| :--- | :--- | :--- |
| `r` (`4`) | Read file contents (`cat`, `less`) | List filenames stored in directory (`ls`). Without `x`, `ls -l` cannot `stat()` entries (`???` displayed) |
| `w` (`2`) | Modify or truncate bytes inside file | Create, rename, or delete entries inside directory (requires `x`). **Deleting a file depends on directory `w`, not write bits on the file itself** |
| `x` (`1`) | Execute binary via `execve()` (scripts need `r` + `x`) | Traverse (`cd`) and open known filenames inside. Mode `0111` blocks `ls`, yet allows `cat /dir/known_file` |

### 1.3 `chmod`, `chown`, and `chgrp`

- Octal mode: 4-digit `chmod 0750 dir` explicitly clears special bits (`SUID`/`SGID`/`Sticky`); in GNU `chmod`, 3-digit `chmod 755 dir` leaves a directory's existing `SGID` bit set. Clear explicitly with `0755` or `g-s`.
- Conditional execute (`X`): `sudo chmod -R g+rwX /srv/project` adds `x` only to directories and files that already carry at least one execute bit, avoiding turning plain text files executable.
- Ownership:
  ```bash
  sudo chown alice:developers file       # Change owner and group
  sudo chown alice: file                 # Change owner and set group to alice's login primary group
  sudo chown :developers file            # Change group only (equivalent to chgrp developers file)
  sudo chown -h alice:alice symlink      # Modify symlink inode itself, not its target
  sudo chmod --reference=ref.txt f.txt   # Copy mode bits from ref.txt (chown supports --reference too)
  ```
- Symlink rule: `chmod` always follows symlinks and modifies the target (mode bits on a symlink inode itself are always `0777` and ignored).

### 1.4 Special Mode Bits (`SUID`, `SGID`, `Sticky`)

| Bit | Octal | Symbolic | On executable binary | On directory | `ls -l` marker |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `SUID` | `4000` | `u+s` | Effective UID becomes file owner (`/usr/bin/passwd`, `sudo`) | Ignored on Linux | `s` in owner `x` (`S` if owner `x` off) |
| `SGID` | `2000` | `g+s` | Effective GID becomes file group | New files/subdirs inherit dir GID; new subdirs inherit `g+s` | `s` in group `x` (`S` if group `x` off) |
| `Sticky` | `1000` | `+t` / `o+t` | Ignored on Linux | Only file owner, dir owner, or `root` can unlink/rename entries inside (`/tmp`, `/var/tmp`) | `t` in other `x` (`T` if other `x` off) |

Security and operational rules:

- Uppercase `S` or `T` flags a special bit set **without** the underlying `x` bit (for instance `drwxr-Sr-x` blocks group traversal; `1666` blocks accessing files inside `/tmp`).
- Linux **ignores** `SUID`/`SGID` on `#!` interpreted scripts (`bash`, `python3`) to prevent environment and TOCTOU race escalations. Delegate scripts via `sudo` instead.
- Standard shared team directory (`SGID` + `Sticky`, paired with `umask 0002`):
  ```bash
  sudo mkdir -p /srv/team
  sudo chown root:developers /srv/team
  sudo chmod 3775 /srv/team
  ```
- Hardening sysctls for sticky world-writable directories: `fs.protected_regular` (`1`/`2`) and `fs.protected_symlinks` (`1`).
- Audit `SUID`/`SGID` binaries: `sudo find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls`.

---

## 2. Linux Capabilities (`capabilities(7)`)

*(Systems-depth section: classic LFCS focuses mainly on `SUID` and `systemd` `AmbientCapabilities=`, yet understanding capabilities explains how modern Linux replaces all-or-nothing `root` privileges.)*

Historically, granting a web server permission to bind port `80` or allowing `ping` to craft ICMP sockets required full `SUID root` (`euid == 0`), giving the process unrestricted power over the entire machine if exploited. Linux **capabilities** break `UID 0` into ~40 distinct, independently grantable kernel privileges:

| Capability | Privilege granted | Typical real-world user |
| :--- | :--- | :--- |
| `CAP_NET_BIND_SERVICE` | Bind TCP/UDP ports below `1024` (`80`, `443`, `53`) | Non-root `nginx`, `caddy`, `systemd` services |
| `CAP_NET_RAW` | Open raw/packet sockets (ICMP, sniffing) | `/usr/bin/ping`, `tcpdump` |
| `CAP_NET_ADMIN` | Configure NICs, routes, firewall, bridges | Network managers, VPNs |
| `CAP_CHOWN` / `CAP_DAC_OVERRIDE` | Change ownership / bypass file DAC checks | Backup agents, `tar` |
| `CAP_KILL` | Send signals to processes owned by other UIDs | Supervisors |
| `CAP_SYS_TIME` | Adjust system clock (`adjtimex`) | `chronyd` |
| `CAP_SYS_RESOURCE` | Raise hard `RLIMIT_*`, override `ext4` reserved blocks | Resource managers |
| `CAP_SETUID` / `CAP_SETGID` | Switch process UID/GID | `sshd`, `login`, `su` |
| `CAP_SYS_ADMIN` | Broad grab-bag (mount, namespaces, swapon, BPF) | Treated near-equivalent to `root` |

### 2.1 The Five Thread Capability Sets and File Capabilities

Every thread tracks five bitmasks inside `struct cred` (visible in hex in `/proc/<PID>/status` and decoded with `capsh --decode=<hex>`):

1. **`Permitted` (`CapPrm`):** ceiling of capabilities the thread may raise into `Effective`.
2. **`Effective` (`CapEff`):** capabilities the kernel **actively enforces right now**.
3. **`Inheritable` (`CapINH`):** capabilities preserved across `execve()` when paired with file inheritable bits.
4. **`Bounding` (`CapBnd`):** hard cap limiting what a process or any future child can ever gain via `execve()`.
5. **`Ambient` (`CapAmb`):** capabilities inherited directly into *both* `Permitted` and `Effective` across `execve()` even for ordinary unprivileged binaries lacking file capabilities (this is how `systemd`'s `AmbientCapabilities=CAP_NET_BIND_SERVICE` lets Python or Go scripts bind port `80` without `root`!).

Binary executables store file capabilities inside extended attribute **`security.capability`** (`p` permitted, `i` inheritable, `e` effective bit):

```bash
getcap /usr/bin/ping
# /usr/bin/ping cap_net_raw=ep

sudo setcap 'cap_net_bind_service+ep' /opt/myapp/server
sudo setcap -r /opt/myapp/server        # Strip file capabilities cleanly
grep '^Cap' /proc/self/status
capsh --decode=0000000000000400         # 0x400 -> cap_net_bind_service
capsh --print                           # Human-readable view of current shell's sets
```

*(Just like `SUID`/`SGID`, the kernel ignores file capabilities on `#!` scripts — grant them to the compiled binary or pass `AmbientCapabilities=` in a `systemd` unit.)*

---

## 3. POSIX Access Control Lists (ACLs)

Standard UGO bits allow only one owner and one group per inode. POSIX ACLs store arbitrary per-user (`u:<name>:perms`) and per-group (`g:<name>:perms`) entries inside inode extended attributes (`xattr`):

- **`system.posix_acl_access`:** active access rules on any file or directory.
- **`system.posix_acl_default`:** inheritance template stored exclusively on directories.

Filesystem support: `XFS` (Rocky/AlmaLinux 10 default) enables ACLs unconditionally. `ext4` (Ubuntu 26.04 LTS default) enables `acl` in `/etc/mke2fs.conf` (`tune2fs -l /dev/sdXN | grep "Default mount options"`, persist with `sudo tune2fs -o acl /dev/sdXN`). `ls -l` appends `+` immediately after the mode string (`-rw-rwxr--+`) whenever extended ACL entries exist.

### 3.1 Entry Types and the `mask::` Ceiling Trap

Base entries (`user::`, `group::`, `other::`) mirror UGO. Adding any named user (`user:alice:rw-`) or named group (`group:qa:r--`) automatically creates a **`mask::`** entry:

- **`mask::` caps the maximum effective permissions** for named users, the owning group (`group::`), and named groups. It never restricts `user::` (the file owner) or `other::`.
- If `mask::` is narrower than an entry (for example `mask::r--` with `user:alice:rw-`), `getfacl` prints `#effective:r--` next to `alice` — meaning `alice` **cannot write** despite `rw-` appearing on her line!
- Once extended ACLs exist (`+`), the middle `rwx` triplet displayed by `ls -l` represents **`mask::`**, **not** `group::`.
- Running **`chmod 640 file`** on an ACL-enabled file overwrites **`mask::`**, silently stripping write or execute permissions from every named user and named group! Modify ACL-bearing files with `setfacl`, not `chmod`.

### 3.2 Access ACLs, Default ACLs, and Exact `umask` / `#effective:` Behavior

```bash
getfacl /srv/data/report.txt
getfacl --omit-header --tabular /srv/data/

setfacl -m u:alice:rw,g:developers:rx /srv/data/report.txt   # Auto-recalculates mask::
setfacl -m o::- /srv/data/report.txt                         # Revoke others
setfacl -m m::r-x /srv/data/report.txt                       # Restrict mask manually
setfacl -n -m u:bob:rwx /srv/data/report.txt                 # -n leaves existing mask untouched
setfacl -x u:alice /srv/data/report.txt                      # Remove single entry (mask stays)
setfacl -b /srv/data/report.txt                              # Strip ALL extended ACLs ('+' vanishes)
```

Default ACLs (`d:`) apply exclusively to **directories** so newly created children inherit them:

```bash
setfacl -m d:u:alice:rwx,d:g:developers:rx,d:o::- /srv/shared
```

**Three exact inheritance rules:**

1. **Existing children are never touched.** Apply access ACLs recursively with capital `X` so directories keep `x` without making plain files executable:
   ```bash
   setfacl -Rm u:alice:rwX,g:developers:rX /srv/shared
   setfacl -Rm d:u:alice:rwx,d:g:developers:rx /srv/shared
   ```
2. **Exact `#effective:` result on new regular files:** When a program creates a regular file with base mode `0666` (no execute bit) inside `/srv/shared` carrying `d:u:alice:rwx` and `d:g:developers:r-x`, the kernel **keeps** the inherited `user:alice:rwx` and `group:developers:r-x` entries verbatim and intersects the creation mode (`0666`) with the default mask to set **`mask::rw-`**. Consequently, `getfacl` prints:
   ```text
   user::rw-
   user:alice:rwx              #effective:rw-
   group::r-x                  #effective:r--
   group:developers:r-x        #effective:r--
   mask::rw-
   other::---
   ```
   *(New subdirectories pass base mode `0777`, so `mask::rwx` leaves `rwx` / `r-x` fully active and copies the `d:` entries themselves.)*
3. **`umask` is ignored when a default ACL exists.** Inside `/srv/shared`, even a process with `umask 0077` creates files governed by `system.posix_acl_default` intersected with `openat(2)`'s requested mode — not by `0077`.

Strip default ACLs only (leaving active access ACLs intact) with `setfacl -k /srv/shared`. Clone ACLs cleanly with:

```bash
getfacl file1 | setfacl --set-file=- file2
getfacl --access /srv/dir | setfacl -d -M - /srv/dir
```

---

## 4. Pluggable Authentication Modules (PAM) and Account Lockout

PAM (`libpam`) decouples authentication, authorization, password policy, and session initialization from daemons (`sshd`, `login`, `su`, `sudo`, `passwd`). Verify whether a binary links PAM via `ldd /usr/sbin/sshd | grep libpam`.

Each PAM-aware application maps to `/etc/pam.d/<service>` (fallback `/etc/pam.d/other`):

- **Ubuntu 26.04 LTS:** shared stacks in `/etc/pam.d/common-{auth,account,password,session}`, generated by `pam-auth-update` from templates under `/usr/share/pam-configs/`.
- **Rocky / AlmaLinux 10:** shared stacks in `/etc/pam.d/system-auth` (console/`su`/`sudo`) and `/etc/pam.d/password-auth` (network services like `sshd`), symlinked into `/etc/authselect/` and managed by `authselect`.

### 4.1 Under the Hood: Stack Execution, `unix_chkpwd`, and Control Flags

Syntax: `<type>  <control>  <module.so>  [arguments...]`

Four management phases:
1. **`auth`:** verifies credentials (using the app's conversation callback `pam_conv` to prompt for passwords/OTP) and tracks failure counters.
2. **`account`:** enforces non-secret policies (account expiry, lockout state, time windows).
3. **`password`:** checks password quality (`pam_pwquality`) and updates hashes (`pam_unix`).
4. **`session`:** sets up and tears down runtime state (`pam_mkhomedir`, `pam_limits`, `pam_umask`, `pam_systemd`).

*(Why `pam_unix.so` can verify passwords inside non-root processes like screen lockers: when lacking direct read access to `0640`/`0000 /etc/shadow`, `pam_unix` invokes the helper binary `/usr/sbin/unix_chkpwd`, which runs privileged strictly to compare the supplied password against the caller's own shadow hash.)*

Modules return standard codes (`PAM_SUCCESS`, `PAM_AUTH_ERR`, `PAM_USER_UNKNOWN`, `PAM_PERM_DENIED`, `PAM_IGNORE`). Control flags govern stack flow:

- **`required`:** must pass; on failure, PAM keeps executing remaining modules of the same type before returning failure (prevents leaking which check failed).
- **`requisite`:** must pass; aborts the stack **immediately** on failure.
- **`sufficient`:** returns success immediately if it passes *and* no earlier `required` module failed; failure is ignored.
- **`optional`:** ignored unless it is the only module of that type.
- **`include` vs `substack`:** `include` splices another config directly into the current stack (`sufficient`/`die` jumps out of the *entire* caller stack), whereas `substack` isolates control jumps strictly inside that sub-file.
- **Bracket syntax (`[success=1 default=ignore]`):** maps exact module return codes to line skips or `die`/`ok`/`done`.

### 4.2 Account Lockout with `pam_faillock`

Legacy `pam_tally` and `pam_tally2` are removed from both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10. Use `pam_faillock.so`, configured in `/etc/security/faillock.conf` (per-user binary failure records live in volatile **`/run/faillock/<user>`**, reset on reboot unless `dir=` points to persistent storage):

```ini
deny = 5
fail_interval = 900
unlock_time = 600
# even_deny_root
# root_unlock_time = 60
audit
```

Required ordering in the stack:
1. `auth required pam_faillock.so preauth` — *before* `pam_unix.so` (rejects locked users before hashing).
2. `auth [default=die] pam_faillock.so authfail` — *after* failing password checks (increments counter).
3. `auth sufficient pam_faillock.so authsucc` plus `account required pam_faillock.so` — clears counter on success and blocks locked accounts during the `account` phase (covering SSH keys too when enabled).

```bash
sudo faillock --user alice
sudo faillock --user alice --reset
```

Always manage shared stacks with native distro tools so package updates never clobber changes:

```bash
# Rocky / AlmaLinux 10:
authselect current
sudo authselect select sssd with-mkhomedir with-faillock --force
sudo authselect enable-feature with-faillock && sudo authselect apply-changes

# Ubuntu 26.04 LTS:
sudo pam-auth-update --enable mkhomedir
```

Companion PAM hardening modules:
- `pam_listfile.so`: allow/deny users or groups from a `0600 root:root` flat file (`auth required pam_listfile.so item=user sense=deny file=/etc/ssh/deniedusers onerr=succeed`).
- `pam_pwquality.so`: complexity rules in `/etc/security/pwquality.conf` (`minlen`, `dcredit`, `ucredit`, `lcredit`, `ocredit`, `dictcheck`).
- `pam_pwhistory.so`: blocks reusing recent passwords (`/etc/security/pwhistory.conf`, `remember=5`).

---

## 5. Central Identity via LDAP Client (`SSSD` and `nslcd`)

Centralized Linux identity separates two responsibilities:
1. **NSS (`/etc/nsswitch.conf`):** resolves `uidNumber`, `gidNumber`, `homeDirectory`, `loginShell`, and group membership.
2. **PAM (`/etc/pam.d/`):** verifies passwords via LDAP `Bind` and creates missing home directories on first login.

An LDAP Directory Information Tree (DIT) organizes POSIX entries beneath a base DN (for example `dc=example,dc=com`): `ou=People` (`objectClass: posixAccount`) and `ou=Groups` (`objectClass: posixGroup`, using `memberUid` usernames in RFC 2307 or full `member` DNs in RFC 2307bis).

### 5.1 LDAP Protocol Modes, Filters, and `ldapsearch`

- **StartTLS (`ldap://`, TCP `389`):** opens plaintext TCP, then upgrades the connection to TLS before sending credentials.
- **LDAPS (`ldaps://`, TCP `636`):** wraps TCP in TLS from the first handshake packet.

RFC 4515 filter examples: `"(uid=alice)"`, `"(&(objectClass=posixAccount)(gidNumber=2000))"`, `"(|(uid=alice)(uid=bob))"`. Search scopes: `base`, `one`, `sub` (default).

Client packages/configs: `ldap-utils` (`/etc/ldap/ldap.conf`) on Ubuntu vs `openldap-clients` (`/etc/openldap/ldap.conf`) on Rocky/AlmaLinux 10.

```bash
ldapsearch -x -H ldap://ldap.example.com -b "dc=example,dc=com" "(uid=alice)"
ldapsearch -x -ZZ -H ldap://ldap.example.com -D "cn=readonly,dc=example,dc=com" -W -b "dc=example,dc=com" "(objectClass=posixAccount)"
ldapsearch -x -H ldaps://ldap.example.com -b "dc=example,dc=com" "(uid=alice)"
```

Both `ldapsearch` and SSSD reject untrusted/self-signed CAs by default. Install the Root CA into the system trust store (`update-ca-certificates` on Ubuntu; `update-ca-trust` on Rocky/AlmaLinux 10) and point `TLS_CACERT` (`ldap.conf`) and `ldap_tls_cacert` (`sssd.conf`) to it.

### 5.2 SSSD Architecture and `/etc/sssd/sssd.conf`

Under the hood, SSSD runs a supervisor (`sssd`) spawning isolated worker daemons: `sssd_be` (LDAP/Kerberos backend), `sssd_nss` (serves `libnss_sss.so.2` over `/var/lib/sss/pipes/nss`), and `sssd_pam` (serves `pam_sss.so` over `/var/lib/sss/pipes/pam`). It caches entries and salted credential hashes inside LDB databases under **`/var/lib/sss/db/`**, letting laptops and servers authenticate offline when `cache_credentials = true`.

*(Real-world note: in Active Directory or FreeIPA environments, SSSD also integrates **Kerberos** — `kinit`/`klist`/`/etc/krb5.keytab` — issuing time-limited tickets on TCP/UDP `88` so passwords never traverse the network on every hop.)*

Packages: `sssd sssd-ldap sssd-tools libnss-sss libpam-sss` (Ubuntu) vs `sssd sssd-ldap sssd-tools` (Rocky/AlmaLinux 10).

`sssd.service` refuses to start unless `/etc/sssd/sssd.conf` is owned by **`root:root`** with mode **`0600`**:

```ini
[sssd]
config_file_version = 2
services = nss, pam
domains = example.com

[domain/example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ldap-ca.crt
cache_credentials = true
enumerate = false
# fallback_homedir = /home/%u
# ldap_schema = rfc2307bis
```

For `ldaps://` (TCP `636`), set `ldap_id_use_start_tls = false`.

Activating SSSD and home-directory creation:

```bash
# Rocky / AlmaLinux 10 (oddjobd ensures SELinux labels new homes user_home_dir_t correctly):
sudo authselect select sssd with-mkhomedir --force
sudo systemctl enable --now sssd oddjobd

# Ubuntu 26.04 LTS (add 'sss' alongside 'files' on passwd/group/shadow in /etc/nsswitch.conf):
sudo pam-auth-update --enable sss mkhomedir
sudo systemctl enable --now sssd
```

Validation and cache controls:

```bash
sudo sssctl config-check
sudo sssctl domain-status example.com
sudo sssctl user-checks alice
sudo sss_cache -E
```

### 5.3 Alternative: `nslcd` (`nss-pam-ldapd`)

`nslcd` forwards uncached LDAP lookups directly using `ldap` (not `sss`) inside `/etc/nsswitch.conf` and `/etc/nslcd.conf` (`0600` when storing `bindpw`). SSSD is strongly preferred for offline caching, TLS pooling, and native `authselect`/`pam-auth-update` integration. Never wire both against the same NSS databases simultaneously.

---

## 6. Legacy Shifts, Cross-Distro Matrix, and Common Failures

### 6.1 Cross-Distro Matrix

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| PAM/NSS manager | `pam-auth-update` (`/usr/share/pam-configs/`) | `authselect` (`/etc/authselect/`) |
| Primary PAM stacks | `/etc/pam.d/common-{auth,account,password,session}` | `/etc/pam.d/system-auth`, `password-auth` |
| Lockout module & records | `pam_faillock` (`/run/faillock/<user>`) | `pam_faillock` (`/run/faillock/<user>`) |
| SSSD packages | `sssd sssd-ldap sssd-tools libnss-sss libpam-sss` | `sssd sssd-ldap sssd-tools` |
| Auto-homedir mechanism | `pam_mkhomedir.so` | `pam_oddjob_mkhomedir.so` + `oddjobd` |
| OpenLDAP client conf & pkg | `/etc/ldap/ldap.conf` (`ldap-utils`) | `/etc/openldap/ldap.conf` (`openldap-clients`) |
| System CA bundle | `/etc/ssl/certs/ca-certificates.crt` | `/etc/pki/tls/certs/ca-bundle.crt` |

### 6.2 Common Failure Modes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Owner gets `Permission denied` on `0070` file despite group membership | Kernel stops at step 1 (`euid == ownerUID`) | Grant owner bits (`chmod 770`) or reassign owner |
| `chmod 4755 script.sh` / `setcap` on `#!` script ignored | Kernel ignores SUID/SGID/fcaps on scripts | Use `sudo` or `systemd` `AmbientCapabilities=` |
| `user:bob:rw-` shown in `getfacl` yet `bob` cannot write | `mask::r--` clips effective rights (often after `chmod`) | Check `#effective:` in `getfacl`; run `setfacl -m m::rw` |
| New file inside default-ACL dir shows `user:alice:rwx #effective:rw-` | Normal kernel behavior (`0666` intersection sets `mask::rw-`) | Verify effective rights via `test -r/-w/-x` or `mask::` |
| Default ACL leaves pre-existing files inaccessible | Default ACLs apply only to newly created objects | Also run `setfacl -Rm u:bob:rwX <dir>` |
| `sssd` fails to start with permission error | `/etc/sssd/sssd.conf` broader than `0600` or wrong owner | `chown root:root`, `chmod 0600`, `sssctl config-check` |
| `ldapsearch -ZZ` fails or `sssd` refuses `ldaps://` | Untrusted CA or `start_tls=true` paired with `ldaps://` | Trust CA cert; set `start_tls=false` on `ldaps://` |
| LDAP SSH login drops in `/` on Rocky 10 | Missing `with-mkhomedir` or stopped `oddjobd` | `authselect select sssd with-mkhomedir --force && systemctl enable --now oddjobd` |

---

## 7. Worked End-to-End Scenario

**Situation:** Configure shared release vault `/srv/release_vault` (`root:releases`, `3770`). Group `releases` creates files inheriting group `releases` without deleting teammates' files; external auditor `audit_ro` (not in `releases`) receives read-only access to existing and future files; `others` receive zero access. On Rocky/AlmaLinux 10, also enable 5-attempt lockout via `authselect` and validate a staged `/etc/sssd/sssd.conf`.

```bash
# 1. Shared vault (SGID + Sticky, mode 3770)
sudo mkdir -p /srv/release_vault
sudo chown root:releases /srv/release_vault
sudo chmod 3770 /srv/release_vault

# 2. Access ACLs (existing objects) + Default ACLs (future objects)
sudo setfacl -Rm u:audit_ro:rX,o::--- /srv/release_vault
sudo setfacl -Rm d:g:releases:rwx,d:u:audit_ro:r-x,d:o::--- /srv/release_vault
getfacl -p /srv/release_vault

# 3. Verify real effective access on a newly created file (ignoring umask!)
sudo touch /srv/release_vault/manifest.txt
getfacl -p /srv/release_vault/manifest.txt   # Shows #effective:rw- and #effective:r--
sudo -u audit_ro test -r /srv/release_vault/manifest.txt && ! sudo -u audit_ro test -w /srv/release_vault/manifest.txt

# 4. Enable pam_faillock safely via authselect
sudo tee /etc/security/faillock.conf >/dev/null <<'EOF'
deny = 5
fail_interval = 900
unlock_time = 600
audit
EOF
sudo authselect enable-feature with-faillock
sudo authselect apply-changes

# 5. Validate staged SSSD config
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 0600 /etc/sssd/sssd.conf
sudo sssctl config-check
```

---

## 8. Offline Manual References

- `man 1 chmod`, `man 1 chown`, `man 7 capabilities`, `man 8 setcap`, `man 8 getcap`, `man 8 capsh`
- `man 5 acl`, `man 1 getfacl`, `man 1 setfacl`, `man 7 xattr`
- `man 5 pam.conf`, `man 8 pam_faillock`, `man 5 faillock.conf`, `man 8 authselect`, `man 8 pam-auth-update`
- `man 1 ldapsearch`, `man 5 sssd.conf`, `man 5 sssd-ldap`, `man 8 sssctl`