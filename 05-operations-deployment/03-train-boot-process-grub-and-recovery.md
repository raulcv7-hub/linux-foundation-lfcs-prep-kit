# Lab: Boot Process, Firmware/UEFI, GRUB2, `dracut`, Recovery, and Hardware Triage

Take clean hypervisor snapshots of **both** `ubuntu-node` (Ubuntu 26.04 LTS) and `rocky-node` (Rocky / AlmaLinux 10) before starting. Use the VM's direct display console (not SSH) for Parts 1–3. **Never** run `grub2-install` or overwrite `/boot/efi/EFI/*/grub.cfg` on UEFI `rocky-node`.

---

## Part 1 — Firmware, `initramfs` (`dracut`), Shutdowns, and Targets

1. Check firmware mode on both VMs (`[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS`), list `/boot/` (`vmlinuz-*`, `initrd*`/`initramfs*`, `grub/` vs `grub2/`), and inspect `/boot/loader/entries/*.conf` on `rocky-node`. If UEFI, run `sudo efibootmgr -v` (and `mokutil --sb-state` if installed).
2. Inspect your active `initramfs` contents on **both** VMs using `dracut` tools:
   ```bash
   sudo lsinitrd -m | head -n 30
   sudo lsinitrd | grep -E 'etc/(fstab|lvm|mdadm|crypttab|systemd)' | head -n 20
   ```
   Confirm `ubuntu-node` `update-initramfs` invokes `dracut` (`which dracut`, `cat "$(command -v update-initramfs)" 2>/dev/null || true`, and test `sudo dracut -f --verbose | tail -n 15`).
3. Check `systemctl get-default`, queue `sudo shutdown -r +15 "Lab test"`, then cancel immediately with `sudo shutdown -c`. Inspect `sysctl kernel.sysrq`.
4. Reboot via VM console, interrupt GRUB (`Esc` or `Shift`), press `e`, append `systemd.unit=emergency.target` to the `linux` line, and press `Ctrl+X`. Authenticate, confirm `findmnt /` is mounted `ro`, non-root `/etc/fstab` filesystems are unmounted, and writing to `/var/log/ro_test` fails (`Read-only file system`). Reboot normally.

---

## Part 2 — GRUB2 and BLS Configuration

1. Inspect `/etc/default/grub` and `/etc/grub.d/` on both VMs.
2. **On `ubuntu-node`:** back up `/etc/default/grub` to `/var/tmp/grub.ubuntu.bak`, set `GRUB_TIMEOUT=8` and append `lab_grub_test=1` to `GRUB_CMDLINE_LINUX`, run `sudo update-grub`, reboot, confirm `lab_grub_test=1` inside `/proc/cmdline`, then restore `/var/tmp/grub.ubuntu.bak` and run `sudo update-grub`.
3. **On `rocky-node`:** inspect `sudo grubby --info=ALL` and `sudo grubby --default-kernel`. If UEFI, read `/boot/efi/EFI/rocky/grub.cfg` (or `almalinux/`) read-only verifying it is merely a redirect stub pointing to `/boot/grub2/grub.cfg`.
4. Append `lab_grub_test=1` via `sudo grubby --update-kernel ALL --args="lab_grub_test=1"`, confirm `/boot/loader/entries/*.conf` updated, reboot, check `/proc/cmdline`, then remove it with `sudo grubby --update-kernel ALL --remove-args="lab_grub_test=1"`. Inspect `man 8 grub2-mkconfig` for `--update-bls-cmdline`.

---

## Part 3 — Boot Disaster Recovery and Hardware / Bus Diagnostics

1. **Forgotten password via `rd.break` (`rocky-node`):** create test user `reset_rk` with a random unknown password (`printf 'reset_rk:%s\n' "Tmp$(date +%s)!" | sudo chpasswd`). Reboot via VM console, interrupt GRUB (`e`), append `rd.break` to `linux`, press `Ctrl+X`, remount `/sysroot` read-write, `chroot /sysroot`, reset `reset_rk` password to `LabBoot!26`, run `touch /.autorelabel`, exit twice, wait for relabel, log in with `LabBoot!26`, and verify `ls -Z /etc/shadow` still shows **`shadow_t`**.
2. **Forgotten password via `rw init=/bin/bash` (`ubuntu-node`):** create disposable `reset_ub` with a random unknown password. Reboot via console, interrupt GRUB (`e`), change `ro` to `rw`, append `init=/bin/bash`, press `Ctrl+X`. Inside PID 1 `bash`, run `passwd reset_ub` (`LabBoot!26`), test running bare `reboot` (`Failed to talk to init daemon`), then run `sync && /sbin/reboot -f` and verify login with `LabBoot!26`.
3. **Broken `/etc/fstab` recovery:** back up `/etc/fstab` to `/etc/fstab.lab_bak`, append `UUID=00000000-1111-2222-3333-444444444444 /mnt/broken_lab ext4 defaults 0 0`, reboot via console, observe drop into `emergency.target`, log in, diagnose with `journalctl -xb | grep -iE 'mount|fstab|00000000'` and `findmnt --verify`, run `mount -o remount,rw /`, remove the broken entry, run `systemctl daemon-reload && mount -a`, and reboot cleanly.
4. **Interactive `grub>` shell:** interrupt GRUB, press `c`, run `ls` and `ls (hd0,gpt...)/boot/grub/` (or `grub2/`), then return with `normal` / `Esc`.
5. **Hardware, PCI/USB drivers, and disk SMART diagnostics:** install `smartmontools` if missing (`nvme-cli` if NVMe), inspect:
   - `dmesg -T -l err,crit` and `journalctl -k | grep -iE 'I/O error|mce|edac'`
   - `lspci -k | grep -A 3 -iE 'sata|nvme|scsi|virtio|ethernet'`
   - `lsusb` and `sudo dmidecode -t bios -t memory | head -n 45`
   - `sudo smartctl -H /dev/sda` (or `vda` / `sudo nvme smart-log /dev/nvme0`) and `sudo smartctl -a /dev/sda | head -n 45`.

---

## Cleanup Checklist

```bash
# On ubuntu-node:
sudo userdel -r reset_ub 2>/dev/null || true
sudo rm -f /etc/fstab.lab_bak /var/tmp/grub.ubuntu.bak

# On rocky-node:
sudo userdel -r reset_rk 2>/dev/null || true
sudo rm -f /etc/fstab.lab_bak
sudo findmnt --verify
```