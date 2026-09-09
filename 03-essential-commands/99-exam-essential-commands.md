# Exam 03: Essential Commands — Git, `systemd` & Cgroups v2, Performance, Disk Space, and OpenSSL

- Format: Live performance-based assessment (7 tasks, 100 points total)
- Time limit: 50 minutes
- Passing score: 67 / 100
- Target node: `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10)
- Rules:
  - Take a VM snapshot before starting.
  - Offline only: use locally installed `man`, `help`, `/usr/share/doc/`, and CLI utilities.
  - Ensure `git`, `strace`, `lsof`, `sysstat`, `openssl`, and `python3` are installed before running setup.

---

## Pre-Exam Setup

Run this block once before starting your timer:

```bash
if [ -f /var/tmp/exam03/.leak_pid ]; then
    sudo kill -9 "$(cat /var/tmp/exam03/.leak_pid)" 2>/dev/null || true
fi
sudo umount /var/tmp/exam03/mnt_inodes /var/tmp/exam03/mnt_open 2>/dev/null || true
sudo rm -rf /var/tmp/exam03 /etc/systemd/system/exam03-worker.service* /usr/local/bin/exam03_worker.sh /var/lib/exam03-worker
sudo mkdir -p /var/tmp/exam03/{git_bare.git,git_repo,tls,diag,mnt_inodes,mnt_open}
sudo chmod 0777 /var/tmp/exam03 /var/tmp/exam03/tls /var/tmp/exam03/diag

# Task 1 Git repository fixtures
git init --bare -b main /var/tmp/exam03/git_bare.git >/dev/null
git clone /var/tmp/exam03/git_bare.git /var/tmp/exam03/git_repo >/dev/null 2>&1
(
    cd /var/tmp/exam03/git_repo
    git config user.name "Exam Proctor"
    git config user.email "proctor@exam.local"
    printf 'port = 8080\nmode = prod\n' > app.conf
    printf 'API_KEY=supersecret\n' > secrets.env
    git add app.conf secrets.env
    git commit -m "Initial commit" >/dev/null
    git push -u origin main >/dev/null 2>&1

    git switch -c feature-port >/dev/null
    printf 'port = 9090\nmode = prod\n' > app.conf
    git add app.conf
    git commit -m "Change port to 9090" >/dev/null

    git switch main >/dev/null
    printf 'port = 8000\nmode = prod\n' > app.conf
    git add app.conf
    git commit -m "Set port to 8000 on main" >/dev/null

    echo "AUDIT_RESTORED_2026" > lost_audit.txt
    git add lost_audit.txt
    git commit -m "Important lost audit commit" >/dev/null
    git reset --hard HEAD~1 >/dev/null
)

# Tasks 2 and 3 broken systemd service fixture
sudo useradd -r -s /usr/sbin/nologin exam03svc 2>/dev/null || sudo useradd -r -s /sbin/nologin exam03svc 2>/dev/null || true
sudo tee /usr/local/bin/exam03_worker.sh >/dev/null <<'EOF'
#!/bin/bash
echo "exam03_worker started mode=${1:-none} pwd=$(pwd)"
while true; do
    sleep 10
done
EOF
sudo chmod 0644 /usr/local/bin/exam03_worker.sh
command -v restorecon >/dev/null && sudo restorecon -v /usr/local/bin/exam03_worker.sh >/dev/null 2>&1 || true

sudo tee /etc/systemd/system/exam03-worker.service >/dev/null <<'EOF'
[Unit]
Description=Exam 03 Broken Worker
After=network.target

[Service]
Type=exec
User=exam03svc
Group=exam03svc
WorkingDirectory=/nonexistent_exam03
ExecStart=/usr/local/bin/exam03_worker.sh
Restart=on-failure
RestartSec=2s

[Install]
WantedBy=multi-user.target
EOF

sudo mkdir -p /etc/systemd/system/exam03-worker.service.d
sudo tee /etc/systemd/system/exam03-worker.service.d/override.conf >/dev/null <<'EOF'
[Service]
ExecStart=/usr/local/bin/exam03_worker.sh --prod
EOF
sudo systemctl daemon-reload
sudo systemctl start exam03-worker.service 2>/dev/null || true

