# Lab: Filesystem Quotas, Software RAID (`mdadm`), and Disk Encryption (`LUKS2`)

Run every exercise inside **`/var/tmp/lab04_adv`** (disk-backed so loop files do not consume RAM `tmpfs` on Ubuntu 26.04) using disposable image files — never risk your OS disk. Take a VM snapshot before Part 4. Verify `quota`, `xfsprogs`, `mdadm`, and `cryptsetup` are installed first.

---

## Setup Fixture

```bash
sudo rm -rf /var/tmp/lab04_adv /mnt/lab04_qext /mnt/lab04_qxfs /mnt/lab04_raid /mnt/lab04_crypt
sudo mkdir -p /var/tmp/lab04_adv /mnt/lab04_{qext,qxfs,raid,crypt}
sudo useradd -m -s /bin/bash quota_user 2>/dev/null || true

# Loopback disks for Quotas, RAID, and LUKS
sudo dd if=/dev/zero of=/var/tmp/lab04_adv/q_ext4.img bs=1M count=80 status=none
sudo dd if=/dev/zero of=/var/tmp/lab04_adv/q_xfs.img  bs=1M count=320 status=none
for n in 1 2 3 4; do
    sudo dd if=/dev/zero of="/var/tmp/lab04_adv/raid${n}.img" bs=1M count=64 status=none
done
sudo dd if=/dev/zero of=/var/tmp/lab04_adv/luks.img bs=1M count=100 status=none

sudo cp /etc/fstab /var/tmp/lab04_adv/.fstab.bak
sudo cp /etc/crypttab /var/tmp/lab04_adv/.crypttab.bak 2>/dev/null || true
```

---

## Part 1 — `ext4` Quotas (Blocks, Inodes, Soft vs. Hard, and Grace)

1. Format `/var/tmp/lab04_adv/q_ext4.img` (`mkfs.ext4 -q -O ^quota` so classic `aquota.*` behavior is exercised cleanly even if default `mke2fs.conf` enables internal quota). Mount with `-o loop,usrquota,grpquota` at `/mnt/lab04_qext`, and create `/mnt/lab04_qext/drop` (`0777`).
2. Initialize accounting with `sudo quotacheck -cugm /mnt/lab04_qext`, inspect created `aquota.*` files, and activate enforcement via `sudo quotaon -vug /mnt/lab04_qext`.
3. Assign `quota_user` limits using `sudo setquota -u quota_user 5120 8192 4 6 /mnt/lab04_qext` (`5 MiB` soft / `8 MiB` hard blocks; `4` soft / `6` hard inodes). Also inspect `sudo edquota -u quota_user` briefly (`:q` without changing).
4. As `quota_user`:
   - Write a `6 MiB` file (`soft_test.bin`): confirm write succeeds yet `sudo repquota -as /mnt/lab04_qext` flags `+` over soft block limit and starts the grace countdown!
   - Append another `3 MiB` (`> 8 MiB` hard limit): confirm kernel stops immediately (`Disk quota exceeded` / `EDQUOT`). Remove `soft_test.bin`.
   - Create `6` tiny files (`f1`–`f6`), observe `+` soft inode warning after file 5, attempt creating `f7` (exceeds hard inode limit `6`!), and confirm `EDQUOT` blocks inode creation even with ~90% free blocks!
5. Unmount `/mnt/lab04_qext` cleanly (`sudo quotaoff -vug /mnt/lab04_qext && sudo umount /mnt/lab04_qext`).

---

## Part 2 — `XFS` User and Directory Project Quotas (`xfs_quota`)

