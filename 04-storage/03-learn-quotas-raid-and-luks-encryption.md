# Filesystem Quotas, Software RAID (`mdadm`), and Disk Encryption (`LUKS2`)

> **Exam Scope Note:** Modern LFCS blueprints prioritize VFS/`ext4`/`XFS`/`/etc/fstab`, LVM2/swap, and remote storage (NFS/`autofs`/iSCSI). Disk quotas, `mdadm` software RAID, and `LUKS2` encryption appeared in earlier LFCS objectives and remain essential Linux storage engineering skills for production servers. Treat this unit as an extended systems-administration module.

---

## 1. Filesystem Quotas (`ext4` vs. `XFS`)

Even on a dedicated multi-terabyte volume, a single runaway script or unmonitored user upload can consume 100% of blocks or inodes and halt every service sharing that mount. Filesystem quotas enforce per-user, per-group, or per-directory (project) ceilings directly in kernel space, returning `EDQUOT` (`Disk quota exceeded`) to offending writers while leaving neighbors unaffected.

Every quota rule tracks two independent resources — **data blocks** (storage capacity) and **inodes** (file/directory count) — with two enforcement tiers:

- **Soft limit:** warning threshold. Users may exceed it temporarily, starting a countdown timer (**grace period**, default 7 days). Once the grace timer expires without dropping below the soft limit, the soft limit acts like a hard limit.
- **Hard limit:** absolute ceiling enforced immediately by the kernel; writes exceeding it fail right away.

### 1.1 `ext4` Quotas (`quota`, `quotacheck`, `setquota`, `repquota`)

Packages: `quota` (Ubuntu 26.04 LTS and Rocky/AlmaLinux 10).

`ext4` traditionally stores quota accounting in hidden/root-owned files (`aquota.user`, `aquota.group`) enabled via mount options in `/etc/fstab`:

```text
UUID=<ext4-uuid>  /srv/home  ext4  defaults,usrquota,grpquota  0  2
```

*(Note: newer `ext4` filesystems formatted with `mkfs.ext4 -O quota` store quota accounting inside reserved internal metadata inodes, removing the need for `aquota.*` files and `quotacheck` — `quotaon` turns accounting on directly. On standard mounts lacking `-O quota`, run `quotacheck` first.)*

Setup workflow (traditional `ext4` with `usrquota,grpquota`):

```bash
# 1. Mount (or remount) with quota options active
sudo mount -o remount /srv/home

# 2. Scan mounted FS and initialize aquota.user / aquota.group (-c create, -u user, -g group, -m no remount-ro)
sudo quotacheck -cugm /srv/home

# 3. Activate kernel enforcement
sudo quotaon -vu /srv/home
sudo quotaon -vg /srv/home

# 4. Set limits non-interactively (user alice: 100M soft / 120M hard blocks in 1K units, 500/600 inodes)
#    (Interactive editor alternative: sudo edquota -u alice)
sudo setquota -u alice 102400 122880 500 600 /srv/home

# 5. Adjust grace periods (-t) and audit usage across all accounts
sudo setquota -t 86400 86400 /srv/home     # 24h block grace, 24h inode grace (seconds)
sudo repquota -as /srv/home                # Summary across users/groups (-h human, -s sizes)
quota -us alice                            # Inspect a single user's live usage
```

### 1.2 `XFS` Quotas (`xfs_quota` and Project Quotas)

`XFS` handles quotas completely differently from `ext4`:

- **No `aquota.*` files, no `quotacheck`, no `quotaon`:** `XFS` maintains quota B+ trees natively inside its own journaled filesystem metadata.
- **Mount-time activation trap:** `XFS` quota accounting flags (`uquota`, `gquota`, **`pquota`**) are read **strictly at initial `mount` time**. Running `mount -o remount,uquota /mnt/xfs` on an already-mounted XFS filesystem fails to turn accounting on (`dmesg` warns that quota flags cannot change on remount). Unmount and mount cleanly (for `/`, add `rootflags=uquota,pquota` to kernel boot parameters).
- **`pquota` (project/directory quotas):** unlike `ext4` user/group quotas, `XFS` `pquota` caps an arbitrary **directory subtree** regardless of which user owns the files inside it.

```text
# /etc/fstab (mount fresh so uquota,pquota activate cleanly):
UUID=<xfs-uuid>  /srv/xfs_data  xfs  defaults,uquota,pquota  0  0
```

Managing user and project limits via `xfs_quota -x` (expert mode):