# Task 4 silent failing binary
cat <<'EOF' > /var/tmp/exam03/diag/mystery_app
#!/usr/bin/env python3
import sys
try:
    with open("/var/tmp/exam03/diag/.secret_gate.conf", "r") as f:
        if "READY=1" in f.read():
            with open("/var/tmp/exam03/diag/solved.txt", "w") as out:
                out.write("MYSTERY_SOLVED\n")
            sys.exit(0)
except Exception:
    pass
sys.exit(1)
EOF
chmod 0755 /var/tmp/exam03/diag/mystery_app

# Task 5 disk exhaustion loopback mounts (sleep 7200 outlasts the 50-minute timer)
dd if=/dev/zero of=/var/tmp/exam03/disk_inodes.img bs=1M count=40 status=none
sudo mkfs.ext4 -q -F -N 64 /var/tmp/exam03/disk_inodes.img
sudo mount -o loop /var/tmp/exam03/disk_inodes.img /var/tmp/exam03/mnt_inodes
sudo mkdir -p /var/tmp/exam03/mnt_inodes/spam
for i in $(seq 1 100); do
    sudo touch "/var/tmp/exam03/mnt_inodes/spam/inode_$i" 2>/dev/null || break
done

dd if=/dev/zero of=/var/tmp/exam03/disk_open.img bs=1M count=60 status=none
sudo mkfs.ext4 -q -F /var/tmp/exam03/disk_open.img
sudo mount -o loop /var/tmp/exam03/disk_open.img /var/tmp/exam03/mnt_open
sudo dd if=/dev/zero of=/var/tmp/exam03/mnt_open/active_leak.log bs=1M count=35 status=none
sudo bash -c 'exec 9<>/var/tmp/exam03/mnt_open/active_leak.log; echo $$ > /var/tmp/exam03/.leak_pid; exec sleep 7200' >/dev/null 2>&1 &
sleep 1
sudo rm -f /var/tmp/exam03/mnt_open/active_leak.log

# Tasks 6 and 7 TLS fixtures
(
    cd /var/tmp/exam03/tls
    openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca.key 2>/dev/null
    openssl req -x509 -new -key ca.key -sha256 -days 3650 -out ca.crt \
      -subj "/CN=Exam03 Internal Root CA" \
      -addext "basicConstraints=critical,CA:TRUE" \
      -addext "keyUsage=critical,keyCertSign,cRLSign" 2>/dev/null

    openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out app.key 2>/dev/null
    openssl req -new -key app.key -out app.csr \
      -subj "/CN=portal.exam03.local" \
      -addext "subjectAltName=DNS:portal.exam03.local,IP:127.0.0.1" 2>/dev/null

    openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out cand_a.key 2>/dev/null
    openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out cand_b.key 2>/dev/null
    openssl req -x509 -new -key cand_a.key -days 30 -out ec_target.crt -subj "/CN=ec.exam03.local" 2>/dev/null
    chmod 0644 ca.crt app.csr ec_target.crt
    chmod 0600 ca.key app.key cand_a.key cand_b.key
)

