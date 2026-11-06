# Boot Process, Firmware/UEFI, GRUB2, `dracut`, Recovery, and Hardware Triage

## 1. Linux Boot Pipeline, Shutdown Controls, and Operating Targets

Pinpointing why a Linux machine fails to start requires knowing exactly which component owns each handoff between power-on and login prompt:

```text
1. Firmware: BIOS MBR (LBA 0) OR UEFI ESP (/boot/efi/EFI/<distro>/shimx64.efi -> grubx64.efi)
       │
       ▼
2. Bootloader: GRUB2 reads /boot/grub/grub.cfg (Ubuntu) OR /boot/grub2/grub.cfg + /boot/loader/entries/*.conf (EL10)
       │  loads vmlinuz-* + initramfs + kernel cmdline args (man 7 kernel-command-line)
       ▼
3. Kernel + initramfs (dracut): unpacks CPIO rootfs, runs udev, loads NVMe/LVM/RAID/LUKS drivers,
       │  mounts real '/' read-only at /sysroot, runs switch_root -> /sbin/init (PID 1)
       ▼
4. PID 1 systemd: parses /etc/fstab, remounts '/' rw, mounts local/remote FS, activates default target
```

Verify active firmware mode anytime on a booted host:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "Legacy BIOS"
```

### 1.1 Under the Hood: BIOS vs. UEFI, `shim`, Secure Boot, and `dracut`

- **Legacy BIOS (`MBR`):** firmware reads strictly the first 512 bytes of the disk (`LBA 0` — 446-byte GRUB Stage 1 + 64-byte partition table + `0x55AA` signature), jumps into Stage 1.5 (`core.img`, tucked into the 1 MiB gap before sector 2048 on MBR disks or inside a dedicated 1 MiB `ef02` BIOS Boot Partition on GPT disks), then loads filesystem drivers to read `/boot/grub/` or `/boot/grub2/`.
- **UEFI + Secure Boot:** firmware understands FAT32 directly. It mounts the EFI System Partition (`ESP`, type `ef00`, mounted at `/boot/efi/`) and launches **`shimx64.efi`** (signed by Microsoft's 3rd-party UEFI CA trusted by PC firmware). `shim` verifies **`grubx64.efi`** against the distribution key or locally enrolled Machine Owner Keys (`MOK`, managed with `mokutil`), and GRUB verifies the signed kernel. Inspect firmware boot entries via `efibootmgr -v`.
- **`dracut` (`initramfs`) and `switch_root`:** because the Linux kernel image (`vmlinuz`) cannot hold drivers for every storage controller, LVM stack, software RAID, and LUKS volume without bloating memory, `dracut` packages only the needed early drivers, `udev` rules, and a minimal `systemd` inside a compressed CPIO archive (`/boot/initrd.img-<kver>` on Ubuntu 26.04 LTS; `/boot/initramfs-<kver>.img` on Rocky/AlmaLinux 10). The kernel unpacks it into volatile `rootfs`/`tmpfs`, mounts the true `/` at `/sysroot`, and invokes **`switch_root`** to replace early user space with `/sbin/init` (`systemd`).
  - Inspect what drivers and configs live inside your initramfs: `sudo lsinitrd | head -n 40` (or `sudo lsinitrd -m` for included `dracut` modules).
  - Force a specific early driver in `/etc/dracut.conf.d/custom.conf` (`add_drivers+=" nvme "`) and rebuild with **`sudo dracut -f`** (on Ubuntu 26.04 LTS, `update-initramfs` is a shim invoking `dracut --force`).

*(Extended awareness — optional outside LFCS exam scope: **`systemd-gpt-auto-generator`** can discover `/` and `swap` partitions automatically by standardized GPT type GUIDs even without `/etc/fstab`; **Unified Kernel Images (UKIs)** bundle UEFI stub + kernel + cmdline + initrd into one Secure-Boot-signed `.efi` file; **`kdump`** reserves crash memory via `crashkernel=` to capture `/proc/vmcore` on kernel panics.)*

### 1.2 Safe Shutdowns and Magic SysRq (`REISUB`)

```bash
sudo shutdown -r +10 "Planned kernel reboot"
sudo shutdown -c                             # Cancel pending shutdown
sudo shutdown -h now                         # Power off cleanly
sudo systemctl reboot                        # Or poweroff / halt
```

When SSH and text VTs freeze completely while `kernel.sysrq` is enabled (`/proc/sys/kernel/sysrq = 1`), the kernel can run emergency recovery directly from hardware keyboard interrupts (`Alt+SysRq+<Key>`) or writes to `/proc/sysrq-trigger` in strict **`REISUB`** order:

`R` (raw keyboard) -> `E` (`SIGTERM` all) -> `I` (`SIGKILL` all) -> `S` (sync dirty buffers to disk) -> `U` (remount filesystems read-only) -> `B` (immediate reboot).

*(Inside desktop VM windows, ensure the hypervisor captures the combo rather than letting your host OS intercept `Alt+SysRq+B`.)*

### 1.3 Operating Targets (`rescue.target` vs. `emergency.target`)

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl isolate multi-user.target       # Runtime switch stopping graphical units
sudo systemctl rescue                          # Warn users and drop to rescue.target
```

