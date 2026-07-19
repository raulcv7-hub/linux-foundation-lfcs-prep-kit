# Lab: Local Users, Groups, `sudo`, Environment Profiles, and Resource Limits

Take a VM snapshot before starting (you will edit `/etc/sudoers.d/`, `/etc/skel/`, `/etc/environment`, `/etc/profile.d/`, and `/etc/security/limits.d/`). Keep a second root console or SSH session open during Parts 3 and 4.

---

## Part 1 — Identity Model, Process Credentials, and Account Databases

1. On both `ubuntu-node` (Ubuntu 26.04 LTS) and `rocky-node` (Rocky / AlmaLinux 10), inspect `root`, your user, and `nobody` using `getent passwd` and `getent group`. Check `nobody`'s group name (`nogroup` vs `nobody`), `UID_MIN`, `SYS_UID_MIN`, `HOME_MODE`, and `UMASK` in `/etc/login.defs`, plus `/etc/subuid` and `/etc/subgid`.
2. Inspect `grep -E '^(Uid|Gid|Groups):' /proc/self/status` and `/proc/self/status` of a running `sudo`/`passwd` wait (for example `passwd` waiting at a prompt from another pane) to observe `ruid != euid` (`euid=0`).
3. Inspect permissions and owners on `/etc/passwd`, `/etc/shadow`, `/etc/group`, and `/etc/gshadow` on both VMs, and inspect `grep -E '^(passwd|group|shadow):' /etc/nsswitch.conf`.
4. As `root`, verify your user's hash prefix in `/etc/shadow` is `$y$` (`yescrypt`) on both VMs. Check your primary group line in `/etc/group` verifying your username is absent from field 4.
5. Run `sudo pwck -r` and `sudo grpck -r` (read-only) and list `/etc/*-` backup snapshots.

---

## Part 2 — User and Group Lifecycle

1. Check `sudo useradd -D` on both VMs, then create `bare_lab` with bare `sudo useradd bare_lab`. Compare home creation, octal home mode (`0750` vs `0700`), and shell (`/bin/sh` vs `/bin/bash`), then remove `bare_lab` cleanly (`-r` if home exists).
2. Create group `devteam` (`GID 2500`), system group `appgrp` (`-r`), and temporary `/etc/skel/WELCOME.txt` (`Managed account`). Create:
   - `alice_lab`: `UID 1550`, home `/home/staff/alice_lab`, shell `/bin/bash`, supplementary group `devteam`, expiry `2028-12-31`, inactivity grace `14`.
   - `svc_lab`: system account (`UID < 1000`), no home directory, `nologin` shell, primary group `appgrp`.
   Confirm `/home/staff/alice_lab/WELCOME.txt` is owned by `alice_lab`, then delete `/etc/skel/WELCOME.txt`.
3. Create group `ops_lab`. Add `alice_lab` with `-aG`, verify `id alice_lab` shows both `devteam` and `ops_lab`, run `sudo usermod -G ops_lab alice_lab` (missing `-a`), verify `devteam` vanished, then re-add `devteam`.
4. Rename `alice_lab` -> `alice_renamed` and move home -> `/home/alice_renamed`. Create `/tmp/alice_orphan.txt` owned by `alice_renamed`, start `sudo -u alice_renamed sleep 300 &`, observe `userdel -r` refusing while active, terminate cleanly, delete `alice_renamed` (`-r`), locate `/tmp/alice_orphan.txt` via `find /tmp -nouser`, and delete it.
5. Create `bob_lab` (`-m -s /bin/bash`). Set password via `chpasswd`, inspect `sudo passwd -S bob_lab`, apply `chage -m 7 -M 90 -W 14 -I 21 -d 0 bob_lab`, re-run `chpasswd` **again**, verify `lastchg=0` was overwritten via `sudo chage -l bob_lab`, then re-run `chage -d 0 bob_lab` last.
6. Set `bob_lab` expiry to `1970-01-02`, test `su - bob_lab` from non-root (denied), then clear expiry (`-e -1`).
7. Create `collab_lab`, add your normal user to it, verify `id` and `grep ^Groups: /proc/self/status` do **not** show it yet, run `newgrp collab_lab`, confirm `Gid:`/`Groups:` updated immediately in the nested shell, then `exit`. Confirm `groupdel appgrp` refuses while `svc_lab` uses it as primary group, and remove `bob_lab` from any supplementary group via `gpasswd -d`.

