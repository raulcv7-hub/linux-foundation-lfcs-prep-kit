# System Performance Diagnostics, Memory/CPU Internals, and Disk Space Exhaustion

## 1. CPU Saturation, Scheduler Internals, and Load Averages

Running `uptime` or reading `/proc/loadavg` returns three numbers — the 1-, 5-, and 15-minute exponentially damped moving averages of system load:

```text
 14:22:08 up 12 days,  3:14,  2 users,  load average: 4.82, 4.15, 2.90
```

Interpret load relative to logical CPU count (`nproc` or `lscpu`). On a 4-core VM, `4.00` means all cores are saturated (or waiting), while `8.00` means demand exceeds capacity by 2×. Comparing `1m > 5m > 15m` (`4.82 > 4.15 > 2.90`) reveals rising pressure; `1m < 15m` shows recovery.

**Linux `R` vs `D` load trap:** Unlike BSD systems that count only runnable CPU threads, Linux sums **both** runnable/queued threads (`R`) **and** threads sleeping in uninterruptible kernel waits (`D`, typically slow disk I/O or a hung NFS server):

- **CPU saturation:** high load + high `%us`/`%sy` + `vmstat` `r > nproc`.
- **Storage / NFS stall:** high load + near-100% `%id` + elevated `%wa` + tasks in `D` state (`ps -eo pid,stat,wchan:20,comm | grep ' D'`). Adding CPU cores will **not** fix `D`-state load.

### 1.1 Under the Hood: EEVDF Scheduler, Context Switches, and CPU Affinity

Both Ubuntu 26.04 LTS and Rocky/AlmaLinux 10 run kernels using the **EEVDF** (*Earliest Eligible Virtual Deadline First*) scheduler (which replaced CFS in Linux 6.6). Every runnable thread receives CPU share proportional to its niceness weight while balancing latency deadlines across cores.

Two counters inside `/proc/<PID>/status` instantly separate I/O-bound waiting from CPU contention:

- **`voluntary_ctxt_switches`:** the task gave up the CPU willingly to wait for disk I/O, network data, a lock, or a timer.
- **`nonvoluntary_ctxt_switches`:** the kernel **preempted** the task mid-work because its time slice expired and another runnable task wanted the core. Rapidly rising `nonvoluntary_ctxt_switches` confirms real CPU contention.

Pinning a process onto specific logical cores (rarely needed outside latency-sensitive workloads) uses `taskset`:

```bash
taskset -cp <PID>             # Show current CPU affinity mask
sudo taskset -cp 0,1 <PID>    # Restrict PID to cores 0 and 1
```

### 1.2 Live CPU Inspection (`top`, `htop`, `mpstat`, `pidstat`)

- `top` hotkeys: `P` (CPU%), `M` (resident RAM), `T` (cumulative CPU), `1` (per-core rows), `H` (threads), `c` (full args), `k` (kill), `r` (renice), `q` (quit). Batch snapshot: `top -b -n 1 -o %CPU | head -n 25`.
- `%Cpu(s)` breakdown:
  - `us`: user-space code. `sy`: kernel space (syscalls, drivers, context switches). `ni`: user-space with non-default nice.
  - `id`: idle with no pending disk I/O. `wa`: idle specifically waiting on outstanding block I/O.
  - `hi` / `si`: hardware / software interrupts (heavy packet rates push `si`).
  - `st` (steal time): cycles the VM needed while the hypervisor ran another guest (`st > 5–10%` indicates host oversubscription).
- `htop`: adds color bars, `F5` process tree, and `F4` live filtering.
- `mpstat -P ALL 1 5` *(from `sysstat`)*: exposes single-threaded bottlenecks. One pegged thread on a 4-core host reports `25%` aggregate CPU while one specific core shows `0%` idle.
- `pidstat -u -r -d 1`: per-PID time-series samples for CPU (`-u`), memory/page faults (`-r`), and disk I/O (`-d`).

---

## 2. Virtual Memory, Page Cache, Reclaim, OOM, PSI, and `vmstat`

### 2.1 `free -h`: Why Low `free` RAM Is Healthy

```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi       4.2Gi       380Mi       210Mi        10Gi        10Gi
Swap:          2.0Gi          0B       2.0Gi
```

