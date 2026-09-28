# Remote Storage (NFS, SMB/CIFS, iSCSI/NBD), Automounters, and I/O Performance

## 1. File-Level vs. Block-Level Network Storage

Network storage follows one of two architectures: either the remote server owns the filesystem and exports directories over a file protocol, or the remote server exports raw block sectors and your host creates and owns the filesystem locally.

| Technology | Layer & default port | Filesystem owner | Concurrent multi-client RW | Primary use case |
| :--- | :--- | :--- | :---: | :--- |
| **NFS** | File (`2049/tcp`) | NFS server | Yes (POSIX ownership/modes) | Shared Linux app data, `/home`, backups |
| **SMB / CIFS** | File (`445/tcp`) | SMB server | Yes (authenticated + mapped IDs) | Windows/NAS cross-platform shares |
| **iSCSI** | Block (`3260/tcp`) | Initiator (client) | **No** *(needs cluster FS such as OCFS2; `GFS2` removed in EL10)* | Dedicated SAN virtual disks |
| **NBD** | Block (`10809/tcp`) | NBD client | **No** | Raw disk exports, `qemu-nbd` image mounts |

Mounting the same `ext4` or `XFS` iSCSI LUN read-write on two hosts simultaneously destroys metadata rapidly because each kernel caches dentries and inodes independently without distributed lock coordination.

---

## 2. Network File System (NFSv4.2 and NFSv3)

### 2.1 Under the Hood: NFSv4.2 `COMPOUND` RPCs, Leases, and `nfsd` Threads

- **NFSv3 (`vers=3`):** splits operations across multiple helper daemons and ports (`rpcbind` `111/tcp+udp`, `mountd`, `statd`), complicating firewall rules.
- **NFSv4 (`vers=4.2` / `4.1`):** consolidates lookups, opens, locks, and reads into **`COMPOUND` RPCs** over a **single TCP port (`2049`)**.
  - **Stateful leases and grace period:** the server tracks open files and byte-range locks via timed leases. If the NFS server restarts, it enters a brief **grace period** so existing clients can reclaim locks without letting newcomers steal them.
  - **Kernel worker threads (`/proc/fs/nfsd/threads`):** NFSv4 serving executes directly inside kernel `nfsd` threads (typically `8` by default, tunable via `/etc/nfs.conf` -> `[nfsd] threads=`). That is why `systemctl status nfs-server` shows **`active (exited)`** when healthy: the user-space helper merely configures kernel exports and threads, then exits.
  - **Identity mapping (`AUTH_SYS` vs `idmapd`):** under default `sec=sys` on NFSv4, modern kernels send numeric UID/GID directly when clients/servers share IDs, or map `user@domain` names via `nfsidmap` using `/etc/idmapd.conf` (`Domain =`).

### 2.2 Server Configuration (`/etc/exports` and `/etc/exports.d/*.exports`)

- Ubuntu 26.04 LTS: `sudo apt install nfs-kernel-server` (`nfs-server.service`).
- Rocky / AlmaLinux 10: `sudo dnf install nfs-utils` (`nfs-server.service`).

```text
/srv/nfs/shared    192.168.56.0/24(rw,sync,no_subtree_check)
/srv/nfs/ro_docs   192.168.56.25(ro,sync) 192.168.56.26(rw,sync,no_root_squash)
```

**Whitespace trap:** Never place a space between the host/CIDR and `(`. Writing `/srv/nfs/shared 192.168.56.0/24 (rw)` exports read-only (`ro` default) to `192.168.56.0/24` and exports `rw` to wildcard **`*`**!

Key export flags:
- `rw` / `ro`: read-write or read-only.
- `sync` *(safe default)* vs `async`: `sync` commits data to stable storage before acknowledging writes.
- `no_subtree_check`: prevents rename failures on subdirectory exports.
- `root_squash` *(default)* vs `no_root_squash` vs `all_squash`: `root_squash` maps client `UID 0` (`root`) to `nobody` (`65534`) so remote root cannot overwrite server-owned root files; `all_squash` maps *every* user to `anonuid`/`anongid`.

