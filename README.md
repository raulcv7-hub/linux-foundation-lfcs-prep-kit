# linux-foundation-lfcs-prep-kit

Personal study notes, VM labs, and self-graded mock exams for the Linux Foundation Certified System Administrator (LFCS) certification.

Most free LFCS guides online are several years out of date. They still point you toward `apt-key`, `ifcfg-*` files, `netstat`, `last`/`lastb` on Ubuntu, `SELINUX=disabled`, or deprecated container workflows. I built this repository to keep a single, current reference calibrated against **Ubuntu 26.04 LTS** and **Rocky / AlmaLinux 10** (noting short backward-compatibility differences for Ubuntu 24.04 LTS and EL9 only where relevant), going deep enough under the hood that you understand *why* commands work rather than memorizing flags.

This is not official Linux Foundation training material and is not affiliated with or endorsed by The Linux Foundation, Canonical, Rocky Linux, or AlmaLinux. Always double-check command flags against the local `man` pages on your host.

## How this was built

I started from public LFCS domain checklists, community notes, and manual pages, then used LLMs extensively to structure, modernize, and expand the material into theory guides, hands-on labs, and exam simulations. I hold a CS degree and reviewed the technical content as I worked through it, though in a repository of this size edge cases and bugs can still slip through. Open an issue or pull request if you hit a snag in a lab or grading script.

## Repository layout

Folders `00` through `06` map directly to the LFCS syllabus (percentages show official exam domain weights):

```text
.
├── 00-foundations/             Terminal/TTY/PTY internals, vim/nano, tmux, jq, FHS, locales, docs
├── 01-base-shell/              fork/execve, FDs, pipes, Bash scripting, regex, find, links, tar/rsync
├── 02-users-and-groups/        Accounts, capabilities, sudo/sudo-rs, limits, ACLs, PAM, SSSD/LDAP (10%)
├── 03-essential-commands/      Git internals, systemd/sockets/cgroups v2, perf/disk, OpenSSL 3.x (20%)
├── 04-storage/                 VFS/blk-mq, GPT, ext4/XFS, LVM2/thin/swap, NFS/SMB/iSCSI, quotas/RAID/LUKS* (20%)
├── 05-operations-deployment/   00 kernel/udev/procs/logs, 01 scheduling, 02 pkgs/source/ELF, (25%)
│                               03 boot/GRUB/dracut/hw, 04 SELinux/AppArmor, 05 KVM/Podman/Docker
├── 06-networking/              IP/DNS/networkd/chrony+NTS, TCP/tcpdump/SSH, nft/FW/NAT, RPDB/bond, proxies (25%)
├── 99-global-exams/            README (pre-mocks setup) + eight 2-hour exam simulations (00 through 07)
├── LAB-SETUP.md                Step-by-step VM setup guide (Windows 11, macOS, and Linux)
├── LICENSE
└── README.md
```

*\*Note: `04-storage/03-{learn,train}-quotas-raid-and-luks-encryption.md` covers disk quotas, `mdadm` software RAID, and `LUKS2` encryption as an extended/classic-LFCS systems module; modern LFCS blueprints focus primarily on `04-storage/00`–`02`.*

Inside each topic folder:

- `NN-learn-*.md` explains both practical administration and the underlying kernel, filesystem, or protocol mechanics, including distribution deltas, failure modes, offline `man` references, and a complete worked scenario distinct from the lab.
- `NN-train-*.md` mirrors the matching `learn` sections with hands-on terminal exercises and deliberate failure drills verified by observable outputs.
- `99-exam-*.md` is a timed domain exam written in dry exam style with setup, tasks, and a self-grading script.

`learn` and `train` are both five letters long so directory listings stay aligned, `learn` always sorts before `train`, and avoiding `[THEORY]`/`[LAB]` square brackets prevents shell globbing issues during tab completion.

### Recommended study path

1. Build `ubuntu-node` and `rocky-node` following **[`LAB-SETUP.md`](LAB-SETUP.md)** and take a `clean-base` snapshot on both VMs.
2. Work sequentially from `00-foundations/` through `06-networking/`, pairing each `learn` guide with its `train` lab (plan roughly half your review time for `05-operations-deployment/` and `06-networking/`, which carry 50% of the exam score).
3. Pass each domain's `99-exam-*.md` offline under a timer before moving on.
4. Run the one-time package and image preparation in **[`99-global-exams/README.md`](99-global-exams/README.md)**, take a `pre-mocks` snapshot, work through simulations `00`–`07`, and save your `killer.sh` sessions for the final 1–2 weeks before exam day.

## The global simulations (`99-global-exams/`)

Every simulation keeps the official LFCS domain balance (Operations Deployment 25%, Networking 25%, Storage 20%, Essential Commands 20%, Users and Groups 10%). See **[`99-global-exams/README.md`](99-global-exams/README.md)** for the shared `pre-mocks` install block, `nginx:latest` pre-pull, and execution checklist:

- `00-exam-simulation.md`: Full dual-node greenfield build (18 tasks, 120 min).
- `01-exam-simulation.md`: Full dual-node incident recovery from pre-broken services and configs (run `T02` reboot first).
- `02-exam-simulation.md`: Single-node Ubuntu 26.04 LTS simulation (`sudo-rs`, `APT 3.1`, `dracut`, `nftables`, `Nginx`; run `T17` reboot first).
- `03-exam-simulation.md`: Single-node Rocky / AlmaLinux 10 simulation (SELinux, `nmcli`, `firewalld`, `DNF`, `HAProxy`; run `T09` reboot first).
- `04-exam-simulation.md`: Dual-node speed sprint (20 shorter tasks × 5 points, 6 minutes per task).
- `05-exam-simulation.md`: Dual-node chaos rescue across boot, disks, LVM, mounts, and firewalls (run `T14` reboot first).
- `06-exam-simulation.md`: Security, PKI chains, identity, tunneling, and edge load balancing.
- `07-exam-simulation.md`: Reboot-mandatory persistence audit (requires running `sudo reboot` on both VMs before grading).

## How to study with this repo

All files are plain Markdown, so you can read and execute everything directly without any AI tools.

If you want to study alongside an LLM chat or coding agent, keep **one focused topic pair per chat** instead of dumping the entire repository into context. Each `learn` file is sized to fit cleanly inside a single chat while going deep on internals. Most importantly, resist asking for final commands immediately — in the real exam you only have local `man`, `help`, `--help`, `/usr/share/doc/`, and `/etc/`.

### 1. Studying a topic (`learn` + `train`)

Open a clean chat, attach one `NN-learn-*.md` file (and optionally its matching `NN-train-*.md` so the tutor tracks exercises without spoiling commands):

> *Prompt (causal deep-dive + predictions):*
> "I'm studying this `learn` file (`NN-learn-*.md`). Walk me through how `[topic]` works under the hood — kernel data structures, syscalls, protocol flow, and precedence rules — explaining terms plainly if I ask basics. Connect theory to failure modes without spoiling commands in the matching `train` file. End with 2–3 'what happens if...' prediction questions (put each answer hidden inside `<details>`)."

Then run through `NN-train-*.md` in your VM using only `man` and local docs. Ask for help only after being stuck 3–5 minutes:

> *Prompt (offline-style hint ladder):*
> "I'm on `NN-train-*.md` Part X, task Y. Command tried and output: `[paste]`. Give me only a small level-1 nudge (which subsystem, `man` section, or file to inspect) instead of the final command unless I ask for the next hint."

### 2. Short mixed-domain drills

Once you complete two or more folders, avoid revising only one subsystem in isolation. Open a fresh chat attaching 2–3 `NN-train-*.md` or `99-exam-*.md` files from different domains (allocating roughly half your sprints to `05-operations-deployment/` and `06-networking/`):

> *Prompt (mixed sprint):*
> "Pick 3 short, unrelated tasks drawn from these files (no hints). Require every system change to survive a reboot. Wait until I report my commands and verification outputs, then critique edge cases or missing persistence checks."

### 3. Domain exams, global mocks, and `killer.sh`

1. Restore `pre-mocks` (for `99-global-exams/`), keep **Adapter 1 (NAT)** active for `apt`/`dnf` checks, run the setup block, start a timer, and solve offline using local `man` pages only.
2. Verify both live state and reboot persistence (`systemctl is-enabled`, `findmnt --verify`, `--permanent` firewall rules, `sshd -T`, `sysctl --system`, or a real `sudo reboot` in `07-exam-simulation.md`), then run the `verify_*.sh` script (use `sudo` if prompted on `su -` checks).
3. LFCS registration includes two exam attempts and two 36-hour `killer.sh` simulator sessions (both run the same 20 scenarios and can be reset). Save those for the final week or two to get used to the PSI Secure Browser XFCE desktop (`Ctrl+Shift+C` / `Ctrl+Shift+V` inside the terminal emulator).

## Lab environment

The labs and simulations use two virtual machines:

- `ubuntu-node`: Ubuntu 26.04 LTS Server, 2 vCPUs, 2–4 GB RAM, 25 GB root disk, plus two empty 5 GB disks for storage exercises.
- `rocky-node`: Rocky Linux 10 or AlmaLinux 10 minimal, 2 vCPUs, 2–4 GB RAM, 25 GB root disk, plus two empty 5 GB disks for LVM migration exercises.

Attach two network adapters to each VM: one NAT adapter for package downloads, and one isolated Host-Only network assigning `192.168.56.11/24` to `ubuntu-node` and `192.168.56.12/24` to `rocky-node`.

Follow **[`LAB-SETUP.md`](LAB-SETUP.md)** for complete step-by-step setup instructions on **Windows 11**, **Apple macOS**, and **Linux** hosts, including taking `clean-base` and optional `pre-mocks` snapshots.

## License

Distributed under [CC BY-NC-SA 4.0](LICENSE). You can read, fork, translate, and adapt this repository for personal or non-commercial study as long as you credit [raulcv7-hub](https://github.com/raulcv7-hub) and share derivatives under the same license. Commercial resale and paid courses are not allowed.