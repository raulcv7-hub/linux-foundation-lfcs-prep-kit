# Lab: Filesystem Hierarchy (FHS), Consoles, Locales, and Local Documentation

Run these drills on both `ubuntu-node` (Ubuntu 26.04 LTS) and `rocky-node` (Rocky / AlmaLinux 10) where noted. Use only offline local docs (`man`, `info`, `help`, `--help`, `/usr/share/doc/`, `/etc/`).

Take a VM snapshot before Part 1 Exercise 3 (reboot test) and Part 4 Exercise 3 (temporarily moves the `mandb` cache). Clean up every temporary file before finishing.

---

## Part 1 — FHS, `/usr`-Merge, and Storage Backing

### 1.1 Verify `/usr`-Merge and Inode Identity
On both VMs, inspect `/bin`, `/sbin`, `/lib`, and `/lib64` directly under `/` (not their contents), then confirm identical inode numbers and resolved paths for `/bin/bash` vs. `/usr/bin/bash` and `/lib/systemd/system` vs. `/usr/lib/systemd/system`:

```bash
ls -ld /bin /sbin /lib /lib64
stat -c '%i %n' /bin/bash /usr/bin/bash
[ "$(stat -c %i /bin/bash)" = "$(stat -c %i /usr/bin/bash)" ] && echo "SAME_INODE"
readlink -f /lib/systemd/system
```

### 1.2 Locate Distro-Specific FHS Paths
Compare `ubuntu-node` and `rocky-node` using commands returning exact paths:

1. Kernel image and initramfs matching `uname -r` inside `/boot/`, plus GRUB config path (`/boot/grub/grub.cfg` vs. `/boot/grub2/grub.cfg`) and BLS snippets (`/boot/loader/entries/`).
2. Confirm `/etc/` drop-in directories exist for at least four subsystems (`sysctl.d`, `sudoers.d`, `ssh/sshd_config.d`, repo configs).
3. Inspect `/usr/local/` subdirectories and confirm `/var/run` and `/var/lock` resolve into `/run` (`readlink -f /var/run /var/lock`).
4. Locate general system logs, auth logs, package logs, and check whether `/var/log/journal/` exists on each node.
5. Verify pseudo-filesystem sizes are `0` (`ls -l /proc/cpuinfo /proc/meminfo`) while `head -n 3 /proc/cpuinfo` prints data. Inspect `/proc/$$/fd/`, `/sys/block/`, `/sys/class/net/`, `/dev/disk/`, and `/dev/{null,zero,urandom,tty}`.
6. Compare ownership and octal permissions of `/root` vs. your home directory under `/home/`.

### 1.3 Persistence Test: `/run` vs. `/tmp` vs. `/var/tmp` and `tmpfiles.d`
1. Inspect backing filesystems and modes on both VMs:
   ```bash
   findmnt /run /tmp /var/tmp
   stat -c '%a %n' /run /tmp /var/tmp
   ```
   Confirm whether `/tmp` is `tmpfs` (expected by default on Ubuntu 26.04 LTS) or disk-backed (expected on default Rocky/AlmaLinux 10 unless `tmp.mount` is enabled).
2. Create markers in all three locations on `ubuntu-node`:
   ```bash
   sudo mkdir -p /run/fhs_probe
   sudo touch /run/fhs_probe/marker /tmp/fhs_probe_file /var/tmp/fhs_probe_file
   ```
3. Reboot `ubuntu-node`, then verify which survived:
   ```bash
   ls -la /run/fhs_probe /tmp/fhs_probe_file /var/tmp/fhs_probe_file
   ```
4. Create a persistent rule at `/etc/tmpfiles.d/fhs_persist.conf` so `/run/fhs_persist` (`0750`, `root:root`) is recreated automatically at every boot. Apply immediately with `sudo systemd-tmpfiles --create /etc/tmpfiles.d/fhs_persist.conf`, confirm `stat -c '%a %U %G' /run/fhs_persist`, reboot once more (confirming survival), then delete `/etc/tmpfiles.d/fhs_persist.conf` and `/var/tmp/fhs_probe_file`.

---

## Part 2 — Consoles, PTYs, `termios`, and Login History

### 2.1 TTY, PTY, `stty`, and Line Discipline
1. Run `tty` inside your SSH session (observe `/dev/pts/<N>`), then run `echo hi | tty` and check `echo $?`.
2. Inspect `stty -a` inside your SSH shell (locate `echo`, `icanon`, `intr`, `susp`, `eof`, `werase`). Test `stty -echo`, type `echo HIDDEN_OK` and press `Enter` (verify nothing echoed while typing yet output printed), then restore cleanly with `stty echo` (or `stty sane`).
3. Start a nested `bash`, test `Ctrl+W` and `Ctrl+U` on an unsubmitted dummy line, run `sleep 60` and interrupt with `Ctrl+C` (`echo $?` -> `130`), run `sleep 60` and suspend with `Ctrl+Z` (`jobs -l`), kill `%1`, and exit cleanly with `Ctrl+D`.

