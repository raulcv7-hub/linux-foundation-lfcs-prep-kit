# Package Management (`APT 3.1` / `DNF4`), Compiling from Source, and Shared Libraries

## 1. Package Management on Ubuntu 26.04 LTS (`APT 3.1` and `dpkg`)

Ubuntu separates dependency resolution and repository downloads (**`apt`** / `apt-get` / `apt-cache`) from low-level archive unpacking and state tracking (**`dpkg`**).

### 1.1 Everyday `apt` Operations and `APT 3.1` Transaction History

```bash
sudo apt update
sudo apt install nginx
sudo apt install ./custom_1.0_amd64.deb     # Installs local .deb AND resolves repo dependencies
sudo apt upgrade                           # Safe upgrades without removing installed packages
sudo apt full-upgrade                      # Handles renames/removals on major kernel/distro updates
sudo apt remove nginx                      # Removes binaries, preserves /etc configs (dpkg state 'rc')
sudo apt purge nginx                       # Removes binaries AND /etc configs
sudo apt autoremove --purge
apt search nginx && apt show nginx
apt list --installed | grep '^nginx/'
apt policy nginx                           # Installed version, candidate version, repo priorities
```

**`APT 3.1` transaction history (new on Ubuntu 26.04 LTS):** brings native rollback and audit parity with `dnf` *(absent in Ubuntu 24.04 LTS APT 2.x)*:

```bash
apt history-list                           # Show recent transactions and numeric IDs
apt history-info 4                         # Inspect exact packages installed/upgraded/removed in tx #4
sudo apt history-undo 4                    # Undo tx #4 (also: history-redo, history-rollback)
```

*(Always verify the exact numeric ID with `apt history-list` and `apt history-info <ID>` rather than blindly parsing table rows, since formatting and borders vary across terminal widths.)*

Version locking (`hold`) and APT pinning (`/etc/apt/preferences.d/`):

```bash
sudo apt-mark hold nginx                   # Prevents accidental automatic upgrades
apt-mark showhold
sudo apt-mark unhold nginx
```

Lock recovery: if `apt` errors with `Could not get lock /var/lib/dpkg/lock-frontend`, never delete the lock file blindly — identify the running process (often `unattended-upgrades`) via `sudo lsof /var/lib/dpkg/lock-frontend` and let it complete. Recover interrupted installs cleanly with `sudo dpkg --configure -a && sudo apt -f install`.

### 1.2 Under the Hood: `.deb` Anatomy, `/var/lib/dpkg/`, and Conffiles

A `.deb` file is a standard UNIX **`ar`** archive containing three files: `debian-binary` (format version `2.0`), `control.tar.*` (package metadata, checksums, and maintainer scripts `preinst`, `postinst`, `prerm`, `postrm`, `conffiles`, `triggers`), and `data.tar.*` (the actual files installed under `/`).

- **`/var/lib/dpkg/status`:** master flat database of installed/removed packages and states (`ii` installed, `rc` removed keeping config files).
- **`/var/lib/dpkg/info/`:** per-package file manifests (`*.list`), MD5 checksums (`*.md5sums`), and maintainer scripts.
- **Conffiles:** config paths listed in a package's `conffiles` receive checksum checks during upgrades. If you edited `/etc/ssh/sshd_config`, `dpkg` pauses and asks whether to keep your file or install the maintainer's version (saving unused copies as `.dpkg-old` / `.dpkg-dist`) rather than silently overwriting local edits.

```bash
ar t ./custom_1.0_amd64.deb                # Inspect raw ar members
dpkg-deb -I ./custom_1.0_amd64.deb         # Inspect control metadata
dpkg-deb -c ./custom_1.0_amd64.deb         # List payload files before installing

dpkg -l | grep -i nginx
dpkg -L nginx                              # Every file owned by nginx
dpkg -S /etc/ssh/sshd_config               # Package owning a local file
sudo dpkg -i pkg.deb                       # Unpacks without repo deps -> follow with: sudo apt -f install
sudo dpkg -V nginx                         # Verify MD5/mode integrity ('??5?????? c' = modified config)
apt-file search /usr/bin/semanage          # Search uninstalled repo files (if apt-file installed)
```

