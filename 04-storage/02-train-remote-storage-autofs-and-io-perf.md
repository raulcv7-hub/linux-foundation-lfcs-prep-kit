# Lab: Remote Storage (NFS, SMB/CIFS, iSCSI/NBD), Automounters, and I/O Performance

Run across `rocky-node` (`192.168.56.12`, server) and `ubuntu-node` (`192.168.56.11`, client). Take snapshots of both VMs first. Always add `_netdev,nofail,x-systemd.device-timeout=10s` to persistent remote `/etc/fstab` mounts, and never mount the same `ext4`/`XFS` iSCSI LUN on both hosts concurrently.

---

## Part 1 — NFSv4 Server and Client

1. On `rocky-node`, install `nfs-utils` and create `/srv/nfs/{shared,readonly,rootsquash}` (`chmod 0777 /srv/nfs/shared /srv/nfs/rootsquash`), seeding `server_note.txt` inside each.
2. Intentionally insert a space before `(` in `/etc/exports`:
   `/srv/nfs/shared 192.168.56.11 (rw,sync,no_subtree_check)`
   Run `sudo exportfs -rav` and `sudo exportfs -v` observing the broken wildcard export!
3. Fix `/etc/exports` and add modular `/etc/exports.d/extra.exports`:
   - `/srv/nfs/shared` -> `192.168.56.11(rw,sync,no_subtree_check,no_root_squash)`
   - `/srv/nfs/readonly` -> `192.168.56.0/24(ro,sync,no_subtree_check)`
   - `/srv/nfs/rootsquash` -> `192.168.56.11(rw,sync,no_subtree_check,root_squash)`
   Run `sudo exportfs -rav`, enable `nfs-server`, verify `active (exited)` status plus `cat /proc/fs/nfsd/threads`, and open `nfs` (`2049/tcp`) permanently in `firewalld`.
4. On `ubuntu-node`, install `nfs-common`. Run `showmount -e 192.168.56.12` (confirming NFSv4-only firewall blocks legacy `rpcbind`/`mountd`), then mount `/srv/nfs/shared` at `/mnt/nfs_shared` and `/srv/nfs/rootsquash` at `/mnt/nfs_squash` (`-t nfs -o vers=4,rw,hard`).
5. Create `from_root.txt` as `root` on `ubuntu-node` inside both mounts, and compare `ls -l` ownership on `rocky-node` (`root` vs `nobody`/`65534`).
6. Persist `/mnt/nfs_shared` in `/etc/fstab` (`_netdev,nofail,x-systemd.device-timeout=10s`), run `findmnt --verify`, `daemon-reload`, `mount -a`, and inspect `nfsstat -m` and `nfsiostat 2 3`.

---

## Part 2 — SMB / CIFS Minimal Server, Discovery (`smbclient`), and Secure Mounting

1. **Minimal Samba server on `rocky-node`:**
   ```bash
   sudo dnf install -y samba
   sudo mkdir -p /srv/smb_lab
   sudo useradd -M -s /sbin/nologin smbuser 2>/dev/null || true
   printf 'LabSmb!26\nLabSmb!26\n' | sudo smbpasswd -a smbuser
   sudo chown smbuser:smbuser /srv/smb_lab
   sudo chmod 0770 /srv/smb_lab

   cat <<'EOF' | sudo tee -a /etc/samba/smb.conf >/dev/null
   [labshare]
       path = /srv/smb_lab
       browseable = yes
       read only = no
       valid users = smbuser
   EOF

   sudo testparm -s
   sudo semanage fcontext -a -t samba_share_t "/srv/smb_lab(/.*)?"
   sudo restorecon -Rv /srv/smb_lab
   sudo firewall-cmd --permanent --add-service=samba && sudo firewall-cmd --reload
   sudo systemctl enable --now smb
   ```
   *(Make a backup `/var/tmp/smb.conf.bak` before appending if you want clean rollback afterward.)*
2. **Discovery and mounting on `ubuntu-node`:** install `cifs-utils` and `smbclient` (on Rocky: `samba-client`). List shares via `smbclient -L //192.168.56.12 -U smbuser`.
3. Create `/etc/cifs-credentials` (`0600 root:root`) holding `username=smbuser`, `password=LabSmb!26`, `domain=WORKGROUP`.
4. Mount `//192.168.56.12/labshare` at `/mnt/lab_smb` first *without* `uid=`/`gid=` (verify non-root writes fail), then re-mount with `credentials=/etc/cifs-credentials,uid=1000,gid=1000,file_mode=0660,dir_mode=0770` verifying non-root write succeeds.
5. Persist in `/etc/fstab` (`_netdev,nofail`), run `findmnt --verify`, `daemon-reload`, and `mount -a`.

---

## Part 3 — iSCSI Target, Initiator, and NBD

1. On `rocky-node`, install `targetcli` and enable `--now target`. Create 512 MiB `/srv/iscsi/lun1.img`. Using `sudo targetcli`, register `/backstores/fileio` (`lun1_bs`), create `iqn.2026-12.com.lab:target1`, map `lun1_bs` under `tpg1/luns`, add ACL `iqn.2026-12.com.lab:ubuntu-client` with CHAP (`userid=iscsiuser`, `password=LabChapPass!`), run `saveconfig`, open `iscsi-target` (`3260/tcp`) permanently in `firewalld`, and verify via `sudo ss -tlnp sport = :3260`.
2. On `ubuntu-node`, install `open-iscsi`. With mismatched `/etc/iscsi/initiatorname.iscsi`, run `sudo iscsiadm -m discovery -t sendtargets -p 192.168.56.12:3260`, try `--login`, and confirm auth failure.
3. Set `InitiatorName=iqn.2026-12.com.lab:ubuntu-client`, configure CHAP in `/etc/iscsi/iscsid.conf`, restart `iscsid`, rediscover, and log in (`--login`).
4. Verify `sudo iscsiadm -m session -P 3` and `lsblk -S`. Set `node.startup = automatic`, enable `iscsid` + `open-iscsi`.
5. Partition and format the attached disk (`ext4`, label `ISCSI_DATA`), persist at `/mnt/lab_iscsi` by `UUID=` + `_netdev,nofail,x-systemd.device-timeout=15s`, write `iscsi_persisted.txt`, reboot `ubuntu-node`, and confirm automatic remount.
6. Tear down cleanly (`umount`, `--logout`, `--op delete`) and check `modinfo nbd`.