### 2.2 Dynamic Virtual Consoles (`tty3` / `tty4`)
Using the hypervisor display console (not SSH):

1. Check `NAutoVTs` in `/etc/systemd/logind.conf` (and `man 5 logind.conf` for the compiled-in default if commented out).
2. Switch to `tty3` (`Ctrl+Alt+F3` from GUI, or `Alt+F3` / `sudo chvt 3`), log in, and confirm `tty` outputs `/dev/tty3`.
3. Switch to `tty4` and verify from SSH which `getty@tty*.service` instances spawned on demand (`systemctl list-units 'getty@*'`).

### 2.3 Active and Historical Session Audit (Ubuntu 26.04 vs. Rocky 10)
Keep two concurrent sessions open (e.g., `tty3` + SSH), fail one intentional login (`ssh baduser@127.0.0.1`), and compare both VMs:

1. Cross-distro baseline (works on **both**): `uptime -s`, `loginctl list-sessions`, `loginctl list-users`, `loginctl session-status <tty3_id>`, and `sudo journalctl -u ssh -u sshd -g 'Accepted|Failed' -n 15`.
2. Traditional `utmp`/`wtmp`/`btmp` check: run `w`, `who -b`, `last -n 5`, and `sudo lastb -n 5`. Verify they populate on `rocky-node`, and observe on fresh `ubuntu-node` (Ubuntu 26.04 LTS) whether `last`/`lastb` are absent or `who -b` prints empty due to `utmp` removal.

### 2.4 One-Time Boot Target Override and SSH PTY Check
1. Record `systemctl get-default`. Reboot via console, interrupt GRUB (`Esc` or `Shift`), press `e`, append `systemd.unit=multi-user.target` to the `linux` line, and boot with `Ctrl+X`. Verify `systemctl is-active multi-user.target`. Reboot normally and confirm the original default target returned.
2. Compare `ssh user@127.0.0.1 tty` vs. `ssh -t user@127.0.0.1 tty`.
3. Create a temporary keypair in `/tmp/tmp_ssh_key` and run `ssh -i /tmp/tmp_ssh_key.pub user@127.0.0.1` to observe the exact error caused by passing a `.pub` key to `-i`. Remove `/tmp/tmp_ssh_key*`.

---

## Part 3 — Locale Precedence (`LC_ALL`, `LC_*`, `LANG`)

1. Run `locale` and `locale -a | head -n 15`, and inspect `/etc/default/locale` (`ubuntu-node`) vs. `/etc/locale.conf` (`rocky-node`).
2. Create `/tmp/sort_locale.txt` containing lines `a`, `A`, `b`, `B`, `/var`, `-test`. Compare output of `sort /tmp/sort_locale.txt` (under UTF-8 if set) against `LC_ALL=C sort /tmp/sort_locale.txt`, and confirm `LC_ALL=C LC_COLLATE=en_US.UTF-8 sort` still obeys `LC_ALL` (highest precedence). Delete `/tmp/sort_locale.txt`.

---

## Part 4 — Command Lookup Precedence and Built-In Help

### 4.1 Resolving Shadowed Commands
1. Define temporary `alias uptime='echo FAKE_UPTIME'` and `labfn() { echo OK; }`.
2. Run `type -a`, `command -v`, `which`, and `whereis` on `uptime`, `cd`, `time`, and `ls`. Confirm `which` misses `cd` and keyword `time`.
3. Bypass `uptime` once with `\uptime`, then run `unalias uptime` and verify `type -a uptime`.

### 4.2 Clearing the Command Hash Table
1. Create `/usr/bin/probe_lab` printing `OLD` (`chmod 0755`) and run `probe_lab` once so Bash caches it (`hash`).
2. Create `/usr/local/bin/probe_lab` printing `NEW` (`chmod 0755`; verify `/usr/local/bin` precedes `/usr/bin` in `$PATH`).
3. Run `probe_lab` and confirm `OLD` still executes despite `$PATH`.
4. Run `hash -r`, execute `probe_lab`, and verify `NEW` runs. Delete both temporary scripts immediately.

### 4.3 `help` and `--help`
1. Inspect `help test`, `help read`, `help ulimit`, and `help -d dir`.
2. Extract permission flags via `find --help | grep -i perm` and route syntax via `ip route help`.

