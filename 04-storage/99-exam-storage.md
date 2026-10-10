# Exam 04: Storage — VFS, Partitioning, Filesystems, `/etc/fstab`, LVM2, Swap, NFSv4, Automounters, and iSCSI

- Format: Live performance-based assessment (7 tasks, 100 points total)
- Time limit: 55 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10) with two empty 5 GiB secondary disks (`EXAM_D1` and `EXAM_D2`)
- Rules:
  - Take a VM snapshot and verify `EXAM_D1` and `EXAM_D2` via `lsblk` before running setup so you never touch your OS disk.
  - Offline only: use locally installed `man`, `help`, `/usr/share/doc/`, and storage utilities.
  - All mounts, swap entries, `sysctl` values, NFS exports, automounters, and iSCSI sessions must persist across reboots unless stated otherwise.
  - Ensure `lvm2`, `xfsprogs`, NFS (`nfs-kernel-server`/`nfs-utils`), `autofs`, and iSCSI (`targetcli-fb`/`targetcli`, `open-iscsi`/`iscsi-initiator-utils`) are installed before starting.

---

## Pre-Exam Setup

Set `EXAM_D1` and `EXAM_D2` to your two unused 5 GiB secondary disks, then run once:

```bash
export EXAM_D1=/dev/sdb
export EXAM_D2=/dev/sdc

for d in "$EXAM_D1" "$EXAM_D2"; do
    [ -b "$d" ] || { echo "ABORT: $d not found"; exit 1; }
    if lsblk -no MOUNTPOINT "$d" | grep -qE '.+'; then
        echo "ABORT: $d has active mountpoints!"; exit 1
    fi
done

sudo umount /mnt/exam04_* 2>/dev/null || true
sudo rm -rf /var/tmp/exam04 /srv/exam04_bind_src /srv/exam04_nfs_export /mnt/exam04_*
sudo mkdir -p /var/tmp/exam04 /srv/exam04_bind_src /srv/exam04_nfs_export
echo "BIND_DATA_OK" | sudo tee /srv/exam04_bind_src/bind_check.txt >/dev/null
echo "NFS_DATA_OK"  | sudo tee /srv/exam04_nfs_export/hello_nfs.txt >/dev/null
sudo chmod 0755 /srv/exam04_bind_src /srv/exam04_nfs_export

sudo dd if=/dev/zero of=/var/tmp/exam04/iscsi_backstore.img bs=1M count=256 status=none
sudo cp /etc/fstab /var/tmp/exam04/.fstab.bak
sudo cp /etc/exports /var/tmp/exam04/.exports.bak 2>/dev/null || true

sudo wipefs -a "$EXAM_D1" "$EXAM_D2" >/dev/null 2>&1 || true
sudo partprobe "$EXAM_D1" "$EXAM_D2" 2>/dev/null || true
printf '%s\n%s\n' "$EXAM_D1" "$EXAM_D2" > /var/tmp/exam04/.disks

echo "Exam 04 setup complete (D1=$EXAM_D1, D2=$EXAM_D2). Start your 55-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — VFS Mounts and GPT Partitioning (15 Points)

1. Configure a persistent `tmpfs` mount at `/mnt/exam04_ram` capped at `64M` with mode `1777` in `/etc/fstab`, and mount it.
2. Configure a persistent bind mount exposing `/srv/exam04_bind_src` at `/mnt/exam04_bind` in `/etc/fstab`, and mount it.
3. Create an aligned GPT partition table on `EXAM_D1`:
   - Partition 1 (`1MiB` to `1024MiB`): format `ext4` with label `EX04_EXT4` and `1%` reserved root blocks; mount persistently by `UUID` at `/mnt/exam04_ext4` with options `defaults,noexec,nosuid,nodev,nofail`, `dump=0`, `pass=2`.
   - Partition 2 (`1024MiB` to `2048MiB`): Linux swap partition type.
   - Partition 3 (`2048MiB` to `3584MiB`): Linux LVM partition type.

### Task 2 — `XFS`, Immutable Protection, and Online Growth (15 Points)

1. Create an aligned GPT partition table on `EXAM_D2`:
   - Partition 1 (`1MiB` to `1536MiB`): Linux LVM partition type.
   - Partition 2 (`1536MiB` to `2560MiB`): format `XFS` with label `EX04_XFS`; mount persistently by `UUID` at `/mnt/exam04_xfs` with `defaults,nofail`, `dump=0`, `pass=0`.
2. Create `/mnt/exam04_ext4/locked.conf` containing `IMMUTABLE_OK` and set extended filesystem attributes so even `root` cannot delete or overwrite it.
3. While `/mnt/exam04_xfs` stays mounted, resize `EXAM_D2` Partition 2 to end at `3584MiB`, inform the kernel, and grow the mounted `XFS` filesystem to fill the expanded partition.

### Task 3 — LVM2 Lifecycle, Snapshots, and Live Disk Migration (20 Points)

1. Initialize `EXAM_D1` Partition 3 as a PV and create Volume Group `vg_exam04` with `8M` Physical Extents.
2. Create LV `lv_data` (`640M`), format `XFS`, mount persistently by `UUID` at `/mnt/exam04_lvm` (`defaults,nofail`), and write `V1_OK` to `/mnt/exam04_lvm/app.txt`.
3. Initialize `EXAM_D2` Partition 1 as a PV, extend `vg_exam04` onto it, and grow `lv_data` and its filesystem online to `1280M`.
4. Create a `128M` snapshot `lv_data_snap` of `vg_exam04/lv_data`, mount it read-only at `/mnt/exam04_snap`, confirm `/mnt/exam04_snap/app.txt` contains `V1_OK`, then unmount `/mnt/exam04_snap` and delete `lv_data_snap`.
5. Relocate all active extents of `lv_data` off `EXAM_D1` Partition 3 onto `EXAM_D2` Partition 1 while `/mnt/exam04_lvm` remains mounted, remove `EXAM_D1` Partition 3 from `vg_exam04`, and wipe its PV metadata.

### Task 4 — Prioritized Swap and Persistent Paging Tunables (10 Points)

1. Format `EXAM_D1` Partition 2 as swap (`EX04_SWP_P`) and persist it in `/etc/fstab` by `UUID` with priority `100`.
2. Create a `256M` zero-filled swap file `/swap_exam04` (`0600`), format it as swap, persist it in `/etc/fstab` with priority `10`, and activate all swap entries.
3. Persist `vm.swappiness = 10` and `vm.vfs_cache_pressure = 50` in `/etc/sysctl.d/99-exam04-swap.conf` and apply live.

### Task 5 — NFSv4 Export, `autofs` Direct Map, and `systemd` Automount (15 Points)

1. Export `/srv/exam04_nfs_export` strictly to `127.0.0.1` (`rw,sync,no_subtree_check,root_squash`) persistently, apply exports, and ensure `nfs-server` is enabled and active.
2. Configure `autofs` (enabled and active) with a direct map mounting `127.0.0.1:/srv/exam04_nfs_export` at `/mnt/exam04_autofs` (timeout `30`s), and trigger access so `/mnt/exam04_autofs/hello_nfs.txt` is readable.
3. Configure a persistent `systemd` automount in `/etc/fstab` mounting `127.0.0.1:/srv/exam04_nfs_export` at `/mnt/exam04_sysd_nfs` (`noauto,x-systemd.automount,x-systemd.idle-timeout=30,_netdev,nofail`) and ensure the corresponding `.automount` unit is active.

### Task 6 — Loopback iSCSI Target and Persistent Initiator Mount (15 Points)

1. Export `/var/tmp/exam04/iscsi_backstore.img` as iSCSI target `iqn.2026-12.local.exam:target04` (`LUN 0`), granting ACL access to your local initiator IQN from `/etc/iscsi/initiatorname.iscsi`. Persist target configuration and ensure the target service is enabled and active.
2. Ensure `iscsid` and the iSCSI initiator service (`open-iscsi` or `iscsi`) are enabled and active, discover `127.0.0.1:3260`, log in to `iqn.2026-12.local.exam:target04`, and set automatic startup on that node record.
3. Partition and format the attached iSCSI disk as `ext4` labeled `EX04_ISCSI`, mount it persistently by `UUID` at `/mnt/exam04_iscsi` (`_netdev,nofail,x-systemd.device-timeout=15s`), and write `ISCSI_OK` into `/mnt/exam04_iscsi/lun_ok.txt`.

### Task 7 — Direct Storage Write Test and Final Mount Audit (10 Points)

1. Run a `64 MiB` direct uncached write benchmark (`oflag=direct`) to `/mnt/exam04_lvm/io_bench.tmp` and delete `io_bench.tmp` immediately afterward.
2. Verify `findmnt --verify` and `mount -a` pass cleanly.
3. Write `/var/tmp/exam04/io_report.txt` in exact `key=value` format:
   - `direct_write_tested=yes`
   - `lvm_mount_fstype=xfs`
   - `autofs_active=<active|inactive>`
   - `iscsi_session_count=<number_of_active_sessions>`

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam04.sh
#!/usr/bin/env bash
score=0
read -r EXAM_D1 < /var/tmp/exam04/.disks
EXAM_D2=$(sed -n '2p' /var/tmp/exam04/.disks)

part_dev() {
    local d=$1 n=$2
    if [[ $d == *[0-9] ]]; then echo "${d}p${n}"; else echo "${d}${n}"; fi
}

D1P1=$(part_dev "$EXAM_D1" 1)
D1P2=$(part_dev "$EXAM_D1" 2)
D1P3=$(part_dev "$EXAM_D1" 3)
D2P1=$(part_dev "$EXAM_D2" 1)
D2P2=$(part_dev "$EXAM_D2" 2)

check() {
    local pts=$1 desc=$2
    shift
    if "$@" >/dev/null 2>&1; then
        printf '[PASS +%02d] %s\n' "$pts" "$desc"
        score=$((score + pts))
    else
        printf '[FAIL +00] %s\n' "$desc"
    fi
}

# Task 1 (15 pts)
check 5 "T1.1: tmpfs mounted at /mnt/exam04_ram (64M, mode 1777) in /etc/fstab" bash -c '
    findmnt -no FSTYPE /mnt/exam04_ram | grep -qx "tmpfs" &&
    [ "$(df -Pm /mnt/exam04_ram | awk "NR==2{print \$2}")" -eq 64 ] &&
    [ "$(stat -c %a /mnt/exam04_ram)" = "1777" ] &&
    grep -q "/mnt/exam04_ram" /etc/fstab
'
check 4 "T1.2: persistent bind mount at /mnt/exam04_bind exposes BIND_DATA_OK" bash -c '
    grep -qx "BIND_DATA_OK" /mnt/exam04_bind/bind_check.txt &&
    grep -q "/mnt/exam04_bind" /etc/fstab
'
check 6 "T1.3: D1 GPT, EX04_EXT4 (~1% reserved), hardened UUID mount in /etc/fstab" bash -c '
    lsblk -no PTTYPE "$EXAM_D1" | grep -qx "gpt" &&
    [ "$(blkid -s LABEL -o value "$D1P1")" = "EX04_EXT4" ] &&
    [ "$(blkid -s TYPE -o value "$D1P1")" = "ext4" ] &&
    tot=$(sudo tune2fs -l "$D1P1" | awk -F: "/^Block count:/{gsub(/ /,\"\",\$2); print \$2}") &&
    res=$(sudo tune2fs -l "$D1P1" | awk -F: "/^Reserved block count:/{gsub(/ /,\"\",\$2); print \$2}") &&
    [ "$(( res * 100 / tot ))" -le 2 ] &&
    u1=$(blkid -s UUID -o value "$D1P1") &&
    grep -q "UUID=$u1" /etc/fstab &&
    opts=$(findmnt -no OPTIONS /mnt/exam04_ext4) &&
    echo "$opts" | grep -q "noexec" && echo "$opts" | grep -q "nosuid" && echo "$opts" | grep -q "nodev"
'

# Task 2 (15 pts)
check 5 "T2.1: D2P2 EX04_XFS mounted persistently by UUID at /mnt/exam04_xfs" bash -c '
    [ "$(blkid -s LABEL -o value "$D2P2")" = "EX04_XFS" ] &&
    findmnt -no FSTYPE /mnt/exam04_xfs | grep -qx "xfs" &&
    u2=$(blkid -s UUID -o value "$D2P2") &&
    grep -q "UUID=$u2" /etc/fstab
'
check 5 "T2.2: /mnt/exam04_ext4/locked.conf immutable (+i)" bash -c '
    grep -qx "IMMUTABLE_OK" /mnt/exam04_ext4/locked.conf &&
    lsattr /mnt/exam04_ext4/locked.conf | awk "{print \$1}" | grep -q "i" &&
    ! sudo rm -f /mnt/exam04_ext4/locked.conf 2>/dev/null
'
check 5 "T2.3: /mnt/exam04_xfs grown online (>=1800 MiB)" bash -c '
    [ "$(df -Pm /mnt/exam04_xfs | awk "NR==2{print \$2}")" -ge 1800 ]
'

# Task 3 (20 pts)
check 10 "T3.1: vg_exam04 PE=8M, lv_data ~1280M XFS by UUID in fstab, snapshot cleaned" bash -c '
    [ "$(sudo vgs --noheadings -o vg_extent_size --units m vg_exam04 | tr -dc "0-9.")" = "8.00" ] &&
    findmnt -no FSTYPE /mnt/exam04_lvm | grep -qx "xfs" &&
    grep -qx "V1_OK" /mnt/exam04_lvm/app.txt &&
    [ "$(df -Pm /mnt/exam04_lvm | awk "NR==2{print \$2}")" -ge 1150 ] &&
    u_lvm=$(sudo blkid -s UUID -o value /dev/vg_exam04/lv_data) &&
    grep -q "UUID=$u_lvm" /etc/fstab &&
    ! mountpoint -q /mnt/exam04_snap &&
    ! sudo lvs vg_exam04/lv_data_snap 2>/dev/null
'
check 10 "T3.2: lv_data migrated off D1P3 onto D2P1 cleanly" bash -c '
    ! sudo pvs --noheadings -o pv_name | awk "{print \$1}" | grep -qx "$D1P3" &&
    sudo lvs --noheadings -o devices vg_exam04/lv_data | grep -q "$D2P1"
'

# Task 4 (10 pts)
check 6 "T4.1: Swap partition (pri=100) and /swap_exam04 (0600, pri=10) active by UUID/file in fstab" bash -c '
    u_swp=$(blkid -s UUID -o value "$D1P2") &&
    grep -q "UUID=$u_swp" /etc/fstab &&
    swapon --show --noheadings | grep -qE "^${D1P2}\s+.*\s100$" &&
    swapon --show --noheadings | grep -qE "^/swap_exam04\s+file\s+.*\s10$" &&
    [ "$(stat -c %a /swap_exam04)" = "600" ] &&
    grep -q "/swap_exam04" /etc/fstab
'
check 4 "T4.2: vm.swappiness=10 and vm.vfs_cache_pressure=50 persisted in /etc/sysctl.d/" bash -c '
    [ "$(sysctl -n vm.swappiness)" = "10" ] &&
    [ "$(sysctl -n vm.vfs_cache_pressure)" = "50" ] &&
    grep -rq "vm.swappiness" /etc/sysctl.d/ &&
    grep -rq "vm.vfs_cache_pressure" /etc/sysctl.d/
'

# Task 5 (15 pts)
check 5 "T5.1: NFSv4 enabled and exports /srv/exam04_nfs_export strictly to 127.0.0.1 with root_squash" bash -c '
    systemctl is-enabled nfs-server | grep -qxE "enabled|alias|indirect" &&
    sudo exportfs -v | grep "/srv/exam04_nfs_export" | grep -q "127.0.0.1" &&
    sudo exportfs -v | grep "/srv/exam04_nfs_export" | grep -qE "(^|,|\()root_squash(,|\))" &&
    ! sudo exportfs -v | grep "/srv/exam04_nfs_export" | grep -q "no_root_squash"
'
check 5 "T5.2: autofs enabled/active and direct map mounts /mnt/exam04_autofs" bash -c '
    systemctl is-enabled autofs | grep -qx "enabled" &&
    systemctl is-active autofs | grep -qx "active" &&
    grep -qx "NFS_DATA_OK" /mnt/exam04_autofs/hello_nfs.txt
'
check 5 "T5.3: systemd.automount unit active and mounts /mnt/exam04_sysd_nfs" bash -c '
    systemctl list-units --type=automount | grep -q "mnt-exam04_sysd_nfs.automount" &&
    grep -qx "NFS_DATA_OK" /mnt/exam04_sysd_nfs/hello_nfs.txt
'

# Task 6 (15 pts)
check 15 "T6: iSCSI target/initiator persistent, EX04_ISCSI mounted by UUID + _netdev" bash -c '
    sudo iscsiadm -m session | grep -q "iqn.2026-12.local.exam:target04" &&
    [ "$(sudo iscsiadm -m node -T iqn.2026-12.local.exam:target04 -p 127.0.0.1:3260 -o show | awk -F"= " "/node\.startup/{print \$2}")" = "automatic" ] &&
    grep -qx "ISCSI_OK" /mnt/exam04_iscsi/lun_ok.txt &&
    iscsi_dev=$(findmnt -no SOURCE /mnt/exam04_iscsi) &&
    [ "$(blkid -s LABEL -o value "$iscsi_dev")" = "EX04_ISCSI" ] &&
    u_isc=$(blkid -s UUID -o value "$iscsi_dev") &&
    grep -q "UUID=$u_isc" /etc/fstab &&
    grep -q "_netdev" /etc/fstab &&
    { systemctl is-enabled target >/dev/null 2>&1 || systemctl is-enabled rtslib-fb-targetctl >/dev/null 2>&1; } &&
    { systemctl is-enabled iscsi >/dev/null 2>&1 || systemctl is-enabled open-iscsi >/dev/null 2>&1; }
'

# Task 7 (10 pts)
check 10 "T7: io_bench.tmp removed, findmnt --verify passes, io_report.txt accurate" bash -c '
    [ ! -e /mnt/exam04_lvm/io_bench.tmp ] &&
    sudo findmnt --verify &&
    sudo mount -a &&
    grep -qx "direct_write_tested=yes" /var/tmp/exam04/io_report.txt &&
    grep -qx "lvm_mount_fstype=xfs" /var/tmp/exam04/io_report.txt &&
    grep -qx "autofs_active=active" /var/tmp/exam04/io_report.txt &&
    grep -qE "^iscsi_session_count=[1-9][0-9]*$" /var/tmp/exam04/io_report.txt
'

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam04.sh
/var/tmp/verify_exam04.sh
```