```bash
# User block & inode limits
sudo xfs_quota -x -c 'limit bsoft=100m bhard=120m isoft=500 ihard=600 alice' /srv/xfs_data

# Directory project quota setup (/etc/projects maps ID -> path; /etc/projid maps name -> ID)
echo '10:/srv/xfs_data/team_a' | sudo tee -a /etc/projects >/dev/null
echo 'team_a:10'               | sudo tee -a /etc/projid   >/dev/null
sudo xfs_quota -x -c 'project -s team_a' /srv/xfs_data
sudo xfs_quota -x -c 'limit -p bsoft=200m bhard=250m team_a' /srv/xfs_data

# Reporting (blocks, inodes, human-readable) and state check
sudo xfs_quota -x -c 'state' /srv/xfs_data
sudo xfs_quota -x -c 'report -bih' /srv/xfs_data
```

---

## 2. Software RAID (`mdadm`)

The Linux kernel Multiple Device (`md`) driver aggregates multiple block devices or partitions (GPT type `fd00` / MBR `fd`) into redundant virtual block devices (`/dev/md0`, `/dev/md/data`). While LVM `raid1` uses Device Mapper (`dm-raid`), classic `mdadm` manages standalone `md` arrays directly above raw disks or beneath LVM (`disk -> md0 -> PV -> VG -> LV`).

### 2.1 RAID Levels Compared

| Level | Min disks | Usable space | Fault tolerance | Internals & trade-offs |
| :---: | :---: | :---: | :--- | :--- |
| **RAID 0** | `2` | `N × S` | **0 disks** (any disk loss wipes all data) | Pure striping; speed only, never redundancy |
| **RAID 1** | `2` | `1 × S` | `N - 1` disks | Full mirroring; fast reads, simple recovery |
| **RAID 5** | `3` | `(N - 1) × S` | `1` disk | Distributed single parity (`XOR`). Slower small writes + *write-hole* risk without write-intent bitmap/UPS; vulnerable if a second drive fails during long rebuilds |
| **RAID 6** | `4` | `(N - 2) × S` | `2` simultaneous disks | Dual parity (`P + Q`). Safe against dual-drive failure during large-disk rebuilds |
| **RAID 10** | `4` | `(N / 2) × S` | `1` per mirror leg | Striped mirrors; high random IOPS and fast copy-only rebuilds without parity math |

### 2.2 Creating, Monitoring, and Persisting Arrays (`mdadm`)

Packages: `mdadm` (Ubuntu 26.04 LTS and Rocky/AlmaLinux 10). Metadata format `1.2` (default) places the array superblock `4 KiB` from the start of each member disk.

```bash
# Create RAID 1 with 2 active disks + 1 hot spare (pass --bitmap=internal for faster crash resyncs)
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1 --spare-devices=1 /dev/sdd1

# Create RAID 5 across 3 disks
sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/sdb2 /dev/sdc2 /dev/sdd2

cat /proc/mdstat                 # Live sync progress, [UU] active vs [U_] degraded status
sudo mdadm --detail /dev/md0     # Full array state, member roles, UUID
sudo mdadm --examine /dev/sdb1   # Inspect raw md superblock directly on a member disk
```

**Persistence config path difference:**
- **Ubuntu 26.04 LTS:** `/etc/mdadm/mdadm.conf`
- **Rocky / AlmaLinux 10:** `/etc/mdadm.conf`

Save scanned array UUID definitions and update `initramfs` so early boot knows the array names cleanly:

```bash
# Ubuntu 26.04 LTS:
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf >/dev/null
sudo dracut -f

# Rocky / AlmaLinux 10:
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf >/dev/null
sudo dracut -f
```

Always mount arrays in `/etc/fstab` using the **filesystem `UUID=`** inside `/dev/md0` (never raw member `/dev/sdb1`!).

### 2.3 Failure Simulation, Hot-Swap Replacement, and Permanent Destruction

```bash
# 1. Mark failed disk faulty -> status becomes degraded ([U_])
sudo mdadm --manage /dev/md0 --fail /dev/sdb1

# 2. Detach failed disk from the array
sudo mdadm --manage /dev/md0 --remove /dev/sdb1

# 3. Insert replacement disk (zero stale signatures first if disk previously belonged to an array)
sudo mdadm --zero-superblock /dev/sde1 2>/dev/null || true
sudo mdadm --manage /dev/md0 --add /dev/sde1

# 4. Watch automatic rebuild until [UU] returns
cat /proc/mdstat
```

**Permanent teardown trap:** stopping `/dev/md0` without wiping member superblocks leaves `md` metadata on disk so the kernel auto-assembles `/dev/md127` again on reboot! Always clean in exact reverse order:

```bash
sudo umount /mnt/raid
# Remove mount from /etc/fstab and ARRAY line from mdadm.conf, then:
sudo mdadm --stop /dev/md0
sudo mdadm --zero-superblock /dev/sdb1 /dev/sdc1 /dev/sdd1
```

---

## 3. Block-Layer Encryption (`LUKS2`, `cryptsetup`, and `/etc/crypttab`)

### 3.1 Under the Hood: `dm-crypt` and `LUKS2` Architecture