1. Format `/var/tmp/lab04_adv/q_xfs.img` (`mkfs.xfs -f`).
2. **Mount-time activation trap:** mount `/var/tmp/lab04_adv/q_xfs.img` at `/mnt/lab04_qxfs` with `-o loop` (**no `uquota`**), run `sudo mount -o remount,uquota /mnt/lab04_qxfs`, and check `sudo xfs_quota -x -c 'state' /mnt/lab04_qxfs` + `dmesg -T | tail -n 5` confirming XFS ignores `uquota` on remount! Unmount `/mnt/lab04_qxfs`.
3. Re-mount cleanly from scratch using `-o loop,uquota,pquota`, verify `sudo xfs_quota -x -c 'state' /mnt/lab04_qxfs` reports accounting and enforcement `ON`.
4. Set user limits for `quota_user`: `sudo xfs_quota -x -c 'limit bsoft=8m bhard=10m isoft=5 ihard=7 quota_user' /mnt/lab04_qxfs`. Test hitting `10 MiB` inside a writable subdir as `quota_user` (`EDQUOT`), then clean up.
5. **Directory Project Quota (`pquota`):** create `/mnt/lab04_qxfs/team_dir` (`chmod 0777`), back up `/etc/projects` and `/etc/projid` if present, register project ID `900`:
   ```bash
   echo '900:/mnt/lab04_qxfs/team_dir' | sudo tee -a /etc/projects >/dev/null
   echo 'lab_proj:900'                 | sudo tee -a /etc/projid   >/dev/null
   sudo xfs_quota -x -c 'project -s lab_proj' /mnt/lab04_qxfs
   sudo xfs_quota -x -c 'limit -p bsoft=6m bhard=8m lab_proj' /mnt/lab04_qxfs
   ```
   Verify even **`root`** cannot write a `10 MiB` file inside `/mnt/lab04_qxfs/team_dir` (`EDQUOT` enforces directory ceiling regardless of UID!), inspect `sudo xfs_quota -x -c 'report -pbih' /mnt/lab04_qxfs`, then unmount `/mnt/lab04_qxfs` and remove the test lines from `/etc/projects` and `/etc/projid`.

---

## Part 3 — Software RAID (`mdadm`: RAID1 Failover, Rebuild, and RAID5)

1. Attach `raid1.img`, `raid2.img`, `raid3.img`, and `raid4.img` to four loop devices via `losetup -f --show` (`L1`, `L2`, `L3`, `L4`).
2. Create a RAID1 array `/dev/md99` with 2 active disks + 1 spare:
   ```bash
   sudo mdadm --create /dev/md99 --level=1 --raid-devices=2 "$L1" "$L2" --spare-devices=1 "$L3" --metadata=1.2
   ```
   Watch `/proc/mdstat` until `[UU]` sync finishes (`sudo mdadm --detail /dev/md99`).
