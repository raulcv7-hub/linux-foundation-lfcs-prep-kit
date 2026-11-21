# Lab: Virtualization (`KVM`/`QEMU`/`libvirt`) and Containers (`Podman`, `Docker`, `Quadlet`)

Take VM snapshots before starting. Parts 1–2 work on `ubuntu-node` (Ubuntu 26.04 LTS) and `rocky-node` (Rocky / AlmaLinux 10) even without nested virtualization enabled (booting a nested guest requires nested VT-x/AMD-V in your host hypervisor). Parts 3–6 exercise Podman 5.x (and optional Docker Engine parity in Part 7).

---

## Part 1 — Hypervisor Daemons and URI Boundary

1. Verify CPU flags (`grep -E 'vmx|svm' /proc/cpuinfo | head -n 4`) and `/dev/kvm`. Install hypervisor packages if absent (`qemu-kvm libvirt-daemon-system libvirt-clients virtinst` on `ubuntu-node`; `qemu-kvm libvirt virt-install` on `rocky-node`).
2. Compare daemon architectures:
   - `ubuntu-node`: confirm `libvirtd.service` / `libvirtd.socket` active.
   - `rocky-node`: run `systemctl list-unit-files 'virt*'`, confirm `libvirtd` is disabled/deprecated while modular sockets `virtqemud.socket`, `virtnetworkd.socket`, and `virtstoraged.socket` are enabled and active.
3. Compare `virsh uri` and `virsh list --all` as normal user (`qemu:///session`) vs `sudo virsh` / `virsh -c qemu:///system` (`qemu:///system`).

---

## Part 2 — Disk Images, Backing Chains, `virsh` XML, `virt-clone`, Pools, and Networks

1. Create thin 2 GiB `qcow2` `/var/lib/libvirt/images/lab-data.qcow2` and 512 MiB `raw` `/var/lib/libvirt/images/lab-raw.img`. Compare `ls -lh` vs `du -h`, check `qemu-img info`, and resize `lab-data.qcow2` by `+1G`.
2. **CoW backing-file chain:** create overlay `/var/lib/libvirt/images/lab-overlay.qcow2` backed by `lab-data.qcow2` (`sudo qemu-img create -f qcow2 -b /var/lib/libvirt/images/lab-data.qcow2 -F qcow2 /var/lib/libvirt/images/lab-overlay.qcow2`) and inspect `sudo qemu-img info --backing-chain /var/lib/libvirt/images/lab-overlay.qcow2` (note near-zero physical disk size!). Delete `lab-overlay.qcow2` afterward.
3. Inspect pools and networks:
   - `sudo virsh pool-list --all`, `pool-info default`, `pool-refresh default`, `vol-list default`, and create `lab-vol.qcow2` (`1G`, `qcow2`) via `virsh vol-create-as`.
   - `sudo virsh net-list --all`, start and autostart `default` (`virbr0`), and inspect `net-dumpxml default`, `ip addr show virbr0`, and `net-dhcp-leases default`.
4. Query `osinfo-query os | grep -iE 'rocky10|ubuntu26|ubuntu24'`. Generate domain XML `/var/tmp/lab-vm.xml` using `virt-install --print-xml` (1 vCPU, 1024 MiB RAM, `/var/lib/libvirt/images/lab-data.qcow2`, network `default`, `--osinfo rocky10` or `ubuntu24.04`, `--graphics none`, `--noautoconsole`).
5. Register persistently (`sudo virsh define /var/tmp/lab-vm.xml`), confirm `sudo virsh list --all` displays `lab-vm` (`shut off`), toggle `virsh autostart`, tune `setmaxmem` / `setmem` / `setvcpus` with `--config`, attach `lab-vol.qcow2` as `vdb` (`--targetbus virtio --subdriver qcow2 --persistent`), verify `vdb` in `dumpxml`, then `detach-disk --persistent`.
6. Clone shutoff `lab-vm` via `sudo virt-clone --original lab-vm --name lab-vm-clone --auto-clone`, verify distinct UUIDs and MAC addresses (`virsh dominfo`, `virsh dumpxml`), then clean up both (`virsh undefine` + `vol-delete` / `rm`).

---