### 1.3 DEB822 `.sources` and `/etc/apt/keyrings/`

**`apt-key` is completely removed** in `APT 3.1` on Ubuntu 26.04 LTS. Never add third-party keys into a host-wide keyring where any compromised key could sign any package. Store each repository's GPG key inside `/etc/apt/keyrings/` and bind it strictly to that single repository with `Signed-By:` inside a DEB822 `.sources` file (`/etc/apt/sources.list.d/`):

```bash
sudo install -d -m 0755 /etc/apt/keyrings
gpg --dearmor < repo-key.asc | sudo tee /etc/apt/keyrings/custom.gpg >/dev/null
sudo chmod 0644 /etc/apt/keyrings/custom.gpg
gpg --show-keys /etc/apt/keyrings/custom.gpg
```

```text
# /etc/apt/sources.list.d/custom.sources
Types: deb
URIs: https://packages.example.com/apt
Suites: resolute
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/custom.gpg
```

Never reference the same URI in both an old `.list` file and a `.sources` file with differing `Signed-By:` paths — `apt update` aborts with `Conflicting values set for option Signed-By`.

---

## 2. Package Management on Rocky / AlmaLinux 10 (`DNF4` and `rpm`)

Rocky and AlmaLinux 10 run **DNF4** on top of **`rpm`** (whose live state sits in an SQLite database at `/var/lib/rpm/rpmdb.sqlite`). *(DNF modularity — `dnf module` — existed in EL9 and is completely removed in EL10.)*

### 2.1 Everyday `dnf`, History Rollback, and Version Locking

```bash
sudo dnf check-update                      # Exits 100 if updates exist, 0 if up to date
sudo dnf makecache
sudo dnf install httpd
sudo dnf install ./local-pkg.rpm           # Installs local .rpm + resolves repo dependencies
sudo dnf upgrade
sudo dnf remove httpd
dnf search httpd && dnf info httpd
dnf provides "*/semanage"                  # Search installed and uninstalled repo files
dnf list --installed | grep -i httpd
dnf group list && sudo dnf group install "Development Tools"

dnf history
dnf history info 14
sudo dnf history undo 14                   # Also: sudo dnf downgrade <pkg>

# Version locking (dnf-plugins-core / python3-dnf-plugin-versionlock)
sudo dnf versionlock add nginx
dnf versionlock list
sudo dnf versionlock delete nginx
```

### 2.2 Low-Level `rpm` Inspection, `.rpmnew`/`.rpmsave`, and Integrity Checks

An `.rpm` file combines a signed metadata header (`%pre`/`%post` scriptlets, dependencies, checksums) with a `cpio` payload archive (`rpm2cpio pkg.rpm | cpio -t` lists files without installing). On upgrades of locally modified `%config(noreplace)` files, RPM preserves your active config and writes the new package file as `<file>.rpmnew` (or renames your old file to `.rpmsave` for `%config` files without `noreplace`).

```bash
rpm -qa | grep -i nginx
rpm -qi nginx
rpm -ql nginx                              # All shipped files
rpm -qc nginx                              # Strictly /etc config files
rpm -qd nginx                              # Strictly docs and man pages
rpm -qf /etc/nginx/nginx.conf              # Package owning local file
rpm -qpl ./pkg.rpm                         # Inspect contents of uninstalled .rpm
rpm -qp --scripts ./pkg.rpm                # Audit %pre/%post scripts BEFORE trusting local RPM
rpm -V nginx                               # Verify: S=size M=mode 5=SHA256 D=dev L=link U=user G=group T=mtime c=config
rpm -K ./pkg.rpm                           # Verify GPG signature & digest on local .rpm
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-custom
rpm -q gpg-pubkey --qf '%{NAME}-%{VERSION}-%{RELEASE}\t%{SUMMARY}\n'
```

