# Logical Volume Management (LVM2), Device Mapper Internals, and Swap Tuning

## 1. LVM2 Architecture, Device Mapper, and Discovery

Raw disk partitions must occupy contiguous sector ranges and cannot easily span multiple disks or expand around neighboring partitions. **LVM2** decouples filesystems from physical disk geometry using the kernel's **Device Mapper (`dm-mod`)** framework across three layers:

```text
Physical Disks / Partitions     ──►  Physical Volumes (PV)   [pvcreate /dev/sdb /dev/sdc1]
                                              │
                                              ▼
                                     Volume Group (VG)       [vgcreate vg_data /dev/sdb /dev/sdc1]
                                     (Physical Extents: default 4 MiB each)
                                              │
                     ┌────────────────────────┼────────────────────────┐
                     ▼                        ▼                        ▼
          Linear / Striped LV           Thin Pool (tp0)          Thick Snapshot (-s)
       [/dev/vg_data/lv_app]     [_tdata + _tmeta B-tree]        [CoW delta buffer]
                                        └─► Thin LV (-V)
```

- **Physical Volume (PV):** a whole disk (`/dev/sdb`) or LVM partition (`8e`/`8e00`, `/dev/sdb1`) stamped with an LVM2 label header and UUID in its opening sectors.
- **Volume Group (VG):** storage pool aggregating one or more PVs, carved into uniform **Physical Extents (PEs)** (default `4 MiB`, tunable via `vgcreate -s`).
- **Logical Volume (LV):** virtual block device assembled from **Logical Extents (LEs)** mapped onto PEs anywhere inside the VG.

### 1.1 Under the Hood: Device Mapper (`dmsetup`)

LVM commands do not move data on every read or write — they exist strictly in user space to manage metadata and push mapping tables down to the kernel **`dm-mod`** driver via `ioctl(2)`. Inspect what the kernel is actively mapping with `dmsetup`:

```bash
sudo dmsetup ls --tree                    # Visual hierarchy: PV -> hidden sub-volumes -> LV
sudo dmsetup table                        # Exact sector mappings (e.g. '0 2097152 linear 8:17 2048')
sudo dmsetup status                       # Live pool/mirror/snapshot state
```

Every active LV exposes three paths resolving to the same device-mapper node:
- `/dev/<vg_name>/<lv_name>` (e.g., `/dev/vg_data/lv_app`).
- `/dev/mapper/<vg_name>-<lv_name>` (**literal hyphens double to `--`**: `vg-01` + `lv-a` -> `/dev/mapper/vg--01-lv--a`).
- `/dev/dm-<N>` (raw kernel minor node). Never put `/dev/dm-0` in `/etc/fstab` because minor numbers shift across reboots; use `UUID=` or `/dev/<vg>/<lv>`.

### 1.2 Rocky / AlmaLinux `system.devices` Trap

RHEL-family releases (9–10) set **`use_devicesfile = 1`** backed by `/etc/lvm/devices/system.devices`, instructing LVM to ignore any block device not registered in that allowlist. Locally created PVs register automatically, yet attaching a disk holding an **existing** PV/VG from another host leaves `pvs` and `vgs` blank until imported:

```bash
sudo lvmdevices --adddev /dev/sdc    # Or: sudo vgimportdevices -a
sudo vgchange -ay vg_imported
```

Ubuntu 26.04 LTS defaults to `use_devicesfile = 0`, scanning all block devices automatically.

---

## 2. Full LVM2 Lifecycle, Thin Provisioning, Metadata Recovery, and Migration

### 2.1 Inspection and Creation (`linear`, `striped`, `raid1`)