---

## Part 4 — Automounters (`autofs` and `systemd.automount`)

1. Unmount `/mnt/nfs_shared` and remove its `/etc/fstab` line on `ubuntu-node`. Install `autofs`.
2. Create `/lab_auto/local_hidden.txt`. Add `/etc/auto.master.d/lab_nfs.autofs` (`/lab_auto  /etc/auto.lab_nfs  --timeout=15 --ghost`) and `/etc/auto.lab_nfs` mapping `shared` (`rw`), `ro_docs` (`ro`), and wildcard `*  -fstype=nfs,ro  192.168.56.12:/srv/nfs/&`.
3. Enable and start `autofs`. Verify `ls /lab_auto` hides `local_hidden.txt` while listing `shared`/`ro_docs`, confirm `findmnt | grep lab_auto` is empty before access, trigger mount via `ls /lab_auto/shared`, wait 20s idle, and confirm unmount.
4. Create direct map `/etc/auto.master.d/lab_direct.autofs` (`/-  /etc/auto.lab_direct  --timeout=15`) mounting `/mnt/exact_nfs/data` -> `192.168.56.12:/srv/nfs/shared`. Reload `autofs` and verify `/mnt/` neighbors stay untouched.
5. Add native `systemd.automount` in `/etc/fstab` mounting `192.168.56.12:/srv/nfs/shared` at `/mnt/sysd_nfs` (`noauto,x-systemd.automount,x-systemd.idle-timeout=15,_netdev,nofail`), run `daemon-reload && sudo systemctl restart remote-fs.target`, verify `mnt-sysd_nfs.automount` active, trigger via `ls /mnt/sysd_nfs`, and watch idle unmount after 20s.

---

## Part 5 — Storage I/O Performance (`iostat`, `iotop`, `pidstat`, `dd`, `fio`)

1. Stream direct writes in Pane 1: `dd if=/dev/zero of=/var/tmp/lab04_io.tmp bs=1M count=512 oflag=direct`. In Pane 2 inspect `iostat -xz 1 5` (discard row 1; read `w/s`, `wkB/s`, `wareq-sz`, `aqu-sz`, `w_await`, `%util`), `sudo iotop -oPa -n 3 -b`, and `pidstat -d 1 3`. Delete `lab04_io.tmp`.
2. Compare 256 MiB writes without vs with `oflag=direct`. If `fio` is installed, run:
   ```bash
   fio --name=rr4k --ioengine=libaio --direct=1 --rw=randread --bs=4k \
     --iodepth=4 --size=128M --time_based --runtime=10 --filename=/var/tmp/lab04_fio.tmp
   ```
   Locate `clat percentiles` (`p50`, `p95`, `p99`) rather than average latency only, then delete both temp files.

---

## Part 6 — Integrated Remote Storage Drill

Export `/srv/nfs/archive` read-only strictly to `192.168.56.11` (`ro,sync,root_squash`) on `rocky-node`. Mount `/mnt/archive` on `ubuntu-node` via `systemd.automount` (`x-systemd.idle-timeout=30,_netdev,nofail`), confirm `nfsstat -m` negotiates NFSv4 on access, and verify `root` on `ubuntu-node` cannot write inside `/mnt/archive`.

---

## Cleanup Checklist

```bash
# On ubuntu-node:
sudo umount /mnt/lab_iscsi /mnt/lab_smb /mnt/nfs_shared /mnt/nfs_squash /mnt/sysd_nfs /mnt/archive 2>/dev/null || true
sudo iscsiadm -m node -T iqn.2026-12.com.lab:target1 -p 192.168.56.12:3260 --logout 2>/dev/null || true
sudo iscsiadm -m node -T iqn.2026-12.com.lab:target1 -p 192.168.56.12:3260 --op delete 2>/dev/null || true
# Clean lab entries from /etc/fstab, then:
sudo systemctl stop autofs 2>/dev/null || true
sudo rm -f /etc/cifs-credentials /etc/auto.master.d/lab_*.autofs /etc/auto.lab_* /var/tmp/lab04_*.tmp
sudo rm -rf /mnt/lab_* /mnt/nfs_* /mnt/sysd_nfs /mnt/exact_nfs /mnt/archive /lab_auto
sudo systemctl daemon-reload && sudo findmnt --verify

# On rocky-node:
sudo rm -f /etc/exports.d/extra.exports
# Clean lab lines from /etc/exports and [labshare] from /etc/samba/smb.conf, then:
sudo exportfs -rav
sudo systemctl stop smb 2>/dev/null || true
sudo semanage fcontext -d "/srv/smb_lab(/.*)?" 2>/dev/null || true
sudo firewall-cmd --permanent --remove-service=samba && sudo firewall-cmd --reload 2>/dev/null || true
sudo userdel smbuser 2>/dev/null || true
sudo targetcli clearconfig confirm=True 2>/dev/null || true
sudo rm -rf /srv/nfs /srv/iscsi /srv/smb_lab
```