# Lab: Package Management (`APT 3.1` / `DNF4`), Compiling from Source, and Shared Libraries

Take a VM snapshot before starting (Parts 1–2 install/remove harmless packages like `tree`, inspect config verification, and test repo definitions; Part 3 compiles C binaries and updates `/etc/ld.so.conf.d/`). Never use `apt-key` or leave `gpgcheck=0` on permanent production repositories.

---

## Part 1 — `APT 3.1` and `dpkg` (`ubuntu-node`)

1. Run `sudo apt update`, check `apt policy tree`, install `tree` (`sudo apt install -y tree`), inspect `apt show tree`, and check `apt list --installed | grep '^tree/'`.
2. **Transaction history and rollback (`APT 3.1`):** run `apt history-list | head -n 12`, inspect the exact `tree` transaction via `apt history-info <ID>`, roll it back with `sudo apt history-undo <ID>`, and verify `dpkg -s tree` reports uninstalled (`deinstall`/`removed`). Re-install `tree` cleanly afterward.
3. Lock `tree` with `sudo apt-mark hold tree`, check `apt-mark showhold`, and release with `unhold`.
4. Inspect `sudo lsof /var/lib/dpkg/lock-frontend` and inspect `/var/lib/dpkg/status` (`head -n 25`) + `/var/lib/dpkg/info/` (`ls /var/lib/dpkg/info/ | grep tree`).
5. Run `dpkg -L tree` and `dpkg -S /etc/ssh/sshd_config`. Back up `/etc/crontab` to `/var/tmp/crontab.bak`, append `# lab verify`, run `sudo dpkg -V cron` observing `??5?????? c /etc/crontab`, then restore `/var/tmp/crontab.bak` and confirm `sudo dpkg -V cron` returns silent clean output.
6. Download a `.deb` package cleanly without installing (`apt download tree` inside `/var/tmp/lab_deb/`), inspect its raw `ar t` layout, `dpkg-deb -I`, and `dpkg-deb -c` contents, then remove `/var/tmp/lab_deb/`.
7. Inspect `/etc/apt/sources.list.d/ubuntu.sources` and confirm `command -v apt-key` fails. Generate a temporary GPG key in `/var/tmp/lab_gpg/`, dearmor it into `/etc/apt/keyrings/lab-demo.gpg` (`0644`), check `gpg --show-keys`, and write `/etc/apt/sources.list.d/lab-demo.sources` (`Types: deb`, `URIs: https://packages.example.invalid/apt`, `Suites: resolute`, `Components: main`, `Signed-By: /etc/apt/keyrings/lab-demo.gpg`, `Enabled: no`). Run `sudo apt update`, temporarily drop a conflicting `.list` pointing to the same URI with a different `Signed-By=` to trigger `Conflicting values set for option Signed-By`, then delete both test files, `/etc/apt/keyrings/lab-demo.gpg`, and `/var/tmp/lab_gpg/`.

---

## Part 2 — `DNF4` and `rpm` (`rocky-node`)

1. Check `dnf --version`, `dnf check-update; echo $?` (`0` or `100`), and query uninstalled repo providers via `dnf provides "*/semanage"` and `dnf provides "*/iostat"`.
2. Install `tree` (`sudo dnf install -y tree`), view `dnf history` and `dnf history info <ID>`, roll back with `sudo dnf history undo <ID>` confirming `rpm -q tree` says not installed, then re-install `tree`. Install `dnf-plugins-core` if missing, lock via `sudo dnf versionlock add tree`, inspect `dnf versionlock list`, and unlock via `delete`.
3. Inspect `openssh-server` with `rpm -qi`, `rpm -qc`, `rpm -qd`, and query `/etc/fstab` with `rpm -qf`.
4. Back up `/etc/chrony.conf` to `/var/tmp/chrony.bak`, append `# lab rpm verify`, run `sudo rpm -V chrony` observing `S.5....T.  c /etc/chrony.conf`, restore `/var/tmp/chrony.bak`, and re-verify clean output. List imported keys via `rpm -q gpg-pubkey --qf '%{NAME}-%{VERSION}-%{RELEASE}\t%{SUMMARY}\n'`.
5. List repos (`dnf repolist all`). Download `tree` RPM into `/srv/lab_localrepo/` (`sudo dnf download --destdir=/srv/lab_localrepo tree`), verify signature (`rpm -K`), inspect scriptlets (`rpm -qp --scripts`), inspect payload files (`rpm2cpio ... | cpio -t | head`), build repo metadata (`sudo createrepo_c /srv/lab_localrepo`), configure `/etc/yum.repos.d/lab-local.repo` (`baseurl=file:///srv/lab_localrepo`, `enabled=1`, `gpgcheck=1`, `gpgkey=file:///etc/pki/rpm-gpg/...`), run `sudo dnf makecache --repo=lab-local`, test `sudo dnf config-manager --disable lab-local`, then remove `lab-local.repo` and `/srv/lab_localrepo`.