```bash
sudo pvs && sudo pvdisplay
sudo vgs && sudo vgdisplay
sudo lvs -o +devices,segtype,data_percent,metadata_percent

sudo wipefs -a /dev/sdb /dev/sdc
sudo pvcreate /dev/sdb /dev/sdc1
sudo vgcreate -s 16M vg_data /dev/sdb /dev/sdc1

sudo lvcreate -n lv_app  -L 10G vg_data          # 10 GiB (rounds up to PE multiple)
sudo lvcreate -n lv_ext  -l 50 vg_data           # Exact 50 PEs (800 MiB when PE=16M)
sudo lvcreate -n lv_logs -l 100%FREE vg_data     # All remaining free space in VG

# Multi-PV topologies:
sudo lvcreate --type striped -i 2 -I 64K -L 4G -n lv_fast vg_data
sudo lvcreate --type raid1   -m 1        -L 4G -n lv_mirr vg_data   # -m 1 = 1 mirror copy (2 legs)
```

### 2.2 Thin Provisioning Internals (`--type thin-pool` / `-T`)

Standard ("thick") LVs commit all physical extents upfront. Thin provisioning creates two hidden sub-volumes inside one pool:
- **`<pool>_tdata`:** physical block pool allocated to thin LVs only when bytes are actually written.
- **`<pool>_tmeta`:** metadata B-tree mapping virtual thin-LV blocks onto physical `_tdata` chunks and tracking shared snapshot blocks.

```bash
# 1. Create a 2 GiB physical thin pool
sudo lvcreate --type thin-pool -L 2G -n tp_pool vg_data
# Equivalent shorthand: sudo lvcreate -T vg_data/tp_pool -L 2G

# 2. Allocate a 5 GiB virtual thin LV inside the 2 GiB pool
sudo lvcreate --type thin -V 5G --thinpool tp_pool -n lv_thin1 vg_data
# Equivalent shorthand: sudo lvcreate -T vg_data/tp_pool -V 5G -n lv_thin1

sudo mkfs.xfs /dev/vg_data/lv_thin1
```

Watch both **`Data%`** and **`Meta%`** via `sudo lvs -o lv_name,lv_size,data_percent,metadata_percent,seg_monitor` (monitored by `dmeventd` under `lvm2-monitor.service`).

- Never allow `Data%` or `Meta%` to hit `100%`: by default (`errorwhenfull n`), I/O stalls temporarily waiting for auto-extension or manual `lvextend` (`--poolmetadatasize +128M` if metadata fills); if set to `y`, writes immediately fail with `ENOSPC`/`EIO`.
- Configure automatic pool expansion in `/etc/lvm/lvm.conf` (`thin_pool_autoextend_threshold = 70`, `thin_pool_autoextend_percent = 20`) when free VG extents exist.
- If metadata corrupts after a power loss or overflow, repair offline with `sudo lvconvert --repair vg_data/tp_pool` (uses `thin_check` / `thin_repair`).

### 2.3 Online Expansion and Safe `ext4` Shrinking