### 2.3 Repository Files (`/etc/yum.repos.d/*.repo`) and Local Repositories

```ini
# /etc/yum.repos.d/custom.repo
[custom-app]
name=Custom App Repo
baseurl=https://repo.example.com/el10/$basearch/
enabled=1
gpgcheck=1
repo_gpgcheck=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-custom
```

Keep `gpgcheck=1` enabled (`repo_gpgcheck=1` additionally checks GPG signatures on `repomd.xml.asc` metadata). Manage repositories via `dnf repolist all`, `sudo dnf config-manager --set-enabled crb`, `sudo dnf config-manager --disable <id>`, `sudo dnf config-manager --add-repo <url>`, and `sudo dnf install epel-release`. Index a local offline directory of `.rpm` files with `sudo createrepo_c /srv/localrepo`.

---

## 3. Compiling Software from Source and Shared Libraries (`ELF`, `ldd`, `ldconfig`)

Package repositories do not carry every version of every tool. Linux administrators frequently build software from source tarballs and troubleshoot runtime dynamic library errors (`cannot open shared object file`).

### 3.1 Build Toolchain and `pkg-config`

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Compiler + `make` + glibc headers | `sudo apt install build-essential` | `sudo dnf group install "Development Tools"` (or `gcc make`) |
| Build dependency headers | `*-dev` (e.g. `libssl-dev`, `zlib1g-dev`) | `*-devel` (e.g. `openssl-devel`, `zlib-devel`) |
| Library include/link flag resolver | `pkg-config` (`pkgconf`) | `pkg-config` (`pkgconf`) |

At compile time, a library requires **headers** (`*.h` inside `-dev`/`-devel` packages), not just runtime `.so` files. `pkg-config --cflags --libs openssl` reads `.pc` descriptors under `/usr/lib/*/pkgconfig/` to pass exact compiler flags.

### 3.2 Standard Build Workflows (`Autotools` and `CMake`)

**Classic GNU Autotools (`./configure` -> `make` -> `make install`):**

```bash
tar -xf myapp-1.4.tar.gz && cd myapp-1.4
./configure --prefix=/usr/local     # Always install local builds under /usr/local or /opt!
make -j"$(nproc)"                   # Parallel compile driven by Makefile mtime DAG
sudo make install                   # Copies binaries, libs, and man pages cleanly
```

- **`--prefix=/opt/myapp`** isolates self-contained packages for easy removal (`rm -rf /opt/myapp`); **`--prefix=/usr/local`** places binaries on default admin `$PATH` without colliding with `dpkg`/`rpm` paths in `/usr/bin/`.
- **`make DESTDIR=/tmp/pkgroot install`:** stages the full installed directory tree inside `/tmp/pkgroot` without touching `/` (essential when auditing what `make install` would copy or packaging into `.deb`/`.rpm` via `fpm`/`checkinstall`).
- Cleanup: `make clean` (deletes `.o` build objects), `make distclean` (also removes generated `Makefile`/`config.h`), `sudo make uninstall` (only works when the Makefile defines an `uninstall` rule).

**Modern CMake workflow:**