3. Format `/dev/md99` (`ext4`), mount at `/mnt/lab04_raid`, write `RAID1_ALIVE` to `flag.txt`, and record the output of `sudo mdadm --detail --scan` (check your distro's `mdadm.conf` path: `/etc/mdadm/mdadm.conf` on Ubuntu vs `/etc/mdadm.conf` on Rocky 10).
4. **Simulate disk failure and hot-spare recovery:**
   - Fail `L1`: `sudo mdadm --manage /dev/md99 --fail "$L1"`. Inspect `/proc/mdstat` (`[_U]`, automatic rebuild onto spare `L3`!).
   - Remove failed `L1`: `sudo mdadm --manage /dev/md99 --remove "$L1"`.
   - Confirm `/mnt/lab04_raid/flag.txt` remains readable throughout, wipe `L1`'s old superblock (`sudo mdadm --zero-superblock "$L1"`), and re-add `L1` as a fresh spare (`sudo mdadm --manage /dev/md99 --add "$L1"`).
5. Unmount `/mnt/lab04_raid`, stop `/dev/md99` (`sudo mdadm --stop /dev/md99`), and zero superblocks on `L1`, `L2`, `L3` (`sudo mdadm --zero-superblock`).
6. Briefly create a 3-disk **RAID 5** array (`/dev/md98`, `--level=5 --raid-devices=3 "$L1" "$L2" "$L3"`), verify usable size in `sudo mdadm --detail /dev/md98` equals `~2×` single disk (minus metadata), check `cat /proc/mdstat`, then `--stop` and `--zero-superblock` across `L1`, `L2`, `L3` and detach `L1`–`L4` (`losetup -d`).

---

## Part 4 — Disk Encryption (`LUKS2`, Keyslots, Header Backup, and `/etc/crypttab`)

1. Attach `/var/tmp/lab04_adv/luks.img` via `losetup -f --show` (`L_CRYPT`).
2. Initialize `LUKS2` (`sudo cryptsetup luksFormat "$L_CRYPT"`, type uppercase `YES` and passphrase `LabLuksPass!26`), then inspect `sudo cryptsetup luksDump "$L_CRYPT"` (verify `Version: 2`, `PBKDF: argon2id`, slot `0: luks2`, and record `UUID` via `sudo cryptsetup luksUUID "$L_CRYPT"`).
3. Back up the LUKS2 header to `/var/tmp/lab04_adv/luks_bak.hdr` (`chmod 0400`).
4. Unlock into `/dev/mapper/lab04_crypt` (`sudo cryptsetup open "$L_CRYPT" lab04_crypt`), check `sudo cryptsetup status lab04_crypt`, format inner FS as `ext4` (`-L CRYPT_INNER`), mount at `/mnt/lab04_crypt`, and write `SECRET_OK` into `data.txt`.
5. **Keyfile enrollment and `/etc/crypttab` persistence test:**
   - Generate `/var/tmp/lab04_adv/crypt.key` (`dd if=/dev/urandom bs=512 count=1`, **`chmod 0400`**), enroll into slot 1 via `sudo cryptsetup luksAddKey "$L_CRYPT" /var/tmp/lab04_adv/crypt.key`, and inspect `luksDump` confirming 2 active keyslots (`0` and `1`).
   - Compare outer `LUKS` UUID (`blkid "$L_CRYPT"`) vs inner `ext4` UUID (`blkid /dev/mapper/lab04_crypt`).
   - Unmount `/mnt/lab04_crypt` and run `sudo cryptsetup close lab04_crypt`.
   - Temporarily append to `/etc/crypttab` and `/etc/fstab` (using the **outer LUKS UUID** in `/etc/crypttab` and **inner mapper/FS UUID** in `/etc/fstab`, with `nofail`!):
     ```text
     # /etc/crypttab:
     lab04_crypt  UUID=<OUTER_LUKS_UUID>  /var/tmp/lab04_adv/crypt.key  luks,nofail
     # /etc/fstab:
     /dev/mapper/lab04_crypt  /mnt/lab04_crypt  ext4  defaults,nofail  0  0
     ```
   - Activate via `systemd-cryptsetup` without rebooting:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl start systemd-cryptsetup@lab04_crypt.service
     sudo mount -a
     cat /mnt/lab04_crypt/data.txt
     ```
6. Revoke slot `1` safely (`sudo cryptsetup luksKillSlot "$L_CRYPT" 1`, verifying slot `0` still exists!) before cleanup.

---

## Cleanup Checklist

```bash
sudo umount /mnt/lab04_crypt /mnt/lab04_raid /mnt/lab04_qxfs /mnt/lab04_qext 2>/dev/null || true
sudo systemctl stop systemd-cryptsetup@lab04_crypt.service 2>/dev/null || true
sudo cryptsetup close lab04_crypt 2>/dev/null || true
sudo cp /var/tmp/lab04_adv/.fstab.bak /etc/fstab
if [ -f /var/tmp/lab04_adv/.crypttab.bak ]; then
    sudo cp /var/tmp/lab04_adv/.crypttab.bak /etc/crypttab
else
    sudo rm -f /etc/crypttab
fi
sudo systemctl daemon-reload
sudo findmnt --verify

sudo mdadm --stop /dev/md99 /dev/md98 2>/dev/null || true
for img in /var/tmp/lab04_adv/*.img; do
    sudo losetup -j "$img" | cut -d: -f1 | xargs -r sudo losetup -d
done
sudo sed -i '/lab04_qxfs\|lab_proj/d' /etc/projects /etc/projid 2>/dev/null || true
sudo userdel -r quota_user 2>/dev/null || true
sudo rm -rf /var/tmp/lab04_adv /mnt/lab04_{qext,qxfs,raid,crypt}
```