Expand **bottom-up** (`pvcreate` -> `vgextend` -> `lvextend -r`):

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
sudo lvextend -r -L +5G /dev/vg_data/lv_app        # -r resizes mounted ext4 or mounted XFS atomically
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_logs
```

**`+` prefix trap:** `lvextend -L +5G` adds `5 GiB`. Bare `lvextend -L 5G` requests **total** size `5 GiB` (failing if the LV is already `>= 5 GiB`).

**Shrink rule:** treat `XFS` as non-shrinkable (`lvreduce -r` aborts safely; note Rocky/AlmaLinux 10.1+ added experimental XFS shrink as Tech Preview, outside standard practice and LFCS). Only `ext4` supports safe shrinking via `lvreduce -r` (unmounts, runs `e2fsck -f`, shrinks FS with `resize2fs`, then shrinks LV):

```bash
sudo umount /mnt/app
sudo lvreduce -r -L -2G /dev/vg_data/lv_app        # Or absolute target: -L 8G
sudo mount /mnt/app
```

Never run `lvreduce` without `-r` (or prior `e2fsck` + `resize2fs`), as doing so chops off live filesystem blocks.

### 2.4 Metadata Backup & Accidental-Removal Recovery (`vgcfgrestore`)

Every time you modify a VG or LV, LVM automatically saves ASCII metadata snapshots in:
- `/etc/lvm/archive/<vg>_NNNNN-<epoch>.vg`: snapshot **before** each command ran.
- `/etc/lvm/backup/<vg>`: latest committed layout (refresh manually with `sudo vgcfgbackup <vg>`).

If an LV is accidentally deleted with `lvremove` (and zero new writes have reused its extents!), restore its exact extent map immediately:

```bash
sudo vgcfgrestore --list vg_data
sudo vgcfgrestore -f /etc/lvm/archive/vg_data_00003-XXXXXXXX.vg vg_data
sudo vgchange -ay vg_data
```

### 2.5 Online Disk Migration (`pvmove`) and Teardown

Relocate live extents off a failing disk without unmounting:

```bash
sudo pvcreate /dev/sde
sudo vgextend vg_data /dev/sde
sudo pvmove /dev/sdb             # Mirrors & relocates active extents off /dev/sdb live
sudo vgreduce vg_data /dev/sdb   # Removes empty PV from VG
sudo pvremove /dev/sdb           # Wipes PV header
```

Full removal reverses creation order: `umount` -> remove `/etc/fstab` line + `systemctl daemon-reload` -> `lvremove` -> `vgremove` -> `pvremove`.

---

## 3. LVM Snapshots (`thick` CoW vs. `thin`) and Rollbacks

### 3.1 Classic Copy-on-Write Snapshots (`-s -L`)

A thick snapshot reserves a dedicated CoW delta buffer (`-L`). Initial usage is near zero; whenever the origin LV overwrites an existing block, `dm-snapshot` copies the *original* block into the snapshot buffer first so the snapshot keeps presenting a consistent point-in-time view.

If `Data%` reaches `100%`, the snapshot turns permanently **`Invalid` (`I` attribute in `lvs`)** and drops offline. Expand busy snapshots before overflow (`sudo lvextend -L +1G /dev/vg_data/lv_app_snap`).

```bash
sudo lvcreate -s -n lv_app_snap -L 1G /dev/vg_data/lv_app
sudo mkdir -p /mnt/snap

# ext4 snapshot:
sudo mount -o ro /dev/vg_data/lv_app_snap /mnt/snap

# XFS snapshot on same host MUST pass 'nouuid' because origin and snapshot share the exact XFS UUID:
sudo mount -o ro,nouuid /dev/vg_data/lv_logs_snap /mnt/snap
```

Rollback (removes snapshot automatically once merged; if origin is mounted/`/`, merge queues until reactivation/reboot):

```bash
sudo umount /mnt/snap
sudo umount /mnt/app
sudo lvconvert --merge /dev/vg_data/lv_app_snap
sudo mount /mnt/app
```

### 3.2 Thin Snapshots (Omitting `-L`)

For a thin LV inside a thin pool, **omit `-L`** (`-L` forces a fixed thick CoW snapshot!). Thin snapshots share pool blocks directly and carry the persistent **activation-skip (`k`)** attribute so `vgchange -ay` skips them by default:

```bash
sudo lvcreate -s -n lv_thin1_snap vg_data/lv_thin1
sudo lvchange -ay -K vg_data/lv_thin1_snap     # -K overrides activation-skip to expose/mount
# Clear permanently via: sudo lvchange -kn vg_data/lv_thin1_snap
```

---

## 4. Swap Space Internals, `zram` vs. `zswap`, and Paging Tuning

Swap provides backing storage for anonymous memory pages (`AnonPages`, heap/stack) when RAM fills, keeping hot file caches resident and cushioning sudden memory bursts before the OOM killer triggers.

### 4.1 Swap Cache, `zram`, and `zswap`

- **Swap cache:** when an anonymous page is read back from disk swap, Linux keeps it indexed in both RAM and swap temporarily so clean unmodified pages do not get rewritten to disk if evicted again.
- **`zram` (`/dev/zram0`):** standalone compressed RAM block device acting directly as high-priority swap (`PRIO=100`) with **no physical disk backing** (common on cloud/desktop images).
- **`zswap`:** compressed in-RAM **front-end cache** sitting *in front of* a real disk swap device/file — it compresses evicted pages first and spills only least-recently-used entries down to disk.

### 4.2 Swap Partitions and Portable Swap Files

Per `swapon(8)`, `fallocate` can produce unwritten/sparse extents rejected by `swapon` (`swapfile has holes`). Always zero-fill swap files with `dd if=/dev/zero` and enforce mode **`0600` (`root:root`)** so dumped memory cannot leak to unprivileged accounts:

```bash
# Swap partition (type 82 / 8200):
sudo mkswap -L SWAP_P /dev/sdb2

