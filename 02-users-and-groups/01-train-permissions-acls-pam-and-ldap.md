# Lab: Permissions, Special Bits, Capabilities, POSIX ACLs, PAM, and LDAP/SSSD

Take a VM snapshot before starting (Part 4 edits PAM stacks and Part 5 touches `sssd` and `nsswitch.conf`). Keep a second root console or SSH session open during Parts 4 and 5.

---

## Setup Fixture

```bash
sudo groupadd -f lab_devs
sudo groupadd -f lab_qa
sudo useradd -m -s /bin/bash -G lab_devs perm_alice 2>/dev/null || true
sudo useradd -m -s /bin/bash -G lab_qa perm_bob 2>/dev/null || true
sudo useradd -m -s /bin/bash perm_carol 2>/dev/null || true
printf 'perm_alice:LabPass123!\nperm_bob:LabPass123!\nperm_carol:LabPass123!\n' | sudo chpasswd
sudo mkdir -p /srv/lab02_perms/{ugo_dir,team_share,acl_dir,sticky_dir}
```

---

## Part 1 — Standard DAC (`UGO`) and Special Bits

1. Create `/srv/lab02_perms/ugo_dir/owner_lock.txt` (`secret`), owned by `perm_alice:lab_devs`, mode `0070`. Temporarily add `perm_carol` to `lab_devs`. Prove `perm_alice` (the owner!) receives `Permission denied` reading it while `perm_carol` (group member only) succeeds. Remove `perm_carol` from `lab_devs`.
2. Test file vs. directory bits as `perm_carol`:
   - `x_only/` (`0111`) holding `known.txt` (`0644`): verify `ls` fails while `cat .../known.txt` succeeds.
   - `r_only/` (`0444`) holding `info.txt` (`0644`): compare `ls`, `ls -l`, and `cat`.
   - `del_test/` (`0775`, `root:lab_devs`) holding `ro_root.txt` (`0444`, `root:root`): verify `perm_alice` cannot overwrite `ro_root.txt`, yet **can delete** it with `rm -f`.
3. Create `ugo_dir/tree/sub/` holding `note.txt` (`0600`) and `run.sh` (`0700`). Run `sudo chmod -R g+rwX ugo_dir/tree`, verifying `run.sh` and dirs gained group `x` while `note.txt` stayed non-executable.
4. Set `chmod 2755 ugo_dir/tree`, test 3-digit `chmod 755` (`SGID` preserved) vs 4-digit `chmod 0755` (`SGID` cleared). Compare `chown` with vs without `-h` on a symlink.
5. Create root-owned `#!` script `/srv/lab02_perms/suid_test.sh` printing `id`, set mode `4755`, run as `perm_alice`, confirming `euid` stays `perm_alice`.
6. Set `chmod 2660` and `chmod 1666` on two scratch dirs and verify uppercase `S` and `T` block traversal.
7. Configure `/srv/lab02_perms/team_share` (`root:lab_devs`, `3775`). Temporarily add `perm_bob` to `lab_devs`, create `a.txt` and `sub/` as `perm_alice` (`umask 0002`), confirm group inheritance and `g+s`, and confirm `perm_bob` cannot delete `a.txt`. Remove `perm_bob` from `lab_devs`.
8. Check `sysctl fs.protected_regular fs.protected_symlinks` and audit `SUID`/`SGID` files on `/` (`sudo find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls | head -n 20`).

---

## Part 2 — Linux Capabilities (`capabilities(7)`)

1. Inspect `getcap /usr/bin/ping` and `grep '^Cap' /proc/self/status` on both VMs. Decode your `CapBnd` and `CapEff` hex values using `capsh --decode=<hex>` (and inspect `capsh --print`).
2. Copy `/usr/bin/python3` (follow symlink via `cp -L`) to `/srv/lab02_perms/cap_py` (mode `0755`). Verify `perm_carol` **fails** binding TCP port `82` with `/srv/lab02_perms/cap_py -c 'import socket; s=socket.socket(); s.bind(("127.0.0.1",82)); print("BOUND_OK")'`.
3. Grant strictly `cap_net_bind_service+ep` with `sudo setcap 'cap_net_bind_service+ep' /srv/lab02_perms/cap_py`, verify via `getcap`, re-run the port `82` bind test as `perm_carol` (confirm **`BOUND_OK`** without `UID 0`!), inspect `sudo setcap -r /srv/lab02_perms/cap_py`, and immediately delete `/srv/lab02_perms/cap_py`.
4. Verify the kernel ignores file capabilities on `#!` scripts (`setcap` on a tiny script still fails binding port `82`).

---

## Part 3 — POSIX ACLs, `mask::`, `#effective:`, and `umask` Bypass

1. Verify ACL support (`tune2fs -l` default options on `ubuntu-node`; direct `setfacl` on `rocky-node`).
2. Create `/srv/lab02_perms/acl_dir/report.txt` (`0640 root:root`). Apply `u:perm_alice:rw,g:lab_qa:r,o::---`. Check trailing `+` in `ls -l`, `getfacl --omit-header --tabular`, and verify access for `perm_alice`, `perm_bob`, and `perm_carol`.
3. Compare the middle `rwx` triplet of `ls -l` against `group::` vs `mask::`. Run `sudo chmod 644 report.txt`, inspect `#effective:r--` clipping `perm_alice`, and confirm `perm_alice` lost write access.
4. Test `sudo setfacl -n -m u:perm_carol:rw report.txt` (`mask::` unchanged!). Restore `m::rw`, verify `perm_alice` writes again, remove `perm_carol` (`-x`), and clone ACL to `report_copy.txt` via `getfacl | setfacl --set-file=-`.
5. Create `acl_dir/shared_drop/` holding existing `before.txt` (`0600 root:root`). Apply default ACLs `d:u:perm_alice:rwx,d:g:lab_qa:rx,d:o::---`.
   - Confirm `before.txt` was untouched.
   - As `root` with a restrictive **`umask 0077`**, create `after.txt` and `after_sub/`. Inspect `getfacl -p after.txt` to confirm **both** facts: (a) `umask 0077` was ignored because of the default ACL, and (b) `user:perm_alice:rwx #effective:rw-` and `group:lab_qa:r-x #effective:r--` appear under `mask::rw-`!