echo "Exam 03 setup complete. Start your 50-minute timer."
```

---

## Tasks (100 Points Total)

### Task 1 — Git Recovery, Untracking, Conflict Resolution, and Tags (15 Points)

Operate inside `/var/tmp/exam03/git_repo`:

1. Recover the discarded commit that created `lost_audit.txt` (`AUDIT_RESTORED_2026`) back onto branch `main`.
2. Stop tracking `secrets.env` while keeping `secrets.env` intact on disk, and ignore `*.env` files via `.gitignore`.
3. Merge `feature-port` into `main`, resolving the conflict in `app.conf` so line 1 reads `port = 8443` and line 2 reads `mode = prod`, with zero conflict markers remaining.
4. Create an annotated tag named `v1.0-prod` with message `Production release`, and push `main` and all tags to `origin`.

### Task 2 — Repairing a Broken `systemd` Service and Drop-In (15 Points)

`exam03-worker.service` is currently failing:

1. Repair `/etc/systemd/system/exam03-worker.service.d/override.conf` so the service executes `/usr/local/bin/exam03_worker.sh --prod`.
2. Repair script permissions and configure the unit to use `/var/lib/exam03-worker` via `StateDirectory=exam03-worker` as its working directory.
3. Validate the unit, reload `systemd`, enable and start `exam03-worker.service` so it runs cleanly (`active (running)`) with `mode=--prod` logged in its journal.

### Task 3 — Cgroups v2 Resource Constraints and Sandboxing (15 Points)

Update `exam03-worker.service` persistently to enforce:

1. Resource limits:
   - `CPUQuota=25%`
   - `MemoryHigh=48M`
   - `MemoryMax=64M`
   - `MemorySwapMax=0`
   - `TasksMax=10`
   - `LimitNOFILE=4096`
2. Execution sandboxing:
   - `ProtectSystem=strict` with explicit `ReadWritePaths=/var/lib/exam03-worker`
   - `ProtectHome=yes`
   - `PrivateTmp=yes`
   - `NoNewPrivileges=yes`
3. Reload and restart `exam03-worker.service` and confirm it remains `active (running)` with the new open-file limit active on its main PID.

### Task 4 — Syscall Debugging and Telemetry Audit (15 Points)

1. Execute `/var/tmp/exam03/diag/mystery_app` (it exits `1` without error text) and trace its runtime execution to identify the missing configuration file it reads.
2. Create that missing file containing `READY=1`, then re-run `/var/tmp/exam03/diag/mystery_app` so it exits `0` and writes `MYSTERY_SOLVED` into `/var/tmp/exam03/diag/solved.txt`.
3. Write `/var/tmp/exam03/diag/perf_audit.txt` in exact `key=value` format:
   - `logical_cpus=<number_of_logical_CPUs>`
   - `mem_available_mib=<integer_from_free_-m_available_column>`
   - `sysstat_data_dir=<distribution_sysstat_binary_log_directory>`
   - `mystery_missing_file=<exact_missing_config_path>`

### Task 5 — Resolving Inode Exhaustion and Open Deleted Files (15 Points)

1. Resolve the `No space left on device` condition on `/var/tmp/exam03/mnt_inodes`, then create `/var/tmp/exam03/mnt_inodes/recovered.txt` containing `INODES_OK`.
2. Diagnose the hidden disk usage on `/var/tmp/exam03/mnt_open`:
   - Write `/var/tmp/exam03/diag/open_leak.txt` in exact `key=value` format:
     - `leak_pid=<PID_holding_deleted_file_open>`
     - `deleted_name=<basename_of_deleted_open_file>`
   - Reclaim the consumed space without unmounting `/var/tmp/exam03/mnt_open`.

### Task 6 — Key Matching and SAN-Preserving Certificate Signing (15 Points)

Operate inside `/var/tmp/exam03/tls/`:

1. Identify whether `cand_a.key` or `cand_b.key` matches `ec_target.crt` and write strictly that filename into `/var/tmp/exam03/tls/matched_key.txt`.
2. Sign `app.csr` with `ca.crt` and `ca.key` to produce `/var/tmp/exam03/tls/app.crt` (valid `365` days, SHA-256) meeting all constraints:
   - `CA:FALSE`
   - Extended Key Usage includes `serverAuth`
   - Subject Alternative Names `DNS:portal.exam03.local` and `IP:127.0.0.1` are present in `app.crt`.

### Task 7 — OS CA Trust Store Installation (10 Points)

Install `/var/tmp/exam03/tls/ca.crt` permanently into the host's system CA trust store so `openssl verify -verify_hostname portal.exam03.local -verify_ip 127.0.0.1 /var/tmp/exam03/tls/app.crt` succeeds with no `-CAfile` flag.

---

## Grading Script (Run After Stopping Your Timer)

```bash
cat <<'EOF' > /var/tmp/verify_exam03.sh
#!/usr/bin/env bash
score=0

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
check 15 "T1: Git recovery, untracked secrets.env, conflict resolved, annotated tag pushed" bash -c '
    cd /var/tmp/exam03/git_repo &&
    [ -f secrets.env ] &&
    ! git ls-files --error-unmatch secrets.env 2>/dev/null &&
    git check-ignore -q secrets.env &&
    grep -qx "AUDIT_RESTORED_2026" lost_audit.txt &&
    [ "$(cat app.conf)" = "$(printf "port = 8443\nmode = prod")" ] &&
    [ "$(git cat-file -t refs/tags/v1.0-prod)" = "tag" ] &&
    [ "$(git rev-parse main)" = "$(git rev-parse origin/main)" ] &&
    git ls-remote --tags origin | grep -q "refs/tags/v1.0-prod"