# Portable swap file:
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 0600 /swapfile
sudo mkswap /swapfile
```

### 4.3 Priorities and Persistence

```bash
sudo swapon /swapfile
swapon --show              # NAME, TYPE, SIZE, USED, PRIO
cat /proc/swaps
```

Higher priority (`pri=0..32767`) fills first; devices sharing the **exact same priority** stripe round-robin. Omitted priorities auto-assign sequential negative integers (`-2`, `-3`, ...).

Persist in `/etc/fstab` (activate with `sudo systemctl daemon-reload && sudo swapon -a`):

```text
UUID=<swap-uuid>   none   swap   defaults,pri=100   0   0
/swapfile          none   swap   defaults,pri=10    0   0
```

Clean removal: `sudo swapoff -v /swapfile` -> delete `/etc/fstab` line -> `sudo systemctl daemon-reload` -> `sudo rm /swapfile`.

### 4.4 Persistent Kernel Paging Tunables (`/etc/sysctl.d/`)

- **`vm.swappiness` (`0–200`, default `60`):** balances swapping anonymous pages vs reclaiming Page Cache (`10` retains server application memory longer; values `> 100` tell the kernel anonymous pages are cheaper to compress/swap than disk cache — useful on fast NVMe or `zram`).
- **`vm.vfs_cache_pressure` (default `100`):** eagerness to reclaim `dentry`/inode caches (`50` keeps lookup metadata resident longer).
- **`vm.page-cluster` (default `3` -> `2^3 = 8` pages / 32 KiB read-ahead):** read-ahead chunk on swap-in; tuning to `0` disables multi-page read-ahead on `zram` / random-I/O NVMe.

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-swap.conf >/dev/null
vm.swappiness = 10
vm.vfs_cache_pressure = 50
EOF
sudo sysctl --system
```

---

## 5. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| LVM `use_devicesfile` default | `0` (scans all disks) | `1` (`/etc/lvm/devices/system.devices`) |
| Default root FS on LVM | `ext4` (offline shrinkable) | `XFS` (grow-only; shrink experimental in 10.1+) |
| Metadata backups | `/etc/lvm/backup/` & `archive/` | `/etc/lvm/backup/` & `archive/` |
| Paging tunables | `/etc/sysctl.d/*.conf` (`sysctl --system`) | `/etc/sysctl.d/*.conf` (`sysctl --system`) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `lvextend -L 5G` fails on an 8 GiB LV | Missing `+` requested 5 GiB total | Run `sudo lvextend -r -L +5G /dev/vg/lv` |
| `lvs` shows 20 GiB while `df -h` shows 10 GiB | `lvextend` omitted `-r` | Run `resize2fs /dev/vg/lv` or `xfs_growfs /mnt` |
| XFS snapshot fails mounting (`duplicate UUID`) | Origin and snapshot share UUID | Mount with `-o ro,nouuid` |
| External LVM disk invisible in `pvs`/`vgs` on EL10 | Absent from `system.devices` | `sudo lvmdevices --adddev /dev/sdc && sudo vgchange -ay <vg>` |
| Thin snapshot missing under `/dev/vg/` | Activation-skip (`k`) flag set | Activate via `sudo lvchange -ay -K vg/snap` |
| `swapon /swapfile` fails (`swapfile has holes`) | Created via `fallocate` instead of `dd` | Recreate with `dd if=/dev/zero`, `chmod 0600`, `mkswap`, `swapon` |
| Snapshot shows `Invalid` (`I`) and won't mount | Origin writes filled CoW buffer to `100%` | `lvremove` it; size/extend earlier next time |

