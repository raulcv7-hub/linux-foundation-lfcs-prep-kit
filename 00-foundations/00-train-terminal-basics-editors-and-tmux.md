# Lab: Terminal Basics, Editors (`vim` and `nano`), `tmux`, and `jq`

Work inside `/tmp/lab00_basics` on `ubuntu-node` (Ubuntu 26.04 LTS) or `rocky-node` (Rocky / AlmaLinux 10). Nothing here alters `/etc/`; the only root-owned test file sits inside `/tmp/lab00_basics/configs/`.

Verify every task with observable command output or exit codes before moving on. Consult `man`, `--help`, and experimentation before checking outside hints.

---

## Setup Fixture

Run this block once to create the workspace:

```bash
rm -rf /tmp/lab00_basics
mkdir -p /tmp/lab00_basics/{files,configs,logs,json}
cd /tmp/lab00_basics

# Part 1 tricky filenames
printf 'keep me\n' > "files/project notes.txt"
printf 'delete me safely\n' > "files/-rf-trap.txt"
printf 'secret flag\n' > "files/.hidden_marker"
printf 'a\nb\nc\n' > "files/data.txt"

# Part 2 permission, type, and errno traps
mkdir -p files/sample_dir
printf '#!/bin/sh\necho RAN_OK\n' > files/not_exec.sh
chmod 0644 files/not_exec.sh
printf 'locked\n' > files/no_read.txt
chmod 0000 files/no_read.txt

# Part 3 realistic broken configs, repeatable macro block, and CRLF script
cat <<'EOF' > configs/app.conf
# Legacy service config
listen = 8080
document_root = /var/www/app
upload_dir = /var/www/uploads
log_level = debug
trace_sql = true
dump_headers = true
cache_ttl = 60
worker_mode = "legacy"
EOF

cat <<'EOF' > configs/macro_list.conf
item_01=old
item_02=old
item_03=old
item_04=old
item_05=old
item_06=old
EOF

printf '#!/bin/sh\r\necho "LAUNCHER_OK"\r\n' > configs/start_app.sh
chmod 0755 configs/start_app.sh

printf 'ROOT_OWNED_LINE=old\n' | sudo tee configs/protected.conf >/dev/null
sudo chown root:root configs/protected.conf
sudo chmod 0644 configs/protected.conf

# Part 4 400-line log stream with one buried token
for i in $(seq 1 400); do
    if [ "$i" -eq 173 ]; then
        printf '2026-12-19 12:00:00 WARN request_id=EXACT-MATCH-7391 timeout on upstream\n'
    else
        printf '2026-12-19 12:00:%02d INFO heartbeat sequence=%d\n' "$((i % 60))" "$i"
    fi
done > logs/server.log

# Part 5 JSON and NDJSON fixtures
cat <<'EOF' > json/cluster.json
{
  "cluster": "lab-west",
  "maintenance": false,
  "nodes": [
    {"name": "web-01", "role": "frontend", "state": "ready", "ip": "10.0.1.11", "ports": [80, 443]},
    {"name": "web-02", "role": "frontend", "state": "maintenance", "ip": "10.0.1.12", "ports": [80, 443]},
    {"name": "db-01", "role": "database", "state": "ready", "ip": "10.0.2.21", "ports": [5432]},
    {"name": "edge-01", "role": "proxy", "state": "ready", "ip": null, "ports": []}
  ]
}
EOF

cat <<'EOF' > json/events.ndjson
{"svc":"api","code":200,"latency_ms":14}
{"svc":"auth","code":401,"latency_ms":8}
{"svc":"api","code":502,"latency_ms":1200}
{"svc":"worker","code":200,"latency_ms":45}
EOF

cat <<'EOF' > json/broken.json
{
  "service": "metrics",
  "enabled": true,
  "port": 9100,
}
EOF

echo "Setup ready in /tmp/lab00_basics"
```

---

## Part 1 — Navigation, Terminal Mechanics, Safe File Ops, and Readline

1. From `/tmp/lab00_basics`, create `archive/2026/12` in a single command.
2. Jump into `archive/2026/12`, confirm with `pwd`, then jump back to `/tmp/lab00_basics` using a two-character `cd` shortcut.
3. List everything inside `files/` including hidden dotfiles, human-readable sizes, sorted newest at the bottom (`ls -lahtr`). Verify `.hidden_marker` appears and note the hard-link count of `files/sample_dir` vs `files/data.txt`.
4. Check `echo "$TERM"`, inspect `stty -a | head -n 4` (spot `intr = ^C`, `susp = ^Z`, `eof = ^D`, `werase = ^W`), and check whether `stat` on your VM is `uutils` or GNU (`stat --version | head -n 1`; on `ubuntu-node`, compare with `gnustat --version | head -n 1` and verify `cp --version | head -n 1` is GNU).
5. Make an archive copy of `files/sample_dir` at `archive/2026/12/sample_dir_copy`, and read `files/project notes.txt` without splitting on the space.
6. Delete `files/-rf-trap.txt` cleanly without `rm` parsing `-rf-trap.txt` as flags. Confirm `files/data.txt` and `files/.hidden_marker` remain intact.
7. Test `Ctrl+R` to recall your `mkdir -p` command, cancel with `Ctrl+C`, then run `ls files/data.txt` followed immediately by `wc -l !$` and verify `3 files/data.txt`. Also test `!!:p` to preview history expansion without running it.