'

# Task 2 (15 pts)
check 15 "T2: exam03-worker.service repaired, enabled, active with --prod" bash -c '
    systemctl is-enabled exam03-worker.service | grep -qx "enabled" &&
    systemctl is-active exam03-worker.service | grep -qx "active" &&
    systemctl show -p ExecStart exam03-worker.service | grep -q -- "--prod" &&
    [ -d /var/lib/exam03-worker ] &&
    [ "$(systemctl show -p WorkingDirectory --value exam03-worker.service)" = "/var/lib/exam03-worker" ] &&
    journalctl -u exam03-worker.service -n 20 --no-pager | grep -q "mode=--prod"
'

# Task 3 (15 pts)
check 15 "T3: cgroups v2 limits, LimitNOFILE=4096, and sandboxing enforced" bash -c '
    pid=$(systemctl show -p MainPID --value exam03-worker.service)
    [ -n "$pid" ] && [ "$pid" -gt 0 ] &&
    [ "$(systemctl show -p MemoryMax --value exam03-worker.service)" = "67108864" ] &&
    [ "$(systemctl show -p MemoryHigh --value exam03-worker.service)" = "50331648" ] &&
    [ "$(systemctl show -p MemorySwapMax --value exam03-worker.service)" = "0" ] &&
    [ "$(systemctl show -p TasksMax --value exam03-worker.service)" = "10" ] &&
    [ "$(systemctl show -p CPUQuotaPerSecUSec --value exam03-worker.service)" = "250ms" ] &&
    grep -qE "Max open files\s+4096\s+4096" "/proc/$pid/limits" &&
    systemctl show -p ProtectSystem --value exam03-worker.service | grep -qx "strict" &&
    systemctl show -p ReadWritePaths --value exam03-worker.service | grep -q "/var/lib/exam03-worker" &&
    systemctl show -p ProtectHome --value exam03-worker.service | grep -qx "yes" &&
    systemctl show -p PrivateTmp --value exam03-worker.service | grep -qx "yes" &&
    systemctl show -p NoNewPrivileges --value exam03-worker.service | grep -qx "yes"
'

# Task 4 (15 pts)
check 8 "T4.1: mystery_app solved via runtime trace -> MYSTERY_SOLVED" \
    grep -qx "MYSTERY_SOLVED" /var/tmp/exam03/diag/solved.txt
check 7 "T4.2: perf_audit.txt matches CPUs, available RAM, sysstat dir, and missing path" bash -c '
    f=/var/tmp/exam03/diag/perf_audit.txt
    cpus=$(nproc)
    cur_mem=$(free -m | awk "/^Mem:/{print \$7}")
    rep_mem=$(awk -F= "/^mem_available_mib=/{print \$2}" "$f")
    [ -n "$rep_mem" ] && [ "$rep_mem" -gt 0 ] &&
    diff_mem=$(( rep_mem > cur_mem ? rep_mem - cur_mem : cur_mem - rep_mem )) &&
    [ "$diff_mem" -le $(( cur_mem / 5 + 64 )) ] &&
    grep -qx "logical_cpus=$cpus" "$f" &&
    if command -v apt >/dev/null 2>&1; then
        grep -qx "sysstat_data_dir=/var/log/sysstat" "$f"
    else
        grep -qx "sysstat_data_dir=/var/log/sa" "$f"
    fi &&
    grep -qx "mystery_missing_file=/var/tmp/exam03/diag/.secret_gate.conf" "$f"