---

## Part 5 — The `man` System, `mandb`, and `less`

### 5.1 Section Disambiguation
1. Run `man -f passwd crontab hosts stat` and record every section returned.
2. Open `man 5 passwd` and `man passwd.5`. Step through every section of `crontab` via `man -a crontab`.
3. Open `man 2 openat`, `man 3 errno`, `man 4 pts`, `man 7 hier`, `man 7 regex`, and `man 7 signal`.

### 5.2 Discovery Modes (`-k`, `-a`, `-K`, `-w`, `-l`, `-d`)
1. Run `man -k -s 8 partition`, `apropos -a network bridge`, and `man -k -s 5 "^mount"`.
2. Use `man -K -s 5` to locate the exact config page documenting: `AllowUsers`, `x-systemd.automount`, and `nofile`.
3. Inspect `man -w 5 fstab` and `man -d 5 passwd 2>&1 | head -n 30`.
4. Create an unindexed page `/tmp/labtool.1` (minimal `.TH`, `.SH NAME`, `.SH EXIT STATUS` documenting exit code `77`) and render it directly via `man -l /tmp/labtool.1` without copying it into `/usr/share/man/`. Remove `/tmp/labtool.1`.

### 5.3 `less` Filtering and Broken `mandb` Recovery
1. Open `man bash`, test `G`, `g`, `/EXPANSION`, `-i`, `&PIPESTATUS`, and clear with `&`.
2. Extract `AllowUsers` cleanly with:
   ```bash
   MANPAGER=cat man 5 sshd_config | col -b | grep -A 5 -i "AllowUsers"
   ```
3. Inspect `/etc/manpath.config` (`ubuntu-node`) vs. `/etc/man_db.conf` (`rocky-node`) and check doc-exclusion rules (`/etc/dpkg/dpkg.cfg.d/` vs. `tsflags=nodocs` in `/etc/dnf/dnf.conf`).
4. Back up `/var/cache/man/index.db*` to `/var/tmp/mandb_bak/`, remove live `index.db*` files (never `/usr/share/man/`!), confirm `man -k crontab` fails while `man 5 crontab` still opens, rebuild via `sudo mandb -c`, verify `man -k crontab` passes again, and remove `/var/tmp/mandb_bak/`.

---

## Part 6 — GNU `info`, `/usr/share/doc/`, Package Docs, and `systemd` Maps

1. Check `ls /usr/share/info/` on both VMs (noting whether minimal Rocky 10 omits `.info` archives due to `tsflags=nodocs`), then flatten one available manual straight into `less`: `info coreutils --subnodes -o - | less`.
2. Read one compressed `.gz` document under `/usr/share/doc/` (`nftables`, `chrony`, or `openssh*`) using `zless` or `zgrep` without extracting it.
3. Run distro-native package lookups:
   - Ubuntu: `dpkg -L openssh-server | grep -E '/usr/share/(doc|man)/'`, `dpkg -L openssh-server | grep '^/etc/'`, `dpkg -S /etc/nsswitch.conf`.
   - Rocky/AlmaLinux: `rpm -qd openssh-server`, `rpm -qc openssh-server`, `rpm -qf /etc/nsswitch.conf`, `dnf provides "*/semanage"`.
4. Query `man systemd.index` and filter `man systemd.directives` to find the exact section 5 page documenting `MemoryMax=`, `OnCalendar=`, `RuntimeDirectory=`, and `Persistent=`.

---

## Part 7 — Integrated Offline Lookup Drill (Under 8 Minutes)

Using only local tools on your VM (zero web searches), resolve and verify all four items in one terminal sequence:

1. Exact manual section, config file path, and default value for `ClientAliveCountMax`.
2. Exact manual section for mount option `x-systemd.idle-timeout`.
3. Confirm via `type -a` whether `umask` is a binary or shell built-in and view its syntax.
4. Locate one sample config file under `/usr/share/doc/` for `nftables` or `chrony` and print its first 10 lines.

---

## Cleanup Checklist

```bash
stty sane 2>/dev/null || true
sudo rm -f /etc/tmpfiles.d/fhs_persist.conf /var/tmp/fhs_probe_file /tmp/fhs_probe_file /tmp/labtool.1 /tmp/tmp_ssh_key* /tmp/sort_locale.txt
sudo rm -rf /run/fhs_probe /run/fhs_persist /var/tmp/mandb_bak /usr/bin/probe_lab /usr/local/bin/probe_lab
sudo mandb -q
man -k crontab >/dev/null && echo "MANDB_OK"
```