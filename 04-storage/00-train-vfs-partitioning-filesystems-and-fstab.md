# Lab: Virtual File System (VFS), Block I/O, Partitioning, Filesystems, and `/etc/fstab`

Always inspect `lsblk` before every `fdisk`, `gdisk`, `parted`, `wipefs`, or `mkfs` command. Operate strictly on your unused 5 GiB secondary disk (`<DISK>`, e.g. `/dev/sdb` or `/dev/vdb`), never on your OS root disk. Take a VM snapshot before Part 4.

---

## Pre-Lab Disk Check

1. Identify `<DISK>` via `lsblk -o NAME,SIZE,TYPE,PTTYPE,FSTYPE,MOUNTPOINT` and `cat /proc/partitions` confirming zero active mount points.
2. Inspect `/dev/disk/` (`by-uuid`, `by-label`, `by-id`, `by-partuuid`, `by-path`), compare `findmnt` tree output against raw `/proc/mounts`, and inspect block queue parameters:
   ```bash
   d=$(basename <DISK>)
   cat /sys/block/"$d"/queue/{scheduler,physical_block_size,logical_block_size,rotational}
   ```

---

## Part 1 — VFS, `tmpfs`, Bind Mounts, Loop Devices, and Busy Unmounts

1. Mount a `tmpfs` at `/mnt/lab_ramcache` (`size=128M,mode=1777`). Verify via `findmnt` and `df -hT`. Write 64 MiB (`ok.bin`) cleanly, then attempt 80 MiB (`overflow.bin`) confirming `ENOSPC`. Unmount `/mnt/lab_ramcache`.
2. Create `/srv/lab_vfs_src/hello.txt` and `/mnt/lab_vfs_bind`. Bind-mount `/srv/lab_vfs_src` -> `/mnt/lab_vfs_bind`, create `created_via_bind.txt` inside the bind mount, and confirm identical inodes (`ls -li`) on both sides. Unmount `/mnt/lab_vfs_bind`.
3. Create 64 MiB `/var/tmp/lab_loop.img`, format `ext4`, mount `-o ro,loop` at `/mnt/lab_iso_test`, verify writes fail (`EROFS` — `Read-only file system`), then unmount.
4. Re-mount `/var/tmp/lab_loop.img` read-write, `cd /mnt/lab_iso_test` in `tmux` Pane 1, attempt `sudo umount /mnt/lab_iso_test` from Pane 2 (`target is busy`), diagnose via `sudo lsof +D /mnt/lab_iso_test` and `sudo fuser -vm /mnt/lab_iso_test`, `cd /`, and unmount cleanly.

---

## Part 2 — MBR (`dos`) vs. GPT (`gpt`) Partitioning

*(Substitute `<DISK>` with your verified disposable 5 GiB disk.)*

1. Run `sudo wipefs -a <DISK>`. With `sudo fdisk <DISK>`, build an MBR (`dos`) table: 3 primary partitions (`500M` each), extended partition `4` covering remainder, logical partition `5` (`500M`). Set partition `2` to type `82` (swap) and `3` to `8e` (LVM). Write (`w`), run `sudo partprobe <DISK> && sudo udevadm settle`, and inspect `lsblk <DISK>` and `cat /proc/partitions`.
2. Launch `sudo gdisk <DISK>` to view its MBR-to-GPT warning, then quit safely (`q`).
3. Wipe `<DISK>` again and create aligned GPT via `sudo parted -s -a optimal <DISK>`:
   - `mklabel gpt`
   - Part 1 (`appdata`): `ext4`, `1MiB` to `1536MiB`
   - Part 2 (`xfsdata`): `xfs`, `1536MiB` to `3072MiB`
   - Part 3 (`esp`): `fat32`, `3072MiB` to `3328MiB` (leave trailing space for Part 3 growth!)
   Verify `align-check optimal` on 1, 2, and 3; run `partprobe` + `udevadm settle`; inspect `lsblk -o NAME,SIZE,TYPE,PTTYPE,PARTUUID,UUID <DISK>` and `sudo file -sL <DISK>1`.

---

## Part 3 — Filesystems, Internals, Reflinks, Resizing, and Repair