```bash
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### 3.3 Under the Hood: ELF Dynamic Linking (`ld.so`), `ldd`, and `ldconfig`

Static linking copies library code directly into the executable (large binaries, no external dependencies, hard to patch CVEs). Dynamic linking keeps binaries small by loading shared object libraries (`libfoo.so`) at launch time via the kernel's dynamic linker **`/lib64/ld-linux-x86-64.so.2`** (ARM64: `/lib/ld-linux-aarch64.so.1`).

Inspecting ELF binaries and shared libraries:

```bash
readelf -h /usr/bin/ssh                                  # ELF header: class, arch, entry point
objdump -p /usr/bin/ssh | grep -E 'NEEDED|RPATH|RUNPATH' # Safe static inspection of direct deps
ldd /usr/bin/ssh                                         # Resolves FULL transitive .so paths
nm -D /lib/x86_64-linux-gnu/libz.so.1 | head             # Exported dynamic symbols
```

**Security warning on `ldd`:** never run `ldd` on untrusted third-party binaries, because `ldd` delegates to the binary's `PT_INTERP` loader and can trigger execution of a crafted binary. Use `readelf -d` or `objdump -p` on untrusted files first.

**How `ld-linux.so` resolves `NEEDED` shared libraries (exact search order):**

1. `DT_RPATH` hardcoded inside the ELF binary (only when `DT_RUNPATH` is absent).
2. **`LD_LIBRARY_PATH`** colon-separated environment variable (convenient for testing; **security kernel rule:** automatically ignored by `ld.so` when executing `SUID`/`SGID` or file-capability binaries with `AT_SECURE=1`!).
3. `DT_RUNPATH` hardcoded inside the ELF binary.
4. **`/etc/ld.so.cache`:** fast binary hash cache compiled from `/etc/ld.so.conf` and **`/etc/ld.so.conf.d/*.conf`**.
5. Standard system library directories (`/lib`, `/lib64`, `/usr/lib`, `/usr/lib64`).

**Persistent fix for `error while loading shared libraries: libfoo.so.1: cannot open shared object file`:**

When a custom source build installs libraries into `/opt/myapp/lib` (or `/usr/local/lib` if uncached), register the directory persistently and rebuild `/etc/ld.so.cache`:

```bash
echo '/opt/myapp/lib' | sudo tee /etc/ld.so.conf.d/myapp.conf >/dev/null
sudo ldconfig
ldconfig -p | grep libfoo       # Verify kernel loader cache resolved libfoo.so.1
```

*(Naming convention: `libdemo.so.1.2.0` is the real versioned file -> `libdemo.so.1` is its ABI `soname` symlink managed by `ldconfig` -> `libdemo.so` is the unversioned symlink used strictly by `gcc -ldemo` at compile time.)*

---

## 4. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| High / low package tools | `apt` (`APT 3.1`) + `dpkg` | `dnf` (DNF4) + `rpm` |
| Transaction rollback | `sudo apt history-undo <id>` | `sudo dnf history undo <id>` |
| Repo definition format | `/etc/apt/sources.list.d/*.sources` (DEB822) | `/etc/yum.repos.d/*.repo` (INI) |
| Repo GPG trust | `/etc/apt/keyrings/*.gpg` (`Signed-By:`) | `/etc/pki/rpm-gpg/` (`gpgkey=`) |
| Version pinning | `sudo apt-mark hold <pkg>` | `sudo dnf versionlock add <pkg>` |
| Integrity verification | `sudo dpkg -V <pkg>` | `sudo rpm -V <pkg>` |
| Find uninstalled owner | `apt-file search <file>` | `dnf provides "*/<file>"` |
| C headers / toolchain | `build-essential`, `*-dev` | `gcc make` (`"Development Tools"`), `*-devel` |
| Shared library loader cache | `/etc/ld.so.conf.d/*.conf` + `ldconfig` | `/etc/ld.so.conf.d/*.conf` + `ldconfig` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `apt update` errors (`Conflicting values set for Signed-By`) | Duplicate `.list` and `.sources` entries for same URI | Keep single `.sources` file pointing to `0644` keyring in `/etc/apt/keyrings/` |
| `apt` aborts (`Could not get lock /var/lib/dpkg/lock-frontend`) | `unattended-upgrades` or concurrent APT holds lock | Check `sudo lsof /var/lib/dpkg/lock-frontend` and wait |
| `dnf` fails (`GPG check FAILED`) | Bad `gpgkey=` path or unimported key | Fix `gpgkey=file:///...` (or `rpm --import`); keep `gpgcheck=1` |
| `./configure` stops (`fatal error: openssl/ssl.h: No such file`) | Missing `-dev` / `-devel` header package | Install `libssl-dev` (Ubuntu) or `openssl-devel` (Rocky 10) |
| Compiled binary fails (`cannot open shared object file`) | Custom `/usr/local/lib` or `/opt/*/lib` not cached | Add path to `/etc/ld.so.conf.d/*.conf` and run `sudo ldconfig` |
| `LD_LIBRARY_PATH` works as user, fails on `SUID` binary | Dynamic linker scrubs `LD_LIBRARY_PATH` when `AT_SECURE=1` | Register path cleanly in `/etc/ld.so.conf.d/*.conf` + `ldconfig` |

