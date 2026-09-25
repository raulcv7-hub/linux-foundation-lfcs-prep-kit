# Lab: Logical Volume Management (LVM2), Device Mapper, and Swap Tuning

Run `lsblk` before every destructive operation. Operate strictly on your unused 5 GiB secondary disks (`<DISK1>`, `<DISK2>` — or two 2.5 GiB partitions on `<DISK1>` alongside `<DISK2>`). Take a VM snapshot before starting.

---

## Pre-Lab Check

1. Verify `lsblk -f` confirms `<DISK1>` and `<DISK2>` are completely clean and unmounted.
2. Compare `use_devicesfile` in `/etc/lvm/lvm.conf` on `ubuntu-node` (`0`) vs `sudo lvmdevices` and `/etc/lvm/devices/system.devices` on `rocky-node` (`1`).

---

## Part 1 — LVM Creation, `dmsetup`, Hyphen Escaping, Topologies, and Thin Pools

1. Wipe `<DISK1>` and `<DISK2>` (`wipefs -a`) and create PV on `<DISK1>`.
2. Create VG `vg-lab` (with literal hyphen) with PE size `16M` (`-s 16M`) on `<DISK1>`. Confirm `PE Size = 16.00 MiB` via `vgdisplay vg-lab`.
3. Create three LVs inside `vg-lab`:
   - `lv-app`: `1G`, formatted `ext4`.
   - `lv_ext`: exact `25` PEs (`-l 25` -> `400.00m`), formatted `XFS`.
   - `lv_pct`: `20%FREE`, formatted `ext4`.
4. Inspect `/dev/vg-lab/`, `/dev/mapper/` (confirm `/dev/mapper/vg--lab-lv--app` doubled both hyphens), plus kernel mappings via **`sudo dmsetup ls --tree`** and **`sudo dmsetup table | grep vg--lab`**.
5. Mount `lv-app` at `/mnt/lvm_app` and `lv_ext` at `/mnt/lvm_ext` persistently by `UUID=` in `/etc/fstab` (`findmnt --verify`, `daemon-reload`, `mount -a`). Seed `data.txt` (`hello app` / `hello xfs`).
6. Create thin pool `tp_lab` (`600M`) and virtual `2G` thin LV `lv_thin` inside it (`--type thin-pool` / `--type thin` or `-T`). Format `ext4`, mount at `/mnt/lvm_thin`, write 20 MiB test file, compare `df -h /mnt/lvm_thin` (`2G` virtual!) vs `sudo lvs -o lv_name,lv_size,data_percent,metadata_percent,seg_monitor vg-lab`, inspect `_tdata` and `_tmeta` inside `sudo dmsetup ls --tree`, then unmount and remove `lv_thin` and `tp_lab`.
7. Extend `vg-lab` onto `<DISK2>` (`pvcreate` + `vgextend`), test creating temporary 2-PV `striped` LV (`--type striped -i 2 -I 64K -L 256M -n lv_stripe`) and `raid1` mirror (`--type raid1 -m 1 -L 256M -n lv_mirror`), inspect `sudo lvs -o +devices,segtype`, then remove both scratch LVs (keep `<DISK2>` in `vg-lab` for Part 2).

---

## Part 2 — Online Resizing, `ext4` Shrinking, `vgcfgrestore`, and Live `pvmove`

1. On `lv-app` (`1G`), run `sudo lvextend -L 512M /dev/vg-lab/lv-app` (no `+`!) confirming smaller target rejection.
2. Extend `lv-app` by `+512M` **without** `-r`, verify `lvs` (`1.50g`) vs `df -h /mnt/lvm_app` (`~1.0G`), then fix online with `sudo resize2fs /dev/vg-lab/lv-app`.
3. Extend `lv_ext` (`XFS`, mounted at `/mnt/lvm_ext`) by `+256M` atomically via `-r`, verifying both `lvs` and `df -h` match immediately.
4. Attempt `sudo lvreduce -r -L -128M /dev/vg-lab/lv_ext` (`XFS`) confirming shrink refusal.
5. Unmount `/mnt/lvm_app`, shrink `lv-app` (`ext4`) from `1.5G` back to `1G` with `sudo lvreduce -r -L 1G /dev/vg-lab/lv-app`, re-mount, and confirm `data.txt` survived intact.
6. **Metadata backup & recovery (`vgcfgrestore`):** run `sudo vgcfgbackup vg-lab`, create a small disposable LV `lv_rec` (`64M`, `ext4`, write `REC_OK` into `msg.txt`, unmount), remove it accidentally with `sudo lvremove -y vg-lab/lv_rec`. Inspect **`sudo vgcfgrestore --list vg-lab`**, locate the archive file immediately *before* `lvremove`, restore with **`sudo vgcfgrestore -f /etc/lvm/archive/<file> vg-lab`**, activate via `sudo vgchange -ay vg-lab`, mount read-only, verify `msg.txt` reads `REC_OK`, unmount, and remove `lv_rec` cleanly!
7. With `/mnt/lvm_app` mounted and a background loop appending timestamps to `/mnt/lvm_app/live.log`, run **`sudo pvmove <DISK1>`** to relocate every active extent onto `<DISK2>`, verify `<DISK1>` shows `PFree == PSize`, detach `<DISK1>` cleanly (`vgreduce` + `pvremove`), stop the loop, and check `live.log`.