---

## Part 3 — Compiling from Source, `DESTDIR`, and Shared Libraries (`ldconfig`)

Ensure compiler and tools are installed (`sudo apt install -y build-essential pkg-config` on `ubuntu-node`; `sudo dnf install -y gcc make pkgconf` on `rocky-node`). Work inside `/var/tmp/lab_build`.

1. Inspect `pkg-config --list-all | head -n 15` (and if `libssl-dev` / `openssl-devel` is installed, run `pkg-config --cflags --libs openssl`).
2. Create a simulated source project in `/var/tmp/lab_build/src/` containing a shared library (`liblabmath.so.1.0.0`) and a binary (`math_cli`) plus a `Makefile` supporting `PREFIX=/opt/lab_app` and `DESTDIR`:
   ```bash
   mkdir -p /var/tmp/lab_build/src /var/tmp/lab_stage /opt/lab_app
   cd /var/tmp/lab_build/src

   cat <<'EOF' > labmath.c
   int lab_mul(int a, int b) { return a * b; }
   EOF

   cat <<'EOF' > math_cli.c
   #include <stdio.h>
   int lab_mul(int a, int b);
   int main(void) { printf("PROD=%d\n", lab_mul(6, 7)); return 0; }
   EOF

   cat <<'EOF' > Makefile
   PREFIX ?= /usr/local
   BINDIR = $(DESTDIR)$(PREFIX)/bin
   LIBDIR = $(DESTDIR)$(PREFIX)/lib

   all: liblabmath.so.1.0.0 math_cli

   liblabmath.so.1.0.0: labmath.c
   	gcc -shared -fPIC -Wl,-soname,liblabmath.so.1 labmath.c -o liblabmath.so.1.0.0
   	ln -sfn liblabmath.so.1.0.0 liblabmath.so.1
   	ln -sfn liblabmath.so.1 liblabmath.so

   math_cli: math_cli.c liblabmath.so
   	gcc math_cli.c -L. -llabmath -o math_cli

   install: all
   	install -d $(BINDIR) $(LIBDIR)
   	install -m 0755 math_cli $(BINDIR)/math_cli
   	install -m 0755 liblabmath.so.1.0.0 $(LIBDIR)/liblabmath.so.1.0.0
   	ln -sfn liblabmath.so.1.0.0 $(LIBDIR)/liblabmath.so.1
   	ln -sfn liblabmath.so.1 $(LIBDIR)/liblabmath.so

   clean:
   	rm -f math_cli liblabmath.so*
   EOF
   ```
   *(Be sure the recipe lines under `Makefile` targets begin with a real TAB character!)*
3. Test staged installation into `/var/tmp/lab_stage` first using `make -j"$(nproc)"` and `make PREFIX=/opt/lab_app DESTDIR=/var/tmp/lab_stage install`, verifying `/var/tmp/lab_stage/opt/lab_app/bin/math_cli` exists while `/opt/lab_app/` is still untouched.
4. Install into `/opt/lab_app` with `sudo make PREFIX=/opt/lab_app install`.
5. Run `/opt/lab_app/bin/math_cli` and observe the exact loader error: `error while loading shared libraries: liblabmath.so.1: cannot open shared object file`.
6. Inspect the ELF binary and library:
   - `readelf -h /opt/lab_app/bin/math_cli | head -n 15`
   - `objdump -p /opt/lab_app/bin/math_cli | grep NEEDED`
   - `ldd /opt/lab_app/bin/math_cli` (confirm `liblabmath.so.1 => not found`)
   - `nm -D /opt/lab_app/lib/liblabmath.so.1.0.0 | grep lab_mul`
7. Test temporary override via `LD_LIBRARY_PATH=/opt/lab_app/lib /opt/lab_app/bin/math_cli` (outputs `PROD=42`), then clear `LD_LIBRARY_PATH` and apply the **persistent** fix:
   - Create `/etc/ld.so.conf.d/lab-math.conf` containing `/opt/lab_app/lib`.
   - Rebuild cache with `sudo ldconfig`.
   - Verify `ldconfig -p | grep liblabmath`, verify `ldd /opt/lab_app/bin/math_cli` now resolves `/opt/lab_app/lib/liblabmath.so.1`, and run `/opt/lab_app/bin/math_cli` cleanly without environment variables!

---

## Cleanup Checklist

```bash
sudo rm -f /etc/apt/sources.list.d/lab-demo.* /etc/apt/keyrings/lab-demo.gpg /etc/yum.repos.d/lab-local.repo /etc/ld.so.conf.d/lab-math.conf
sudo ldconfig
sudo rm -rf /opt/lab_app /var/tmp/lab_build /var/tmp/lab_stage /var/tmp/lab_deb /var/tmp/lab_gpg /srv/lab_localrepo
sudo apt-mark unhold tree 2>/dev/null || true
sudo dnf versionlock delete tree 2>/dev/null || true
```