---

## Part 3 — Root Access, Account Locking, `rbash`, and `sudo` / `sudo-rs`

1. Compare `pwd`, `$HOME`, `$PATH`, and `shopt -q login_shell` across `su bob_lab` vs `su - bob_lab` and `sudo -s` vs `sudo -i`.
2. Create `keytest` (`-m -s /bin/bash`), authorize an Ed25519 SSH key for `keytest@127.0.0.1`, run `sudo passwd -l keytest`, and prove SSH key login **still works** while password auth fails. Lock fully (`usermod -L -e 1 -s /usr/sbin/nologin` and clear `authorized_keys`) and verify SSH key login is blocked.
3. Briefly place `"Maintenance"` in `/etc/nologin` (confirm non-root login is rejected while `root` works), then immediately delete `/etc/nologin`.
4. Provision `restricted_lab` (`/bin/rbash`, symlink `/bin/bash` if missing) with `root:root 0755` `~/bin` and `.bash_profile` setting `PATH=$HOME/bin` and symlinking only `ls` and `uptime`. Confirm `ls`/`uptime` work while `cd /etc`, `/usr/bin/id`, `PATH=/usr/bin`, and `echo x > a.txt` fail.
5. Inspect `/etc/sudoers` (`@includedir /etc/sudoers.d`, `%sudo` vs `%wheel`). On `ubuntu-node`, confirm `sudo --version` reports `sudo-rs` and verify `/usr/bin/sudo.ws` exists.
6. Create `/etc/sudoers.d/bob_lab.conf` (`0440`) granting `bob_lab` `NOPASSWD: /usr/bin/id ""`. Confirm `sudo -l -U bob_lab` silently ignores it due to the dot. Rename to `/etc/sudoers.d/bob_lab`, run `sudo visudo -c`, confirm `sudo -u bob_lab sudo -n /usr/bin/id` succeeds while `sudo -u bob_lab sudo -n /usr/bin/id root` fails.
7. Add `/etc/sudoers.d/zzz_override` requiring a password for `bob_lab` to prove last-match-wins via `sudo -l -U bob_lab`, then delete `zzz_override`.
8. **Verify `sudo-rs` quirks (`ubuntu-node`):** test three scratch rules with `sudo visudo -c -f /tmp/test_sudors` (delete `/tmp/test_sudors` afterward):
   - `Defaults requiretty` (confirm rejection: unknown setting).
   - `bob_lab ALL=(root) /bin/rm *.txt` (confirm rejection: wildcard not at end of line) vs `bob_lab ALL=(root) /usr/bin/echo hello *` (accepted).
   - `bob_lab ALL=(root) /usr/bin/echo item[0-9]` (confirm `visudo -c` accepts it silently — note `sudo-rs` matches `[0-9]` literally!).
   Also test `sudo -l` with `sudoedit /tmp/sudoedit_demo` rule (verify `SUDO_EDITOR` edits safely without root shell escape).
9. Export `LAB_SECRET=abc` and confirm `sudo printenv LAB_SECRET` returns empty (`env_reset`). Verify `sudo -k` drops cached credentials.

---

## Part 4 — Environment Profiles and `umask`