---

## 6. Worked End-to-End Scenario

**Situation:** On Rocky/AlmaLinux 10 with unused 2 GiB `/dev/vdb1` and 512 MiB `/dev/vdb2`: (1) create thin pool `tp_app` (`800M`) in `vg_prod` hosting a `2G` over-provisioned `XFS` volume `lv_api` mounted persistently at `/srv/api`, (2) take and read-only inspect a thin snapshot (`nouuid`), (3) extend `tp_app` by `+400M`, (4) inspect live Device Mapper tables, and (5) activate `/dev/vdb2` as prioritized swap (`pri=100`) with `vm.swappiness = 10`.

```bash
# 1. LVM thin pool + over-provisioned thin LV
sudo pvcreate /dev/vdb1
sudo vgcreate vg_prod /dev/vdb1
sudo lvcreate --type thin-pool -L 800M -n tp_app vg_prod
sudo lvcreate --type thin -V 2G --thinpool tp_app -n lv_api vg_prod
sudo mkfs.xfs -L API_THIN /dev/vg_prod/lv_api

# 2. Persistent mount by UUID
u_api=$(sudo blkid -s UUID -o value /dev/vg_prod/lv_api)
sudo mkdir -p /srv/api /mnt/api_snap
echo "UUID=$u_api  /srv/api  xfs  defaults,nofail  0  0" | sudo tee -a /etc/fstab >/dev/null
sudo findmnt --verify --verbose && sudo systemctl daemon-reload && sudo mount -a
echo "API_V1" | sudo tee /srv/api/version.txt >/dev/null

# 3. Thin snapshot (omit -L!), override activation-skip (-K), mount with nouuid
sudo lvcreate -s -n lv_api_snap vg_prod/lv_api
sudo lvchange -ay -K vg_prod/lv_api_snap
sudo mount -o ro,nouuid /dev/vg_prod/lv_api_snap /mnt/api_snap
cat /mnt/api_snap/version.txt

# 4. Expand backing pool and inspect Device Mapper tree
sudo lvextend -L +400M vg_prod/tp_app
sudo lvs -o lv_name,lv_size,data_percent,metadata_percent vg_prod
sudo dmsetup ls --tree

# 5. Prioritized swap + swappiness persistence
sudo mkswap -L PROD_SWAP /dev/vdb2
u_swp=$(sudo blkid -s UUID -o value /dev/vdb2)
echo "UUID=$u_swp  none  swap  defaults,pri=100  0  0" | sudo tee -a /etc/fstab >/dev/null
sudo systemctl daemon-reload && sudo swapon -a
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-prod-swap.conf >/dev/null
sudo sysctl --system
swapon --show
```

---

## 7. Offline Manual References

- `man 8 lvm`, `man 8 pvcreate`, `man 8 vgcreate`, `man 8 lvcreate`, `man 8 lvextend`, `man 8 lvreduce`, `man 8 lvconvert`, `man 8 pvmove`
- `man 8 vgcfgbackup`, `man 8 vgcfgrestore`, `man 8 lvmdevices`, `man 8 dmsetup`, `man 7 lvmthin`
- `man 8 mkswap`, `man 8 swapon`, `man 5 fstab`, `man 5 sysctl.d`