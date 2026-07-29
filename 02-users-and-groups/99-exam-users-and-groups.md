# Exam 02: Users and Groups — Accounts, `sudo`, Profiles, Limits, ACLs, PAM, and SSSD

- Format: Live performance-based assessment (7 tasks, 100 points total)
- Time limit: 45 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10)
- Rules:
  - Take a VM snapshot and keep a backup root console or SSH session open before starting.
  - Offline only: use locally installed `man`, `help`, `/usr/share/doc/`, and OS utilities.
  - All configuration changes must persist across reboots.

---

## Pre-Exam Setup

Run this block once before starting your timer:

```bash
sudo rm -rf /var/tmp/exam02 /srv/exam02
sudo mkdir -p /var/tmp/exam02 /srv/exam02/{collab,acl_vault}
sudo chmod 0777 /var/tmp/exam02

sudo groupadd -f exam_devs
sudo groupadd -f exam_qa

sudo useradd -m -s /bin/bash -G exam_devs,exam_qa exam_olduser 2>/dev/null || true
sudo useradd -m -s /bin/bash exam_locked 2>/dev/null || true
sudo useradd -m -s /bin/bash exam_disposable 2>/dev/null || true
printf 'exam_olduser:OldPass123!\nexam_locked:LockPass123!\nexam_disposable:Disp123!\n' | sudo chpasswd

sudo passwd -l exam_locked >/dev/null
sudo mkdir -p /home/exam_locked/.ssh
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExamDummyKeyNotReal1234567890abcdef exam@host' | sudo tee /home/exam_locked/.ssh/authorized_keys >/dev/null
sudo chown -R exam_locked:exam_locked /home/exam_locked/.ssh
sudo chmod 0700 /home/exam_locked/.ssh
sudo chmod 0600 /home/exam_locked/.ssh/authorized_keys

sudo -u exam_disposable nohup sleep 900 >/dev/null 2>&1 &
echo "orphan_data" | sudo tee /var/tmp/exam02_orphan.txt >/dev/null
sudo chown exam_disposable:exam_disposable /var/tmp/exam02_orphan.txt

echo 'exam_olduser ALL=(ALL) NOPASSWD: /usr/bin/id ""' | sudo tee /etc/sudoers.d/exam_broken.conf >/dev/null
sudo chmod 0440 /etc/sudoers.d/exam_broken.conf

sudo cp /etc/environment /var/tmp/exam02/.env.bak
sudo cp /etc/security/faillock.conf /var/tmp/exam02/.faillock.bak 2>/dev/null || true
sudo cp /etc/nsswitch.conf /var/tmp/exam02/.nsswitch.bak

echo "Exam 02 setup complete. Start your 45-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — Local User Lifecycle, Skeleton Files, Aging, and System Account (15 Points)

1. Create group `exam_ops` with GID `3100`.
2. Ensure `/home/exam_dev1` receives a file `README_EXAM` containing `Managed Exam Home` from `/etc/skel`, then remove `/etc/skel/README_EXAM` immediately afterward. Create user `exam_dev1` with:
   - UID `3150`, login shell `/bin/bash`, home directory `/home/exam_dev1`
   - Supplementary groups `exam_devs` and `exam_ops`
   - Password `ExamDevPass!26`
   - Aging policy: minimum `5` days, maximum `60` days, warning `10` days, inactivity grace `14` days, account expiration date `2028-12-31`, and password change required on next login.
3. Create system account `exam_svc` with UID below `1000`, no home directory, `nologin` shell, and no password aging.

### Task 2 — Group Updates, Clean Deletion, and Orphan Audit (15 Points)

1. Add `exam_olduser` to supplementary group `exam_ops` while keeping `exam_devs`, and remove `exam_olduser` from `exam_qa`.
2. Stop all running processes owned by `exam_disposable`, then delete `exam_disposable` along with its home directory and mail spool.
3. Locate the orphaned file left behind in `/var/tmp` by `exam_disposable`, write its exact absolute path (single line) into `/var/tmp/exam02/orphan_path.txt`, and remove the orphaned file.

### Task 3 — Complete Account Lockout and `sudoers.d` Repair (15 Points)

1. Shut down every interactive login path for `exam_locked` (locked password, expired account date `1970-01-02`, `nologin` shell, and remove or empty `/home/exam_locked/.ssh/authorized_keys`).
2. Replace `/etc/sudoers.d/exam_broken.conf` with a valid drop-in at `/etc/sudoers.d/exam_privileges` (`root:root`, mode `0440`) granting:
   - `exam_olduser`: passwordless execution strictly of `/usr/bin/id` with no arguments permitted.
   - `exam_dev1`: passwordless execution of `/usr/bin/uname` (arguments allowed).
   Confirm full `sudoers` syntax validation passes.

### Task 4 — Environment Profiles and User `umask` (15 Points)

1. Set static system-wide variable `EXAM_CORP=linux_lab` in `/etc/environment`.
2. Create `/etc/profile.d/exam_env.sh` (`0644`) exporting `EXAM_TOOLS=/opt/exam_tools` and appending `/opt/exam_tools` to `PATH`.
3. Configure `exam_dev1`'s personal shell profiles so both interactive login and interactive non-login Bash sessions for `exam_dev1` default to `umask 0027` without breaking normal `.bashrc` loading.

### Task 5 — PAM Resource Limits and Service Boundary (15 Points)

1. Create `/etc/security/limits.d/95-exam.conf` enforcing these limits for `@exam_ops`:
   - `soft nofile 4096`
   - `hard nofile 8192`
   - `hard maxlogins 2`
   - `soft core 0`
2. Inspect the effective open-file limits enforced for `@exam_ops` members (note: on **Ubuntu 26.04 LTS**, `/etc/pam.d/su` often comments out `pam_limits.so`, so test via **SSH** — and if you log in interactively as `exam_dev1` and reset its forced-expired password during testing, re-run `sudo chage -d 0 exam_dev1` afterward so Task 1 stays satisfied; or verify via `exam_olduser`, which also belongs to `exam_ops`). Confirm whether `/etc/security/limits.conf` applies to `systemd` system daemons, and write `/var/tmp/exam02/limits_audit.txt` in exact `key=value` format:
   - `exam_dev1_soft_nofile=<number>`
   - `exam_dev1_hard_nofile=<number>`
   - `limits_conf_governs_systemd_daemons=<yes|no>`

### Task 6 — Special DAC Bits and POSIX ACL Inheritance (15 Points)

1. Set `/srv/exam02/collab` to owner `root`, group `exam_devs`, mode `3770`.
2. Set `/srv/exam02/acl_vault` to owner `root`, group `root`, base mode `0750`, with both access ACLs and default ACLs granting:
   - Named user `exam_dev1`: `rwx` on directory (effective `rw-` on new regular files)
   - Named group `exam_qa`: `r-x` on directory (effective `r--` on new regular files)
   - Others: no access
3. After configuring the default ACLs, create `/srv/exam02/acl_vault/seed.txt` and ensure `exam_dev1` retains effective read/write permission (not execute), `exam_qa` retains effective read-only permission, and `others` have no access.

### Task 7 — `pam_faillock` and SSSD/LDAP Client Configuration (10 Points)

1. Configure `/etc/security/faillock.conf` with `deny = 4`, `unlock_time = 600`, and `fail_interval = 900`.
2. Ensure `sssd`, `sssd-ldap`, and `sssd-tools` are installed, then create `/etc/sssd/sssd.conf` (`root:root`, mode `0600`) for domain `lab.example.com`:
   - `config_file_version = 2`, `services = nss, pam`, `domains = lab.example.com`
   - `id_provider = ldap`, `auth_provider = ldap`
   - `ldap_uri = ldap://ldap.lab.example.com`
   - `ldap_search_base = dc=lab,dc=example,dc=com`
   - `ldap_id_use_start_tls = true`, `cache_credentials = true`
   Ensure SSSD configuration validation passes.
