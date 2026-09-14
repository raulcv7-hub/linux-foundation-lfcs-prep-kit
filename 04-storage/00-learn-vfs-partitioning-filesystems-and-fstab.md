# Virtual File System (VFS), Block I/O, Partitioning, Filesystems, and `/etc/fstab`

## 1. The Virtual File System (VFS), I/O Path, and In-Memory Mounts

Applications invoke uniform POSIX system calls (`openat`, `read`, `write`, `statx`) whether a target sits on an NVMe `ext4` volume, an `XFS` logical volume, a FAT32 EFI partition, a remote NFS export, or RAM. The kernel's **Virtual File System (VFS)** abstracts those differences into a single inverted tree rooted at `/` using four core kernel structures:

- **`superblock`:** metadata describing one mounted filesystem (filesystem type, block size, mount flags, root inode pointer, free-block/inode counters).
- **`inode`:** unique object inside one filesystem (file type, mode, UID/GID, `nlink`, timestamps, size, data extent pointers, `xattr`).
- **`dentry`:** cached pathname-to-inode mapping (`"sshd_config" -> inode 41921`) held in the `dentry` cache (`dcache`) so repeated path walks avoid disk reads.
- **`file`:** open file description created on `openat(2)` (access mode `O_RDONLY`/`O_APPEND`, current byte offset, pointer to `dentry`).

### 1.1 Under the Hood: From `write(2)` to Disk Platter or NVMe Flash

```text
User process calls write(fd, buf, 4096)
  │
  ▼
VFS layer (struct file -> dentry -> inode)
  │
  ▼
Page Cache (address_space)   ◄── bypassed when opened with O_DIRECT
  │ (marks page Dirty; kernel writeback flushes asynchronously unless fsync/O_SYNC)
  ▼
Filesystem driver (ext4 / xfs: allocates extents, logs metadata journal)
  │
  ▼
Block Layer (struct bio -> blk-mq multi-queue + I/O scheduler)
  │   /sys/block/<dev>/queue/scheduler: none | mq-deadline | kyber | bfq
  ▼
Device driver (nvme / virtio_blk / sd) -> physical media
```

Inspecting the active scheduler and block geometry tells you how the kernel treats a disk:

```bash
cat /sys/block/sda/queue/scheduler              # Bracketed entry [mq-deadline] or [none] is active
cat /sys/block/sda/queue/physical_block_size    # 512 or 4096 bytes
cat /sys/block/sda/queue/rotational             # 1 = spinning HDD, 0 = SSD/NVMe/virtual flash
```

*(Single-queue spinning HDDs benefit from reordering schedulers like `bfq`/`mq-deadline`; fast NVMe SSDs and hypervisor-backed virtual disks typically use `none` to avoid CPU locking overhead.)*

### 1.2 Pseudo-Filesystems and `tmpfs` vs. `ramfs`

- `procfs` (`/proc`): live kernel process and tunable tables (`/proc/mounts`, `/proc/partitions`, `/proc/swaps`, `/proc/sys/`).
- `sysfs` (`/sys`): structured view of buses, block devices (`/sys/block/`), network interfaces (`/sys/class/net/`), and driver flags.
- `devtmpfs` (`/dev`): dynamic device nodes maintained by the kernel and `systemd-udevd`, plus persistent symlinks under `/dev/disk/by-uuid/`, `by-label/`, `by-id/`, `by-partuuid/`, and `by-path/`.
- **`tmpfs` vs. `ramfs`:** `tmpfs` stores pages in Page Cache, allocates RAM only for bytes actually written, enforces a hard `size=` cap (defaults to 50% of RAM when omitted, returning `ENOSPC` safely), and swaps cold pages under pressure. `ramfs` enforces **no ceiling** and cannot swap — filling it hangs the host. Always use `tmpfs`:

```bash
sudo mkdir -p /mnt/ramcache
sudo mount -t tmpfs -o size=512M,mode=1777 tmpfs /mnt/ramcache
```

### 1.3 Bind Mounts, Loop Devices, `findmnt`, and Busy Unmounts

- **Bind mount (`mount --bind`):** attaches an existing directory tree onto a second path sharing identical underlying inodes (`--rbind` includes nested submounts):
  ```bash
  sudo mount --bind /srv/shared /var/www/shared
  # /etc/fstab: /srv/shared  /var/www/shared  none  bind  0  0
  ```