| Target (`systemd.unit=...`) | Root `/` state | Non-root `/etc/fstab` mounts | Basic services | Best recovery use |
| :--- | :--- | :--- | :--- | :--- |
| `multi-user.target` (`3`) | `rw` | Mounted | Yes (network, SSH) | Normal headless server boot |
| `rescue.target` (`1` / `single`) | `rw` | Attempted / mounted | Minimal `sysinit` | Broken network/daemons when `/etc/fstab` works |
| `emergency.target` | Read-only (`ro`) | **None mounted** | None (raw root shell) | Broken `/etc/fstab`, corrupt filesystems, or hangs blocking `rescue.target` |

---

## 2. GRUB2, Boot Loader Specification (BLS), and Boot Protection

Never edit generated `grub.cfg` files directly — kernel upgrades regenerate and overwrite them. Modify `/etc/default/grub` (`GRUB_TIMEOUT`, `GRUB_DEFAULT`, `GRUB_CMDLINE_LINUX`, `GRUB_CMDLINE_LINUX_DEFAULT`) or `/etc/grub.d/`, then regenerate using distribution tooling:

- **Ubuntu 26.04 LTS:**
  ```bash
  sudo update-grub               # Runs grub-mkconfig -o /boot/grub/grub.cfg
  sudo dracut -f                 # Rebuild initramfs (24.04 used update-initramfs -u)
  ```
- **Rocky / AlmaLinux 10:**
  Individual kernel entries live as BLS snippets in `/boot/loader/entries/*.conf`. Use **`grubby`** for day-to-day kernel arguments and default kernel selection:
  ```bash
  sudo grubby --info=ALL
  sudo grubby --default-kernel
  sudo grubby --set-default /boot/vmlinuz-<working-ver>
  sudo grubby --update-kernel ALL --args="psi=1"
  sudo grubby --update-kernel ALL --remove-args="quiet"
  sudo dracut -f                 # Add --regenerate-all to rebuild every installed kernel
  ```
  **Two critical Rocky / AlmaLinux 10 `grub2-mkconfig` traps:**
  1. On UEFI hosts, `/boot/efi/EFI/rocky/grub.cfg` (or `almalinux/`) is a tiny pointer stub redirecting to `/boot/grub2/grub.cfg`. **Never** run `grub2-mkconfig -o /boot/efi/EFI/rocky/grub.cfg` or you overwrite the redirect stub and stop new kernel updates from appearing!
  2. When manually editing `/etc/default/grub` on EL9.3+ / EL10, plain `grub2-mkconfig -o /boot/grub2/grub.cfg` leaves `/boot/loader/entries/*.conf` untouched unless you add **`--update-bls-cmdline`**:
     ```bash
     sudo grub2-mkconfig -o /boot/grub2/grub.cfg --update-bls-cmdline
     ```

**Bootloader password protection:** run `sudo grub2-setpassword` on Rocky/AlmaLinux 10 (creates `/boot/grub2/user.cfg`); on Ubuntu, hash with `grub-mkpasswd-pbkdf2`, add to `/etc/grub.d/40_custom`, and run `sudo update-grub` (keep `--unrestricted` on normal menu entries so unattended reboots do not stall asking for a password).

---

## 3. Boot, Filesystem, and Hardware Failure Recovery

Interrupt GRUB2 at boot (`Esc` on UEFI, hold `Shift` on BIOS), highlight the desired kernel entry, and press **`e`**. Locate the line starting with `linux` (frequently wraps across lines ending in `ro quiet ...`), edit in RAM, and boot once with **`Ctrl+X`** (or `F10`).

### 3.1 Forgotten Password Recovery (`rd.break` vs. `rw init=/bin/bash`)