---

## Part 2 — Diagnosing `errno` Errors and Exit Codes

1. Verify `vim`, `nano`, `tmux`, and `jq` exist with `command -v`. Install anything missing (`apt` on `ubuntu-node`, `dnf` on `rocky-node`).
2. Trigger each failure as your normal user (no `sudo`) and check `echo $?` immediately after each:
   - `cat files/missing_file.txt` (`ENOENT` — `No such file or directory`).
   - `cat files/no_read.txt` (`EACCES` — `Permission denied`).
   - `cat files/sample_dir` (`EISDIR` — `Is a directory`).
   - `./files/not_exec.sh` (verify exit code `126`).
   - `definitely_not_a_real_command` (verify exit code `127`).
3. Fix only `files/not_exec.sh` so `./files/not_exec.sh` prints `RAN_OK` and exits `0`.

---

## Part 3 — Editing Safely with `nano` and `vim`

1. **Quick edit with `nano`:** Open `files/data.txt` with line numbers (`nano -l`), replace `b` with `beta` (`Ctrl+\`), save, and exit. Confirm with `cat files/data.txt`.
2. **Modal editing and Visual Block in `vim`:** Open `configs/app.conf` and perform all four edits without holding Backspace across lines:
   - Change `listen = 8080` to `listen = 8443` and change `"legacy"` to `"modern"` using `ci"`.
   - Replace every `/var/www` path with `/srv/www` using a single substitution without escaping `/`.
   - Use Visual Block (`Ctrl+v`) to comment out `log_level`, `trace_sql`, and `dump_headers` simultaneously with `# `.
   - Save and verify:
     ```bash
     grep -q 'listen = 8443' configs/app.conf &&
     grep -q 'worker_mode = "modern"' configs/app.conf &&
     ! grep -q '/var/www' configs/app.conf &&
     [ "$(grep -c '^# ' configs/app.conf)" -ge 4 ] && echo "APP_CONF_OK"
     ```
3. **Registers and macros in `vim`:** Open `configs/macro_list.conf`:
   - Yank line 1 into named register `a` (`"ayy`), move down, delete line 2 into the black-hole register (`"_dd`) so register `a` and `"0` stay untouched, check `:reg a 0`, then undo (`u`).
   - Record macro `q` on line 1 (`qq0f=lc$new<Esc>jq` — or substitute `old` -> `new` and step down with `j`), then replay `5@q` across lines 2–6. Save and verify:
     ```bash
     [ "$(grep -c '=new$' configs/macro_list.conf)" -eq 6 ] && echo "MACRO_OK"
     ```
4. **Multiple buffers (`:ls`, `:bn`, `:bufdo`):** Open `vim configs/app.conf configs/macro_list.conf`, inspect `:ls`, switch between buffers with `:bn` and `:bp`, then quit cleanly.
5. **Fixing invisible CRLF line endings:** Execute `./configs/start_app.sh` and inspect the broken-interpreter error (note Bash 5.3 vs 5.2 wording if comparing both VMs). Open in `vim`, run `:set list` to see `^M$`, run `:set ff=unix`, save, and confirm `./configs/start_app.sh` prints `LAUNCHER_OK` with exit `0`.
6. **Recovering from a dropped `vim` session (`.swp`):**
   - Open `files/data.txt` in `vim` and append `RECOVERED_LINE` without saving.
   - Suspend (`Ctrl+Z`) or open a second terminal and `kill -9 <vim_pid>` so `files/.data.txt.swp` remains on disk.
   - Recover cleanly with `vim -r files/data.txt`, save to `/tmp/lab00_basics/data.recovered`, compare with `diff -u files/data.txt /tmp/lab00_basics/data.recovered`, keep the recovered copy at `files/data.txt`, delete `files/.data.txt.swp`, and confirm reopening `vim files/data.txt` emits no warning.
7. **Saving a root-owned file when you forgot `sudo`:** Open `configs/protected.conf` **without** `sudo`, change `old` to `new`, write the buffer via `:w !sudo tee % >/dev/null`, reload/exit cleanly, and confirm `cat configs/protected.conf` prints `ROOT_OWNED_LINE=new`.

---

## Part 4 — Persistent Multi-Pane Work and Sockets with `tmux`

1. Launch named session `ops` inside `/tmp/lab00_basics`. Print its socket path (`tmux display -p '#{socket_path}'`) and inspect `$TMUX` and `$TMUX_PANE` inside the pane.
2. Build a three-pane layout:
   - Pane 0 (left): write incrementing integers every second into `/tmp/lab00_basics/logs/heartbeat.log` (`i=1; while true; do echo "$i" >> logs/heartbeat.log; i=$((i+1)); sleep 1; done`).
   - Pane 1 (top-right): `tail -f logs/heartbeat.log`.
   - Pane 2 (bottom-right): free shell pane.
3. Cycle preset layouts once or zoom Pane 2 (`Ctrl+b z`) and unzoom back.
4. Create a second window named `search`, view `logs/server.log`, enter copy mode (`Ctrl+b [`), search backward for `EXACT-MATCH`, capture `EXACT-MATCH-7391`, exit copy mode, and paste (`Ctrl+b ]`) or write it into `/tmp/lab00_basics/logs/found_id.txt`.
5. Detach cleanly (`Ctrl+b d`). Check the last line of `logs/heartbeat.log`, wait 4 seconds, and check again to verify the ticker kept running with zero terminal attached.
6. Verify an isolated second server works independently: start `tmux -L lab_iso new -d -s iso_sess`, confirm `tmux ls` does **not** show `iso_sess` while `tmux -L lab_iso ls` does, check `ls -la /tmp/tmux-$(id -u)/` (verify mode `0600` on sockets), then kill `lab_iso` cleanly (`tmux -L lab_iso kill-session -t iso_sess`).
7. Reattach to `ops`, stop the ticker and `tail -f`, confirm `logs/found_id.txt` contains `EXACT-MATCH-7391`, and destroy `ops`.

---

## Part 5 — Inspecting, Validating, and Updating JSON with `jq`

1. Validate `json/broken.json` with `jq empty json/broken.json`; inspect `echo $?` (`5` on `jq 1.7+/1.8`, `4` on `jq 1.6`). Fix the trailing comma and re-run `jq empty json/broken.json` verifying exit `0`.
2. Query `json/cluster.json` (using `-r` for unquoted strings):
   - Ready node names only.
   - `<name> <ip_or_unassigned>` for every node (no literal `null` for `edge-01`).
   - `<name> <port_count>` for every node (`edge-01` -> `0`).
   - Output tab-separated `<name>\t<role>\t<ip_or_none>` using `@tsv`.
3. Safe parameterization and exit-code gating:
   - Query nodes matching `role="database"` with `ports >= 1` using `--arg` and `--argjson` (zero shell interpolation inside single quotes).
   - Test `jq -e` returning `0` when querying an active `"proxy"` node and returning `1` when querying a non-existent `"cache"` role.
   - Slurp `json/events.ndjson` with `jq -s` to print only entries with `code >= 400` sorted by `latency_ms` descending (`sort_by(.latency_ms) | reverse`).
   - Update `maintenance` from `false` to `true` in a copy `json/cluster_copy.json` safely via `mktemp` + `mv` (confirm non-empty valid file).
4. Live VM JSON queries:
   - `ip -j addr show | jq -r '.[] | "\(.ifname) \(.operstate) \([.addr_info[]?.local] | join(","))"'`
   - `lsblk -J -o NAME,SIZE,TYPE | jq -r '.blockdevices[] | select(.type=="disk") | "\(.name) \(.size)"'`
   - `sudo journalctl -n 10 -o json | jq -r '"\(._COMM // "kernel"): \(.MESSAGE)"'`
     *(Using `sudo` ensures kernel entries lacking `_COMM` are included even on minimal Rocky/AlmaLinux 10 installs where normal users are outside `systemd-journal`.)*

---

## Part 6 — Timed Mini-Challenge (10 Minutes)

Start a 10-minute timer and finish all four checks inside `/tmp/lab00_basics/sprint`:

1. Create `/tmp/lab00_basics/sprint` inside a new `tmux` session `sprint` with two vertical panes.
2. Copy `configs/app.conf` to `sprint/final.conf`, uncomment `log_level`, change `8443` to `9443`, and switch `cache_ttl = 60` to `cache_ttl = 300`.
3. Extract the IP address of `db-01` from `json/cluster.json` using `--arg node "db-01"` (raw, unquoted, single line) and save it to `sprint/db_ip.txt`.
4. Detach, verify from outside that `sprint` is alive, then confirm:
   ```bash
   grep -q '^log_level = debug' sprint/final.conf &&
   grep -q '^listen = 9443' sprint/final.conf &&
   grep -q '^cache_ttl = 300' sprint/final.conf &&
   [ "$(cat sprint/db_ip.txt)" = "10.0.2.21" ] &&
   tmux has-session -t sprint && echo "SPRINT_OK"
   ```

---

## Cleanup Checklist

```bash
tmux kill-session -t sprint 2>/dev/null || true
tmux kill-session -t ops 2>/dev/null || true
tmux -L lab_iso kill-server 2>/dev/null || true
chmod 0644 /tmp/lab00_basics/files/no_read.txt 2>/dev/null || true
sudo rm -rf /tmp/lab00_basics
tmux ls 2>&1 | grep -q "no server running" || tmux ls
```