## Part 3 — Container Internals (Namespaces, `uid_map`, OverlayFS) and Engine Config

Install `podman` on both VMs (`podman --version` should report `5.x`).

1. Inspect `/etc/subuid`, `/etc/subgid`, `/etc/containers/registries.conf`, and `/etc/containers/storage.conf` (`driver = "overlay"`). Temporarily drop `/etc/containers/registries.conf.d/99-lab.conf` (`registry.lab.local:5000`, `insecure = true`), check `podman info | grep -A 6 -i registries`, then delete `99-lab.conf`.
2. Verify rootless network backend `pasta` via `podman info | grep -iE 'networkBackend|rootlessNetworkCmd'`.
3. Pull `docker.io/library/nginx:latest` (both rootless `podman pull` and rootful **`sudo podman pull`** so later rootful Quadlets find it cached) and run detached `lab-nginx` on `-p 8080:80 -e LAB_ENV=dev`.
4. Inspect host-side container kernel isolation:
   - Grab PID (`pid=$(podman inspect -f '{{.State.Pid}}' lab-nginx)`), compare `readlink /proc/$$/ns/*` vs `ls -l "/proc/$pid/ns/"` (distinct `pid`, `net`, `mnt`, `uts`, `ipc`, `user`, `cgroup` inode IDs!).
   - Inspect rootless UID mapping (`podman unshare cat /proc/self/uid_map`).
   - Inspect OverlayFS `lowerdir`/`upperdir`/`workdir` layers (`podman inspect lab-nginx --format '{{.GraphDriver.Data.LowerDir}} | {{.GraphDriver.Data.UpperDir}}'`).
5. Test `podman ps`, `curl -I http://127.0.0.1:8080/`, `podman logs --tail 20 lab-nginx`, `podman exec -it lab-nginx env | grep LAB_ENV`, `podman top lab-nginx`, `podman stats --no-stream`, and `podman cp`. Stop and remove `lab-nginx`.

---

## Part 4 — Volumes, SELinux `:Z`/`:z`, Bridge DNS, Rootless, and `Containerfile`

1. Create named volume `lab_vol`, write `/data/persist.txt` from an `alpine` or `nginx` container, remove container, attach `lab_vol` to a brand-new container, confirm `persist.txt` survived, then remove `lab_vol`.
2. Create `/srv/lab_html/index.html` (`Bind OK`, `0755`/`0644`). On `rocky-node` (SELinux `Enforcing`):
   - Launch `sudo podman run -d --name bind_fail -p 8081:80 -v /srv/lab_html:/usr/share/nginx/html:ro docker.io/library/nginx:latest` (**omit `:Z`**). Verify `curl -i http://127.0.0.1:8081/` returns `403`, inspect `sudo ausearch -m avc -ts recent | audit2why`, then remove `bind_fail`.
   - Re-run with `:ro,Z`, inspect `ls -ldZ /srv/lab_html` (`container_file_t` + unique MCS category), verify `200 OK`.
   - Launch two concurrent containers (`8082` and `8083`) mounting `/srv/lab_html:ro,z` (shared `:z`) confirming both return `200 OK`. Remove all three containers.
3. Create custom bridge `labnet` (`podman network create labnet`), start `api` (`nginx`) and `client` (`alpine sleep 300`) on `--network labnet`, confirm `client` reaches `http://api` by name, then remove both and `labnet`.
4. As normal user: confirm `-p 80:80` fails, run `-p 8084:80`, test `podman unshare chown 1000:1000` on scratch dir `~/rootless_data`, then revert `0:0` and clean up.
5. Build image `localhost/labweb:1.0` in `/var/tmp/lab05_build` using `.containerignore` (excluding `secret.tmp`) and a `Containerfile` (`FROM docker.io/library/ubuntu:26.04`, single chained `RUN` installing `nginx` + cleaning `/var/lib/apt/lists/*`, `COPY html/ /var/www/html/`, `EXPOSE 80`, `CMD ["nginx", "-g", "daemon off;"]`). Notice: build with **`sudo podman build -t localhost/labweb:1.0 .`** when deploying via a rootful Quadlet! Verify `curl`, verify `secret.tmp` absent inside container, stop/remove, test `sudo podman save -o /var/tmp/labweb.tar localhost/labweb:1.0` -> `sudo podman rmi` -> `sudo podman load -i /var/tmp/labweb.tar`.