Linux deliberately invests unused RAM into disk **Page Cache** (file data) and kernel **Slab** caches (`dentry`/inode metadata) so repeated reads stay in RAM. Low `free` (`380Mi`) with high `available` (`10Gi`) is optimal:

- **`available`:** realistic RAM immediately usable by new allocations without swapping (`free` + reclaimable Page Cache + `SReclaimable` slab).
- **`shared`:** RAM held by `tmpfs` (`/run`, `/dev/shm`, and `/tmp` on Ubuntu 26.04 LTS). It sits inside `buff/cache`, yet **cannot** be dropped to reclaim RAM (`available` excludes it).
- Never use `echo 3 > /proc/sys/vm/drop_caches` as a "fix" — it merely evicts hot caches, spiking disk reads without freeing leaked application memory.

### 2.2 Under the Hood: Dirty Writeback, Reclaim, Page Faults, `RSS` vs `PSS`, and Slab

1. **Anonymous vs. file-backed pages:** heap/stack memory (`AnonPages` in `/proc/meminfo`) has no file on disk — reclaiming it requires **swap**. File-backed Page Cache pages that are *clean* can simply be discarded and re-read from disk later.
2. **Dirty pages and writeback:** writes go to RAM first, marking Page Cache pages `Dirty`. When dirty bytes reach `vm.dirty_background_ratio` (default ~10%), kernel writeback threads flush asynchronously to disk (`Writeback:` in `/proc/meminfo`). If disks fall behind and dirty bytes hit `vm.dirty_ratio` (default ~20%), **writing applications block synchronously**, spiking `D`-state load!
3. **`kswapd` vs direct reclaim:** under mild pressure, background daemon `kswapd` frees pages smoothly. Under acute pressure, allocating threads stall inside **direct reclaim**, synchronously flushing caches or swapping before `malloc()` returns.
4. **Minor vs major page faults** (`pidstat -r` or `ps -o pid,min_flt,maj_flt,comm`):
   - `minflt`: page resolved entirely in RAM (already in Page Cache or newly zeroed anonymous page — fast, microseconds).
   - `majflt`: kernel had to stall and read the page from **disk or swap** (slow, milliseconds — surging `majflt/s` signals thrashing or memory shortage).
5. **`VSZ` vs `RSS` vs `PSS`:**
   - `VSZ`: total virtual address range reserved (lazy/unallocated mappings make `VSZ` look huge harmlessly).
   - `RSS`: physical RAM resident right now — **double-counts shared libraries** (`libc.so`, `libssl.so`) across every process mapping them.
   - **`PSS` (Proportional Set Size):** divides shared pages evenly across all sharing processes (`cat /proc/<PID>/smaps_rollup`), giving the truest per-service memory footprint.
6. **Kernel Slab cache (`sudo slabtop -o`):** tracks kernel object pools (`dentry`, `inode_cache`, `kmalloc-*`). Watch `SUnreclaim` in `/proc/meminfo` if memory disappears without matching user-space `RSS`.

### 2.3 OOM Killer Scoring and Pressure Stall Information (PSI)

When RAM + swap run dry (or a `systemd` unit exceeds `MemoryMax=`), the kernel OOM killer picks the task with the highest `/proc/<PID>/oom_score` (`0–1000+`):

- Tune protection or sacrifice via `/proc/<PID>/oom_score_adj` (`-1000` completely exempts critical daemons such as `sshd`; `+1000` kills first).

```bash
sudo journalctl -k -g "Out of memory|Killed process"
dmesg -T | grep -iE "oom|killed process"
cat /proc/<PID>/oom_score /proc/<PID>/oom_score_adj
```

**PSI (`/proc/pressure/{cpu,memory,io}`):** reports the exact percentage of wall-clock time tasks stalled waiting for CPU, memory, or I/O across 10s/60s/300s averages (`some` = at least one task stalled; `full` = all non-idle tasks stalled simultaneously).

*(Distribution note: PSI is enabled by default on **Ubuntu 26.04 LTS**. **Rocky / AlmaLinux 9–10** kernels compile PSI off by default — reading `/proc/pressure/*` fails with `Operation not supported` until `psi=1` is passed via `grubby` and rebooted.)*