---

## Part 3 — LVM Snapshots (`thick`, `XFS nouuid`, `thin`) and Overflow

1. Create `256M` thick snapshot `lv_app_snap` of `lv-app`, inspect `Data%`, overwrite `/mnt/lvm_app/data.txt` with `CORRUPTED`, write 40 MiB `delta.bin`, verify `Data%` climbed. Mount snapshot `ro` at `/mnt/lvm_snap` confirming `hello app`. Unmount both, run `sudo lvconvert --merge /dev/vg-lab/lv_app_snap`, re-mount `/mnt/lvm_app`, verify `hello app` returned and `delta.bin` vanished.
2. Create `128M` snapshot `lv_ext_snap` of `lv_ext` (`XFS`), attempt `mount -o ro` (no `nouuid`!) observing duplicate-UUID refusal in `dmesg -T | tail`, then mount cleanly with `-o ro,nouuid`. Unmount and delete `lv_ext_snap`.
3. Create `32M` snapshot `lv_tiny` of `lv-app`, write 45 MiB `over.bin` on `/mnt/lvm_app`, confirm `lvs` flags `Invalid` (`I`, `100%`). Remove `lv_tiny` and `over.bin`.
4. Recreate thin pool `tp_snap` (`300M`) + thin LV `lv_th` (`500M`, `ext4`), take a **thin snapshot** (`lvcreate -s -n lv_th_snap vg-lab/lv_th`, omitting `-L`), verify `k` activation-skip attribute in `lvs`, activate with `sudo lvchange -ay -K vg-lab/lv_th_snap`, verify `/dev/vg-lab/lv_th_snap` exists, then remove both.

---

## Part 4 — Swap Partitions, Portable Swap Files, `zram`/`page-cluster`, and `sysctl`

1. On freed `<DISK1>`, create `512M` swap partition (`<DISK1>1`, type `82`/`8200`), run `partprobe`, and run `sudo mkswap -L LAB_SWAP <DISK1>1`.
2. Create zero-filled `512M` `/swapfile_lab` (`dd if=/dev/zero`), intentionally leave mode `0644`, format (`mkswap`), run `sudo swapon /swapfile_lab` observing the insecure-permissions warning, `swapoff`, `chmod 0600`, and re-activate.
3. Inspect `swapon --show`, `/proc/swaps`, and `sysctl vm.swappiness vm.vfs_cache_pressure vm.page-cluster` (note `/dev/zram0` if present).
4. Persist `<DISK1>1` (`UUID=`, `pri=100`) and `/swapfile_lab` (`pri=10`) in `/etc/fstab`, activate via `sudo systemctl daemon-reload && sudo swapon -a`, persist `vm.swappiness = 10` and `vm.vfs_cache_pressure = 50` in `/etc/sysctl.d/99-lab-swap.conf`, apply via `sudo sysctl --system`, reboot, and verify swap priorities, sysctl values, and LVM mounts all returned automatically.

---

## Part 5 — Multi-Volume LVM + Swap Deployment Drill

Using clean extents on `<DISK2>`, provision VG `vg_prod` (`-s 8M`), `500M` `XFS` LV `lv_db` mounted persistently by `UUID=` at `/mnt/prod_db`, grow online to `800M` in one command, inspect a read-only snapshot (`nouuid`) then discard it, and activate zero-filled `256M` `/swap_extra` (`0600`, `pri=5`) persisted in `/etc/fstab` and verified via `swapon --show` and `findmnt --verify`.

---

## Cleanup Checklist

```bash
sudo swapoff "${DISK1}1" /swapfile_lab /swap_extra 2>/dev/null || true
sudo umount /mnt/lvm_app /mnt/lvm_ext /mnt/lvm_snap /mnt/lvm_thin /mnt/prod_db 2>/dev/null || true
# Remove lab LVM and swap lines from /etc/fstab, then:
sudo systemctl daemon-reload
sudo findmnt --verify
sudo rm -f /swapfile_lab /swap_extra /etc/sysctl.d/99-lab-swap.conf
sudo sysctl --system >/dev/null
sudo lvremove -f vg-lab vg_prod 2>/dev/null || true
sudo vgremove -f vg-lab vg_prod 2>/dev/null || true
sudo pvremove -ff -y "${DISK1}" "${DISK1}1" "${DISK2}" 2>/dev/null || true
sudo wipefs -a "$DISK1" "$DISK2"
sudo rm -rf /mnt/lvm_* /mnt/prod_db
```