---

## Part 5 — Persistent `systemd` Quadlets (`.container` and `.pod`)

1. Create rootful `/etc/containers/systemd/labweb.container` (`Image=docker.io/library/nginx:latest`, `ContainerName=labweb-quad`, `PublishPort=8087:80`, `Volume=/srv/lab_html:/usr/share/nginx/html:ro,Z`, `Restart=always`, `TimeoutStartSec=180`, `[Install] WantedBy=multi-user.target`). Run `sudo systemctl daemon-reload`, verify `sudo systemctl enable labweb.service` refuses transient generated units, run `sudo systemctl start labweb.service`, test `curl http://127.0.0.1:8087/`, check `sudo podman quadlet list`, reboot, and verify `labweb-quad` came back automatically!
2. Create rootful `.pod` Quadlet `/etc/containers/systemd/labstack.pod` (`PodName=labstack`, `PublishPort=8088:80`, `[Install] WantedBy=multi-user.target`) paired with `/etc/containers/systemd/labstack-web.container` (`Pod=labstack.pod`, `Image=docker.io/library/nginx:latest`), reload, start `labstack-pod.service`, and verify `curl http://127.0.0.1:8088/`.
3. As normal user, pull `docker.io/library/nginx:latest` rootlessly if needed, create `~/.config/containers/systemd/userweb.container` (`8089:80`, `WantedBy=default.target`), run `systemctl --user daemon-reload && systemctl --user start userweb.service`, run `sudo loginctl enable-linger "$USER"`, log out of SSH, reconnect, and verify port `8089` stayed live!

---

## Part 6 — Rootful Custom-Build Deployment Drill

Build `localhost/capweb:1.0` as **`root` (`sudo podman build`)** serving custom HTML, verify `sudo podman save`/`load` restores it cleanly, deploy persistently via rootful Quadlet `/etc/containers/systemd/capweb.container` on `8091:80` mounting `/srv/cap_assets:/usr/share/nginx/html/assets:ro,Z`, confirm `curl http://127.0.0.1:8091/`, and confirm it remains active after reboot.

---

## Part 7 — Docker Engine and `docker compose` Parity *(Optional)*

*(Run only on a test snapshot where `docker.io` / `docker-ce` and `docker-compose-v2` are installed — stop Podman listeners using port `80`/`8092` first.)*

1. Inspect `systemctl status docker`, `/var/run/docker.sock` group ownership (`docker` group root equivalence!), and test adding `{"log-driver":"json-file","log-opts":{"max-size":"10m","max-file":"3"}}` to `/etc/docker/daemon.json` validated via `jq empty /etc/docker/daemon.json` + `sudo systemctl restart docker`.
2. Create `/var/tmp/lab05_compose/compose.yaml` running `docker.io/library/nginx:latest` on `8092:80` mounting `/srv/lab_html:/usr/share/nginx/html:ro` (no `:Z` required under Ubuntu AppArmor). Run `sudo docker compose up -d`, `sudo docker compose ps`, `curl http://127.0.0.1:8092/`, and tear down cleanly via `sudo docker compose down`.

---

## Cleanup Checklist

```bash
sudo systemctl stop labweb.service labstack-pod.service capweb.service 2>/dev/null || true
systemctl --user stop userweb.service 2>/dev/null || true
sudo loginctl disable-linger "$USER" 2>/dev/null || true
sudo rm -f /etc/containers/systemd/{labweb.container,labstack.pod,labstack-web.container,capweb.container} ~/.config/containers/systemd/userweb.container
sudo systemctl daemon-reload && systemctl --user daemon-reload
sudo podman rmi localhost/labweb:1.0 localhost/capweb:1.0 2>/dev/null || true
sudo virsh undefine lab-vm 2>/dev/null || true
sudo virsh undefine lab-vm-clone 2>/dev/null || true
sudo rm -rf /var/lib/libvirt/images/lab-* /var/tmp/lab-vm*.xml /var/tmp/lab05_build /var/tmp/lab05_compose /var/tmp/labweb.tar /srv/lab_html /srv/cap_assets
```