```bash
sudo exportfs -rav      # Re-read /etc/exports and /etc/exports.d/*.exports
sudo exportfs -v        # Effective exports (mirrored in /var/lib/nfs/etab)
sudo systemctl enable --now nfs-server
cat /proc/fs/nfsd/threads
```

### 2.3 Client Mounting and Persistence

Packages: `nfs-common` (Ubuntu 26.04 LTS) vs `nfs-utils` (Rocky/AlmaLinux 10).

Note: `showmount -e <server>` queries legacy `rpcbind`/`mountd` (`111`/ephemeral). On an NFSv4 server allowing strictly TCP `2049`, `showmount -e` times out even when `mount -t nfs` works cleanly.

```bash
sudo mount -t nfs -o vers=4,rw,hard 192.168.56.12:/srv/nfs/shared /mnt/nfs
```

- `hard` *(safe default)* vs `soft`: `hard` retries indefinitely during outages rather than corrupting in-flight writes (always pair with `nofail` in `/etc/fstab` so offline servers never hang boot). `soft` returns I/O errors on timeout — appropriate only for non-critical read-only data.
- Legacy `intr` has been a kernel no-op since Linux `2.6.25` (`SIGKILL` interrupts hung `hard` mounts natively).

Persistent `/etc/fstab` entry (`sudo systemctl daemon-reload && sudo mount -a`):

```text
192.168.56.12:/srv/nfs/shared  /mnt/nfs  nfs  defaults,_netdev,nofail,x-systemd.device-timeout=10s  0  0
```

Inspect negotiated mount options and per-op latency via `nfsstat -m` and `nfsiostat 2`.

---

## 3. SMB / CIFS Server Basics, Discovery, and Client Mounting

### 3.1 Minimal Samba Server Setup (for Labs and Quick File Sharing)

Packages: `samba` (`smbd.service` on Ubuntu) vs `samba` (`smb.service` on Rocky/AlmaLinux 10).

```ini
# /etc/samba/smb.conf (append share stanza)
[labshare]
    path = /srv/smb_lab
    browseable = yes
    read only = no
    valid users = smbuser
```