'

# Task 5 (15 pts)
check 7 "T5.1: mnt_inodes freed and recovered.txt = INODES_OK" \
    grep -qx "INODES_OK" /var/tmp/exam03/mnt_inodes/recovered.txt
check 8 "T5.2: mnt_open remains mounted with <10M used and open_leak.txt matches PID" bash -c '
    exp_pid=$(cat /var/tmp/exam03/.leak_pid 2>/dev/null)
    used=$(df -Pm /var/tmp/exam03/mnt_open | awk "NR==2 {print \$3}")
    mountpoint -q /var/tmp/exam03/mnt_open &&
    [ -n "$exp_pid" ] &&
    [ "$used" -lt 10 ] &&
    grep -qx "leak_pid=$exp_pid" /var/tmp/exam03/diag/open_leak.txt &&
    grep -qx "deleted_name=active_leak.log" /var/tmp/exam03/diag/open_leak.txt
'

# Task 6 (15 pts)
check 5 "T6.1: matched_key.txt identifies cand_a.key" \
    grep -qx "cand_a.key" /var/tmp/exam03/tls/matched_key.txt
check 10 "T6.2: app.crt signed by ca.crt with CA:FALSE, serverAuth, and SANs" bash -c '
    c=/var/tmp/exam03/tls/app.crt
    [ -s "$c" ] &&
    openssl verify -CAfile /var/tmp/exam03/tls/ca.crt -verify_hostname portal.exam03.local -verify_ip 127.0.0.1 "$c" &&
    openssl x509 -in "$c" -noout -checkend 25920000 &&
    openssl x509 -in "$c" -noout -text | grep -q "CA:FALSE" &&
    openssl x509 -in "$c" -noout -text | grep -q "TLS Web Server Authentication"
'

# Task 7 (10 pts)
check 10 "T7: OS trust store trusts ca.crt -> app.crt verifies without -CAfile" \
    openssl verify -verify_hostname portal.exam03.local -verify_ip 127.0.0.1 /var/tmp/exam03/tls/app.crt

echo "----------------------------------------"
echo "FINAL SCORE: $score / 100"
[ "$score" -ge 67 ] && echo "RESULT: PASS (>= 67%)" || echo "RESULT: FAIL (< 67%)"
EOF
chmod +x /var/tmp/verify_exam03.sh
/var/tmp/verify_exam03.sh
```

---

## Cleanup

```bash
sudo systemctl stop exam03-worker.service 2>/dev/null || true
sudo systemctl disable exam03-worker.service 2>/dev/null || true
sudo rm -rf /etc/systemd/system/exam03-worker.service* /var/lib/exam03-worker /usr/local/bin/exam03_worker.sh
sudo systemctl daemon-reload && sudo systemctl reset-failed
sudo userdel exam03svc 2>/dev/null || true

if [ -f /var/tmp/exam03/.leak_pid ]; then
    sudo kill -9 "$(cat /var/tmp/exam03/.leak_pid)" 2>/dev/null || true
fi
sudo pkill -f 'active_leak\.log' 2>/dev/null || true
sudo umount /var/tmp/exam03/mnt_inodes /var/tmp/exam03/mnt_open 2>/dev/null || true

sudo rm -f /usr/local/share/ca-certificates/*exam03*.crt /usr/local/share/ca-certificates/ca.crt 2>/dev/null || true
command -v update-ca-certificates >/dev/null && sudo update-ca-certificates --fresh >/dev/null 2>&1 || true
sudo rm -f /etc/pki/ca-trust/source/anchors/*exam03* /etc/pki/ca-trust/source/anchors/ca.crt 2>/dev/null || true
command -v update-ca-trust >/dev/null && sudo update-ca-trust >/dev/null 2>&1 || true

sudo rm -rf /var/tmp/exam03 /var/tmp/verify_exam03.sh
```