1. Temporarily append `TEST_STATIC="ok"` and `TEST_BAD="$PATH:/opt/fake"` to `/etc/environment`, open `su - bob_lab`, and verify `TEST_BAD` contains literal `$PATH:/opt/fake`. Remove both test lines immediately.
2. Add `if [ "$USER" = "bob_lab" ]; then echo "LOADED:$0:<name>"; fi` markers inside `/etc/profile.d/99-lab-trace.sh` (`0644`), `~bob_lab/.profile`, `~bob_lab/.bashrc`, and `~bob_lab/.bash_logout`. Trace load order for `su - bob_lab`, nested `bash`, non-interactive `ssh bob_lab@127.0.0.1 'echo hi'`, and exiting the login shell. On `ubuntu-node`, add an empty `~bob_lab/.bash_profile` confirming `.profile`/`.bashrc` stop loading. Remove all markers afterward.
3. Verify creation modes for files and directories under `umask 0022`, `0002`, and `0027`, correlating against `/etc/login.defs`.

---

## Part 5 — Resource Limits (`ulimit` and `pam_limits`)

1. Inspect `ulimit -a`, `ulimit -Ha`, `/proc/$$/limits`, and `sysctl fs.nr_open`. Lower soft `nofile` to `512`, verify raising past hard fails, then inside a nested `bash` lower hard `nofile` to `1024` and confirm unprivileged raising fails.
2. Inspect `/etc/security/limits.d/20-nproc.conf` on `rocky-node`. Create `/etc/security/limits.d/90-lab.conf`:
   - `bob_lab soft nofile 2048`
   - `bob_lab hard nofile 4096`
   - `bob_lab hard maxlogins 2`
   - `@devteam - memlock 65536`
3. Compare `/etc/pam.d/su` across `ubuntu-node` and `rocky-node` (`grep pam_limits /etc/pam.d/su /etc/pam.d/sshd`). Test `bob_lab`'s limits first via `su - bob_lab` and then via **SSH (`ssh bob_lab@127.0.0.1 'ulimit -Sn; ulimit -Hn'`)**, confirming SSH reliably enforces `2048`/`4096` even when Ubuntu `su` ignores `pam_limits`. Open two concurrent SSH sessions for `bob_lab` and verify a third is rejected by `maxlogins 2`.
4. Check `Max open files` in `/proc/<PID>/limits` of an active `systemd` service (`sshd` or `chrony`/`chronyd`). Briefly add `* - nofile 12345` in `/etc/security/limits.d/99-test.conf`, restart the daemon, confirm `/proc/<PID>/limits` stayed unchanged, and remove `99-test.conf`.

---

## Part 6 — Integrated Onboarding Drill

Provision `contractor1` (`-m -s /bin/bash`, max age `30`, warn `7`, expiry `+60 days`, forced reset on next login), grant passwordless `sudo` strictly for `/usr/bin/systemctl status ssh` (`ubuntu-node`) or `sshd` (`rocky-node`) with `""`, enforce PAM limits `soft nproc 50`, `hard nproc 100`, `core 0`, and export `ORG_ENV=staging` in `/etc/profile.d/`. Verify with `id`, `chage -l`, `sudo -l -U contractor1`, and a fresh login before cleaning up.

---

## Cleanup Checklist

```bash
for u in bare_lab bob_lab keytest restricted_lab svc_lab contractor1; do
    sudo loginctl terminate-user "$u" 2>/dev/null || true
    sudo userdel -r "$u" 2>/dev/null || sudo userdel "$u" 2>/dev/null || true
done
for g in devteam appgrp ops_lab collab_lab; do sudo groupdel "$g" 2>/dev/null || true; done
sudo rm -f /etc/sudoers.d/bob_lab /etc/sudoers.d/zzz_override /etc/sudoers.d/contractor1 /etc/security/limits.d/90-lab.conf /etc/security/limits.d/99-test.conf /etc/profile.d/99-lab-trace.sh /etc/nologin /tmp/test_sudors /tmp/sudoedit_demo
sudo rm -rf /home/staff
sudo visudo -c
```