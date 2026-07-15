# Local Users, Groups, `sudo`, Environment Profiles, and Resource Limits

## 1. Kernel Identity Model, Process Credentials, and NSS

The Linux kernel has no concept of usernames or group names. Every inode on disk stores a numeric owner UID and GID, and every running process carries numeric credential fields inside its kernel task structure (`struct cred`). Human-readable names exist purely in user space, translated by the C library (`glibc`).

### 1.1 Under the Hood: Real, Effective, Saved, and Filesystem IDs

Inspecting `/proc/<PID>/status` reveals four columns on both the `Uid:` and `Gid:` lines (plus `Groups:` for supplementary GIDs):

```text
Uid:    1000    0       0       0
        ruid    euid    suid    fsuid
```

1. **Real UID (`ruid`):** identifies *who actually started* the process (for example user `1000`). Used for signals, accounting, and auditing.
2. **Effective UID (`euid`):** the UID the kernel checks for **nearly every permission decision** (reading `/etc/shadow`, binding privileged ports, modifying system files). When you run `/usr/bin/passwd`, its `SUID` bit sets `euid=0` while leaving `ruid=1000`, so `passwd` can write `/etc/shadow` *and* still know it should update user `1000`'s password rather than `root`'s.
3. **Saved Set-UID (`suid`):** preserves the privileged `euid` so a daemon can temporarily drop to an unprivileged user and switch back if necessary.
4. **Filesystem UID (`fsuid`):** tracks `euid` automatically unless explicitly split (used historically by `nfsd` to enforce file ownership without losing signal privileges).

*(Group IDs mirror the same four slots plus a sorted list of supplementary GIDs inherited across `fork()`/`execve()` — which is why adding yourself to a group never updates an already-open terminal.)*

### 1.2 Under the Hood: Name Service Switch (NSS) and `dlopen(3)`