- **Method 1 — `rd.break` (Rocky / AlmaLinux 10 under `dracut`):**
  1. Append `rd.break` to the end of the `linux` line and press `Ctrl+X`.
  2. Inside the `initramfs` rescue shell, remount `/sysroot` read-write and `chroot` into it:
     ```bash
     mount -o remount,rw /sysroot
     chroot /sysroot
     passwd root
     ```
  3. **Mandatory SELinux relabeling:** because `passwd` writes a brand-new `/etc/shadow` inode while SELinux policy is unloaded inside `initramfs`, the file lacks `shadow_t`. Enforcing SELinux rejects logins after reboot unless relabeled:
     - Reliable standard step: run `touch /.autorelabel` inside `/sysroot` before exiting.
     - Fast single-file alternative: boot with `rd.break enforcing=0`, reset the password, run `sudo restorecon -v /etc/shadow` after multi-user boot, then `sudo setenforce 1`.
  4. Type `exit` twice to exit `chroot` and resume booting.
- **Method 2 — `rw init=/bin/bash` (Ubuntu 26.04 LTS primary recovery):**
  1. Change `ro` to `rw` on the `linux` line (or run `mount -o remount,rw /` afterward) and append `init=/bin/bash`, then press `Ctrl+X`.
  2. Run `passwd <username>` (or `passwd root`).
  3. Because `bash` replaced `systemd` as PID 1, bare `reboot` fails (`Failed to talk to init daemon`). Flush dirty buffers and force reboot (or `exec /sbin/init`):
     ```bash
     sync
     /sbin/reboot -f
     ```

### 3.2 Broken `/etc/fstab` and Corrupt Filesystems

- **Broken `/etc/fstab`:** boot with `systemd.unit=emergency.target`, log in as `root`, run `mount -o remount,rw /`, diagnose via `journalctl -xb | grep -iE 'mount|fstab|fail'` and `findmnt --verify`, repair or comment out the bad entry (preferring `UUID=` plus `nofail,x-systemd.device-timeout=10s`), run `systemctl daemon-reload && mount -a`, and reboot cleanly.
- **Corrupt filesystems:** run `e2fsck -fvy /dev/sdXN` (`ext4`) or `xfs_repair -n` / `xfs_repair` (`XFS`) strictly unmounted (from `emergency.target` for non-root mounts, or from a live ISO if `/` is damaged).

### 3.3 Corrupted Bootloader and Bad Kernel Fallback

- **Interactive `grub>` prompt:** discover partitions with `ls`, find `/boot` via `ls (hd0,gpt2)/boot`, then boot manually:
  ```text
  set root=(hd0,gpt2)
  set prefix=(hd0,gpt2)/boot/grub
  insmod normal
  normal
  ```
- **Live-ISO `chroot` repair:** mount `/` at `/mnt` (plus separate `/boot` and `/boot/efi`), bind `/dev /proc /sys /run`, `chroot /mnt`, then reinstall:
  - Legacy BIOS: `grub-install /dev/sda && update-grub` (Ubuntu) or `grub2-install /dev/sda && grub2-mkconfig -o /boot/grub2/grub.cfg` (Rocky/AlmaLinux 10).
  - UEFI: `grub-install && update-grub` (Ubuntu) vs **`dnf reinstall grub2-efi shim grub2-tools grub2-common && grub2-mkconfig -o /boot/grub2/grub.cfg`** on Rocky/AlmaLinux 10 (**never** run `grub2-install` on UEFI EL10!).
- **Broken kernel update:** choose the previous working kernel from the GRUB menu, confirm `uname -r`, and pin it (`sudo grubby --set-default /boot/vmlinuz-<good>` on EL10 or `GRUB_DEFAULT=` + `update-grub` on Ubuntu).

### 3.4 Diagnosing Hardware, Bus Drivers, and Disk Failures

When filesystems abruptly drop read-only (`ro`), tasks wedge in `D` state, or spurious crashes strike:

```bash
dmesg -T -l err,crit | tail -n 30
journalctl -k | grep -iE 'I/O error|remounting filesystem read-only|nvme|ata|mce|edac|hardware error'

# Inspect PCI/USB hardware and bound kernel driver modules
lspci -k
lsusb
sudo dmidecode -t bios -t memory | head -n 40

# SATA/SAS SMART health (smartmontools)
sudo smartctl -H /dev/sda           # Overall health (PASSED vs FAILED!)
sudo smartctl -a /dev/sda           # Watch Reallocated_Sector_Ct, Current_Pending_Sector, Offline_Uncorrectable, UDMA_CRC_Error_Count
sudo smartctl -t short /dev/sda     # Non-destructive ~2-min self-test (view via -l selftest)

# NVMe SSD health (nvme-cli)
sudo nvme smart-log /dev/nvme0      # Watch critical_warning, media_errors, percentage_used
```