6. Fix `before.txt` with `-Rm ...:rwX`, inspect raw xattr names with `getfattr -d -m - /srv/lab02_perms/acl_dir/shared_drop` (if `attr` is installed), strip default ACLs with `-k` on a copy, and strip all extended ACLs with `-b` confirming `+` disappears.

---

## Part 4 — PAM Stacks, `pam_faillock`, and `pam_listfile`

1. Confirm `ldd /usr/sbin/sshd | grep libpam`, inspect `/etc/pam.d/sshd` include chains across both VMs, confirm `/usr/sbin/unix_chkpwd` permissions, and confirm `pam_tally2` is absent from the PAM module directory.
2. Back up `/etc/security/faillock.conf` to `/tmp/faillock.bak`. Enable `with-faillock` on `rocky-node` via `authselect` (on `ubuntu-node`, inspect `common-auth` / `pam-auth-update` first). Set `deny = 3` and `unlock_time = 300` (leave `even_deny_root` commented out).
3. Fail 4 password logins as `perm_carol`, inspect `/run/faillock/` and `sudo faillock --user perm_carol`, confirm even the **correct** password fails, unlock with `--reset`, verify login succeeds again, and restore `/tmp/faillock.bak`.
4. Back up `/etc/pam.d/sshd` to `/tmp/sshd.pam.bak`. Create `/etc/ssh/lab_denied` (`0600 root:root`) listing `perm_carol`. Add `auth required pam_listfile.so item=user sense=deny file=/etc/ssh/lab_denied onerr=succeed`, confirm `perm_carol` is denied over SSH while your main user succeeds, then restore `/tmp/sshd.pam.bak` and delete `/etc/ssh/lab_denied`.

---

## Part 5 — SSSD / LDAP Client Architecture and Validation

1. Install packages if missing (`ldap-utils sssd sssd-ldap sssd-tools libnss-sss libpam-sss` on `ubuntu-node`; `openldap-clients sssd sssd-ldap sssd-tools oddjob-mkhomedir` on `rocky-node`). Inspect `/etc/ldap/ldap.conf` vs `/etc/openldap/ldap.conf` and OS CA bundle paths.
2. Create `/etc/sssd/sssd.conf` for LDAP domain `example.com` (`id_provider = ldap`, `auth_provider = ldap`, `ldap_uri = ldap://127.0.0.1`, `ldap_search_base = dc=example,dc=com`, `ldap_id_use_start_tls = true`, `cache_credentials = true`, `enumerate = false`, `fallback_homedir = /home/%u`).
3. Leave mode `0644`, test `sudo sssctl config-check` and `sudo systemctl start sssd`, and inspect `journalctl -u sssd -n 15` to observe the permission denial.
4. Fix to `root:root 0600`, re-run `sudo sssctl config-check` (exit `0`), start `sssd`, inspect `/var/lib/sss/pipes/`, `/var/lib/sss/db/`, `sudo sssctl domain-status example.com`, and `sudo sss_cache -E`.
5. Wire SSSD into NSS/PAM:
   - `rocky-node`: `sudo authselect select sssd with-mkhomedir --force` + `sudo systemctl enable --now oddjobd`; inspect `/etc/nsswitch.conf` and `/etc/pam.d/system-auth`.
   - `ubuntu-node`: inspect `/usr/share/pam-configs/{sss,mkhomedir}`, run `sudo pam-auth-update --enable sss mkhomedir`, and verify `/etc/nsswitch.conf` + `/etc/pam.d/common-session`.
6. Confirm via `man 5 sssd-ldap` what `ldap_id_use_start_tls` must be when switching to `ldaps://` (`636`).

---

## Part 6 — Shared Vault Fault-and-Fix Drill

1. Create `/srv/lab02_perms/vault` (`root:lab_devs`, `3770`). Apply access and default ACLs granting `u:perm_carol:r-x` (files `r--`), `g:lab_qa:rwx` (files `rw-`), and `o::---`.
2. As `perm_bob` (in `lab_qa`), create `/srv/lab02_perms/vault/note.txt`. Prove `perm_bob` writes and `perm_carol` reads only and cannot delete.
3. Run `sudo chmod 0600 /srv/lab02_perms/vault/note.txt`, prove both lost access via `mask::`, restore strictly using `setfacl` (not `chmod`), and confirm both checks pass again.

---

## Cleanup Checklist

```bash
sudo rm -rf /srv/lab02_perms /etc/sssd/sssd.conf
sudo cp /tmp/faillock.bak /etc/security/faillock.conf 2>/dev/null || true
sudo cp /tmp/sshd.pam.bak /etc/pam.d/sshd 2>/dev/null || true
sudo rm -f /tmp/faillock.bak /tmp/sshd.pam.bak /etc/ssh/lab_denied
for u in perm_alice perm_bob perm_carol; do sudo userdel -r "$u" 2>/dev/null || true; done
sudo groupdel lab_devs 2>/dev/null || true
sudo groupdel lab_qa 2>/dev/null || true
sudo systemctl stop sssd 2>/dev/null || true
```
*(Confirm a brand-new SSH login succeeds before closing your backup session.)*