Linux encrypts disks cleanly at the **block device layer** using **`dm-crypt`** (another Device Mapper target beneath filesystems and LVM). Every 512-byte sector passes transparently through **`AES-XTS`** encryption in kernel space (`cryptsetup benchmark` measures hardware AES-NI speed).

Modern `cryptsetup` defaults to **`LUKS2`** (*Linux Unified Key Setup v2*):
- Stores a cleartext **JSON metadata header** (plus redundant backup header and checksums) at the start of the partition (`16 MiB` default header alignment).
- Holds a single random **volume (master) key** wrapped independently inside up to **32 keyslots** (`0–31`). Each keyslot stores a passphrase or keyfile stretched with **`Argon2id`** (memory-hard KDF resisting brute-force GPUs). Changing a passphrase or adding a backup keyfile never re-encrypts terabytes of disk data — it simply wraps the same master key into another keyslot!

**Irreversible loss warning:** `cryptsetup luksFormat` erases existing data headers, and **if you lose both all valid passphrases/keyfiles AND the LUKS header**, recovery is mathematically impossible. Back up critical LUKS headers offline immediately:

```bash
sudo cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file /root/sdb1-luks2.hdr
sudo chmod 0400 /root/sdb1-luks2.hdr
```

### 3.2 Encrypting, Opening, Formatting, and Managing Keyslots

Packages: `cryptsetup` (both distributions).

```bash
# 1. Initialize LUKS2 container (prompts YES uppercase; use --batch-mode carefully in scripts)
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup luksDump /dev/sdb1           # Inspect LUKS2 version, cipher, Argon2id keyslots, UUID

# 2. Unlock into /dev/mapper/crypt_data
sudo cryptsetup open /dev/sdb1 crypt_data
sudo cryptsetup status crypt_data

# 3. Format inner filesystem & mount
sudo mkfs.xfs -L SEC_DATA /dev/mapper/crypt_data
sudo mkdir -p /mnt/secure_vol
sudo mount /dev/mapper/crypt_data /mnt/secure_vol
```

Managing multiple keyslots (`0–31`):

```bash
# Generate a 0400 binary keyfile for unattended boot unlock and enroll it into a free slot
sudo dd if=/dev/urandom of=/etc/luks-keys/crypt_data.key bs=512 count=1
sudo chmod 0400 /etc/luks-keys/crypt_data.key
sudo cryptsetup luksAddKey /dev/sdb1 /etc/luks-keys/crypt_data.key

sudo cryptsetup luksChangeKey /dev/sdb1                # Rotate passphrase in place
sudo cryptsetup luksKillSlot /dev/sdb1 1               # Remove slot 1 (never kill last active slot!)
```

### 3.3 Persistent Unlocking (`/etc/crypttab` + `/etc/fstab`)

**Critical UUID distinction:**
- **`/etc/crypttab`** identifies the **outer raw LUKS container** (`sudo cryptsetup luksUUID /dev/sdb1` or `blkid /dev/sdb1` showing `TYPE="crypto_LUKS"`).
- **`/etc/fstab`** identifies `/dev/mapper/crypt_data` (or the **inner filesystem UUID** inside the decrypted mapper device — which is completely different from the LUKS partition UUID!).

```text
# /etc/crypttab: <mapper_name>  <raw_LUKS_UUID>                         <keyfile_or_none>                 <options>
crypt_data       UUID=11112222-3333-4444-5555-666677778888              /etc/luks-keys/crypt_data.key     luks,nofail

# /etc/fstab:
/dev/mapper/crypt_data  /mnt/secure_vol  xfs  defaults,nofail,x-systemd.device-timeout=10s  0  0
```

`systemd-cryptsetup-generator` turns `/etc/crypttab` entries into `systemd-cryptsetup@crypt_data.service` units automatically on `daemon-reload`:

```bash
sudo systemctl daemon-reload
sudo systemctl start systemd-cryptsetup@crypt_data.service
sudo mount -a
findmnt /mnt/secure_vol
```

*(Note: when encrypting the root `/` filesystem itself, `/etc/crypttab` must also be embedded inside the `initramfs` via `sudo dracut -f` so early boot prompts for a passphrase or reads a TPM/Clevis/NBDE unlock key before mounting `/`.)*

Clean permanent teardown: `sudo umount /mnt/secure_vol` -> remove entries from `/etc/fstab` and `/etc/crypttab` -> `sudo systemctl daemon-reload` -> `sudo cryptsetup close crypt_data` -> `sudo wipefs -a /dev/sdb1`.

---