When `ls -l`, `id`, or `sshd` needs to translate `1001` into `alice` (or look up `alice`'s home directory), it calls glibc functions such as `getpwnam(3)` or `getpwuid(3)`. Those functions read **`/etc/nsswitch.conf`**:

```text
passwd: files sss
group:  files sss
shadow: files sss
```

Behind the scenes, glibc calls `dlopen(3)` to load shared libraries named `libnss_<service>.so.2` (`libnss_files.so.2` reads `/etc/passwd`, `libnss_sss.so.2` talks to SSSD over a Unix socket). For each source, NSS tracks four statuses (`SUCCESS`, `NOTFOUND`, `UNAVAIL`, `TRYAGAIN`) and optional bracket actions such as `[NOTFOUND=return]` (stop immediately rather than querying slower remote backends) or `[UNAVAIL=continue]`.

Always query accounts using **`getent`** rather than grepping `/etc/passwd` so lookups respect NSS order and include LDAP/SSSD accounts:

```bash
getent passwd alice
getent group wheel
```

### 1.3 UID/GID Ranges and Subordinate IDs

| Range / File | Purpose | Key behavior |
| :--- | :--- | :--- |
| `0` (`root`) | Superuser | Kernel bypasses standard DAC checks strictly on numeric `euid == 0`, not the name `root` |
| `1–999` | System service accounts | Allocated downward from `999` via `useradd -r` (`SYS_UID_MIN`/`SYS_UID_MAX` in `/etc/login.defs`) |
| `1000–60000` | Human accounts | Controlled by `UID_MIN`/`UID_MAX` and `GID_MIN`/`GID_MAX` in `/etc/login.defs` |
| `65534` (`nobody`) | Unprivileged fallback | Group is `nogroup` on Ubuntu vs `nobody` on Rocky/AlmaLinux 10 |
| `/etc/subuid`, `/etc/subgid` | Subordinate ID ranges | 65,536-ID blocks allocated automatically per user for rootless container user namespaces |

### 1.4 Anatomy of the Four Identity Databases

#### `/etc/passwd` (`0644 root:root` — world-readable)
World-readable so unprivileged tools (`ls -l`, `ps`) can resolve numeric IDs into names. Seven colon-separated fields:

```text
alice:x:1001:1001:Alice Admin,,,:/home/alice:/bin/bash
  1   2  3    4        5            6          7
```

1. Username (unique, case-sensitive).
2. Password placeholder (`x` delegates hash storage to `/etc/shadow`; empty allows passwordless logins if PAM permits `nullok`).
3. Numeric UID.
4. Numeric **primary** GID.
5. GECOS metadata (full name, room, phone, comma-separated).
6. Home directory path.
7. Login shell (`/bin/bash`, `/usr/sbin/nologin`, `/bin/false`).

#### `/etc/shadow` (`0640 root:shadow` on Ubuntu | `0000 root:root` on Rocky/AlmaLinux 10)
Isolates password hashes and aging policy from ordinary users across nine colon-separated fields:

```text
alice:$y$j9T$salt...$hash...:20400:0:99999:7:30:20800:
  1            2               3   4   5   6 7   8   9
```

1. Username (matches field 1 of `/etc/passwd`).
2. Password hash or lock marker:
   - **`$y$` (`yescrypt`):** default password KDF on **both** Ubuntu 26.04 LTS and Rocky/AlmaLinux 10. Unlike older SHA-512 (`$6$`, cheap to brute-force in parallel on GPUs), `yescrypt` is **memory-hard**, requiring significant RAM per guess and resisting GPU/ASIC cracking. *(Rocky/AlmaLinux 9 defaulted to `$6$`; `$1$` MD5 and `$2a$`/`$5$` legacy hashes should not be used for new accounts.)*
   - `*` or `!`: unusable/disabled password (note: **SSH public-key logins still succeed** unless blocked separately).
   - `!!`: RHEL-family marker for a freshly created account with no password set yet.
   - `!<hash>`: password temporarily locked via `usermod -L` or `passwd -l`, preserving the original hash so `-U`/`-u` restores it.
   - *(empty)*: passwordless login allowed if PAM permits `nullok`.
3. `lastchg`: days since Unix epoch (`1970-01-01`). Special value **`0`** forces a password reset on next login.
4. `min`: minimum days required between password changes.
5. `max`: maximum days before password expires (`99999` disables practical expiration).
6. `warn`: days before `max` to display an expiration warning.
7. `inactive`: grace days *after* `max` expires before the account locks completely.
8. `expire`: absolute account expiration date in days since `1970-01-01` (blocks **all** login methods, including SSH keys).
9. Reserved unused field.

#### `/etc/group` and `/etc/gshadow`
```text
developers:x:1005:alice,bob
developers:!::alice,bob
```

A user's **primary** group is recorded strictly in field 4 of `/etc/passwd`; field 4 of `/etc/group` lists **supplementary members only**. Grepping `/etc/group` misses accounts whose primary GID matches that group — always inspect with `id` or `getent`. `/etc/gshadow` holds optional group password (`!`), group administrators (field 3, allowed to run `gpasswd -a/-d` without root), and members (field 4).

### 1.5 Safe Manual Editing and Integrity Checks

Never edit identity files directly in `vim` — concurrent `useradd` or `passwd` writes can race and corrupt them. Use advisory-locked wrappers (which lock `/etc/.pwd.lock`) and integrity auditors:

```bash
sudo vipw && sudo vipw -s       # Safely lock & edit /etc/passwd and /etc/shadow
sudo vigr && sudo vigr -s       # Safely lock & edit /etc/group and /etc/gshadow
sudo pwck                       # Audit passwd/shadow consistency, duplicate UIDs, missing homes
sudo grpck                      # Audit group/gshadow consistency
```

`shadow-utils` maintains single-step backups at `/etc/passwd-`, `/etc/shadow-`, `/etc/group-`, and `/etc/gshadow-`.

---

## 2. User and Group Lifecycle Management

### 2.1 `useradd` vs. `adduser` Across Distributions

| Tool | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| `useradd` | Low-level binary; bare `useradd bob` skips home creation and assigns `/bin/sh` unless overridden | Low-level binary; `CREATE_HOME yes` builds `/home/bob` and assigns `/bin/bash` |
| `adduser` | Interactive Perl wrapper (`/etc/adduser.conf`) | Symlink to `useradd` (rejects Debian flags such as `--disabled-password`) |

Always invoke `useradd` with explicit `-m -s /bin/bash` so behavior matches identically across every Linux distribution.

Important defaults (`/etc/login.defs` and `sudo useradd -D`):

- `HOME_MODE`: `0750` (`drwxr-x---`) on Ubuntu vs `0700` (`drwx------`) on Rocky/AlmaLinux 10.
- `SHELL` in `/etc/default/useradd`: `/bin/sh` on Ubuntu vs `/bin/bash` on Rocky/AlmaLinux 10.
- Run `sudo useradd -D` with `sudo` to inspect active persistent defaults. Changes via `sudo useradd -D -s /bin/bash -b /home -f 30` affect only *future* accounts.

```bash
# Cross-distro human account (admin group: 'sudo' on Ubuntu, 'wheel' on Rocky/AlmaLinux)
sudo useradd -m -s /bin/bash -c "Alice Admin" -G sudo alice

# Full custom attributes (UID, primary group, extra groups, alt home, skel, expiry, grace)
sudo useradd -m -u 1500 -g devs -G ops,docker -s /bin/bash \
  -d /home/contractors/bob -k /etc/skel -e 2028-01-31 -f 14 bob

# System service account (UID < 1000, no home dir, no password aging, non-interactive shell)
sudo useradd -r -s /usr/sbin/nologin -c "App Service" appuser
```

Key flags: `-m`/`-M` force or suppress home creation; `-N`/`-U` override `USERGROUPS_ENAB yes` (which creates a private primary group sharing username and UID); `-r` pulls from system range and disables aging.

When `-m` runs, `useradd` copies everything (including dotfiles) from `/etc/skel` (or `-k <dir>`) and `chown`s the result to the new user. Ubuntu ships `.profile`, `.bashrc`, and `.bash_logout`; Rocky/AlmaLinux ships `.bash_profile`, `.bashrc`, and `.bash_logout`.

### 2.2 Modifying and Deleting Accounts

The most destructive `usermod` typo is forgetting `-a`:

```bash
sudo usermod -aG docker alice    # Appends docker, preserving existing supplementary groups
sudo usermod -G docker alice     # REPLACES all supplementary groups with docker only!
```

Other frequent updates:

- `sudo usermod -g developers alice`: change primary group.
- `sudo usermod -s /bin/zsh alice` (or `chsh -s /bin/zsh alice`; unprivileged `chsh` accepts only shells listed inside `/etc/shells`).
- `sudo usermod -d /srv/home/alice -m alice`: relocate home path and move contents.
- `sudo usermod -l alice2 alice`: rename account (does not rename home directory or private group).
- `sudo usermod -u 2050 alice`: change numeric UID (re-owns files inside `$HOME` only; files outside `$HOME` keep the old numeric UID until fixed manually!).

Clean deletion:

```bash
sudo loginctl terminate-user alice           # End active sessions before deletion
sudo userdel -r alice                        # Deletes account, empty private group, home, mail spool
find / -xdev \( -nouser -o -nogroup \) -ls   # Audit orphaned files outside $HOME
```

Avoid `userdel -f` on active accounts, and remember `deluser` is Debian/Ubuntu-only.

### 2.3 Passwords and Aging Policies (`chpasswd`, `passwd`, `chage`)

- Interactive change: `sudo passwd alice` (`root` bypasses complexity rules).
- Non-interactive portable standard:
  ```bash
  printf '%s:%s\n' 'alice' 'Str0ngPass!' | sudo chpasswd
  ```
  *(Both Ubuntu 26.04 LTS `shadow 4.17.4` and Rocky/AlmaLinux 9–10 also accept `passwd --stdin`, while Ubuntu 24.04 LTS `shadow 4.13` rejects it. Prefer `chpasswd` everywhere.)*
- Status snapshot: `sudo passwd -S alice` (`P` usable, `L` locked, `NP` no password; EL9 prints `PS`/`LK`/`NP`).
- Aging controls:
  ```bash
  sudo chage -l alice
  sudo chage -m 7 -M 90 -W 14 -I 30 alice     # Min 7d, Max 90d, Warn 14d, Inactive grace 30d
  sudo chage -d 0 alice                       # Force reset at next login (shadow field 3 = 0)
  sudo chage -E 2028-06-30 alice              # Absolute account expiration (-E -1 clears)
  ```
- **Order trap:** `passwd` and `chpasswd` overwrite `lastchg` with today's day count. Always execute `chage -d 0` (or `passwd -e`) **after** setting the password, never before.
- Password expiry (`max` within `inactive` grace) allows one login with the old password to pick a new one. Account expiry (`expire`) or elapsed `inactive` grace shuts down **every** authentication path, including SSH keys.

### 2.4 Groups and Immediate Session Switching (`newgrp`)

```bash
sudo groupadd -g 2000 developers            # -r creates system group (< 1000)
sudo groupmod -n engineers developers       # Rename (-g 2050 changes GID; old files retain old GID)
sudo gpasswd -a alice developers            # Add member
sudo gpasswd -d alice developers            # Remove member (portable; replaces Ubuntu-only deluser)
sudo gpasswd -M alice,bob developers        # Replace entire member list
sudo gpasswd -A alice developers            # Delegate group admin
sudo groupdel engineers                     # Fails if still any user's primary GID in /etc/passwd
```

Because kernel supplementary groups load into `struct cred` at login time, `usermod -aG docker alice` has zero effect on `alice`'s already-open terminal. Open a fresh login session, or run `newgrp docker` to spawn a nested shell whose effective GID (`egid`) immediately switches to `docker` (new files inherit group `docker`).

---

## 3. Root Access, Account Locking, Restricted Shells, and `sudo` / `sudo-rs`

### 3.1 `su` vs. `sudo`

| Command | Credential asked | Resulting environment |
| :--- | :--- | :--- |
| `su alice` | Target (`alice`) password | Non-login shell; preserves caller's cwd and often omits `/sbin` & `/usr/sbin` |
| `su - alice` | Target (`alice`) password | Full login shell; clears env, sets `$HOME`/`$PATH`, sources login profiles |
| `sudo -i` | Caller's password | Full `root` login shell (cwd `/root`) |
| `sudo -s` | Caller's password | Non-login `root` shell preserving cwd |
| `sudo -u bob cmd` | Caller's password | Runs single command as `bob` |

### 3.2 Complete Account Locking vs. Password Lock

`sudo passwd -l alice` and `sudo usermod -L alice` only insert `!` into `/etc/shadow` field 2. SSH public-key logins, `cron`, and `sudo -u alice` continue working.

To shut down every interactive login vector:

```bash
sudo usermod -L -e 1 -s /usr/sbin/nologin alice
# Also remove or empty ~alice/.ssh/authorized_keys
```

Shell distinctions:

- `/usr/sbin/nologin` (`/sbin/nologin` symlink): prints `This account is currently not available` (customizable via `/etc/nologin.txt`) and exits. Root can still test with `su -s /bin/bash svc_user`.
- `/bin/false`: exits `1` silently. (Never add `nologin` or `false` to `/etc/shells`.)
- `/etc/nologin` (or `/run/nologin`): denies all non-root logins host-wide while displaying its text.

Restricted shell (`rbash` / `bash -r`): blocks `cd`, `/` in command names, modifying `PATH`/`SHELL`/`ENV`, and `>`/`>>` redirects. Keep `~user/.bash_profile` and `~user/bin` owned by `root:root` (`0755`), and **never** symlink subshell-capable tools (`vim`, `less`, `more`, `man`, `awk`, `find`, `python3`) into `~/bin` or users trivially escape restriction.

### 3.3 `sudo`, `sudoers.d`, Security Internals, and Ubuntu 26.04's `sudo-rs`

Default admin groups: `%sudo ALL=(ALL:ALL) ALL` on Ubuntu vs `%wheel ALL=(ALL) ALL` on Rocky/AlmaLinux 10.

Always edit via `sudo visudo` or `sudo visudo -f /etc/sudoers.d/<name>` (acquires file lock and validates syntax before replacing) and audit with `sudo visudo -c`.

Drop-in rules:

- Modern `/etc/sudoers` ends with `@includedir /etc/sudoers.d` (replacing legacy `#includedir`, where `#` was not a comment).
- Any filename inside `/etc/sudoers.d/` containing a dot **`.`** (such as `alice.conf`) or ending in `~` is **silently ignored**. Name drop-ins without dots (`01_ops`, `alice`).
- Mode must be `0440` (or `0400`), owned by `root:root`.

Rule grammar and precedence:

```text
User_Alias  NETADMINS = alice, bob, %netops
Cmnd_Alias  NETCMDS   = /usr/sbin/ip, /usr/bin/nmcli, /usr/sbin/ss
NETADMINS   ALL = (root) NETCMDS

alice       ALL = (root:root) NOPASSWD: /usr/bin/systemctl restart nginx ""
%ops        ALL = (ALL:ALL)   NOEXEC:   /usr/bin/less /var/log/syslog
```

- `""` forbids any extra arguments (`/usr/bin/id ""` allows `sudo id` and rejects `sudo id root`).
- `NOEXEC:` prevents child `execve()` shell escapes inside pagers/editors (implemented via a `LD_PRELOAD` wrapper library returning `EACCES` on `execve()` — note statically linked binaries bypass `LD_PRELOAD`-based `NOEXEC:`).
- **Last-match-wins precedence:** `sudoers` evaluates top to bottom (including `@includedir /etc/sudoers.d` alphabetically at the bottom) and applies the **last** matching entry. Putting `alice ALL=(ALL) NOPASSWD: ALL` above `%sudo` loses to `%sudo` and still prompts for a password.
- **Security hygiene:** `Defaults env_reset` scrubs dangerous variables (`LD_PRELOAD`, `LD_LIBRARY_PATH`, `PYTHONPATH`, `BASH_ENV`, `IFS`) so a user cannot hijack a privileged binary's dynamic loader or shell startup. Use `sudoedit /etc/foo` (`sudo -e`) instead of granting `sudo vim` — `sudoedit` copies the target to a temp file, runs your editor as *your unprivileged UID*, and copies the result back as `root`, preventing root shell escapes entirely.
- Common `Defaults`: `secure_path=...`, `env_keep += "HTTP_PROXY"`, `timestamp_timeout=5` (`0` prompts every call), `use_pty`.
- Audits: `sudo -l` (self), `sudo -l -U alice` (inspect another account as `root`), `sudo -k` (invalidate cached credential timestamp immediately).

**Ubuntu 26.04 LTS `sudo-rs` exact differences:** Ubuntu 26.04 LTS replaces classic C `sudo` with Rust-based `sudo-rs` (`v0.2.13` with distro patches). Standard `sudoers` syntax, `@includedir`, `NOPASSWD:`, `NOEXEC:`, aliases, `env_keep`, and `visudo` work normally, with these verified differences:

- Reads `/etc/sudoers-rs` if present, otherwise `/etc/sudoers`.
- **Wildcard `*` restriction:** `*` inside command arguments is allowed **only as the final trailing token** (for example `/usr/bin/echo hello *` works, while `/bin/rm *.txt` is rejected).
- **Character-class trap (`[0-9]`, `[abc]`):** `sudo-rs` does **not** raise a syntax error for bracket patterns inside command arguments — it accepts them silently and compares them **literally** as characters!
- Rejects `Defaults requiretty` (`unknown setting: 'requiretty'`).
- Shows asterisks (`*`) by default when typing passwords (`pwfeedback` behavior).
- Does **not** support `logfile=` (logs strictly through syslog/journald), `sudo -E`, disabling `env_reset`, mail alerts, or LDAP-backed sudoers rules.
- Classic C `sudo` remains installed alongside at `/usr/bin/sudo.ws` if a specialized feature is ever needed.

---

## 4. Shell Environment Profiles and `umask`

### 4.1 Static PAM Environment Files (Not Shell Scripts)

Before any shell spawns, `pam_env.so` reads static `KEY=VALUE` files:

- `/etc/environment`: accepts strictly literal `KEY=VALUE` pairs. It never runs Bash — writing `PATH="$PATH:/opt"` inserts literal `$PATH` text!
- `/etc/security/pam_env.conf`: supports `VAR DEFAULT=val OVERRIDE=val`.
- System locale: `/etc/default/locale` (Ubuntu) vs `/etc/locale.conf` (Rocky/AlmaLinux 10), managed via `localectl set-locale LANG=en_US.UTF-8`.

### 4.2 Exact Startup File Load Order

Test shell type via `shopt -q login_shell` (login vs non-login) and `[[ $- == *i* ]]` (interactive vs non-interactive). Non-interactive shells (`cron`, `./script.sh`, `ssh host 'cmd'`) skip all profile and rc files below.

```text
Interactive Login Shell (SSH, TTY login, su -, sudo -i, bash --login)
  ├─ 1. /etc/profile  -> sources /etc/profile.d/*.sh
  │     ├─ Rocky/AlmaLinux 10: also sources /etc/bashrc
  │     └─ Ubuntu 26.04 LTS:   sources /etc/bash.bashrc if interactive
  └─ 2. First user file found (STOPS after the first hit!):
        ~/.bash_profile  ->  ~/.bash_login  ->  ~/.profile
          ├─ Rocky/AlmaLinux 10 default: ~/.bash_profile sources ~/.bashrc -> /etc/bashrc
          └─ Ubuntu 26.04 LTS default:   ~/.profile sources ~/.bashrc
             (Trap: creating ~/.bash_profile on Ubuntu without sourcing ~/.bashrc skips ~/.profile!)
```

Interactive non-login shell (GUI terminal tab, `tmux` pane, bare `bash`, `su` without `-`):

- Ubuntu 26.04 LTS: `/etc/bash.bashrc` -> `~/.bashrc`.
- Rocky/AlmaLinux 10: `~/.bashrc` -> `/etc/bashrc` (which also sources `/etc/profile.d/*.sh`).

`~/.bash_logout` runs on clean exit of an interactive login shell. Place host-wide settings in `/etc/profile.d/<name>.sh` (`0644`, no `+x` needed) rather than editing `/etc/profile`. Graphical sessions and `systemd --user` daemons bypass Bash profiles; place variables for them in `~/.config/environment.d/*.conf`.

### 4.3 `umask` Derivation

`umask` masks out bits from the kernel's base creation mode (`0666` for regular files, `0777` for directories):

- `0022` -> files `0644`, dirs `0755`.
- `0002` -> files `0664`, dirs `0775` (pairs with `SGID` shared team dirs).
- `0027` / `0077` -> restricts others (and group under `077`).

Source of default `umask`: `pam_umask.so` reads `UMASK` from `/etc/login.defs` (`022`). When `USERGROUPS_ENAB yes` is set and a user's private primary group shares their username and UID, `pam_umask` automatically relaxes `022` to `002`. `systemd` services ignore `/etc/login.defs` and `/etc/bashrc`, defaulting to `UMask=0022` unless overridden inside the unit.

---

## 5. User Resource Limits (`ulimit` and `pam_limits`)

### 5.1 Under the Hood: Kernel `RLIMIT_*` Bounds

Every process tracks an array of `struct rlimit` entries inside `task_struct->signal->rlim`, enforcing two bounds per resource:

- **Soft limit (`-S`):** actively enforced ceiling. Unprivileged processes can adjust it anywhere within `[0, hard]`.
- **Hard limit (`-H`):** ceiling for the soft limit. Unprivileged processes can lower it irreversibly within that session; raising it requires `CAP_SYS_RESOURCE` (`root`).

Child processes inherit `RLIMIT_*` across `fork()`/`execve()`. The global kernel cap on `RLIMIT_NOFILE` is `/proc/sys/fs/nr_open` (raising `nofile` above `fs.nr_open` fails).

```bash
ulimit -a                 # Active soft limits (-Ha for hard limits)
ulimit -S -n 4096         # Raise soft nofile up to <= hard limit
cat /proc/<PID>/limits    # Authoritative effective limits for ANY running process
```

Persistent login limits reside in `/etc/security/limits.conf` and `/etc/security/limits.d/*.conf` (alphabetical order; last matching entry wins):

```text
# <domain>     <type>  <item>     <value>
*              soft    core       0
*              hard    nofile     65535
*              soft    nofile     8192
root           -       nofile     65535
@developers    hard    nproc      4096
@audio         -       memlock    unlimited
john           hard    maxlogins  3
```

Key items: `nofile` (open FDs), `nproc` (processes + threads; EL9–10 ships `/etc/security/limits.d/20-nproc.conf` setting `* soft nproc 4096`), `memlock` (locked RAM in KiB), `core` (`0` disables core dumps), `fsize`, `as`/`rss`/`data`/`stack`, `maxlogins`, `nice`/`priority`. In modern `pam_limits`, `*` does **not** match `root` (`UID 0`); specify `root` explicitly when needed.

**Two critical `pam_limits` boundaries:**
1. **`systemd` daemons bypass PAM login sessions entirely:** `/etc/security/limits.conf` has zero effect on `nginx`, `sshd`, or custom `.service` units — configure `LimitNOFILE=`, `LimitNPROC=`, or `LimitMEMLOCK=` inside the unit file.
2. **`/etc/pam.d/su` on Ubuntu:** Ubuntu commonly leaves `pam_limits.so` **commented out** in `/etc/pam.d/su`, so testing limits with `su - bob` may still show defaults even though SSH logins enforce `limits.d/*.conf` cleanly. Always verify `pam_limits` with a fresh **SSH** session (or inspect `/etc/pam.d/su` first).

---

## 6. Legacy Shifts, Cross-Distro Matrix, and Common Failures

### 6.1 Cross-Distro Matrix

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Default `sudo` binary | `sudo-rs` (`/etc/sudoers-rs` fallback `/etc/sudoers`; C fallback `/usr/bin/sudo.ws`) | Classic C `sudo` (`/etc/sudoers`) |
| Default admin group | `sudo` | `wheel` |
| `adduser` / `deluser` | Interactive Perl scripts | `adduser` symlinks to `useradd`; no `deluser` |
| Bare `useradd` behavior | No home dir; `/bin/sh` | Creates `/home/<user>` (`0700`); `/bin/bash` |
| Home dir default mode | `HOME_MODE 0750` | `HOME_MODE 0700` |
| Default password hash | `$y$` (`yescrypt`) | `$y$` (`yescrypt`) *(EL9: `$6$` SHA-512)* |
| `/etc/shadow` permissions | `0640 root:shadow` | `0000 root:root` |
| `passwd --stdin` | Supported (`chpasswd` still preferred for 24.04 parity) | Supported (`chpasswd` still preferred) |
| Skeleton files (`/etc/skel`) | `.profile`, `.bashrc`, `.bash_logout` | `.bash_profile`, `.bashrc`, `.bash_logout` |
| Global non-login RC | `/etc/bash.bashrc` | `/etc/bashrc` |
| Default `nproc` drop-in | None | `/etc/security/limits.d/20-nproc.conf` |
| `pam_limits.so` in `/etc/pam.d/su` | Often commented out (test via SSH!) | Active in login stacks |

### 6.2 Common Failure Modes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `usermod -G docker alice` removes `sudo`/`wheel` | Missing `-a` overwrote all supplementary groups | Always run `usermod -aG <group> <user>`; verify via `id` |
| `/etc/sudoers.d/alice.conf` silently ignored | Dot `.` in filename (or mode != `0440`) | Rename without dots (`alice`), `chmod 0440`, check `visudo -c` and `sudo -l -U alice` |
| `NOPASSWD:` rule still asks for password | Placed above `%sudo`/`%wheel`; last match wins | Put override in `/etc/sudoers.d/` or below group rule |
| `sudo-rs` rejects `requiretty` or `/bin/rm *.txt` | Unsupported `requiretty`; `*` only allowed at end of line | Drop `requiretty`, move wildcard strictly to end or use exact args |
| `sudo-rs` rule with `[0-9]` never matches digits | `sudo-rs` matches `[0-9]` literally without error | Use exact args or trailing `*` (or `/usr/bin/sudo.ws`) |
| Creating `~/.bash_profile` on Ubuntu breaks prompt/aliases | Login shell stops before `~/.profile` | Source `~/.bashrc` inside `~/.bash_profile`, or edit `~/.profile` |
| `limits.conf` seems ignored for `nginx` or under `su -` | `systemd` bypasses PAM; Ubuntu `su` may skip `pam_limits` | Set `LimitNOFILE=` in unit for daemons; test user limits via SSH |
| `chpasswd` after `chage -d 0` removes forced reset | `chpasswd` resets shadow field 3 to today | Always run `chage -d 0` last |
| `PATH="$PATH:/opt"` in `/etc/environment` breaks `$PATH` | `pam_env` does not expand shell variables | Put shell expressions in `/etc/profile.d/*.sh` |

---

## 7. Worked End-to-End Scenario

**Situation:** Onboard temporary release engineer `releng1` (`UID 2200`, group `releases` `GID 2200`), force password change on first login, expire the account in 90 days, allow passwordless `sudo` strictly for `/usr/bin/systemctl restart myapp` (blocking extra args), allow safe editing of `/etc/myapp/app.conf` via `sudoedit` without granting root `vim`, enforce `soft nofile 4096` / `hard nofile 8192` and `maxlogins 2`, and expose `APP_STAGE=staging` across logins — clean under both Ubuntu 26.04 `sudo-rs` and Rocky/AlmaLinux 10.

```bash
# 1. Group and account
sudo groupadd -g 2200 releases
sudo useradd -m -u 2200 -g releases -s /bin/bash -e "$(date -d '+90 days' +%F)" releng1

# 2. Password first, aging and forced reset LAST
printf 'releng1:%s\n' 'TempInit!2026' | sudo chpasswd
sudo chage -m 7 -M 60 -W 10 -I 14 -d 0 releng1

# 3. Sudoers drop-in (no dots, mode 0440, sudoedit instead of sudo vim!)
sudo tee /etc/sudoers.d/releng1 >/dev/null <<'EOF'
releng1 ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp "", sudoedit /etc/myapp/app.conf
EOF
sudo chown root:root /etc/sudoers.d/releng1
sudo chmod 0440 /etc/sudoers.d/releng1
sudo visudo -c

# 4. Persistent PAM limits (verify over SSH, not su - on Ubuntu!)
sudo tee /etc/security/limits.d/90-releng1.conf >/dev/null <<'EOF'
@releases  soft  nofile     4096
@releases  hard  nofile     8192
@releases  hard  maxlogins  2
EOF

# 5. Static global environment variable
echo 'APP_STAGE=staging' | sudo tee -a /etc/environment >/dev/null

# 6. Independent checks
id releng1
sudo chage -l releng1
sudo -l -U releng1
```

---

## 8. Offline Manual References

- `man 5 passwd`, `man 5 shadow`, `man 5 group`, `man 5 nsswitch.conf`, `man 5 login.defs`
- `man 8 useradd`, `man 8 usermod`, `man 8 userdel`, `man 1 chage`, `man 8 chpasswd`, `man 1 gpasswd`, `man 1 newgrp`
- `man 5 sudoers`, `man 8 visudo`, `man 8 sudo`, `man 5 limits.conf`, `man 8 pam_limits`, `man 2 getrlimit`, `man 5 proc_pid_status`