- **Loop device (`-o loop`):** exposes a regular image or ISO file as a block device `/dev/loopN`:
  ```bash
  sudo mount -o ro,loop /root/installer.iso /mnt/iso
  sudo losetup -fP --show /tmp/disk.img   # Attaches image AND scans partitions (-P -> /dev/loopXp1)
  ```
- **`findmnt`:** displays parent-child mount hierarchies clearly:
  ```bash
  findmnt                              # Full mount tree
  findmnt -T /tmp                      # Filesystem backing any path (even non-mountpoint subdirs)
  findmnt -t ext4,xfs
  sudo findmnt --verify --verbose      # Audits /etc/fstab syntax, UUIDs, options, and dirs
  ```
- **Busy unmount (`target is busy`):** verify your shell's cwd is outside the mount (`cd /`), locate open handles via `sudo lsof +D /mnt/data` or `sudo fuser -vm /mnt/data`, stop or close the holding process, and unmount cleanly. Avoid `umount -l` (lazy unmount): hiding an active mount point while writers still flush risks silent data loss or blocked `fsck`.

---

## 2. Block Device Discovery and Partitioning (MBR vs. GPT)

### 2.1 Discovery and Naming Schemes

```bash
lsblk -f
lsblk -o NAME,SIZE,TYPE,PTTYPE,PARTUUID,UUID,MOUNTPOINT
sudo blkid
cat /proc/partitions
sudo file -sL /dev/sdb1
```

Standard block device naming:
- SATA / SCSI / VirtualBox: `/dev/sda` -> `/dev/sda1`, `/dev/sda2`.
- KVM VirtIO: `/dev/vda` -> `/dev/vda1`.
- NVMe SSDs: `/dev/nvme0n1` -> `/dev/nvme0n1p1` (mandatory `p` before partition index).

### 2.2 MBR (`dos`) vs. GPT Internals

| Property | MBR (`dos` / `msdos`) | GPT (`GUID Partition Table`) |
| :--- | :--- | :--- |
| Max addressable disk | 2 TiB (32-bit LBA × 512B sectors) | > 2 TiB (64-bit LBA; ~8 ZiB theoretical) |
| Partition limit | 4 primary (or 3 primary + 1 extended containing logical `>= 5`) | 128 partitions by default (flat; no extended container) |
| Redundancy & integrity | Single sector (`LBA 0`), zero checksums | Protective MBR (`LBA 0`, type `0xEE`) + primary header/array (`LBA 1–33`) + **backup copy at disk end** + **`CRC32` checksums** |
| Persistent IDs | 32-bit disk signature only | Unique `PARTUUID` and UTF-16 `PARTLABEL` per partition |

Because GPT writes a backup header and partition table at the final sectors of the disk, `gdisk` recovery mode can rebuild a wiped primary header — and after enlarging a virtual disk image, you may see a GPT backup-position mismatch warning fixed by `sgdisk -e` or `parted`/`gdisk` rewrite.

**Alignment rule:** start partitions on **1 MiB boundaries** (`sector 2048` on 512B disks) so writes align cleanly with `4 KiB` physical sectors, SSD erase blocks, and storage array stripe widths. Common MBR hex / GPT 4-digit type codes: Linux filesystem (`83` / `8300`), swap (`82` / `8200`), LVM (`8e` / `8e00`), EFI System Partition (`ef` / `ef00`), Linux RAID (`fd` / `fd00`).

### 2.3 Partitioning Tools and Kernel Refresh

- **`fdisk /dev/sdb`:** edits both MBR (`o`) and GPT (`g`). Keeps edits strictly in memory until `w` writes (`q` discards). Keys: `n`, `t`, `d`, `p`, `w`.
- **`gdisk /dev/sdb` (interactive GPT) / `sgdisk` (CLI):** `gdisk` auto-converts MBR tables to GPT in memory at startup — press `q` immediately if unintended!
- **`parted /dev/sdb`:** **commits every command directly to disk immediately** without asking `w`. Great for deterministic scripting:
  ```bash
  sudo parted -s -a optimal /dev/sdb mklabel gpt
  sudo parted -s -a optimal /dev/sdb mkpart appdata ext4 1MiB 5GiB
  sudo parted -s -a optimal /dev/sdb mkpart lvmdata 5GiB 100%
  sudo parted -s /dev/sdb set 2 lvm on
  sudo parted /dev/sdb align-check optimal 1
  sudo parted -s /dev/sdb resizepart 1 8GiB   # Resizes partition boundary only (not filesystem!)
  ```