---

## 5. Worked End-to-End Scenario

**Situation:** Pin `jq` against unexpected upgrades, test transaction rollback safely with `tree`, and build + persistently link a custom local C library `/opt/custom/lib/libcalc.so.1` and tool `/opt/custom/bin/calc_cli` so any user on the system can invoke it without setting `LD_LIBRARY_PATH`.

```bash
# 1. Package hold and safe transaction rollback check
# Ubuntu 26.04 LTS:
sudo apt install -y jq tree
sudo apt-mark hold jq
apt history-list | head -n 10
# Inspect exact transaction ID from 'apt history-list', confirm with 'apt history-info <ID>', then:
# sudo apt history-undo <ID>

# Rocky / AlmaLinux 10:
sudo dnf install -y jq tree
sudo dnf versionlock add jq
dnf history | head -n 10
# Inspect exact transaction ID via 'dnf history info <ID>', then:
# sudo dnf history undo <ID>

# 2. Build shared library + linked binary in /opt/custom (simulate ./configure --prefix=/opt/custom)
sudo mkdir -p /opt/custom/{bin,lib}
cat <<'EOF' > /tmp/calc.c
int add_nums(int a, int b) { return a + b; }
EOF
cat <<'EOF' > /tmp/main.c
#include <stdio.h>
int add_nums(int a, int b);
int main(void) { printf("SUM=%d\n", add_nums(20, 22)); return 0; }
EOF

sudo gcc -shared -fPIC -Wl,-soname,libcalc.so.1 /tmp/calc.c -o /opt/custom/lib/libcalc.so.1.0.0
sudo ln -sfn libcalc.so.1.0.0 /opt/custom/lib/libcalc.so.1
sudo ln -sfn libcalc.so.1 /opt/custom/lib/libcalc.so
sudo gcc /tmp/main.c -L/opt/custom/lib -lcalc -o /opt/custom/bin/calc_cli

# 3. Observe missing library before ldconfig, then register persistently
/opt/custom/bin/calc_cli 2>&1 || true        # Fails: libcalc.so.1 cannot open shared object file
ldd /opt/custom/bin/calc_cli | grep calc     # libcalc.so.1 => not found

echo '/opt/custom/lib' | sudo tee /etc/ld.so.conf.d/custom-calc.conf >/dev/null
sudo ldconfig
ldconfig -p | grep libcalc
/opt/custom/bin/calc_cli                     # Prints SUM=42 cleanly!
```

---

## 6. Offline Manual References

- `man 8 apt`, `man 5 sources.list` (DEB822), `man 1 dpkg`, `man 1 dpkg-deb`, `man 8 apt-mark`, `man 1 ar`
- `man 8 dnf`, `man 8 rpm`, `man 5 yum.conf`, `man 8 createrepo_c`, `man 1 rpm2cpio`
- `man 1 gcc`, `man 1 make`, `man 1 pkg-config`, `man 1 ldd`, `man 8 ldconfig`, `man 8 ld.so`, `man 1 readelf`, `man 1 objdump`