## 4. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| `ext4` / `XFS` quota packages | `quota`, `xfsprogs` | `quota`, `xfsprogs` |
| `mdadm` persistent config | `/etc/mdadm/mdadm.conf` | `/etc/mdadm.conf` |
| `initramfs` update after RAID/LUKS change | `sudo dracut -f` | `sudo dracut -f` |
| LUKS2 / crypttab package | `cryptsetup` (`systemd-cryptsetup`) | `cryptsetup` (`systemd-cryptsetup`) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `xfs_quota` prints `Function not implemented` / `XFS_QUOTARM` after `mount -o remount,uquota` | XFS reads quota flags strictly on initial mount | `umount /mnt/xfs`, then `mount` cleanly with `-o uquota,pquota` |
| `quotacheck` refuses or fails on `XFS` | `quotacheck` is `ext4`/VFS only; XFS uses internal metadata | Use `xfs_quota -x`, never `quotacheck` or `quotaon` |
| Stopped `md0` reappears as `/dev/md127` after reboot | Stale `md` superblocks remained on member partitions | Run `mdadm --stop` followed by `mdadm --zero-superblock` on every member |
| `/etc/fstab` fails mounting `UUID=<LUKS-UUID>` | Put outer `crypto_LUKS` UUID in `fstab` instead of `/dev/mapper/name` or inner FS UUID | Keep `crypto_LUKS` UUID in `/etc/crypttab`; use `/dev/mapper/<name>` or inner FS UUID in `/etc/fstab` |
| Unattended LUKS unlock rejects keyfile (`WARNING: key file ... has insecure permissions` / prompt hangs) | Wrong keyfile path, wrong perms, or keyfile not enrolled via `luksAddKey` | Enroll keyfile with `cryptsetup luksAddKey`, `chmod 0400`, check `/etc/crypttab` |

---

## 5. Worked End-to-End Scenario

**Situation:** Prepare `/dev/sdb1` and `/dev/sdc1` as a persistent mirrored RAID1 array `/dev/md0`, encrypt `/dev/md0` with `LUKS2` (unlocked automatically at boot via a `0400` keyfile + backed-up header), format the encrypted mapper volume as `XFS` with user and project quotas active at `/srv/vault`, and enforce a `50M` hard limit on directory `/srv/vault/dept_x`.

```bash
# 1. Create RAID1 array and persist ARRAY definition
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1 --metadata=1.2
# Ubuntu: /etc/mdadm/mdadm.conf | Rocky 10: /etc/mdadm.conf
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf >/dev/null

# 2. Initialize LUKS2, back up header, enroll unattended keyfile
sudo cryptsetup luksFormat /dev/md0
sudo mkdir -p /etc/luks-keys
sudo dd if=/dev/urandom of=/etc/luks-keys/vault.key bs=512 count=1 status=none
sudo chmod 0400 /etc/luks-keys/vault.key
sudo cryptsetup luksAddKey /dev/md0 /etc/luks-keys/vault.key
sudo cryptsetup luksHeaderBackup /dev/md0 --header-backup-file /root/md0-vault.hdr && sudo chmod 0400 /root/md0-vault.hdr

# 3. Unlock, format XFS, configure crypttab + fstab (with uquota,pquota active from first mount!)
sudo cryptsetup open /dev/md0 crypt_vault --key-file /etc/luks-keys/vault.key
sudo mkfs.xfs -L SEC_VAULT /dev/mapper/crypt_vault
sudo mkdir -p /srv/vault

luks_uuid=$(sudo cryptsetup luksUUID /dev/md0)
fs_uuid=$(sudo blkid -s UUID -o value /dev/mapper/crypt_vault)
echo "crypt_vault  UUID=$luks_uuid  /etc/luks-keys/vault.key  luks,nofail" | sudo tee -a /etc/crypttab >/dev/null
echo "UUID=$fs_uuid  /srv/vault  xfs  defaults,uquota,pquota,_netdev,nofail  0  0" | sudo tee -a /etc/fstab >/dev/null

sudo systemctl daemon-reload
sudo mount -a

# 4. Enforce XFS project quota on /srv/vault/dept_x
sudo mkdir -p /srv/vault/dept_x
echo '101:/srv/vault/dept_x' | sudo tee -a /etc/projects >/dev/null
echo 'dept_x:101'            | sudo tee -a /etc/projid   >/dev/null
sudo xfs_quota -x -c 'project -s dept_x' /srv/vault
sudo xfs_quota -x -c 'limit -p bsoft=40m bhard=50m dept_x' /srv/vault
sudo xfs_quota -x -c 'report -pbih' /srv/vault
```

---

## 6. Offline Manual References

- `man 8 quota`, `man 8 quotacheck`, `man 8 quotaon`, `man 8 setquota`, `man 8 repquota`, `man 8 xfs_quota`
- `man 8 mdadm`, `man 5 mdadm.conf`, `man 4 md`
- `man 8 cryptsetup`, `man 5 crypttab`, `man 8 systemd-cryptsetup-generator`