---

## Cleanup

```bash
read -r EXAM_D1 < /var/tmp/exam04/.disks
EXAM_D2=$(sed -n '2p' /var/tmp/exam04/.disks)
part_dev() { if [[ $1 == *[0-9] ]]; then echo "${1}p${2}"; else echo "${1}${2}"; fi; }

sudo chattr -i /mnt/exam04_ext4/locked.conf 2>/dev/null || true
sudo umount /mnt/exam04_iscsi /mnt/exam04_autofs /mnt/exam04_sysd_nfs /mnt/exam04_lvm /mnt/exam04_xfs /mnt/exam04_ext4 /mnt/exam04_bind /mnt/exam04_ram /mnt/exam04_snap 2>/dev/null || true
sudo swapoff "$(part_dev "$EXAM_D1" 2)" /swap_exam04 2>/dev/null || true

sudo iscsiadm -m node -T iqn.2026-12.local.exam:target04 -p 127.0.0.1:3260 --logout 2>/dev/null || true
sudo iscsiadm -m node -T iqn.2026-12.local.exam:target04 -p 127.0.0.1:3260 --op delete 2>/dev/null || true
sudo targetcli clearconfig confirm=True 2>/dev/null || true

sudo lvremove -f vg_exam04/lv_data 2>/dev/null || true
sudo vgremove -f vg_exam04 2>/dev/null || true
sudo pvremove -ff -y "$(part_dev "$EXAM_D2" 1)" 2>/dev/null || true
sudo wipefs -a "$EXAM_D1" "$EXAM_D2" 2>/dev/null || true
sudo partprobe "$EXAM_D1" "$EXAM_D2" 2>/dev/null || true

sudo cp /var/tmp/exam04/.fstab.bak /etc/fstab
sudo cp /var/tmp/exam04/.exports.bak /etc/exports 2>/dev/null || sudo truncate -s 0 /etc/exports
sudo rm -f /etc/exports.d/exam04.exports /etc/auto.master.d/exam04.autofs /etc/auto.exam04_direct /etc/sysctl.d/99-exam04-swap.conf /swap_exam04
sudo exportfs -rav 2>/dev/null || true
sudo sysctl --system >/dev/null
sudo systemctl daemon-reload
sudo systemctl stop autofs 2>/dev/null || true

sudo rm -rf /mnt/exam04_* /srv/exam04_* /var/tmp/exam04 /var/tmp/verify_exam04.sh
```