### 2.4 Interpreting `vmstat 1 5`

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 412000 184000 982000    0    0    12    28  410  890  4  2 94  0  0
```

**Line 1 trap:** The very first row of `vmstat 1 5` always prints cumulative averages **since boot**. Always discard line 1 and read lines 2+.

- `r`: runnable queue (`r > 2 * nproc` sustained = CPU contention). `b`: blocked `D`-state tasks.
- `swpd`: swap currently allocated. Non-zero `swpd` with `si = 0` and `so = 0` simply means cold pages were parked safely; sustained non-zero **`si`/`so`** (swap-in / swap-out KiB/s) proves active **swap thrashing**.
- `bi`/`bo`: block reads/writes per second. `in`/`cs`: hardware interrupts and context switches per second.

---

## 3. Historical System Telemetry (`sar` / `sysstat`)

Live monitors cannot inspect a spike that happened at 03:15 AM. `sysstat` runs `sadc` (`sa1`) every 10 minutes via `systemd` timers (`sysstat-collect.timer`), writing binary daily files `saDD` (`DD` = day of month):

- **Ubuntu 26.04 LTS:** `/var/log/sysstat/saDD`, config `/etc/sysstat/sysstat` (`HISTORY=7`). Enable via `sudo dpkg-reconfigure sysstat` or `sudo systemctl enable --now sysstat sysstat-collect.timer` (editing `ENABLED="true"` in `/etc/default/sysstat` alone does not start the timers).
- **Rocky / AlmaLinux 10:** `/var/log/sa/saDD`, config `/etc/sysconfig/sysstat` (`HISTORY=28`). Enable via `sudo systemctl enable --now sysstat`.

```bash
sar -u 1 5                   # Live CPU
sar -r 1 5                   # Memory
sar -S 1 5                   # Swap
sar -B 1 5                   # Paging & page faults
sar -q 1 5                   # Run queue and load averages
sar -d -p 1 5                # Per-device disk I/O with device names
sar -n DEV 1 5               # Network interface throughput