3. Configure `/etc/nsswitch.conf` so `passwd`, `group`, and `shadow` resolve `sss` alongside `files`. (Do not break local login.)

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam02.sh
#!/usr/bin/env bash
score=0

check() {
    local pts=$1 desc=$2
    shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"
        score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

# Task 1 (15 pts)
check 3 "T1.1: Group exam_ops created with GID 3100" bash -c '
    [ "$(getent group exam_ops | cut -d: -f3)" = "3100" ]
'
check 8 "T1.2: exam_dev1 UID/shell/home/skel/groups/aging and forced reset valid" bash -c '
    entry=$(getent passwd exam_dev1)
    [ -n "$entry" ] &&
    [ "$(echo "$entry" | cut -d: -f3)" = "3150" ] &&
    [ "$(echo "$entry" | cut -d: -f6)" = "/home/exam_dev1" ] &&
    [ "$(echo "$entry" | cut -d: -f7)" = "/bin/bash" ] &&
    [ -f /home/exam_dev1/README_EXAM ] &&
    grep -qx "Managed Exam Home" /home/exam_dev1/README_EXAM &&
    [ "$(stat -c %U /home/exam_dev1/README_EXAM)" = "exam_dev1" ] &&
    [ ! -e /etc/skel/README_EXAM ] &&
    id -nG exam_dev1 | grep -qw exam_devs &&
    id -nG exam_dev1 | grep -qw exam_ops &&
    sh_line=$(sudo grep "^exam_dev1:" /etc/shadow) &&
    exp_days=$(( $(date -u -d "2028-12-31" +%s) / 86400 )) &&
    f8=$(echo "$sh_line" | cut -d: -f8) &&
    [ "$(echo "$sh_line" | cut -d: -f3)" = "0" ] &&
    [ "$(echo "$sh_line" | cut -d: -f4)" = "5" ] &&
    [ "$(echo "$sh_line" | cut -d: -f5)" = "60" ] &&
    [ "$(echo "$sh_line" | cut -d: -f6)" = "10" ] &&
    [ "$(echo "$sh_line" | cut -d: -f7)" = "14" ] &&
    { [ "$f8" -eq "$exp_days" ] || [ "$f8" -eq "$((exp_days + 1))" ]; }
'
check 4 "T1.3: exam_svc is system account (<1000), no home dir, nologin shell" bash -c '
    entry=$(getent passwd exam_svc)
    [ -n "$entry" ] &&
    uid=$(echo "$entry" | cut -d: -f3) &&
    [ "$uid" -lt 1000 ] &&
    [ ! -d "$(echo "$entry" | cut -d: -f6)" ] &&
    echo "$entry" | cut -d: -f7 | grep -qE "/nologin$"
'

# Task 2 (15 pts)
check 5 "T2.1: exam_olduser in exam_devs and exam_ops (not exam_qa)" bash -c '
    grps=$(id -nG exam_olduser)
    echo "$grps" | grep -qw exam_devs &&
    echo "$grps" | grep -qw exam_ops &&
    ! echo "$grps" | grep -qw exam_qa
'
check 5 "T2.2: exam_disposable, processes, and home cleanly deleted" bash -c '
    ! getent passwd exam_disposable &&
    [ ! -d /home/exam_disposable ] &&
    ! pgrep -u exam_disposable
'
check 5 "T2.3: orphan_path.txt accurate and orphan file removed" bash -c '
    grep -qx "/var/tmp/exam02_orphan.txt" /var/tmp/exam02/orphan_path.txt &&
    [ ! -e /var/tmp/exam02_orphan.txt ]
'

# Task 3 (15 pts)
check 7 "T3.1: exam_locked completely disabled across all login paths" bash -c '
    sh=$(sudo grep "^exam_locked:" /etc/shadow)
    exp=$(echo "$sh" | cut -d: -f8)
    echo "$sh" | cut -d: -f2 | grep -q "^!" &&
    [ -n "$exp" ] && [ "$exp" -le 5 ] &&
    getent passwd exam_locked | cut -d: -f7 | grep -qE "/nologin$" &&
    [ ! -s /home/exam_locked/.ssh/authorized_keys ]
'
check 8 "T3.2: sudoers.d repaired (no dot, 0440, visudo -c, argument lock enforced)" bash -c '
    [ ! -e /etc/sudoers.d/exam_broken.conf ] &&
    [ -f /etc/sudoers.d/exam_privileges ] &&
    [ "$(stat -c "%a %U %G" /etc/sudoers.d/exam_privileges)" = "440 root root" ] &&
    sudo visudo -c &&
    sudo -l -U exam_olduser | grep -qE "NOPASSWD:.*id" &&
    sudo -l -U exam_dev1 | grep -qE "NOPASSWD:.*uname" &&
    sudo -u exam_olduser sudo -n /usr/bin/id &&
    ! sudo -u exam_olduser sudo -n /usr/bin/id root 2>/dev/null &&
    sudo -u exam_dev1 sudo -n /usr/bin/uname -a
'

# Task 4 (15 pts)
check 5 "T4.1: /etc/environment sets EXAM_CORP=linux_lab" grep -qE '^EXAM_CORP="?linux_lab"?$' /etc/environment
check 5 "T4.2: /etc/profile.d/exam_env.sh exports EXAM_TOOLS and PATH" bash -c '
    [ -f /etc/profile.d/exam_env.sh ] &&
    [ "$(stat -c %a /etc/profile.d/exam_env.sh)" = "644" ] &&
    [ "$(sudo su - exam_olduser -c "printf \"%s\" \"\$EXAM_TOOLS\"" </dev/null)" = "/opt/exam_tools" ] &&
    sudo su - exam_olduser -c "printf \"%s\" \"\$PATH\"" </dev/null | grep -q "/opt/exam_tools"
'
check 5 "T4.3: exam_dev1 receives umask 0027 in login and non-login interactive shells" bash -c '
    [ "$(sudo su - exam_dev1 -c "umask" </dev/null)" = "0027" ] &&
    [ "$(sudo -u exam_dev1 bash -ic "umask" </dev/null 2>/dev/null)" = "0027" ]
'

# Task 5 (15 pts)
check 8 "T5.1: /etc/security/limits.d/95-exam.conf defines @exam_ops limits" bash -c '
    f=/etc/security/limits.d/95-exam.conf
    [ -f "$f" ] &&
    grep -qE "^@exam_ops\s+soft\s+nofile\s+4096" "$f" &&
    grep -qE "^@exam_ops\s+hard\s+nofile\s+8192" "$f" &&
    grep -qE "^@exam_ops\s+hard\s+maxlogins\s+2" "$f" &&
    grep -qE "^@exam_ops\s+soft\s+core\s+0" "$f"
'
check 7 "T5.2: limits_audit.txt accurate" bash -c '
    f=/var/tmp/exam02/limits_audit.txt
    grep -qx "exam_dev1_soft_nofile=4096" "$f" &&
    grep -qx "exam_dev1_hard_nofile=8192" "$f" &&
    grep -qx "limits_conf_governs_systemd_daemons=no" "$f"
'

# Task 6 (15 pts)
check 7 "T6.1: /srv/exam02/collab mode 3770 root:exam_devs inherits group" bash -c '
    [ "$(stat -c "%a %U %G" /srv/exam02/collab)" = "3770 root exam_devs" ] &&
    sudo -u exam_olduser touch /srv/exam02/collab/t_inherit.txt &&
    [ "$(stat -c %G /srv/exam02/collab/t_inherit.txt)" = "exam_devs" ] &&
    sudo rm -f /srv/exam02/collab/t_inherit.txt
'
check 8 "T6.2: /srv/exam02/acl_vault ACLs, defaults, and effective rights on seed.txt" bash -c '
    acl_dir=$(getfacl -p /srv/exam02/acl_vault)
    echo "$acl_dir" | grep -q "user:exam_dev1:rwx" &&
    echo "$acl_dir" | grep -q "group:exam_qa:r-x" &&
    echo "$acl_dir" | grep -q "default:user:exam_dev1:rwx" &&
    echo "$acl_dir" | grep -q "default:group:exam_qa:r-x" &&
    echo "$acl_dir" | grep -qx "other::---" &&
    [ -f /srv/exam02/acl_vault/seed.txt ] &&
    sudo -u exam_dev1 test -r /srv/exam02/acl_vault/seed.txt &&
    sudo -u exam_dev1 test -w /srv/exam02/acl_vault/seed.txt &&
    ! sudo -u exam_dev1 test -x /srv/exam02/acl_vault/seed.txt &&
    sudo -u nobody -g exam_qa test -r /srv/exam02/acl_vault/seed.txt &&
    ! sudo -u nobody -g exam_qa test -w /srv/exam02/acl_vault/seed.txt &&
    ! sudo -u nobody test -r /srv/exam02/acl_vault/seed.txt
'

# Task 7 (10 pts)
check 4 "T7.1: /etc/security/faillock.conf sets deny=4, unlock_time=600, fail_interval=900" bash -c '
    f=/etc/security/faillock.conf
    grep -qE "^\s*deny\s*=\s*4\b" "$f" &&
    grep -qE "^\s*unlock_time\s*=\s*600\b" "$f" &&
    grep -qE "^\s*fail_interval\s*=\s*900\b" "$f"
'
check 6 "T7.2: /etc/sssd/sssd.conf (0600 root:root) valid and sss wired in nsswitch.conf" bash -c '
    [ "$(stat -c "%a %U %G" /etc/sssd/sssd.conf)" = "600 root root" ] &&
    sudo sssctl config-check &&
    grep -qE "^passwd:.*\bsss\b" /etc/nsswitch.conf &&
    grep -qE "^group:.*\bsss\b" /etc/nsswitch.conf &&
    grep -qE "^shadow:.*\bsss\b" /etc/nsswitch.conf
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam02.sh
sudo /var/tmp/verify_exam02.sh
```

---

## Cleanup

```bash
sudo userdel -r exam_dev1 2>/dev/null || true
sudo userdel -r exam_olduser 2>/dev/null || true
sudo userdel -r exam_locked 2>/dev/null || true
sudo userdel exam_svc 2>/dev/null || true
sudo groupdel exam_ops 2>/dev/null || true
sudo groupdel exam_devs 2>/dev/null || true
sudo groupdel exam_qa 2>/dev/null || true

sudo rm -rf /srv/exam02 /etc/sudoers.d/exam_* /etc/profile.d/exam_env.sh /etc/security/limits.d/95-exam.conf /etc/sssd/sssd.conf
sudo cp /var/tmp/exam02/.env.bak /etc/environment 2>/dev/null || true
sudo cp /var/tmp/exam02/.faillock.bak /etc/security/faillock.conf 2>/dev/null || true
sudo cp /var/tmp/exam02/.nsswitch.bak /etc/nsswitch.conf 2>/dev/null || true
sudo rm -rf /var/tmp/exam02 /var/tmp/verify_exam02.sh
sudo visudo -c
```