1. Format `<DISK>1` (`ext4`, `-L APP_EXT4 -m 1`), `<DISK>2` (`XFS`, `-L DATA_XFS`), and `<DISK>3` (`vfat`, `-F 32 -n LAB_ESP`). Run `mkfs.xfs` again *without* `-f` to see overwrite protection, then clean with `-f`. Inspect `sudo blkid <DISK>1 <DISK>2 <DISK>3`.
2. **Inspect `ext4` internals (`<DISK>1`):** inspect `sudo dumpe2fs -h <DISK>1 | head -n 40` (block size, block groups, inode count, journal features) and `sudo tune2fs -l <DISK>1` (default mount options, `Default mount options: ... acl`). Relabel to `APP_TUNED`, regenerate UUID (`-U random`), confirm UUID changed in `blkid`, and set reserved blocks to `2%`.
3. **Inspect `XFS` internals + `reflink` (`<DISK>2`):** mount at `/mnt/lab_xfs`, run `xfs_info /mnt/lab_xfs` (record `agcount` and `reflink=1`). Test `dd if=/dev/zero of=/mnt/lab_xfs/src.bin bs=1M count=64 conv=fdatasync`, copy via `cp --reflink=auto /mnt/lab_xfs/src.bin /mnt/lab_xfs/clone.bin`, and verify `df -Pm /mnt/lab_xfs` consumed near **0 extra MiB**! Verify `xfs_admin -L` refuses while mounted, unmount, relabel to `XFS_TUNED`, run `-U generate`, and confirm in `blkid`.
4. Mount `<DISK>1` at `/mnt/lab_ext4`, test `chattr +i` on `immutable.txt` and `chattr +a` on `appendonly.log` (verify `lsattr` and `root` restrictions), clear both flags (`-i`, `-a`), and delete both files.
5. Remove partition `3` (`sudo parted -s <DISK> rm 3`). With `<DISK>2` mounted at `/mnt/lab_xfs`, expand partition `2` to `100%` (`resizepart 2 100% && sudo partx -u <DISK>`), verify `lsblk` vs `df -h` mismatch, then grow online with `sudo xfs_growfs /mnt/lab_xfs` and verify `df -h`.
6. On unmounted `500M` `ext4` image `/var/tmp/lab_shrink.img`: `e2fsck -f -y`, shrink offline to `350M` (`resize2fs`), expand image file (`truncate -s 700M`), attach loop, and grow with `resize2fs`. Unmount and detach.
7. Unmount `<DISK>1` and `<DISK>2`: run `e2fsck -f -y <DISK>1` (inspect backup superblocks with `mke2fs -n <DISK>1`) and `xfs_repair -n <DISK>2` followed by `xfs_repair <DISK>2`.

---

## Part 4 — Persistent Mounting (`/etc/fstab` and `systemd`)

1. Back up `/etc/fstab` to `/var/tmp/fstab.lab_bak`, then persist:
   - `<DISK>1` (`ext4`) by `UUID=` at `/mnt/lab_ext4` (`defaults,noexec,nosuid,nodev,nofail,x-systemd.device-timeout=10s`, `0 2`)
   - `<DISK>2` (`XFS`) by `UUID=` at `/mnt/lab_xfs` (`defaults,noatime,nofail,x-systemd.device-timeout=10s`, `0 0`)
   - Bind mount `/srv/lab_vfs_src` -> `/mnt/lab_vfs_bind` (`none bind 0 0`)
2. Run all four checks: `sudo findmnt --verify --verbose` -> `sudo systemctl daemon-reload` -> `sudo mount -a` -> `findmnt /mnt/lab_ext4 /mnt/lab_xfs /mnt/lab_vfs_bind`, and inspect generated `.mount` units inside `/run/systemd/generator/`.
3. Place `0755` script `/mnt/lab_ext4/hi.sh` and confirm direct execution fails (`noexec` -> `Permission denied`) while `sh /mnt/lab_ext4/hi.sh` works.
4. Reboot and confirm all three mounts persisted with identical options.
5. Check unit naming for `/mnt/lab_native` via `systemd-escape -p --suffix=mount /mnt/lab_native`.

---

## Part 5 — Hardened Data Volume Provisioning Drill

Format a 256 MiB loopback image `/var/tmp/lab04_final.img` as `ext4` (`SECURE_DATA`, `1%` reserve), persist in `/etc/fstab` by `UUID=` at `/srv/secure_data` (`loop,noexec,nosuid,nodev,nofail`), run `findmnt --verify`, `daemon-reload`, and `mount -a`, verify `noexec` blocks a `0755` script inside `/srv/secure_data`, and check `findmnt /srv/secure_data`.

---

## Cleanup Checklist

```bash
sudo umount /srv/secure_data /mnt/lab_ext4 /mnt/lab_xfs /mnt/lab_vfs_bind /mnt/lab_iso_test /mnt/lab_ramcache 2>/dev/null || true
sudo cp /var/tmp/fstab.lab_bak /etc/fstab 2>/dev/null || true
sudo systemctl daemon-reload
sudo findmnt --verify
sudo rm -rf /mnt/lab_* /srv/lab_vfs_src /srv/secure_data /var/tmp/lab_loop.img /var/tmp/lab_shrink.img /var/tmp/lab04_final.img /var/tmp/fstab.lab_bak
sudo wipefs -a <DISK>
```