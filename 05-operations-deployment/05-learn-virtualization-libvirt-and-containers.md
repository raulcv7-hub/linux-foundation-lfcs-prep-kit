# Virtualization (`KVM`/`QEMU`/`libvirt`) and Containers (`Podman`, `Docker`, `Quadlet`)

## 1. Hypervisor Stack, Daemons, and Connection URIs

Linux hardware virtualization splits cleanly across three layers:

- **KVM:** kernel module (`kvm_intel` / `kvm_amd`) turning the Linux kernel into a Type-1-equivalent hypervisor using CPU extensions (`Intel VT-x` / `AMD-V`).
- **QEMU:** user-space emulator exposing virtual CPUs, PCI buses, NVMe/VirtIO disks, and NICs through `/dev/kvm` `ioctl(2)` calls. Because each guest runs as a host Linux process (`qemu-system-*` / `qemu-kvm`), MAC engines (`svirt_t` in SELinux or `libvirt` AppArmor profiles) isolate one guest from another.
- **`libvirt`:** control daemon and API driving `virsh`, `virt-install`, and `virt-clone` atop QEMU/KVM.

Verify hardware support before deploying VMs:

```bash
grep -E 'vmx|svm' /proc/cpuinfo
ls -l /dev/kvm
```

### 1.1 Monolithic `libvirtd` vs. Modular Daemons

| Distribution | Packages | Daemon model | Non-root admin group |
| :--- | :--- | :--- | :--- |
| **Ubuntu 26.04 LTS** | `qemu-kvm libvirt-daemon-system libvirt-clients virtinst` | Monolithic `libvirtd.service` / `libvirtd.socket` | `sudo usermod -aG libvirt,kvm <user>` |
| **Rocky / AlmaLinux 10** | `qemu-kvm libvirt virt-install` | Modular sockets (`virtqemud.socket`, `virtnetworkd.socket`, `virtstoraged.socket`; `libvirtd` deprecated) | `sudo usermod -aG libvirt <user>` (or `sudo virsh`) |

Enable modular sockets on Rocky/AlmaLinux 10:

```bash
sudo systemctl enable --now virtqemud.socket virtnetworkd.socket virtstoraged.socket
```

### 1.2 Connection URI Trap (`qemu:///system` vs. `qemu:///session`)

Running `virsh` without `sudo` or `-c` defaults to **`qemu:///session`**, managing isolated unprivileged VMs under `~/.local/share/libvirt/` with user-mode networking. Production host VMs run under **`qemu:///system`** (`/var/lib/libvirt/images/`, NAT/bridged networking via `virbr0`). Always run `sudo virsh`, `virsh -c qemu:///system`, or export `LIBVIRT_DEFAULT_URI=qemu:///system`.

---

## 2. Managing VMs (`virsh`, `qemu-img`, `virt-install`, `virt-clone`)

### 2.1 Domain Lifecycle and XML Configuration

```bash
virsh list                                 # Running domains only
virsh list --all                           # All defined domains (running, paused, shut off)
virsh start web-vm
virsh shutdown web-vm                      # Graceful ACPI shutdown
virsh destroy web-vm                       # Immediate hard power cut (does NOT delete domain/disks!)
virsh reboot web-vm && virsh reset web-vm
virsh suspend web-vm && virsh resume web-vm
virsh autostart web-vm                     # Start at host boot (--disable turns off)

virsh console web-vm                       # Requires console=ttyS0 inside guest; detach with Ctrl+]

virsh dominfo web-vm
virsh dumpxml web-vm > /tmp/web-vm.xml     # Inspect <domain>, <devices>, <disk>, <interface>
virsh edit web-vm                          # Schema-validating XML editor
virsh define /tmp/web-vm.xml               # Register persistent domain
virsh create /tmp/web-vm.xml               # Launch transient domain (gone after poweroff)
virsh undefine web-vm                      # Remove XML (--remove-all-storage deletes attached disks!)

virsh setvcpus web-vm 4 --config --live
virsh setmaxmem web-vm 4G --config
virsh setmem web-vm 2G --config --live

virsh save web-vm /tmp/web-vm.state && virsh restore /tmp/web-vm.state
```