Always inform the kernel and wait for `/dev/disk/by-*` symlinks to settle:

```bash
sudo partprobe /dev/sdb    # Or: sudo partx -u /dev/sdb
sudo udevadm settle
```

---

## 3. Filesystem Internals: `ext4`, `XFS`, and `vfat`

| Feature | `ext4` | `XFS` | `vfat` (`FAT32`) |
| :--- | :--- | :--- | :--- |
| On-disk layout | **Block groups** (local bitmap/inode table + data) | **Allocation Groups (AGs)** (independent parallel trees) | File Allocation Table |
| Block mapping | **Extents** (contiguous runs, not legacy indirect blocks) | **B+ trees** for extents & free space | Linked cluster chain |
| Inode allocation | Fixed table set at `mkfs.ext4` (`-N` / `-i`) | Dynamic B+ tree across free space | None (directory entries) |
| Journaling | `ordered` (default), `journal`, `writeback` | Metadata intent log (internal) | None |
| CoW file clones | No | Yes (**`reflink`**, default on modern `mkfs.xfs`) | No |
| Online expand | Yes (`resize2fs /dev/sdXN`) | Yes (`xfs_growfs /mount/point`) | No |
| Shrink | Offline shrink supported (`e2fsck` + `resize2fs`) | Treat as **grow-only** *(see version note below)* | No |
| Root reserve | 5% default (`-m` tunable) | 0% | N/A |

### 3.1 Under the Hood: `ext4` Journal Modes vs. `XFS` Reflinks

- **`ext4` journal modes (`data=` mount option):**
  - `ordered` *(default)*: journals metadata only, yet guarantees file **data** reaches disk *before* the metadata commit — preventing uninitialized garbage appearing inside files after a sudden power loss.
  - `journal`: writes both data and metadata through the journal (safest against partial overwrites, heavy write amplification).
  - `writeback`: journals metadata only with no data ordering (fastest, risks stale garbage in recently extended files after crash).
- **`ext4` `lazy_itable_init`:** speeds up `mkfs.ext4` on multi-terabyte volumes by finishing inode-table zeroing quietly in the background kernel thread `ext4lazyinit` after mounting.
- **`XFS` reflinks (`cp --reflink=auto`):** modern `mkfs.xfs` enables `reflink=1` by default. Copying a 10 GiB VM image on the same XFS volume clones only extent pointers in milliseconds using near-zero extra blocks; modifying blocks later triggers Copy-on-Write only on altered blocks.
- **XFS shrink version note:** Rocky/AlmaLinux **10.1+** introduced experimental/Technology Preview XFS shrinking in upstream/downstream tooling. For production stability, `lvreduce -r`, and LFCS exam rules, continue treating XFS as **not shrinkable** (back up -> recreate smaller -> restore).

### 3.2 Wiping Signatures, Formatting, and Tuning

Always clear stale LVM, swap, or filesystem superblock magic before repurposing a disk:

```bash
sudo wipefs -a /dev/sdb1

sudo mkfs.ext4 -L APPDATA -m 1 /dev/sdb1     # 1% reserved root blocks (-i bytes-per-inode / -N total)
sudo mkfs.xfs -L XFS_DATA -f /dev/sdb2       # -f required to overwrite existing signatures
sudo mkfs.vfat -F 32 -n ESP /dev/sdb3        # UEFI EFI System Partition
```

Inspection and tuning:

```bash
# ext4:
sudo tune2fs -l /dev/sdb1                    # Superblock summary, UUID, inode stats, mount options
sudo dumpe2fs -h /dev/sdb1                   # Header + journal features (omit -h for all block groups)
sudo tune2fs -L NEW_LABEL /dev/sdb1          # Or: e2label /dev/sdb1 NEW_LABEL
sudo tune2fs -U random /dev/sdb1             # Regenerate UUID (must be unmounted — vital after cloning!)
sudo tune2fs -m 0 /dev/sdb1                  # Adjust reserved %
sudo tune2fs -o acl /dev/sdb1                # Embed default mount option

# XFS:
xfs_info /mnt/xfsdata                        # Live AG count, block size, reflink=1, log geometry
sudo xfs_admin -L NEW_XFS /dev/sdb2          # Must be unmounted
sudo xfs_admin -U generate /dev/sdb2         # Must be unmounted
```

