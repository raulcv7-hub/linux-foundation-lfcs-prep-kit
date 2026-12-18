# Global Exam Simulations (`00` through `07`)

Eight full-length 120-minute LFCS mock exams balanced to the official exam weights (**Operations Deployment 25%, Networking 25%, Storage 20%, Essential Commands 20%, Users and Groups 10%**).

| File | Scenario | Nodes | Extra `5 GiB` Disks | GRUB / Reboot Rule |
| :--- | :--- | :--- | :--- | :--- |
| `00-exam-simulation.md` (`sim1`) | Greenfield dual-node build (18 tasks) | `ubuntu-node` + `rocky-node` | Rocky: `D1`, `D2` | No reboot required |
| `01-exam-simulation.md` (`sim2`) | Dual-node incident recovery (18 tasks) | `ubuntu-node` + `rocky-node` | Rocky: `D1` | Complete `T02` reboot **first** |
| `02-exam-simulation.md` (`sim3`) | Single-node Ubuntu 26.04 LTS (18 tasks) | `ubuntu-node` | Ubuntu: `D1` | Complete `T17` reboot **first** |
| `03-exam-simulation.md` (`sim4`) | Single-node Rocky / AlmaLinux 10 (18 tasks) | `rocky-node` | Rocky: `D1`, `D2` | Complete `T09` reboot **first** |
| `04-exam-simulation.md` (`sim5`) | Dual-node 20-task speed sprint (`20 × 5 pts`) | `ubuntu-node` + `rocky-node` | Ubuntu: `D1`, Rocky: `D1` | No reboot required |
| `05-exam-simulation.md` (`sim6`) | Dual-node chaos rescue (18 tasks) | `ubuntu-node` + `rocky-node` | Ubuntu: `D1`, Rocky: `D1` | Complete `T14` reboot **first** |
| `06-exam-simulation.md` (`sim7`) | Security, PKI chains, identity, edge LB (18 tasks) | `ubuntu-node` + `rocky-node` | Ubuntu: `D1`, Rocky: `D1` | No reboot required |
| `07-exam-simulation.md` (`sim8`) | Reboot-mandatory persistence audit (18 tasks) | `ubuntu-node` + `rocky-node` | Ubuntu: `D1`, Rocky: `D1` | **Mandatory `sudo reboot` on both nodes before grading** |

---

## One-Time `pre-mocks` Preparation (Run Before Starting Any Timer)

Starting from your `clean-base` snapshots, run the matching block once on each VM to avoid wasting 10–15 minutes of exam clock downloading packages or container images. Leave **Adapter 1 (NAT)** enabled during mocks because several graders run `apt-get update` or `dnf makecache` and some tasks pull or reference images.

### On `ubuntu-node` (Ubuntu 26.04 LTS)

```bash
sudo apt update
sudo apt install -y \
  vim nano tmux jq curl git man-db info psmisc acl attr tree bc \
  strace lsof sysstat smartmontools tcpdump openssl python3 \
  at cron rsyslog chrony \
  sssd sssd-ldap sssd-tools libnss-sss libpam-sss ldap-utils \
  lvm2 xfsprogs autofs nfs-kernel-server nfs-common cifs-utils smbclient \
  targetcli-fb open-iscsi \
  nginx haproxy socat apache2 \
  podman qemu-kvm libvirt-daemon-system libvirt-clients virtinst \
  ufw nftables

# Pre-pull Nginx image into ROOT's Podman store (used by rootful Quadlets)
sudo podman pull docker.io/library/nginx:latest

# Keep web ports 80/443 free until a mock asks to start a proxy
sudo systemctl disable --now nginx haproxy apache2 2>/dev/null || true
sudo systemctl enable --now cron atd rsyslog sysstat sysstat-collect.timer 2>/dev/null || true
sudo mandb -q
```

### On `rocky-node` (Rocky / AlmaLinux 10)

```bash
sudo dnf install -y \
  vim-enhanced nano tmux jq curl git man-db info bash-completion psmisc acl attr tree bc \
  strace lsof sysstat smartmontools tcpdump openssl python3 \
  at cronie rsyslog chrony \
  policycoreutils-python-utils setools-console audit \
  createrepo_c dnf-plugins-core \
  sssd sssd-ldap sssd-tools oddjob-mkhomedir openldap-clients \
  lvm2 xfsprogs autofs nfs-utils cifs-utils samba-client \
  targetcli iscsi-initiator-utils \
  nginx haproxy socat httpd mod_ssl \
  podman qemu-kvm libvirt virt-install \
  firewalld nftables

# Pre-pull Nginx image into ROOT's Podman store (used by rootful Quadlets)
sudo podman pull docker.io/library/nginx:latest

# Keep web ports 80/443 free until a mock asks to start a proxy
sudo systemctl disable --now nginx haproxy httpd 2>/dev/null || true
sudo systemctl enable --now crond atd rsyslog sysstat 2>/dev/null || true
sudo mandb -q
```

*(Note: verify `socat`, `createrepo_c`, and `nginx` resolve from your enabled AppStream/BaseOS repos; if any package is unavailable on a minimal mirror, install `epel-release` where needed. Then power off both VMs and take a **`pre-mocks`** snapshot so you can reset cleanly between simulations.)*

---

## Operational Rules Checklist for Every Simulation

1. **Restore `pre-mocks`** on both VMs before starting a fresh simulation.
2. **GRUB / reboot tasks first:** in `sim2`, `sim3`, `sim4`, and `sim6`, always complete the offline GRUB password/cmdline reboot task **first** so temporary tunnels, `losetup` devices, or `renice` adjustments made on later tasks are not wiped by rebooting.
3. **Rootful Podman Quadlets (`/etc/containers/systemd/`):** always run **`sudo podman build`** and **`sudo podman pull`** — images built without `sudo` sit in your normal user's store and are invisible to rootful Quadlets. Add `TimeoutStartSec=180` inside `[Service]` when pulling over slower links.
4. **SELinux HAProxy bind ports on `rocky-node`:** `8443/tcp` belongs to `http_port_t` by default, whereas **`8404` (stats), `8480` (HTTP redirect), and `9443` (Layer 4 TCP frontend)** do not — label them persistently with `sudo semanage port -a -t http_port_t -p tcp <port>` and enable `sudo setsebool -P haproxy_connect_any on`.
5. **Running graders:** scripts inside `00`–`07` call `sudo` internally where needed; if prompted repeatedly or debugging `su -` checks, execute `sudo /var/tmp/verify_*.sh`.