*(Rising `UDMA_CRC_Error_Count` with healthy sectors often flags a loose/faulty SATA cable rather than a dying platter; rising `Reallocated_Sector_Ct`, `Current_Pending_Sector`, or NVMe `media_errors` signals real media degradation — prioritize copying critical data off via `rsync` or `dd conv=noerror,sync` before risking heavy writes or `fsck`.)*

---

## 4. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| GRUB config & regeneration | `/boot/grub/grub.cfg` (`update-grub`) | `/boot/grub2/grub.cfg` + `/boot/loader/entries/*.conf` (`grubby`, `grub2-mkconfig --update-bls-cmdline`) |
| `initramfs` builder & path | `dracut` -> `/boot/initrd.img-<kver>` | `dracut` -> `/boot/initramfs-<kver>.img` |
| Primary password recovery | `rw init=/bin/bash` -> `passwd` -> `sync; /sbin/reboot -f` | `rd.break` -> `chroot /sysroot` -> `passwd` -> `touch /.autorelabel` |
| UEFI GRUB repair | `grub-install && update-grub` | `dnf reinstall grub2-efi shim grub2-tools grub2-common` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Valid root password fails after `rd.break` reset on Rocky 10 | Omitted `/.autorelabel`, leaving `/etc/shadow` without `shadow_t` | Boot `rd.break enforcing=0`, run `restorecon -v /etc/shadow`, `setenforce 1` |
| `reboot` inside `init=/bin/bash` fails | `bash` is PID 1, not `systemd` | Run `sync && /sbin/reboot -f` |
| `grub2-mkconfig` on EL10 leaves kernel args unchanged | Missing `--update-bls-cmdline` | Pass `--update-bls-cmdline` or use `grubby --update-kernel ALL` |
| Kernel update entries stop showing on UEFI Rocky 10 | Ran `grub2-mkconfig -o /boot/efi/EFI/rocky/grub.cfg` overwriting stub | Restore stub redirecting `search`/`configfile` to `/boot/grub2/grub.cfg` or reinstall `grub2-common` |
| VM drops into `dracut:/#` emergency shell unable to find LVM/LUKS | Missing early driver or stale `initramfs` | Inspect via `lsinitrd`, add driver/conf, rebuild via `sudo dracut -f` |

---

## 5. Worked End-to-End Scenario

**Situation:** A Rocky / AlmaLinux 10 server fails to reach multi-user boot because a bad `/etc/fstab` entry hangs startup, its `root` password was forgotten, and `dmesg` previously warned about I/O issues on `/dev/sda`. Recover access cleanly without breaking SELinux labels and audit disk/controller health immediately afterward.

1. Interrupt GRUB (`e`), append **`systemd.unit=emergency.target`** to the `linux` line, and press `Ctrl+X`.
2. Since `emergency.target` needs the root password (which is lost), reboot and instead append **`rd.break`** to the `linux` line (`Ctrl+X`):
   ```bash
   mount -o remount,rw /sysroot
   chroot /sysroot
   passwd root
   # Also fix the broken line inside /etc/fstab while chrooted!
   findmnt --verify
   touch /.autorelabel
   exit
   exit
   ```
3. Once relabeled and booted into `multi-user.target`, verify SELinux context, bootloader kernel args, initramfs drivers, and hardware health:
   ```bash
   getenforce
   ls -Z /etc/shadow
   sudo lsinitrd -m | head -n 20
   lspci -k | grep -A 3 -iE 'sata|nvme|scsi|virtio'
   dmesg -T -l err,crit | tail -n 20
   sudo smartctl -H /dev/sda
   sudo smartctl -a /dev/sda | grep -iE 'reallocated|pending|uncorrectable|udma_crc'
   ```

Fixing `/etc/fstab` inside the same `rd.break` chroot avoids two reboots, `touch /.autorelabel` keeps `/etc/shadow` labeled `shadow_t` under Enforcing SELinux, and checking `smartctl` + `lspci -k` isolates whether errors are media failure or cable/driver faults.

---

## 6. Offline Manual References

- `man 7 kernel-command-line`, `man 7 bootup`, `man 8 dracut`, `man 1 lsinitrd`, `man 8 switch_root`
- `man 8 grubby`, `man 8 grub2-mkconfig`, `man 8 grub-mkconfig`, `man 8 efibootmgr`, `man 8 shutdown`
- `man 8 smartctl`, `man 1 nvme-smart-log`, `man 8 lspci`, `man 8 dmidecode`