### 3.3 Extended Inode Attributes (`chattr` and `lsattr`)

Enforced directly inside `ext4`/`XFS` inode flags — restricting even **`UID 0` (`root`)**:

```bash
sudo chattr +i /etc/critical.conf     # Immutable: blocks delete, rename, overwrite, truncate, hardlinks
sudo chattr +a /var/log/audit.log     # Append-only: permits '>>', blocks overwrite/delete/truncate
lsattr /etc/critical.conf             # -d inspects directory entry itself
sudo chattr -i /etc/critical.conf     # Clear immutable bit before editing or removing
```

### 3.4 Resizing and Offline Repair

Grow **bottom-up** (partition/LV -> filesystem); shrink **top-down** (filesystem -> partition/LV, `ext4` only):

- Grow `ext4` (online or offline): `sudo resize2fs /dev/sdb1`.
- Shrink `ext4` (strictly offline): `sudo umount /mnt/app && sudo e2fsck -f /dev/sdb1 && sudo resize2fs /dev/sdb1 4G`.
- Grow `XFS` (strictly mounted online; pass the **mount point**, never `/dev/sdb2`): `sudo xfs_growfs /mnt/xfsdata`.

Offline repair (never run repair tools on a mounted read-write filesystem):

- `ext4`: `sudo umount /dev/sdb1 && sudo e2fsck -f -y /dev/sdb1` (if the primary superblock is damaged, list backup superblock offsets via `mke2fs -n /dev/sdb1` and run `e2fsck -b <offset>`).
- `XFS`: `sudo umount /dev/sdb2 && sudo xfs_repair -n /dev/sdb2` (dry run), then `sudo xfs_repair /dev/sdb2`. Note `fsck.xfs` is an intentional no-op stub. If `xfs_repair` warns of a dirty log, mount and cleanly `umount` first to replay transactions safely before ever resorting to destructive `xfs_repair -L`.

---

## 4. Persistent Mounting (`/etc/fstab` and Native `.mount` Units)

```text
# <fs_spec>                              <fs_file>   <fs_vfstype> <fs_mntops>                        <dump> <pass>
UUID=a2db89ed-d599-4138-8838-0b950b6c3fbb /          ext4         errors=remount-ro                    0      1
UUID=7f9c12ab-4412-49a1-9811-112233445566 /mnt/data  xfs          defaults,noexec,nosuid,nodev,nofail  0      0
/srv/shared                               /var/www/s none         bind                                 0      0
```

Field contract (`man 5 fstab`):
1. `fs_spec`: always prefer `UUID=`, `LABEL=`, `PARTUUID=`, or `/dev/vg/lv` over `/dev/sdXN` (probe order shifts across reboots).
2. `fs_file`: existing directory path (or `none` for swap).
3. `fs_vfstype`: `ext4`, `xfs`, `vfat`, `swap`, `nfs`, `cifs`, `tmpfs`, `none` (bind mount).
4. `fs_mntops`: comma-separated with **zero spaces**:
   - `defaults` (`rw,suid,dev,exec,auto,nouser,async`).
   - Hardening: `noexec` (blocks direct `execve()`), `nosuid` (ignores SUID/SGID), `nodev` (ignores device nodes).
   - `ro`/`rw`, `noatime`/`relatime`, `noauto`, `user`/`users`.
   - `nofail` (stops missing disks from dumping boot into `emergency.target`; pair with `x-systemd.device-timeout=10s` to shorten the 90s default wait).
   - `_netdev` (orders after `network-online.target`) and `x-systemd.automount`.
5. `fs_freq`: `0` on modern systems.
6. `fs_passno`: `1` for root `ext4`, `2` for secondary local `ext4`, `0` for `XFS`, swap, bind mounts, `tmpfs`, and remote filesystems.

`systemd-fstab-generator` compiles `/etc/fstab` into transient `.mount` units under `/run/systemd/generator/` at boot and on `daemon-reload`. Always run this four-step check before rebooting:

```bash
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/data
```