### 2.2 Virtual Disks (`qemu-img`), VirtIO, Backing Chains, and Cloning

VirtIO paravirtualized drivers (`virtio-blk`, `virtio-net`, `vhost`) communicate over shared kernel memory ring buffers (`virtqueues`), delivering far higher throughput than emulating physical IDE disks or Intel e1000 NICs.

- **`qcow2`:** thin-provisioned format growing dynamically up to its virtual ceiling; supports snapshots, compression, and **backing files**.
- **`raw`:** flat byte image with minimal overhead; no internal snapshots.

```bash
sudo qemu-img create -f qcow2 /var/lib/libvirt/images/data.qcow2 20G
sudo qemu-img info /var/lib/libvirt/images/data.qcow2
sudo qemu-img resize /var/lib/libvirt/images/data.qcow2 +10G

# Copy-on-Write backing chain (overlay grows only with delta writes atop golden base!)
# Never modify base-gold.qcow2 while overlays depend on it!
sudo qemu-img create -f qcow2 -b /var/lib/libvirt/images/base-gold.qcow2 -F qcow2 /var/lib/libvirt/images/overlay1.qcow2
sudo qemu-img info --backing-chain /var/lib/libvirt/images/overlay1.qcow2

sudo virsh attach-disk web-vm /var/lib/libvirt/images/data.qcow2 vdb \
  --targetbus virtio --subdriver qcow2 --persistent
sudo virsh detach-disk web-vm vdb --persistent
```

Provision with `virt-install` using `osinfo-query os`:

```bash
sudo virt-install \
  --name rocky10-node \
  --memory 2048 --vcpus 2 \
  --disk path=/var/lib/libvirt/images/rocky10.qcow2,size=20,format=qcow2 \
  --osinfo rocky10 \
  --network network=default \
  --location /var/lib/libvirt/images/Rocky-10-minimal.iso \
  --graphics none --extra-args 'console=ttyS0,115200n8'
```

Clone a shutoff/paused guest with `virt-clone` — duplicates disks, regenerates UUIDs, and assigns fresh MAC addresses (`virt-sysprep` cleans `machine-id` and SSH host keys on templates):

```bash
sudo virt-clone --original rocky10-node --name rocky10-clone --auto-clone
```

### 2.3 Storage Pools, Virtual Networks (`virbr0`), and Snapshots

`libvirt`'s `default` network runs a host bridge `virbr0` backed by `dnsmasq` (DHCP + local DNS) and kernel NAT rules (`nftables`) so guests reach outbound networks.

```bash
virsh pool-list --all && virsh pool-info default
virsh pool-refresh default
virsh vol-list default
virsh vol-create-as default extra.qcow2 10G --format qcow2

virsh net-list --all
sudo virsh net-start default && sudo virsh net-autostart default
virsh net-dumpxml default
virsh net-dhcp-leases default
virsh domifaddr web-vm

virsh snapshot-create-as web-vm pre-patch --description "Before upgrade"
virsh snapshot-list web-vm
virsh snapshot-revert web-vm pre-patch
virsh snapshot-delete web-vm pre-patch
```

`virsh undefine` refuses to remove a guest carrying snapshot metadata until snapshots are deleted or `--snapshots-metadata` is supplied.

---

## 3. Under the Hood: How Linux Containers Actually Work

Unlike KVM VMs (which boot a separate guest kernel), containers are **ordinary host Linux processes** running on the **host's kernel**, isolated by four kernel building blocks:

```text
Host Kernel (shared)
  ├── Namespaces (clone/unshare/setns -> /proc/<PID>/ns/*):
  │     pid (PID 1 inside) | net (veth/IP) | mnt (pivot_root) | uts | ipc | cgroup | user (UID map) | time
  ├── OverlayFS (mount -t overlay):
  │     lowerdir=L3:L2:L1 (immutable image layers) + upperdir (CoW writable layer) + workdir -> merged '/'
  ├── Cgroups v2: caps CPU, memory, PIDs, block I/O
  └── seccomp-bpf + Capabilities + MAC (SELinux container_t / AppArmor docker-default)
```

1. **Namespaces (`/proc/<PID>/ns/*`):** isolate visibility. Inside a **`user` namespace** (`/proc/<PID>/uid_map`), container `UID 0` (`root`) maps via `/etc/subuid` and `newuidmap` to an unprivileged host UID (such as `100000` or `1000`) — so even breaking out of the container yields zero host root privileges.
2. **`pivot_root(2)`:** switches the mount namespace's `/` cleanly to the assembled container rootfs (safer than `chroot`, which leaves host escape paths).
3. **OverlayFS (`overlay`):** stacks read-only image layers (`lowerdir`) beneath one thin writable directory (`upperdir`, plus an empty `workdir` on the same filesystem for atomic renames). Reading reads straight from `lowerdir`; modifying a base file triggers **copy-up** into `upperdir`, leaving the image clean for other containers. Removing the container discards `upperdir`.
4. **Cgroups v2, `seccomp`, and capability dropping:** container runtimes drop hazardous capabilities (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`) and block dangerous syscalls (`kexec_load`, `reboot`, `init_module`) by default.

---

## 4. Podman (`5.x`) Engine Configuration and Operations

| Dimension | Podman (`5.x`) | Docker Engine |
| :--- | :--- | :--- |
| Execution model | Daemonless (`conmon` + `crun` OCI runtime) | Client-server (`dockerd` + `containerd` + `runc`) |
| Rootless execution | Native first-class (`/etc/subuid`, `/etc/subgid`, `pasta`) | Optional rootless install; rootful daemon default |
| Privilege boundary | Normal users stay unprivileged on host | **`docker` group == passwordless `root`** via `/var/run/docker.sock` |
| `systemd` persistence | Native declarative **Quadlets** | `dockerd` `--restart` / Compose services |

### 4.1 Configuring Podman Defaults (`registries.conf` and `storage.conf`)

Both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10 ship **Podman 5.x** using `crun`, `netavark`/`aardvark-dns`, and **`pasta`** (from `passt`, replacing older `slirp4netns` for rootless networking).

- Registry search order, mirrors, and insecure registries (`/etc/containers/registries.conf` or `/etc/containers/registries.conf.d/*.conf`; per-user `~/.config/containers/`):
  ```toml
  unqualified-search-registries = ["docker.io", "quay.io"]

  [[registry]]
  location = "registry.internal:5000"
  insecure = true                     # Plain HTTP strictly on isolated lab registries

  [[registry.mirror]]
  location = "mirror.internal:5000"
  ```
  Always write **fully qualified** image names (`docker.io/library/nginx:latest`) in scripts and Quadlets so non-interactive pulls never stall prompting for a registry.
- Storage backend (`/etc/containers/storage.conf` or `~/.config/containers/storage.conf`):
  ```ini
  [storage]
  driver = "overlay"
  graphroot = "/var/lib/containers/storage"
  runroot = "/run/containers/storage"
  ```

**Rootful vs. rootless store trap:** images pulled or built as your normal user live in `~/.local/share/containers/storage`, **invisible to `root`** (`/var/lib/containers/storage`). Any rootful `systemd` Quadlet (`/etc/containers/systemd/`) runs as `root` and requires **`sudo podman pull`** or **`sudo podman build`**!

### 4.2 Core Container Commands, Volumes, and SELinux `:Z`/`:z`

```bash
podman pull docker.io/library/nginx:latest
podman images
podman run -d --name web -p 8080:80 -e ENV=prod docker.io/library/nginx:latest
podman ps                              # Running only (-a includes exited/created)
podman logs -f --tail 50 web
podman exec -it web /bin/bash          # Interactive shell (prefer over 'attach')
podman inspect --format '{{.NetworkSettings.IPAddress}}' web
podman top web && podman stats --no-stream
podman cp ./app.conf web:/etc/nginx/conf.d/app.conf
podman stop web && podman rm web
podman system prune -a
```

- **Named volumes** (managed in `/var/lib/containers/storage/volumes/` or `~/.local/share/...`):
  ```bash
  podman volume create pgdata
  podman run -d --name db -v pgdata:/var/lib/postgresql/data docker.io/library/postgres:17
  ```
- **Bind mounts on SELinux-enforcing Rocky/AlmaLinux 10:** containers execute under `container_t` and hit `Permission denied` on host paths labeled `var_t`/`default_t` even at `0777`. Append a relabel flag:
  - **`:Z`** (uppercase): assigns a **private** MCS label (`container_file_t:s0:c1,c2`) accessible strictly by that one container.
  - **`:z`** (lowercase): assigns a **shared** label (`container_file_t`) usable concurrently by multiple containers.
  Never pass `:Z` on `/etc`, `/usr`, or `/home`.

### 4.3 Bridge DNS, Pods, and Rootless Constraints

- Custom bridge networks provide automatic container-name DNS (`aardvark-dns`; legacy default bridges lack name DNS):
  ```bash
  podman network create appnet
  podman run -d --name backend --network appnet myapi:1.0
  podman run -d --name frontend --network appnet -p 8080:80 docker.io/library/nginx:latest
  ```
- Rootless constraints:
  - Privileged host ports `< 1024` are denied to non-root users (`-p 80:80` fails unless `net.ipv4.ip_unprivileged_port_start=80` is configured).
  - `/etc/subuid` and `/etc/subgid` must carry subordinate ranges (`65536` per user). To map host bind-mount ownership to a container's internal UID inside rootless user namespaces, run `podman unshare chown 1000:1000 /srv/data`.
- Pods share one network namespace (`127.0.0.1` loopback across members):
  ```bash
  podman pod create --name webpod -p 8080:80
  podman run -d --pod webpod --name app myapi:1.0
  podman run -d --pod webpod --name proxy docker.io/library/nginx:latest
  ```

### 4.4 Building Images (`Containerfile`) and Offline Transfer

```dockerfile
FROM docker.io/library/ubuntu:26.04
ENV APP_ENV=production
WORKDIR /var/www/html
RUN apt-get update && apt-get install -y --no-install-recommends nginx \
    && rm -rf /var/lib/apt/lists/*
COPY ./html /var/www/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

- Chain `apt-get`/`dnf` installs and cache cleanups inside a **single `RUN`** so package metadata does not stay frozen inside a lower layer.
- Exclude `.git`, secrets, and build junk using `.containerignore` (or `.dockerignore`).
- Prefer `COPY` over `ADD` (unless extracting local tarballs). `EXPOSE` is purely metadata (it never publishes ports without `-p`). Use JSON exec form `CMD [...]` so PID 1 receives `SIGTERM` cleanly without an intermediate shell swallowing signals.

```bash
sudo podman build -t localhost/myweb:1.0 -f Containerfile .   # Use sudo for rootful Quadlets!
podman tag localhost/myweb:1.0 registry.example.com/team/myweb:1.0
podman save -o myweb.tar localhost/myweb:1.0
podman load -i myweb.tar
```

---

## 5. Persistent Containers with `systemd` Quadlets (Podman 5.x)

Both **Ubuntu 26.04 LTS** and **Rocky / AlmaLinux 10** include Podman 5.x Quadlets across `.container`, `.volume`, `.network`, and `.pod` files (replacing deprecated `podman generate systemd`):

- Rootful units: `/etc/containers/systemd/` (`WantedBy=multi-user.target`, reads `root` image storage).
- Rootless units: `~/.config/containers/systemd/` (`WantedBy=default.target` + `sudo loginctl enable-linger <user>`).

```ini
# /etc/containers/systemd/myweb.container
[Unit]
Description=Persistent Nginx Container
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/library/nginx:latest
ContainerName=myweb
PublishPort=8080:80
Volume=/srv/html:/usr/share/nginx/html:ro,Z
Environment=TZ=UTC

[Service]
Restart=always
TimeoutStartSec=180

[Install]
WantedBy=multi-user.target
```

**Quadlet activation trap:** `quadlet-generator` emits transient generated services inside `/run/systemd/generator/`, so `systemctl enable myweb.service` fails (`transient or generated`). Declare `[Install]` directly inside the `.container` (or `.pod`) file, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl start myweb.service
sudo podman quadlet list
```

---

## 6. Docker Engine and Docker Compose (`docker` Parity)

On hosts or exam environments running **Docker Engine** (`docker-ce` / `docker.io`) instead of Podman, container CLI flags (`run`, `ps`, `logs`, `exec`, `build`, `volume`, `network`, `save`/`load`) are nearly 1:1 with Podman, with four key operational differences:

1. **Daemon & socket privilege risk:** Docker runs background daemon **`dockerd`** (`sudo systemctl enable --now docker`) listening on `/var/run/docker.sock`. Adding a user to the `docker` group grants **effective passwordless `root`** (mounting `/` via `docker run -v /:/host` exposes the entire host filesystem).
2. **`/etc/docker/daemon.json`:** central JSON daemon configuration (validate via `jq empty /etc/docker/daemon.json` before `sudo systemctl restart docker`!):
   ```json
   {
     "storage-driver": "overlay2",
     "log-driver": "json-file",
     "log-opts": {
       "max-size": "10m",
       "max-file": "3"
     },
     "live-restore": true
   }
   ```
   *(Capping log size prevents container stdout from filling `/var/lib/docker`; `live-restore: true` keeps running containers alive during `dockerd` upgrades.)*
3. **Firewall interaction (`DOCKER-USER`):** publishing `-p 8080:80` injects `PREROUTING`/`FORWARD` NAT rules that bypass `ufw` `INPUT` rules — bind `-p 127.0.0.1:8080:80` or filter in chain `DOCKER-USER` (covered in `06-networking/02`). Also note Ubuntu's AppArmor confines containers automatically without needing `:Z`, while Rocky/AlmaLinux SELinux still requires `:Z`/`:z` on bind mounts.
4. **Docker Compose v2 (`compose.yaml`):**
   ```yaml
   services:
     web:
       image: docker.io/library/nginx:latest
       ports: ["8080:80"]
       volumes: ["./html:/usr/share/nginx/html:ro"]
       restart: unless-stopped
   ```
   Manage multi-container stacks cleanly with `docker compose up -d`, `docker compose ps`, `docker compose logs -f`, `docker compose exec web sh`, and `docker compose down` (`-v` removes named volumes). *(Podman 5.x also supports `podman compose` when `podman-compose` or `docker-compose` is installed.)*

---

## 7. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| KVM / `libvirt` packages | `qemu-kvm libvirt-daemon-system libvirt-clients virtinst` | `qemu-kvm libvirt virt-install` |
| `libvirt` daemon model | Monolithic `libvirtd.service` | Modular `virtqemud`, `virtnetworkd`, `virtstoraged` |
| Podman & rootless net | Podman `5.x` + `pasta` (`crun`, `netavark`) | Podman `5.x` + `pasta` (`crun`, `netavark`) |
| Quadlet support | `.container`, `.volume`, `.network`, `.pod` | `.container`, `.volume`, `.network`, `.pod` |
| Bind-mount MAC isolation | AppArmor (no `:Z` required; harmless if passed) | SELinux Enforcing (`:Z` or `:z` mandatory) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Rootful Quadlet fails (`image not known`) after `podman build` | Built image into user's rootless store instead of `root`'s store | Rebuild/pull with `sudo podman build` / `sudo podman pull` |
| Container on Rocky 10 fails `Permission denied` on `-v` | Host directory lacks `container_file_t` label | Append `:Z` (private) or `:z` (shared) |
| `systemctl --user enable myweb.service` fails | Quadlet generates transient runtime units | Put `[Install] WantedBy=...` inside `.container`; run `daemon-reload && start` |
| Rootless Quadlet stops on SSH logout | `systemd --user` exits when sessions close | Run `sudo loginctl enable-linger <user>` |
| Rootless container fails `-p 80:80` | Non-root users cannot bind ports `< 1024` | Publish `>= 1024` (`-p 8080:80`) or tune `ip_unprivileged_port_start` |
| `virsh list` empty despite created VMs | Missing `--all` or running under `qemu:///session` | Run `sudo virsh list --all` (`qemu:///system`) |
| `virsh console <vm>` hangs ignoring `Ctrl+C` | Guest missing serial console (`ttyS0`) | Detach with `Ctrl+]` |
| `systemctl status libvirtd` inactive on Rocky 10 | Modular daemons replaced monolithic `libvirtd` | Check `virtqemud.socket` / `virtnetworkd.socket` |

---

## 8. Worked End-to-End Scenario

**Situation:** On Rocky / AlmaLinux 10: (1) permit internal plain-HTTP registry `registry.lab.local:5000` cleanly via drop-in, (2) deploy a rootful Podman `.pod` Quadlet (`app-stack.pod`) publishing `8095:80` shared by an Nginx container mounting `/srv/stack_html` read-only with private SELinux MCS isolation (`:Z`), (3) verify OverlayFS and namespace isolation of the running container, and (4) clone shutoff VM `base-rocky` into `clone-rocky` under `qemu:///system`.

```bash
# 1. Modular registry drop-in
sudo tee /etc/containers/registries.conf.d/90-internal.conf >/dev/null <<'EOF'
[[registry]]
location = "registry.lab.local:5000"
insecure = true
EOF

# 2. Rootful .pod + .container Quadlet
sudo mkdir -p /srv/stack_html
echo "POD_QUADLET_OK" | sudo tee /srv/stack_html/index.html >/dev/null

sudo tee /etc/containers/systemd/app-stack.pod >/dev/null <<'EOF'
[Unit]
Description=App Stack Pod

[Pod]
PodName=app-stack
PublishPort=8095:80

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/containers/systemd/app-web.container >/dev/null <<'EOF'
[Unit]
Description=App Stack Frontend

[Container]
Image=docker.io/library/nginx:latest
ContainerName=app-web
Pod=app-stack.pod
Volume=/srv/stack_html:/usr/share/nginx/html:ro,Z

[Service]
Restart=always
TimeoutStartSec=180
EOF

sudo systemctl daemon-reload
sudo systemctl start app-stack-pod.service
curl -s http://127.0.0.1:8095/

# 3. Inspect container namespaces & OverlayFS mount layers from host
pid=$(sudo podman inspect -f '{{.State.Pid}}' app-web)
sudo ls -l "/proc/$pid/ns/"
sudo findmnt -T "/proc/$pid/root" 2>/dev/null || mount | grep overlay | head -n 2

# 4. Clone shutoff base VM cleanly under qemu:///system
sudo virt-clone --original base-rocky --name clone-rocky --auto-clone
sudo virsh list --all
```

---

## 9. Offline Manual References

- `man 1 virsh`, `man 1 virt-install`, `man 1 virt-clone`, `man 1 qemu-img`, `man 1 osinfo-query`
- `man 1 podman`, `man 5 podman-systemd.unit` (Quadlets), `man 5 containers-registries.conf`, `man 5 containers-storage.conf`, `man 1 pasta`
- `man 7 namespaces`, `man 7 user_namespaces`, `man 2 pivot_root`, `man 8 mount` (`overlay`)