Validate syntax, create a dedicated Samba password (stored separately from `/etc/shadow` in Samba's `tdbsam` DB), configure firewall, and set SELinux labeling on Rocky/AlmaLinux 10:

```bash
sudo testparm -s                                            # Syntax audit
sudo smbpasswd -a smbuser                                   # Account must exist in /etc/passwd first
# Rocky/AlmaLinux 10 (specific label preferred over broad samba_export_all_rw boolean):
sudo semanage fcontext -a -t samba_share_t "/srv/smb_lab(/.*)?"
sudo restorecon -Rv /srv/smb_lab
sudo firewall-cmd --permanent --add-service=samba && sudo firewall-cmd --reload
sudo systemctl enable --now smb                             # Ubuntu: smbd
```

### 3.2 Client Discovery and Secure Credential Mounting

Client packages: `cifs-utils` + `smbclient` (Ubuntu) vs `cifs-utils` + `samba-client` (Rocky/AlmaLinux 10).

Always list exported share names first with `smbclient`:

```bash
smbclient -L //192.168.56.20 -U smbuser      # -N for anonymous/guest listing
```

Because `/etc/fstab` is world-readable (`0644`), never embed `password=...` inside `/etc/fstab`. Store credentials in a root-only file:

```bash
cat <<'EOF' | sudo tee /etc/cifs-credentials >/dev/null
username=smbuser
password=SecretPassword!
domain=WORKGROUP
EOF
sudo chmod 0600 /etc/cifs-credentials
```

Because SMB does not expose native Linux inode UID/GID ownership by default, `mount.cifs` assigns ownership to `root:root` unless explicitly mapped in `/etc/fstab`:

```text
//192.168.56.20/labshare  /mnt/smb  cifs  credentials=/etc/cifs-credentials,uid=1000,gid=1000,file_mode=0660,dir_mode=0770,_netdev,nofail  0  0
```

---

## 4. Network Block Devices: iSCSI, Multipath Awareness, and NBD

### 4.1 iSCSI Target (`targetcli` / `targetcli-fb`)

An iSCSI target encapsulates SCSI commands inside TCP Protocol Data Units (**PDUs**) on port `3260`, exposing block devices or file backstores through a Target Portal Group (`tpg1`), LUN mapping, and client IQN Access Control Lists (ACLs). IQNs follow `iqn.YYYY-MM.<reversed-domain>:<id>`.

Packages and units: `targetcli-fb` (`rtslib-fb-targetctl.service`) on Ubuntu 26.04 LTS vs `targetcli` (`target.service`) on Rocky/AlmaLinux 10.

```text
# Inside 'sudo targetcli':
/backstores/block create dev=/dev/vg_san/lv_lun1 name=lun1_bs
# Or file-backed test LUN: /backstores/fileio create bs1 /srv/iscsi/disk1.img 1G
/iscsi create iqn.2026-12.com.example:target1
/iscsi/iqn.2026-12.com.example:target1/tpg1/luns create /backstores/block/lun1_bs
/iscsi/iqn.2026-12.com.example:target1/tpg1/acls create iqn.2026-12.com.example:client01
# Optional CHAP inside ACL: set auth userid=iscsiuser password=StrongChapPassword
saveconfig
exit
```

`saveconfig` writes `/etc/target/saveconfig.json`; enable the target unit so LUNs re-export on boot.

### 4.2 iSCSI Initiator (`iscsiadm`) and Persistence

Packages and units: `open-iscsi` (`iscsid` + `open-iscsi`) on Ubuntu vs `iscsi-initiator-utils` (`iscsid` + `iscsi`) on Rocky/AlmaLinux 10.

1. Match `/etc/iscsi/initiatorname.iscsi` exactly to the ACL IQN:
   ```text
   InitiatorName=iqn.2026-12.com.example:client01
   ```
2. Optional CHAP in `/etc/iscsi/iscsid.conf` (`node.session.timeo.replacement_timeout` tunes how long SCSI I/O stalls during brief link blips before returning errors — default `120`s):
   ```text
   node.session.auth.authmethod = CHAP
   node.session.auth.username = iscsiuser
   node.session.auth.password = StrongChapPassword
   ```
3. Restart `iscsid` so it reads the updated IQN and CHAP values:
   ```bash
   sudo systemctl enable --now iscsid && sudo systemctl restart iscsid
   ```
4. Discover, log in, verify attached SCSI device, and persist automatic boot login:
   ```bash
   sudo iscsiadm -m discovery -t sendtargets -p 192.168.56.12:3260
   sudo iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.12:3260 --login
   sudo iscsiadm -m session -P 3
   sudo iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.12:3260 \
     --op update -n node.startup -v automatic
   ```
5. Partition, format, and add to `/etc/fstab` strictly by **`UUID=`** plus **`_netdev,nofail,x-systemd.device-timeout=15s`** (never `/dev/sdb1`, because probe order varies across logins). `_netdev` guarantees `systemd` orders the mount strictly after `network-online.target` and unmounts it cleanly before shutting down networking.
6. Teardown: `sudo umount /mnt/iscsi` -> `--logout` -> `--op delete` (only when detaching permanently).

*(Enterprise awareness: when dual NICs attach to redundant SAN portals, **`multipathd`** from `multipath-tools`/`device-mapper-multipath` combines `/dev/sdb` and `/dev/sdc` sharing the same WWID into a single failover device `/dev/mapper/mpatha`.)*

### 4.3 NBD (Network Block Device)

Exports raw block devices or disk images over TCP `10809` with minimal protocol overhead (`nbd-server` / `nbd-client`), sharing the kernel `nbd` driver used locally to inspect VM images with `qemu-nbd`:

```bash
sudo modprobe nbd
sudo nbd-client 192.168.56.12 10809 /dev/nbd0 -N export1
sudo nbd-client -d /dev/nbd0
# Local qcow2 inspection: sudo qemu-nbd -c /dev/nbd0 /var/lib/libvirt/images/vm.qcow2
```

---

## 5. On-Demand Automounting (`autofs` and `systemd.automount`)

Static `/etc/fstab` mounts hold remote connections open constantly. Automounters mount transparently on first path traversal and unmount after an idle period.

### 5.1 `autofs` Indirect and Direct Maps

Install `autofs` and run `sudo systemctl enable --now autofs`. Master configs live in `/etc/auto.master` and drop-ins `/etc/auto.master.d/*.autofs`.

- **Indirect map:** owns the entire parent directory (`/nfs`, hiding any pre-existing local files inside it while running). `--ghost` pre-populates stub mount folders so `ls /nfs` lists shares before mounting; wildcard `*` + `&` maps dynamic subdirectories:
  ```text
  # /etc/auto.master.d/nfs.autofs
  /nfs    /etc/auto.nfs    --timeout=60 --ghost

  # /etc/auto.nfs
  shared     -fstype=nfs,rw      192.168.56.12:/srv/nfs/shared
  *          -fstype=nfs,rw      192.168.56.12:/srv/homes/&
  ```
- **Direct map (`/-`):** mounts individual full paths without claiming ownership of parent directories like `/mnt/`:
  ```text
  # /etc/auto.master.d/direct.autofs
  /-    /etc/auto.direct    --timeout=120

  # /etc/auto.direct
  /mnt/finance/reports    -fstype=nfs,rw    192.168.56.12:/srv/finance
  ```

Never define the same path in both `/etc/fstab` and `autofs`. Apply edits via `sudo systemctl reload autofs`.

### 5.2 Native `systemd.automount`

Built straight into PID 1 via `/etc/fstab` with zero extra packages:

```text
192.168.56.12:/srv/nfs/shared  /mnt/shared  nfs  noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev,nofail  0  0
```

Activate with `sudo systemctl daemon-reload && sudo systemctl restart remote-fs.target`.

---

## 6. Storage I/O Performance Monitoring (`iostat`, `iotop`, `pidstat`, `dd`, `fio`)

### 6.1 Device and Process I/O Telemetry

Like `vmstat`, **line 1 of `iostat` prints boot-time cumulative averages** — always analyze lines 2+:

```bash
iostat -xz 1 5          # Extended stats, skip idle devices, 1s samples (-m for MiB/s)
sudo iotop -oPa         # Active I/O processes only with accumulated byte totals
pidstat -d 1 5          # Non-interactive per-PID read/write KB/s
```

Key `iostat -xz` metrics:
- `r/s`, `w/s`: IOPS. `rkB/s`, `wkB/s`: throughput. `rareq-sz`, `wareq-sz`: average request size in KiB (small `4K` = random IOPS-bound; large `256K+` = sequential throughput-bound).
- `aqu-sz`: average in-flight queue depth. Rising `aqu-sz` paired with rising **`await`** (queue wait + device service time in ms) proves genuine storage contention.
- **`%util` multi-queue NVMe caveat:** on a single spinning HDD, `%util = 100%` signals saturation. On multi-queue NVMe SSDs and hardware RAID, `%util` hits `100%` whenever even *one* queue holds a single request, while substantial bandwidth remains free — trust **`await`** and **`aqu-sz`**.

### 6.2 Direct Benchmarking (`dd` vs. `fio` Tail Latency)

Plain `dd if=/dev/zero of=test.bin ...` benchmarks RAM Page Cache rather than disk media. Bypass cache with `oflag=direct` (`--direct=1` in `fio`), and inspect **tail latency percentiles (`p95`/`p99`)** rather than misleading averages:

```bash
dd if=/dev/zero of=/mnt/test/bench.tmp bs=1M count=256 oflag=direct status=progress
rm -f /mnt/test/bench.tmp

# fio random 4K read with queue depth 4 (displays IOPS, BW, and clat p50/p95/p99 percentiles)
fio --name=randread --ioengine=libaio --direct=1 --rw=randread --bs=4k \
  --iodepth=4 --size=128M --numjobs=1 --time_based --runtime=10 \
  --filename=/mnt/test/fio.tmp
rm -f /mnt/test/fio.tmp
```

---

## 7. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| NFS server pkg & unit | `nfs-kernel-server` (`nfs-server`) | `nfs-utils` (`nfs-server`) |
| NFS client pkg | `nfs-common` | `nfs-utils` |
| SMB server / client pkgs | `samba` (`smbd`), `smbclient`, `cifs-utils` | `samba` (`smb`), `samba-client`, `cifs-utils` |
| iSCSI target pkg & unit | `targetcli-fb` (`rtslib-fb-targetctl`) | `targetcli` (`target`) |
| iSCSI initiator pkg & units | `open-iscsi` (`iscsid` + `open-iscsi`) | `iscsi-initiator-utils` (`iscsid` + `iscsi`) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| NFS client sees `ro` or `Permission denied` despite `(rw)` | Space before `(` in `/etc/exports` | Write `host(rw,...)`, run `exportfs -rav` |
| Boot stalls when remote share is unreachable | Missing `_netdev`/`nofail`/timeout in `/etc/fstab` | Add `_netdev,nofail,x-systemd.device-timeout=10s` + `daemon-reload` |
| `iscsiadm --login` fails (auth error 24) | IQN/CHAP mismatch or forgot `restart iscsid` | Match ACL IQN/CHAP, restart `iscsid`, rediscover and login |
| iSCSI mount vanishes at reboot | `node.startup` is `manual` or used `/dev/sdXN` | Set `node.startup = automatic`, mount by `UUID=` + `_netdev` |
| CIFS blocks non-root writes | Default owner `root:root` | Add `uid=`, `gid=`, `file_mode=`, `dir_mode=` |
| Samba share gives `Permission denied` on Rocky 10 | Wrong SELinux label on shared dir | `semanage fcontext -a -t samba_share_t "/dir(/.*)?"` + `restorecon -Rv` |
| `autofs` indirect map hides existing local dirs | Indirect map owns parent directory | Use direct map (`/-`) or dedicated empty parent dir |

---

## 8. Worked End-to-End Scenario

**Situation:** Discover available SMB shares on `192.168.56.20` before mounting `//192.168.56.20/drop` cleanly for local user `appuser` (`UID 1005`), configure on-demand `systemd.automount` NFSv4 at `/mnt/logs_ro` pointing to `192.168.56.12:/srv/nfs/logs`, and verify whether disk latency (`await`/`aqu-sz`) shows real contention.

```bash
# 1. Discover SMB shares first, store creds at 0600
smbclient -L //192.168.56.20 -U svc_smb
sudo tee /etc/cifs-credentials >/dev/null <<'EOF'
username=svc_smb
password=SmbPass!2026
EOF
sudo chmod 0600 /etc/cifs-credentials

sudo mkdir -p /mnt/smb_drop /mnt/logs_ro
cat <<'EOF' | sudo tee -a /etc/fstab >/dev/null
//192.168.56.20/drop         /mnt/smb_drop  cifs  credentials=/etc/cifs-credentials,uid=1005,gid=1005,file_mode=0660,dir_mode=0770,_netdev,nofail  0  0
192.168.56.12:/srv/nfs/logs  /mnt/logs_ro   nfs   noauto,x-systemd.automount,x-systemd.idle-timeout=30,ro,_netdev,nofail                              0  0
EOF

sudo findmnt --verify --verbose && sudo systemctl daemon-reload && sudo mount -a
sudo systemctl restart remote-fs.target
ls /mnt/logs_ro
nfsstat -m

# 2. Check await and aqu-sz (rows 2+)
iostat -xz 1 4
```

---

## 9. Offline Manual References

- `man 5 exports`, `man 5 nfs`, `man 8 exportfs`, `man 8 nfsstat`, `man 5 idmapd.conf`
- `man 5 smb.conf`, `man 1 smbclient`, `man 8 mount.cifs`, `man 8 testparm`
- `man 8 targetcli`, `man 8 iscsiadm`, `man 5 autofs`, `man 5 auto.master`, `man 1 iostat`, `man 8 iotop`, `man 1 fio`