# Historical replay (use /var/log/sysstat/sa19 on Ubuntu)
sar -u -f /var/log/sa/sa19 -s 03:00:00 -e 04:00:00
sar -o /tmp/capture.sa 2 30  # Ad-hoc binary recording
```

---

## 4. Syscall Tracing (`strace`) and Open Files (`lsof`, `fuser`)

### 4.1 Under the Hood: `strace` and `ptrace(2)` Overhead

`strace` attaches via `ptrace(2)`, instructing the kernel to **stop the traced thread twice on every single system call** (once on entry, once on exit) and context-switch to `strace` to read registers and strings. On a quiet failing CLI or startup bug it is instant and priceless; attached broadly to a hot 100k-req/s database it can slash throughput dramatically. Always filter events (`-e`) and detach promptly.

**Modern `glibc` `openat()` trap:** legacy `strace -e open,access` misses most file lookups because modern `glibc` calls `openat()`, `newfstatat()`, and `statx()`. Filter by category instead:

- `-e trace=%file`: path syscalls (`openat`, `statx`, `newfstatat`, `access`, `readlink`, `unlink`).
- `-e trace=%network`: socket calls (`socket`, `connect`, `bind`, `listen`, `sendto`, `recvfrom`).
- `-e trace=%process`: `fork`, `clone`, `execve`, `wait4`.
- **`-Z`:** print **only failing syscalls** (cuts noise dramatically during triage; `-z` prints only succeeding).

```bash
strace -f -Z -e trace=%file /usr/local/bin/myapp
sudo strace -f -yy -tt -T -p 1842 -o /tmp/app.strace   # -yy resolves FDs, -tt timestamps, -T latency
sudo strace -c -p 1842                                  # Summary table of counts, time, errors
```

*(Outside LFCS exam scope, production engineers use **`perf stat`/`perf top`** for hardware CPU sampling and **eBPF / `bpftrace`** for in-kernel tracing with a fraction of `ptrace(2)`'s overhead.)*

Frequent failure returns: `ENOENT` (missing path/socket), `EACCES` (DAC/MAC denial), `ECONNREFUSED`/`ETIMEDOUT` (peer unreachable), `EADDRINUSE` (port already bound).

### 4.2 `lsof` and `fuser`

```bash
sudo lsof -p 1842                        # Everything opened by PID 1842
sudo lsof -u www-data                    # Open handles owned by www-data
sudo lsof -i :8080 -nP                   # Processes using port 8080 (-nP skips slow DNS/service lookups)
sudo lsof -iTCP -sTCP:LISTEN -nP         # All listening TCP sockets
sudo lsof +D /mnt/data                   # Every process holding open files/cwd inside /mnt/data
sudo fuser -vm /mnt/data                 # Compact PID/user/access view (c=cwd, e=exec, f=open file)
```

*(Reserve `fuser -km` strictly for emergencies when intentionally sending `SIGKILL` to free a hung mount.)*

---

## 5. Four-Step Disk Space Exhaustion Triage

When writes fail with `No space left on device` (`ENOSPC`), walk these four steps in sequence before deleting anything blindly:

### Step 1 — Data Blocks and `ext4` 5% Reserved Space

```bash
df -hT -x tmpfs -x devtmpfs
```

`mkfs.ext4` reserves **5% of blocks strictly for `UID 0` (`root`)** (`Reserved block count` in `tune2fs -l /dev/sdXN`) so system daemons survive if users fill `/`. Unprivileged accounts hit `ENOSPC` at `100% Use%` even while `Size - Used` looks non-zero. On dedicated data volumes, tune safely with `sudo tune2fs -m 1 /dev/sdXN` (or `-m 0`).

### Step 2 — Inode Exhaustion (`df -i`)

```bash
df -ihT -x tmpfs -x devtmpfs
```

If `df -h` shows 45% free gigabytes while `touch` fails with `ENOSPC`, check `IUse%`. Fixed `ext4` inode tables run out when millions of tiny files accumulate in spool/session/cache directories (`XFS` allocates inodes dynamically until blocks run out). Locate inode hogs fast:

```bash
sudo find /var -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -n 20
sudo du --inodes -x --max-depth=2 /var | sort -rn | head -n 20
```

### Step 3 — Large Directories, Sparse Files, and Hidden Mount Masking

Always pass `-x` (`--one-file-system`) so `du` stays off separate mounts and pseudo-filesystems:

```bash
sudo du -xh --max-depth=1 / | sort -hr
sudo find /var -xdev -type f -size +100M -exec ls -lh {} +
sudo ncdu -x /
```

- **Sparse files:** `ls -lh` shows logical apparent size; `du -h` reports real allocated disk blocks (`du --apparent-size` matches `ls`).
- **Hidden mount-point masking:** files written into `/mnt/backup/` *before* `/dev/sdb1` mounted over it become invisible to `du -x /` while still consuming space counted by `df -h /`. Inspect underneath without unmounting live workloads using a temporary bind mount of `/`:
  ```bash
  sudo mkdir -p /mnt/rootview
  sudo mount --bind / /mnt/rootview
  sudo du -xh --max-depth=1 /mnt/rootview/mnt
  sudo umount /mnt/rootview && sudo rmdir /mnt/rootview
  ```

### Step 4 — Deleted Files Still Held Open (`lsof +L1`)

Unlinking an open log drops `nlink` to `0` (`du` drops immediately), yet kernel blocks stay allocated until **every** open file descriptor closes (`df` stays at 100%).

```bash
sudo lsof +L1              # Open files with link count < 1 (flagged '(deleted)')
sudo lsof -aL1 /var        # Scoped to a specific mount/directory
```

Resolution order:
1. Reload/restart the owning daemon cleanly so it closes the deleted descriptor and opens a fresh file.
2. Zero-downtime emergency truncation (never `sudo : > /proc/.../fd/4` — shell opens `>` before `sudo` runs; use `truncate`):
   ```bash
   sudo truncate -s 0 /proc/1420/fd/4
   ```

### 5.1 Safe Cleanup Operations

- Package caches: `sudo apt clean && sudo apt autoremove --purge` (Ubuntu) vs `sudo dnf clean all` (Rocky/AlmaLinux 10).
- Journal vacuum: `journalctl --disk-usage` -> `sudo journalctl --vacuum-size=200M` (persist `SystemMaxUse=200M` in `/etc/systemd/journald.conf`).
- Active open logs: truncate in place (`sudo truncate -s 0 /var/log/app.log`), never `rm`.

---

## 6. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| Kernel PSI (`/proc/pressure/*`) | Enabled by default | Disabled by default (`psi=1` kernel arg required) |
| `sysstat` binary logs | `/var/log/sysstat/saDD` | `/var/log/sa/saDD` |
| `sysstat` config & retention | `/etc/sysstat/sysstat` (`HISTORY=7`) | `/etc/sysconfig/sysstat` (`HISTORY=28`) |
| `sysstat` activation | `sudo dpkg-reconfigure sysstat` (or enable unit + timer) | `sudo systemctl enable --now sysstat` |
| Package cache cleanup | `sudo apt clean` | `sudo dnf clean all` |
| Default root FS inodes | `ext4` (fixed table at `mkfs.ext4`) | `XFS` (dynamic allocation) |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Load `12.0` on 4 cores while `%id = 97%` | Tasks stalled in `D` state (disk/NFS I/O) | Inspect `vmstat 1 5` (`b`, `wa`) and `ps -eo pid,stat,wchan:20,comm \| grep ' D'` |
| `df -h` shows free GBs yet writes fail (`ENOSPC`) | `ext4` inode exhaustion (`IUse% = 100%`) or `ext4` 5% reserve | Check `df -ihT` and `tune2fs -l` reserved block count |
| `df -h /var` is 100% while `du -xhd1 /var` shows 3G | Open deleted file or hidden files beneath a mount | Check `sudo lsof +L1` first; else bind-mount `/` |
| `sar` prints `No such file or directory` for `saDD` | `sysstat` collection timers disabled | Enable timers via `dpkg-reconfigure` / `systemctl enable --now sysstat` |
| `vmstat 1 5` row 1 shows high `si`/`so` while idle | Row 1 is cumulative boot average | Discard row 1; inspect rows 2+ |
| `strace -e open myapp` prints nothing | Modern `glibc` uses `openat()` / `statx()` | Use `strace -f -Z -e trace=%file myapp` |
| `cat /proc/pressure/cpu` errors on Rocky 10 | PSI compiled off without `psi=1` | `sudo grubby --update-kernel ALL --args="psi=1"` and reboot |

---

## 7. Worked End-to-End Scenario

**Situation:** `/srv/app` alerts with `No space left on device`, load average jumped to `9.40` on 4 cores, and `/usr/local/bin/job_sync` exits `1` with zero log output.

1. Separate CPU contention from `D`-state I/O stalls first:
   ```bash
   uptime
   mpstat -P ALL 1 3
   vmstat 1 5
   ps -eo pid,stat,wchan:20,comm | grep ' D'
   ```
   Rows 2+ show `r=1`, `b=7`, `si=0`, `so=0`, and `wa=62` — the spike is disk wait, not CPU saturation or swap thrashing.
2. Run the 4-step disk triage on `/srv/app`:
   ```bash
   df -hT /srv/app
   df -ihT /srv/app
   ```
   `df -hT` shows 45% free, while `df -ihT` shows `IUse% = 100%`. Pinpoint the directory holding millions of tiny files:
   ```bash
   sudo find /srv/app -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -n 10
   ```
   After pruning `/srv/app/tmp_sessions`, verify `sudo lsof +L1 /srv/app` shows no stranded deleted descriptors.
3. Isolate `/usr/local/bin/job_sync`'s silent failure with failing-only `%file` trace:
   ```bash
   strace -f -Z -e trace=%file /usr/local/bin/job_sync
   ```
   Prints `openat(AT_FDCWD, "/etc/job_sync/token.conf", O_RDONLY) = -1 ENOENT`. Creating `/etc/job_sync/token.conf` resolves the failure cleanly.

---

## 8. Offline Manual References

- `man 1 top`, `man 8 vmstat`, `man 1 mpstat`, `man 1 pidstat`, `man 1 sar`, `man 1 taskset`, `man 1 slabtop`
- `man 1 strace`, `man 2 ptrace`, `man 8 lsof`, `man 1 fuser`
- `man 5 proc_meminfo`, `man 5 proc_pid_status`, `man 5 proc_pid_smaps_rollup`, `man 5 proc_loadavg`