Native `.mount` unit files may also live in `/etc/systemd/system/`, named strictly using `systemd-escape -p --suffix=mount /mnt/data`.

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Default root FS | `ext4` (offline shrink + `e2fsck`) | `XFS` (`reflink=1`, online grow; shrink experimental only in 10.1+) |
| Default `/tmp` backing | `tmpfs` (`tmp.mount`) | Disk directory unless `tmp.mount` enabled |
| Tuning / inspection | `tune2fs`, `dumpe2fs`, `e2label` | `xfs_info`, `xfs_admin` |
| `/etc/fstab` generator | `/run/systemd/generator/*.mount` | `/run/systemd/generator/*.mount` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Host lands in `emergency.target` after reboot | Bad UUID/option/space in `/etc/fstab` or missing disk lacking `nofail` | Remount `rw`, run `findmnt --verify`, fix `/etc/fstab`, `daemon-reload && mount -a` |
| `parted` alters disk without prompting `w` | `parted` commits immediately | Always verify target device with `lsblk` first |
| `xfs_growfs /dev/sdb2` fails | `xfs_growfs` expects mount point, not device node | Run `sudo xfs_growfs /mnt/data` while mounted |
| `rm /etc/file` fails as `root` (`Operation not permitted`) | `chattr +i` or `+a` flag set | Inspect `lsattr`, clear via `sudo chattr -i` |
| `umount /mnt/data` reports `target is busy` | Shell cwd inside mount or open FD | `cd /`, check `lsof +D` / `fuser -vm`, stop locker, retry |
| `xfs_repair` refuses due to dirty log | Unclean unmount left journal entries | Mount and cleanly `umount` to replay log (`-L` last resort only) |

---

## 6. Worked End-to-End Scenario

**Situation:** You attach a fresh 4 GiB disk `/dev/vdb`. Provision: (1) a hardened `ext4` upload partition (`1.5 GiB`, label `UPLOADS`, 1% root reserve) mounted persistently by `UUID` at `/srv/uploads` (`noexec,nosuid,nodev,nofail`), (2) immutable license file `/srv/uploads/key.lic`, and (3) an `XFS` archive partition starting at `1.5 GiB`, expanded online afterward by `1 GiB`.

```bash
# 1. Aligned GPT partitioning
sudo parted -s -a optimal /dev/vdb mklabel gpt
sudo parted -s -a optimal /dev/vdb mkpart uploads ext4 1MiB 1537MiB
sudo parted -s -a optimal /dev/vdb mkpart archive xfs 1537MiB 2561MiB
sudo partprobe /dev/vdb && sudo udevadm settle

# 2. Format
sudo mkfs.ext4 -L UPLOADS -m 1 /dev/vdb1
sudo mkfs.xfs -L ARCHIVE /dev/vdb2

# 3. Persist by UUID in /etc/fstab
u1=$(sudo blkid -s UUID -o value /dev/vdb1)
u2=$(sudo blkid -s UUID -o value /dev/vdb2)
sudo mkdir -p /srv/uploads /srv/archive

cat <<EOF | sudo tee -a /etc/fstab >/dev/null
UUID=$u1  /srv/uploads  ext4  defaults,noexec,nosuid,nodev,nofail,x-systemd.device-timeout=10s  0  2
UUID=$u2  /srv/archive  xfs   defaults,nofail,x-systemd.device-timeout=10s                      0  0
EOF

# 4. Mandatory 4-step verification before reboot
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount -a
findmnt /srv/uploads /srv/archive

# 5. Lock license file immutably
echo "LICENSE_KEY_2026" | sudo tee /srv/uploads/key.lic >/dev/null
sudo chattr +i /srv/uploads/key.lic
lsattr /srv/uploads/key.lic

# 6. Online expansion of archive partition + live XFS grow
sudo parted -s /dev/vdb resizepart 2 3585MiB
sudo partx -u /dev/vdb
sudo xfs_growfs /srv/archive
df -h /srv/archive
```

---

## 7. Offline Manual References

- `man 5 fstab`, `man 8 mount`, `man 8 findmnt`, `man 8 lsblk`, `man 8 blkid`, `man 5 systemd.mount`
- `man 8 fdisk`, `man 8 gdisk`, `man 8 parted`, `man 8 partprobe`, `man 8 losetup`
- `man 8 mkfs.ext4`, `man 8 tune2fs`, `man 8 dumpe2fs`, `man 8 resize2fs`, `man 8 e2fsck`
- `man 8 mkfs.xfs`, `man 8 xfs_info`, `man 8 xfs_admin`, `man 8 xfs_growfs`, `man 8 xfs_repair`, `man 1 chattr`