# Lab Environment Setup Guide

This guide walks you through building the two-VM Linux lab used across every lesson, lab, and mock exam in this repository.

> **Choose your host OS below:** Sections 1–3 cover **Windows 11**, **Apple macOS**, and **Linux** hosts. Once both virtual machines are created, follow Sections 4–7 (identical on every platform).
>
> **Need help along the way?** Every laptop and desktop vendor has small differences (BIOS wording, host firewall prompts, or hypervisor permissions). If anything looks slightly different on your machine or prints an unfamiliar error, paste the exact message into an AI assistant—it will help resolve host-specific quirks quickly so you can focus on Linux.

## Table of Contents

- [Target Lab Architecture](#target-lab-architecture)
- [1. Windows 11 Setup (Oracle VirtualBox)](#1-windows-11-setup-oracle-virtualbox)
- [2. Apple macOS Setup (Intel and Apple Silicon)](#2-apple-macos-setup-intel-and-apple-silicon)
- [3. Linux Setup (KVM or VirtualBox)](#3-linux-setup-kvm-or-virtualbox)
- [4. Installing the Guest Operating Systems](#4-installing-the-guest-operating-systems)
- [5. SSH Workflow and Post-Install Verification](#5-ssh-workflow-and-post-install-verification)
- [6. Taking Your Clean Base and `pre-mocks` Snapshots](#6-taking-your-clean-base-and-pre-mocks-snapshots)
- [7. Troubleshooting](#7-troubleshooting)

---

## Target Lab Architecture

Every VM gets **two virtual network adapters** (one NAT interface for internet downloads and one Host-Only / Isolated interface on `192.168.56.0/24` for VM-to-VM traffic and SSH from your host terminal) plus **three virtual disks**:

```mermaid
flowchart TB
    Host["Host Terminal (SSH)"]
    Lan["Host-Only / Isolated Switch<br/>192.168.56.0/24 (Host: .1)"]
    Nat["NAT Network (Internet)"]
    Ub["ubuntu-node (.11)<br/>Ubuntu 26.04 LTS<br/>25G OS + 2x 5G empty"]
    Rk["rocky-node (.12)<br/>Rocky / AlmaLinux 10<br/>25G OS + 2x 5G empty"]

    Host <-->|"SSH"| Lan
    Lan <-->|"Adapter 2 (Static)"| Ub
    Lan <-->|"Adapter 2 (Static)"| Rk
    Ub -->|"Adapter 1 (DHCP)"| Nat
    Rk -->|"Adapter 1 (DHCP)"| Nat
```

| VM Name | Guest OS | Adapter 1 (Internet) | Adapter 2 (Private LAN) | Virtual Disks |
| :--- | :--- | :--- | :--- | :--- |
| `ubuntu-node` | Ubuntu 26.04 LTS Server | NAT (DHCP) | Host-Only (`192.168.56.11/24`) | `25 GB` OS + `2 × 5 GB` empty |
| `rocky-node` | Rocky Linux 10 Minimal *(or AlmaLinux 10)* | NAT (DHCP) | Host-Only (`192.168.56.12/24`) | `25 GB` OS + `2 × 5 GB` empty |

### Hardware Sizing Rules (Any Computer)

- **16 GB+ host RAM (recommended):** Assign **3072 MB – 4096 MB** RAM and **2 vCPUs** to each VM. Both VMs run comfortably together for multi-node networking, NFS/iSCSI, container, and proxy labs.
- **8 GB host RAM (minimum):** Assign **2048 MB** RAM and **2 vCPUs** to each VM. Close heavy desktop browsers while running both VMs at once, or power on only one VM during single-node exercises.
- **CPU rule:** Never assign all physical cores to a VM; keep at least 2 CPU threads free for your host OS.
- **Host disk space:** Reserve **25–35 GB** of free SSD space for ISOs, installed systems, and snapshots. Because dynamic/thin virtual disks start near zero bytes and grow only as data is written, attaching **two empty 5 GB disks to both VMs** costs almost no space while letting you run every LVM, RAID, swap, and storage exam on either node without modifying VM hardware later.

---

## 1. Windows 11 Setup (Oracle VirtualBox)

### 1.1 Check Hardware Virtualization and Install VirtualBox

1. **Confirm CPU virtualization is enabled:**
   - Open **Task Manager** (`Ctrl+Shift+Esc`) → **Performance → CPU** and verify **Virtualization: Enabled**.
   - If it shows **Disabled**, reboot into your PC's BIOS/UEFI menu (typically `F2`, `F10`, `F12`, or `Del` during startup) and turn on **Intel Virtualization Technology (VT-x)** or **AMD SVM Mode**.
2. **Install Oracle VirtualBox:**
   - Download and install **Oracle VirtualBox 7.2.10 or newer** for Windows hosts from [virtualbox.org](https://www.virtualbox.org/). Keeping VirtualBox at 7.2.10+ avoids CPU feature compatibility bugs with RHEL/Rocky 10 kernels.
   - You do **not** need the optional VirtualBox Extension Pack; the open-source base installer includes NAT, Host-Only networking, VDI disks, and snapshots.
   - Reboot Windows if prompted.

> **Windows 11 Hyper-V / `x86-64-v3` note:** Rocky Linux 10 requires an `x86-64-v3` CPU. On some older CPUs—or on Windows 11 hosts where *Memory Integrity (Core Isolation)*, *WSL2*, or *Docker Desktop* pushes VirtualBox into Hyper-V compatibility mode (shown by a **green turtle** icon in the VM status bar)—Rocky 10 may refuse to boot. You have two clean options:
> - **Keep Windows untouched:** Use **AlmaLinux 10 `x86_64_v2` Minimal** instead of Rocky 10 (100% compatible with every command and lab in this repository).
> - **Use Rocky 10 at native speed:** Turn off *Memory Integrity* in *Windows Security → Device Security → Core isolation details*, and if the green turtle remains, run `bcdedit /set hypervisorlaunchtype off` in an Administrator PowerShell and reboot Windows (re-enable anytime with `auto`).

### 1.2 Download Official ISOs

Download the **Server / Minimal** editions (never Desktop/GUI ISOs) and store them outside your Git repository (for example, `C:\VMs\ISOs\`):

1. **Ubuntu 26.04 LTS Server (`amd64`):** `ubuntu-26.04-live-server-amd64.iso` from [ubuntu.com/download/server](https://ubuntu.com/download/server)
2. **Rocky Linux 10 Minimal (`x86_64`):** `Rocky-10-latest-x86_64-minimal.iso` from [rockylinux.org/download](https://rockylinux.org/download)
   - *(Optional fallback for `x86_64_v2` hosts: `AlmaLinux-10-latest-x86_64_v2-minimal.iso` from [mirrors.almalinux.org](https://mirrors.almalinux.org/) inside `10/isos/x86_64_v2/`.)*

Optional integrity check in PowerShell against the official `SHA256SUMS` published on the download page:

```powershell
Get-FileHash C:\VMs\ISOs\ubuntu-26.04-live-server-amd64.iso -Algorithm SHA256
```

### 1.3 Configure the Host-Only Virtual Network

Set up the `192.168.56.0/24` virtual LAN once:

1. Open **Oracle VirtualBox**.
2. Go to **File → Tools → Network Manager** (or click the **Tools** icon → **Network**).
3. Select the **Host-Only Networks** tab.
4. If `VirtualBox Host-Only Ethernet Adapter` is absent, click **Create**.
5. Select it → **Adapter → Configure Adapter Manually**:
   - **IPv4 Address:** `192.168.56.1`
   - **IPv4 Network Mask:** `255.255.255.0`
6. Switch to the **DHCP Server** tab and either **uncheck Enable Server** (recommended since both VMs use static private IPs) or ensure the range starts at `192.168.56.100`–`192.168.56.254` so it never collides with `.11` or `.12`.
7. Click **Apply**.

### 1.4 Create Both Virtual Machines

#### Create `ubuntu-node`

1. Click **New**:
   - **Name:** `ubuntu-node`
   - **Folder:** your VM storage path (e.g., `C:\VMs\`)
   - **ISO Image:** browse to `ubuntu-26.04-live-server-amd64.iso`
   - **CRITICAL:** Check **`[X] Skip Unattended Installation`**. *(Leaving it unchecked skips manual partitioning and breaks Adapter 2 static configuration.)*
2. Click **Next → Hardware**:
   - **Base Memory:** `3072 MB` – `4096 MB` (`2048 MB` on 8 GB hosts)
   - **Processors:** `2`
   - *(Optional)* **Enable EFI (special OSes only):** check this if you want to explore UEFI `/boot/efi/` layouts; leave unchecked for standard BIOS. Both work for all LFCS tasks.
3. Click **Next → Hard Disk**:
   - Select **Create a Virtual Hard Disk Now**
   - **Disk Size:** `25.00 GB`
   - Leave **Pre-allocate Full Size** unchecked (dynamic allocation).
4. Click **Next → Finish**.
5. Select `ubuntu-node` and click **Settings** to complete hardware setup:
   - **System → Motherboard:** uncheck **Floppy** in Boot Order (keep **Optical** and **Hard Disk** checked).
   - **System → Processor:** confirm `2` CPUs, check **Enable PAE/NX**, and check **Enable Nested VT-x/AMD-V** if selectable (required only if booting nested KVM guests).
   - **Display → Screen:** set Video Memory to `16 MB`, Graphics Controller `VMSVGA`.
   - **Audio:** uncheck **Enable Audio** (saves overhead on headless servers).
   - **Storage → Controller: SATA:**
     1. Click the **Add Hard Disk** icon next to `Controller: SATA` → **Create** → **VDI** → **Dynamically allocated** → **`5.00 GB`** → name it `ubuntu-disk2.vdi` → **Choose**.
     2. Repeat once more to create a second separate `5.00 GB` disk named `ubuntu-disk3.vdi`. *(Never attach the same `.vdi` file to two different VMs.)*
   - **Network:**
     - **Adapter 1:** Enabled, Attached to **NAT**, Cable Connected checked.
     - **Adapter 2:** Check **Enable Network Adapter**, Attached to **Host-Only Adapter**, Name `VirtualBox Host-Only Ethernet Adapter`. Expand **Advanced** → set **Promiscuous Mode: Allow VMs**, and keep Cable Connected checked.
6. Click **OK**.

#### Create `rocky-node`

Repeat the exact steps above with these changes:
- **Name:** `rocky-node`
- **ISO Image:** `Rocky-10-latest-x86_64-minimal.iso` (or `AlmaLinux-10-latest-x86_64_v2-minimal.iso`)
- **Skip Unattended Installation:** **Checked**
- **Hardware:** `3072 MB` – `4096 MB` RAM (`2048 MB` on 8 GB hosts), `2` vCPUs (+ Nested VT-x/AMD-V if available)
- **Storage (SATA):** `25.00 GB` main VDI + two separate `5.00 GB` dynamic VDI disks (`rocky-disk2.vdi`, `rocky-disk3.vdi`)
- **Network:** Adapter 1 **NAT**, Adapter 2 **Host-Only Adapter** (`VirtualBox Host-Only Ethernet Adapter`, Promiscuous Mode `Allow VMs`)

Continue to [Section 4](#4-installing-the-guest-operating-systems).

---

## 2. Apple macOS Setup (Intel and Apple Silicon)

### 2.1 Check Architecture and Choose a Hypervisor

Check your Mac architecture via **Apple Menu → About This Mac** (or `uname -m` in Terminal):

| Mac Chip | `uname -m` | Required Linux ISOs | Recommended Hypervisors |
| :--- | :--- | :--- | :--- |
| **Apple Silicon** (M1–M4+) | `arm64` | **`arm64` / `aarch64`** | **Oracle VirtualBox 7.2+** (Apple Silicon), **VMware Fusion**, or **UTM** |
| **Intel Mac** | `x86_64` | **`amd64` / `x86_64`** | **Oracle VirtualBox 7.2+** (Intel) or **VMware Fusion** |

- **Oracle VirtualBox 7.2+:** Closest match to the Windows/Linux VirtualBox steps, using `vboxnet0` for Host-Only networking.
- **VMware Fusion** (free for personal, educational, and commercial use from Broadcom) and **UTM** ([mac.getutm.app](https://mac.getutm.app/), free open-source): Run natively on Apple's Hypervisor framework with high speed and reliable ARM64 support.

> **macOS security permissions:** On first launch, macOS may prompt you to approve virtualization permissions or system extensions under **System Settings → Privacy & Security**. Approve them and restart the hypervisor app.

### 2.2 Download Matching ISOs

- **On Apple Silicon (`arm64` / `aarch64`):**
  - Ubuntu 26.04 LTS Server ARM64: `ubuntu-26.04-live-server-arm64.iso` (from [cdimage.ubuntu.com](https://cdimage.ubuntu.com/releases/))
  - Rocky Linux 10 Minimal AArch64: `Rocky-10-latest-aarch64-minimal.iso` (from [rockylinux.org/download](https://rockylinux.org/download))
- **On Intel Mac (`amd64` / `x86_64`):**
  - Use `ubuntu-26.04-live-server-amd64.iso` and `Rocky-10-latest-x86_64-minimal.iso` from [Section 1.2](#12-download-official-isos).

Verify downloads in macOS Terminal:

```bash
shasum -a 256 ~/Downloads/ubuntu-26.04-live-server-*.iso
```

> **Apple Silicon guest notes:** On ARM64 Linux guests, virtual serial consoles appear as `ttyAMA0` rather than `ttyS0`, and nested KVM virtualization inside a VM is available only on M3+ Macs with hypervisor support. Every core LFCS tool (`vim`, `systemd`, `lvm2`, `nftables`, `firewalld`, `nginx`, `haproxy`, `podman`) works identically.

### 2.3 Network and VM Creation on macOS

#### Path A: Oracle VirtualBox 7.2+ on macOS
1. Open **File → Tools → Network Manager → Host-Only Networks** and click **Create** to add **`vboxnet0`**.
2. Set **Adapter → Configure Adapter Manually**: IPv4 `192.168.56.1`, Mask `255.255.255.0`. Disable its DHCP server (or set range `.100–.254`).
3. Create `ubuntu-node` and `rocky-node` following the exact hardware, disk (`25 GB` + two `5 GB` dynamic VDI disks), and **Skip Unattended Installation** settings from [Section 1.4](#14-create-both-virtual-machines), choosing **`vboxnet0`** for **Adapter 2 (Host-Only Adapter)**.

#### Path B: VMware Fusion on macOS
1. Open **VMware Fusion → Settings (Preferences) → Network**, unlock the padlock, and click **`+`** to create a custom Host-Only network (`vmnet2` or similar):
   - Uncheck *Provide addresses on this network via DHCP* (or configure manually), check *Connect the host Mac to this network*, and set Subnet IP `192.168.56.0`, Subnet Mask `255.255.255.0` (so your Mac holds `192.168.56.1`).
2. Create two Custom Linux VMs (`ubuntu-node` and `rocky-node`): `2` vCPUs, `3072`–`4096 MB` RAM (`2048 MB` minimum), `25 GB` primary disk + two empty `5 GB` disks (`Customize Settings → Add Device → Hard Disk`).
3. Set **Network Adapter 1** to **Share with my Mac (NAT)** and add **Network Adapter 2** connected to your custom **`192.168.56.0` Host-Only** `vmnet`.

#### Path C: UTM on macOS (Apple Silicon)
1. Click **`+` → Virtualize → Linux** and select your ARM64 ISO.
2. Assign `3072`–`4096 MB` RAM (`2048 MB` minimum), `2` CPU cores, and `25 GB` primary storage.
3. Open VM **Settings**:
   - Under **Drives**, click **New Drive** twice to add two `5 GiB` `VirtIO` drives.
   - Keep **Network Interface 1** as **Shared Network (NAT)** and add a second network interface set to **Host Only** (if your macOS/UTM version exposes a custom subnet, assign `192.168.56.0/24`; otherwise check the subnet UTM assigns to its Host-Only bridge in *System Settings → Network* and adjust `.11`/`.12` to match that subnet).

Continue to [Section 4](#4-installing-the-guest-operating-systems).

---

## 3. Linux Setup (KVM or VirtualBox)

Running on a Linux host lets you use **KVM + `libvirt` + `virt-manager`** directly inside the kernel with near-zero overhead, or **Oracle VirtualBox** if you want identical tooling across Windows/Mac/Linux.

### 3.1 Option A: KVM and `virt-manager` (Recommended on Linux)

1. **Verify hardware virtualization and `/dev/kvm`:**
   ```bash
   grep -E 'vmx|svm' /proc/cpuinfo | head -n 2
   ls -l /dev/kvm
   ```
   *(If empty or `/dev/kvm` is missing, enable Intel VT-x or AMD SVM in BIOS/UEFI.)*

2. **Install KVM, `libvirt`, and `virt-manager`:**
   - **Ubuntu / Debian host:**
     ```bash
     sudo apt update && sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
     sudo usermod -aG libvirt,kvm "$USER"
     ```
   - **Fedora / Rocky / AlmaLinux host:**
     ```bash
     sudo dnf install -y qemu-kvm libvirt virt-install virt-manager
     sudo systemctl enable --now libvirtd 2>/dev/null || \
       sudo systemctl enable --now virtqemud.socket virtnetworkd.socket virtstoraged.socket
     sudo usermod -aG libvirt "$USER"
     ```
   - **Arch Linux host:**
     ```bash
     sudo pacman -S --needed qemu-full libvirt virt-manager dnsmasq
     sudo systemctl enable --now libvirtd
     sudo usermod -aG libvirt "$USER"
     ```
   Log out and back in (or run `newgrp libvirt`) so your user picks up the new group.

3. **Download standard `amd64` / `x86_64` ISOs** from [Section 1.2](#12-download-official-isos) into `/var/lib/libvirt/images/` (recommended so SELinux/AppArmor permissions stay clean) or `~/ISOs/`.

4. **Create the two `libvirt` networks (`default` NAT + `lab-priv` Isolated `192.168.56.0/24`):**
   ```bash
   # Start and autostart the built-in NAT network
   sudo virsh net-start default 2>/dev/null || true
   sudo virsh net-autostart default

   # Define an isolated 192.168.56.0/24 network (bridge virbr56 at 192.168.56.1, no DHCP)
   cat <<'EOF' > /tmp/lab-priv.xml
   <network>
     <name>lab-priv</name>
     <bridge name="virbr56" stp="on" delay="0"/>
     <ip address="192.168.56.1" netmask="255.255.255.0"/>
   </network>
   EOF
   sudo virsh net-define /tmp/lab-priv.xml
   sudo virsh net-start lab-priv
   sudo virsh net-autostart lab-priv
   rm -f /tmp/lab-priv.xml
   ```

5. **Host firewall check (important on Linux hosts):**
   - If your Linux host uses **`ufw`**, allow traffic on `virbr56` if SSH to `192.168.56.x` is blocked:
     ```bash
     sudo ufw allow in on virbr56 && sudo ufw allow out on virbr56
     ```
   - If your host uses **`firewalld`** (Fedora/Rocky), `libvirt` normally assigns `virbr56` to the `libvirt` zone automatically; verify with `sudo firewall-cmd --get-active-zones`.

6. **Create `ubuntu-node` and `rocky-node` in `virt-manager`:**
   - Open `virt-manager` → **File → New Virtual Machine → Local install media** → browse to your ISO.
   - Set **Memory:** `3072` – `4096 MiB` (`2048 MiB` on 8 GB hosts), **CPUs:** `2`, **Disk:** `25 GiB` (`qcow2`).
   - Check **`[X] Customize configuration before install`** → **Finish**:
     - **Overview:** Choose BIOS or UEFI (`OVMF`) if you want to practice `/boot/efi/`.
     - **CPUs → Configuration:** optionally select **host-passthrough** (enables nested KVM inside the guest).
     - Click **Add Hardware → Storage** twice to add two empty **`5 GiB` `qcow2` VirtIO disks** (`vdb`, `vdc`).
     - Verify **NIC 1** points to **`default`** (NAT).
     - Click **Add Hardware → Network**, set Network source to **`lab-priv`** (Isolated), Device model `virtio` → **Finish**.
     - Click **Begin Installation**.

### 3.2 Option B: Oracle VirtualBox on Linux

1. Install **Oracle VirtualBox 7.2.10+** from your distribution repository or [virtualbox.org](https://www.virtualbox.org/) and add your user to `vboxusers` (`sudo usermod -aG vboxusers "$USER"`, then log out and back in). *(If your Linux host boots with UEFI Secure Boot enabled, VirtualBox DKMS modules such as `vboxdrv` must be signed and enrolled via MOK during install.)*
2. Download the `amd64` / `x86_64` ISOs from [Section 1.2](#12-download-official-isos).
3. In VirtualBox **File → Tools → Network Manager → Host-Only Networks**, create **`vboxnet0`** (`192.168.56.1`, mask `255.255.255.0`, DHCP off or `.100–.254`).
4. Create `ubuntu-node` and `rocky-node` following [Section 1.4](#14-create-both-virtual-machines), selecting **`vboxnet0`** as **Adapter 2**.

---

## 4. Installing the Guest Operating Systems

Depending on your hypervisor and disk controller, Linux assigns slightly different device names:

| Hypervisor | NAT NIC | Private NIC | `25 GB` OS Disk | Two `5 GB` Empty Disks |
| :--- | :--- | :--- | :--- | :--- |
| VirtualBox | `enp0s3` | `enp0s8` | `/dev/sda` | `/dev/sdb`, `/dev/sdc` |
| KVM (`virt-manager` VirtIO) | `enp1s0` | `enp2s0` | `/dev/vda` | `/dev/vdb`, `/dev/vdc` |
| VMware Fusion / UTM | `ens*` / `enp0s1` | `ens*` / `enp0s2` | `sda` / `vda` | `sdb`/`sdc` or `vdb`/`vdc` |

Always identify disks by **size (`25 GB` vs `5 GB`)** and interfaces by **NAT lease vs unconfigured adapter**, rather than guessing device names.

### 4.1 Ubuntu 26.04 LTS Server Installation

Boot `ubuntu-node` from the Ubuntu ISO and pick **Try or Install Ubuntu Server**:

1. **Language & Keyboard:** Select preferences → **Done**.
2. **Choose type of install:**
   - Select **`Ubuntu Server`**.
   - **Do NOT choose `Ubuntu Server (minimized)`** — minimized mode strips local `man` pages and `/usr/share/doc/`, which you rely on for offline LFCS study.
3. **Network connections:**
   - Leave the first NIC (`NAT`) on DHCPv4 (should show an IP such as `10.0.2.15` or `192.168.122.x`).
   - Select the second NIC (`Host-Only` / `lab-priv`) → **Edit IPv4**:
     - **IPv4 Method:** `Manual`
     - **Subnet:** `192.168.56.0/24`
     - **Address:** `192.168.56.11`
     - **Gateway:** **LEAVE BLANK** *(CRITICAL: entering `192.168.56.1` here creates a competing default route and cuts off internet access!)*
     - **Name servers & Search domains:** leave blank
   - **Save → Done**.
4. **Proxy address & Ubuntu archive mirror:** Leave defaults → **Done**.
5. **Guided storage configuration:**
   - Keep **Use an entire disk**, and verify in the target disk dropdown that **ONLY the 25 GB disk** is selected.
   - Make sure both **5 GB disks remain completely untouched**.
   - *(Tip: On the Storage summary screen, Ubuntu Server defaults to sizing `ubuntu-lv` to roughly half of the 25 GB disk inside `ubuntu-vg`. You can leave that default or select `ubuntu-lv` → Edit to expand it to the full free space of `ubuntu-vg`—just never touch the two 5 GB disks.)*
   - Select **Done → Continue**.
6. **Profile setup:**
   - **Your name:** your name
   - **Your server's name:** `ubuntu-node`
   - **Pick a username:** personal username such as `ops` or your first name *(avoid `alice`, `bob`, `carol`, or `deploy`, since multiple labs create and delete those accounts)*
   - **Choose a password:** enter and confirm → **Done**.
7. **Upgrade to Ubuntu Pro:** Select **Skip for now** → **Continue**.
8. **SSH Setup:**
   - **Check `[X] Install OpenSSH server`** (mandatory for SSH access from your host terminal).
   - Leave SSH identity import off → **Done**.
9. **Featured Server Snaps:** Skip all → **Done**.
10. When installation completes, choose **Reboot Now**. If prompted `Please remove the installation medium, then press ENTER`, confirm the `.iso` is ejected from the VM's optical drive and press `Enter`.

### 4.2 Rocky Linux 10 or AlmaLinux 10 Installation

Boot `rocky-node` from the Rocky Linux 10 (or AlmaLinux 10) Minimal ISO:

1. **Language & Keyboard:** Choose preferences → **Continue**.
2. **Time & Date:** Pick your region/city and ensure **Network Time** is **ON** → **Done**.
3. **Software Selection:** Keep **Minimal Install** → **Done**.
4. **Installation Destination:**
   - Click **Installation Destination**.
   - Ensure **ONLY the 25 GB disk** has a checkmark `[X]`.
   - Ensure both **5 GB disks are UNCHECKED** so they stay raw and unformatted.
   - Keep **Automatic** storage configuration → **Done**.
5. **Network & Host Name:**
   - Enter `rocky-node` in **Host Name** at the bottom and click **Apply**.
   - Select the first interface (`NAT`) → toggle it **ON** (top-right) and verify it pulls a NAT IP.
   - Select the second interface (`Host-Only` / `lab-priv`) → toggle it **ON** → click **Configure... → IPv4 Settings**:
     - **Method:** `Manual`
     - Click **Add**:
       - **Address:** `192.168.56.12`
       - **Netmask:** `255.255.255.0`
       - **Gateway:** **LEAVE BLANK** *(do not put `192.168.56.1` here)*
     - **Save → Done**.
6. **Root Password:** Set a strong root password (keep *Allow root SSH login with password* unchecked) → **Done**.
7. **User Creation:**
   - Enter your admin username (again, avoid `alice`, `bob`, `carol`, `deploy`).
   - **Check `[X] Make this user administrator`** (adds your user to `wheel` for `sudo`).
   - Set password → **Done**.
8. Click **Begin Installation**, then **Reboot System** once complete. (If the VM boots back into the installer menu, power it off, detach the `.iso` from the optical drive, and start it again.)

---

## 5. SSH Workflow and Post-Install Verification

Doing all labs over SSH from your host terminal gives you clean font scaling, scrollback, and copy/paste (`Ctrl+Shift+C`/`V` or `Cmd+C`/`V`). Save the hypervisor window strictly for GRUB boot recovery and virtual console (`tty3`–`tty4`) exercises.

### 5.1 Connect from Your Host Terminal

Open **Windows Terminal** (Windows 11) or **Terminal** (macOS/Linux) with both VMs running:

```bash
ssh <your_user>@192.168.56.11
```
```bash
ssh <your_user>@192.168.56.12
```

*(Optional time-saver)* Authorize your host SSH key and add short aliases in `~/.ssh/config` (on Windows: `%USERPROFILE%\.ssh\config`) before snapshotting:

1. Generate an Ed25519 key if you do not have one yet:
   ```bash
   ssh-keygen -t ed25519
   ```
2. Copy the public key to both VMs:
   - **macOS / Linux:**
     ```bash
     ssh-copy-id <your_user>@192.168.56.11
     ssh-copy-id <your_user>@192.168.56.12
     ```
   - **Windows 11 (PowerShell):**
     ```powershell
     type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <your_user>@192.168.56.11 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
     type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <your_user>@192.168.56.12 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
     ```
3. Add shortcuts in `~/.ssh/config` (`chmod 600` on macOS/Linux):
   ```text
   Host ubuntu-node
       HostName 192.168.56.11
       User <your_user>

   Host rocky-node
       HostName 192.168.56.12
       User <your_user>
   ```
   Now `ssh ubuntu-node` and `ssh rocky-node` connect immediately.

### 5.2 Update Packages and Verify Readiness

Run these checks with **both** VMs powered on. *(Later, when running domain exams or global simulations, execute `/var/tmp/verify_*.sh` scripts with `sudo` if any check invokes `su -` or reads restricted files.)*

On **`ubuntu-node` (`192.168.56.11`)**:

```bash
# 1. Verify network, default route, DNS, internet, and peer connectivity
ip -br addr
ip route show default                      # Must go via NAT gateway, NOT 192.168.56.1
ping -c 2 1.1.1.1                          # Internet check
getent hosts archive.ubuntu.com            # DNS resolution check
ping -c 2 192.168.56.12                    # Cross-VM check

# 2. Verify both 5G secondary disks are completely empty and unmounted
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT

# 3. Update system and install baseline tools required from Module 00 onward
sudo apt update && sudo apt upgrade -y
sudo apt install -y vim nano tmux jq curl git man-db info

# 4. Verify offline manuals and reboot onto updated kernel
sudo mandb -q
man -k crontab >/dev/null && echo "UBUNTU_READY"
sudo reboot
```

On **`rocky-node` (`192.168.56.12`)**:

```bash
# 1. Verify network, default route, DNS, internet, and peer connectivity
ip -br addr
ip route show default                      # Must go via NAT gateway, NOT 192.168.56.1
ping -c 2 1.1.1.1                          # Internet check
getent hosts rockylinux.org                # DNS resolution check (or almalinux.org)
ping -c 2 192.168.56.11                    # Cross-VM check

# 2. Verify both 5G secondary disks are completely empty and unmounted
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT

# 3. Update system and install baseline tools
sudo dnf upgrade -y
sudo dnf install -y vim-enhanced nano tmux jq curl git man-db info bash-completion

# 4. Confirm SELinux, offline manuals, and reboot onto updated kernel
getenforce                                 # Must output Enforcing
sudo mandb -q
man -k crontab >/dev/null && echo "ROCKY_READY"
sudo reboot
```

---

## 6. Taking Your Clean Base and `pre-mocks` Snapshots

Labs intentionally break `/etc/fstab`, interrupt GRUB, lock accounts, and overwrite firewall rules. Take a clean snapshot right now so you can reset in seconds.

1. Log back in once both VMs finish rebooting from Section 5.2, confirm `uname -r` and `ip -br addr` look clean, and power down both VMs gracefully:
   ```bash
   sudo poweroff
   ```
   *(Powering off before snapshotting produces smaller, cleaner snapshots with no RAM dump overhead.)*
2. Take a snapshot named **`clean-base`** on both `ubuntu-node` and `rocky-node`:
   - **VirtualBox:** Select VM → **Snapshots → Take** → `clean-base`.
   - **VMware Fusion:** **Virtual Machine → Snapshots → Take Snapshot** → `clean-base`.
   - **KVM (`virt-manager`):** Open VM → **Manage VM Snapshots** icon → **`+`** → `clean-base` (or `sudo virsh snapshot-create-as ubuntu-node clean-base` / `rocky-node`).
   - **UTM:** Duplicate the clean `.utm` bundle folder (or use UTM snapshot controls if available for your disk format).
3. **Optional `pre-mocks` snapshot (recommended before `99-global-exams/`):** once you finish modules `00`–`06` and want to run the 2-hour mock exams without losing 10–15 minutes of exam clock installing packages, restore `clean-base`, run the one-time setup commands inside **[`99-global-exams/README.md`](99-global-exams/README.md)** (which also pre-pull `docker.io/library/nginx:latest` and leave ports `80`/`443` free), power off, and save a second snapshot named **`pre-mocks`**.
4. **Study rule:** Take quick checkpoint snapshots before risky domains (`04-storage`, `05-operations-deployment`, `06-networking`), and delete old intermediate snapshots periodically so they do not bloat your SSD.

---

## 7. Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `192.168.56.x` works via SSH, yet `apt`/`dnf` and `ping 1.1.1.1` fail | Gateway `192.168.56.1` was accidentally entered on Adapter 2 | Remove the gateway on Adapter 2 (`netplan` on Ubuntu, `nmcli` on Rocky) so default routing uses Adapter 1 (`NAT`) |
| Host terminal cannot SSH to `192.168.56.11` or `.12` | OpenSSH unchecked during Ubuntu install, Adapter 2 down, or host firewall blocking virtual bridge | Verify `ip -br addr` and `systemctl status ssh`/`sshd` in the VM console; ensure Host-Only (`192.168.56.1`) is enabled and allowed in host firewall (`virbr56` on Linux hosts) |
| SSH prints `REMOTE HOST IDENTIFICATION HAS CHANGED` after restoring a snapshot or reinstalling | Your host `~/.ssh/known_hosts` cached the old VM host key | Clear the stale fingerprint: `ssh-keygen -R 192.168.56.11` (or `.12`), then reconnect |
| VM boots back into the installer after installation finishes | ISO is still mounted in the optical drive | Power off the VM, detach the `.iso` in VM storage settings, and boot again |
| `man ls` shows missing documentation on Ubuntu | Installed `Ubuntu Server (minimized)` instead of standard `Ubuntu Server` | Reinstall choosing standard `Ubuntu Server` (or run `sudo unminimize` if available) |
| One of the `5 GB` disks shows partitions or LVM headers | Extra disk was checked during OS installation | Verify with `lsblk` that it does not hold `/` or `/boot`, then wipe with `sudo wipefs -a /dev/<disk>` |
| Rocky 10 fails to boot (`CPU does not support x86-64-v3`) | Older CPU or host hypervisor compatibility mode (e.g., Windows Hyper-V/Memory Integrity under VirtualBox) hides `x86-64-v3` flags | Use **`AlmaLinux-10-latest-x86_64_v2-minimal.iso`** (100% compatible with all labs), or adjust hypervisor settings on your host |
| VirtualBox on Linux fails to start VMs (`Kernel driver not installed`) | Missing kernel headers or Secure Boot blocking unsigned `vboxdrv` module | Install `linux-headers` / `kernel-devel` and either enroll MOK for `vboxdrv` or switch to native KVM ([Section 3.1](#31-option-a-recommended-kvm-and-virt-manager)) |

> **Still stuck?** Copy the exact command or error message you see on screen and ask an AI assistant—host-specific virtualization quirks usually have a two-line fix.