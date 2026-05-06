# Terminal Basics, Editors (`vim` and `nano`), `tmux`, `jq`, and Exam Mechanics

## 1. Shell Navigation, File Mechanics, and How a Terminal Works

Graphical file managers hide nearly everything happening underneath: your working directory, what deleting a file actually does to the disk, why a command returned an error code, and how keystrokes travel from your keyboard into a program. On a headless Linux server, the shell is your entire workspace. Learning the real mechanism once prevents accidental data loss and makes every later subsystem far easier to debug.

### 1.1 Prompt Anatomy, the Single Tree, and Path Resolution

A standard Bash prompt compresses four facts into one line:

```text
ops@ubuntu-node:~/projects$
root@rocky-node:/etc/ssh#
```

- `$` marks an unprivileged user shell. `#` marks a `root` (`UID 0`) shell, where a typo can overwrite or erase the entire operating system.
- `~` expands to your home directory (usually `/home/<user>`, or `/root` for `root`).
- Every Linux system exposes one inverted tree rooted at `/`. There are no drive letters such as `C:`. Disks, partitions, RAM filesystems, and network shares all attach as mount points inside this single tree.

Paths come in two forms:

- **Absolute paths** start with `/` and always name the same object regardless of your current directory (`/etc/ssh/sshd_config`).
- **Relative paths** resolve starting from your current working directory (`ssh/sshd_config`, `./run.sh`, `../logs/app.log`). Every directory contains two special entries maintained by the filesystem: `.` (the directory itself) and `..` (its parent directory; at `/`, `..` points back to `/`).

Core navigation and listing commands:

```bash
pwd                     # Print current working directory
cd /var/log             # Jump to an absolute path
cd ..                   # Move up one level
cd ~                    # Return to your home directory (bare 'cd' does the same)
cd -                    # Swap back to the previous working directory ($OLDPWD)
ls -la                  # Long listing including hidden dotfiles (names starting with '.')
ls -lh                  # Human-readable sizes (K, M, G)
ls -ld /etc/ssh         # Inspect the directory entry itself rather than its contents
ls -ltr                 # Sort oldest-to-newest (most recently modified entry sits at the bottom)
```

One line of `ls -l` summarizes half of Linux administration:

```text
-rw-r--r--. 1 alice alice 1.4K Dec 19 10:15 app.conf
│└───────┘│ │ └───┘ └───┘ └──┘ └──────────┘ └──────┘
│  mode   │ │ owner group size  mtime        name
│         │ └─ hard-link count (on dirs: includes '.' and child '..' entries)
│         └─ optional marker: '.' = SELinux context, '+' = POSIX ACL (on Rocky/AlmaLinux 10)
└─ file type: '-' regular, 'd' directory, 'l' symlink, 'b' block, 'c' char, 'p' FIFO, 's' socket
```

### 1.2 Under the Hood: Keystrokes, Line Discipline, `TERM`, and ANSI Escapes

When you press `Ctrl+C` or `Enter` in a terminal window, the shell itself does not directly watch the keyboard hardware. Bytes flow through a kernel software layer called the **TTY line discipline** (`N_TTY`) sitting between the terminal emulator (or serial console) and your running program:

```text
[Keyboard / SSH client] ──bytes──► [TTY Line Discipline (kernel N_TTY)] ──► [Shell / Program stdin]
                                      │
                                      ├─ Canonical ("cooked") mode: buffers a full line until Enter,
                                      │  handles Backspace, Ctrl+W, Ctrl+U locally, and converts:
                                      │    0x03 (Ctrl+C)  ──► SIGINT
                                      │    0x1A (Ctrl+Z)  ──► SIGTSTP
                                      │    0x1C (Ctrl+\)  ──► SIGQUIT
                                      │    0x04 (Ctrl+D)  ──► EOF (0-byte read on empty line)
                                      │
                                      └─ Raw mode (vim, less, tmux, ssh): passes every byte straight
                                         through so the app handles Ctrl+C, Ctrl+W, and arrow keys itself
```

Three practical consequences explain common terminal mysteries:

1. **Why passwords show nothing when typed:** `sudo` and `passwd` temporarily disable the line discipline's `ECHO` flag while keeping canonical editing active (`Backspace` and `Ctrl+U` still erase what you typed silently).
2. **Why `TERM` and `terminfo` matter:** Full-screen programs (`vim`, `less`, `htop`, `tmux`) do not draw pixels; they emit **ANSI escape sequences** such as `\033[31m` (red text) or `\033[2J` (clear screen). The `$TERM` variable (for example `xterm-256color` or `tmux-256color`) tells programs which capability record to read from `/usr/share/terminfo/`. If you SSH to a minimal host lacking a matching `terminfo` entry, arrow keys print `^[[A` and `clear` fails (`unknown terminal type`); setting `TERM=xterm-256color` or `TERM=vt100` temporarily restores basic rendering.
3. **Why pasting into older raw consoles staircases text:** Modern terminal emulators support **bracketed paste**, wrapping pasted text between `\033[200~` and `\033[201~` so editors like Vim 8+ know the text was pasted rather than typed and pause auto-indentation automatically. Minimal serial consoles or older emulators lack that wrapper, which is why `:set paste` exists in Vim.

*(If accidentally running `cat` on a binary file leaves your terminal printing gibberish or breaks line endings, type `reset` or `stty sane` followed by `Enter` to reset the TTY flags.)*

### 1.3 Creating, Viewing, Copying, Moving, and Deleting Files

There is no Recycle Bin on the Linux command line. Understanding the underlying system calls explains how every operation behaves:

- **`rm file` calls `unlink(2)`:** it removes the directory entry pointing to the file's inode and decrements the inode's hard-link count. Disk space is reclaimed only when **both** the link count drops to zero **and** no running process still holds an open file descriptor to that inode.
- **`mv old new` calls `rename(2)`:** within the **same filesystem**, moving or renaming a 50 GB file updates only directory entries and completes instantaneously without copying data. Moving across different filesystems (for example from `/home` to `/tmp` on `tmpfs`) fails with `EXDEV` internally, so `mv` falls back to copying all bytes, verifying completion, and unlinking the source.
- **`cp source dest`:** allocates a brand-new inode, opens the source for reading, and copies bytes into the destination. Passing `-a` (archive) recurses into directories and preserves mode bits, timestamps, symlinks, hard links, and extended attributes (`xattr`/ACLs/SELinux contexts).

```bash
mkdir -p ~/lab/a/b/c          # -p creates missing parents and succeeds if dirs already exist
touch notes.txt               # Creates empty file (or updates atime/mtime if it already exists)

cp source.txt dest.txt        # Copy bytes to a new inode
cp -a dir_src dir_dst         # Archive copy preserving structure and metadata
mv old.txt new.txt            # Instant rename on same FS; copy+unlink across filesystems
rm file.txt                   # Unlink immediately (no undo!)
rm -i file.txt                # Prompt before each deletion
rm -r old_dir                 # Recursive directory removal
rmdir empty_dir               # Safe removal: fails unless the directory is completely empty
```

Essential inspection commands:

```bash
cat file.txt                  # Stream entire file to stdout (avoid on huge logs or raw binaries)
less file.txt                 # Paged viewer (Space/b page, /pattern search, -i case-fold, q quit)
head -n 20 file.txt           # First 20 lines
tail -n 20 file.txt           # Last 20 lines
tail -f /var/log/auth.log     # Follow appended writes live (Ctrl+C stops; -F survives log rotation)
file mystery.bin              # Identify content format by magic bytes, ignoring filename extension
wc -l file.txt                # Count newline characters
```

**Filenames containing spaces or leading dashes:** The shell splits unquoted arguments on whitespace and hands tokens beginning with `-` to commands as option flags. Quote names containing spaces (`"my report.txt"`), and terminate option parsing with `--` before any filename starting with `-` (or prefix with `./`):

```bash
rm -- -weird-name.txt
cat "./-weird-name.txt"
```

*(Distribution note — `rust-coreutils` on Ubuntu 26.04 LTS: Ubuntu 26.04 replaces most GNU coreutils such as `ls`, `stat`, `sort`, `cut`, `date`, and `chown` with `uutils` `rust-coreutils` (`0.8.0`, updated to `0.10.0` via phased updates), while keeping `cp`, `mv`, and `rm` on GNU coreutils `9.7` due to open TOCTOU race fixes. GNU equivalents remain installed alongside `uutils` under a `gnu` prefix — for example `gnustat` or `gnuchown` — so you can compare `stat --version | head -n 1` against `gnustat --version | head -n 1` if a niche GNU flag ever differs. Rocky/AlmaLinux 10 ships GNU coreutils everywhere.)*

### 1.4 Running Administrative Commands with `sudo`

Perform routine reading, editing of personal files, and inspection as your normal account. Prefix only commands that genuinely require elevated privileges with `sudo`:

```bash
sudo cat /etc/shadow          # Execute a single command as root (UID 0)
sudo -i                       # Open a full root login shell (use sparingly; exit promptly)
sudo -l                       # Display which commands your account is permitted to run
```

*(Distribution note: Ubuntu 26.04 LTS defaults to Rust-based `sudo-rs`, whereas Rocky/AlmaLinux 10 ships classic C `sudo`. Everyday `sudo`, `sudo -i`, and `sudo -l` behave identically; policy-file differences such as `logfile=`, `sudo -E`, and wildcards are covered in `02-users-and-groups/00-learn-users-groups-sudo-and-profiles.md`.)*

### 1.5 Completion, History, and Readline Shortcuts

GNU Readline provides interactive line editing inside Bash. Building muscle memory here cuts typos and saves minutes under exam pressure:

- `Tab` / `Tab Tab`: autocomplete commands, filenames, paths, and flags (twice lists ambiguous candidates).
- `Ctrl+R`: incremental reverse history search. Type any substring of a past command, press `Ctrl+R` repeatedly to cycle older matches, press `Enter` to execute, or press `Right Arrow` / `Esc` to edit first.
- `Ctrl+A` / `Ctrl+E`: jump cursor to beginning / end of line.
- `Alt+B` / `Alt+F`: jump backward / forward one word.
- `Ctrl+W` / `Ctrl+U` / `Ctrl+K`: kill previous word / kill to start of line / kill to end of line (`Ctrl+Y` pastes back the last killed text).
- `Ctrl+L`: clear visible screen (scrollback stays intact).
- `Ctrl+C` / `Ctrl+Z` / `Ctrl+D`: interrupt foreground job (`SIGINT`) / suspend job (`SIGTSTP`) / send `EOF`.
- History expansion: `!!` (previous full command — handy as `sudo !!`), `!$` (last argument of previous command), `!*` (all arguments of previous command), `!42` (re-run entry 42 from `history`). Tip: append `:p` (for example `!!:p`) to print the expansion without executing it first.

---

## 2. Reading Kernel Error Messages (`errno`) and Exit Status Codes

Nearly every Linux CLI error prints a uniform three-part diagnostic backed directly by the kernel's numeric `errno` value translated through `strerror(3)`:

```text
<command>: <target>: <reason from kernel or library>
cat: /etc/shadow: Permission denied
ls: cannot access '/etc/ssh/sshd.conf': No such file or directory
```

Instead of guessing or randomly adding `sudo`, decode the exact error first:

| Error message | Kernel `errno` | Root cause | First diagnostic check |
| :--- | :--- | :--- | :--- |
| `No such file or directory` | `ENOENT` | Typo, missing parent dir, deleted target, or dangling symlink | `ls -la` on the parent directory (`readlink -f` if symlink) |
| `Permission denied` | `EACCES` | DAC mode bits/ACLs deny access, or MAC (SELinux/AppArmor) blocks it | `id`, `ls -la` (and `ls -Z` / `ausearch -m avc` on Rocky 10) |
| `Operation not permitted` | `EPERM` | Missing Linux capability or inode flag (`chattr +i`), even as `root` | Check `sudo`, `lsattr`, or container/namespace restrictions |
| `Is a directory` / `Not a directory` | `EISDIR` / `ENOTDIR` | Supplied a directory where a file was expected, or vice versa | `ls -ld <target>` |
| `Read-only file system` | `EROFS` | Mount is `ro` (emergency boot, ISO, or kernel I/O protection) | `findmnt -T <path>` and `dmesg -T \| tail` |
| `No space left on device` | `ENOSPC` | Zero free data blocks **or** zero free inodes | Check **both** `df -h` and `df -i` |
| `Text file busy` | `ETXTBSY` | Attempted to overwrite a binary currently executing | Replace via temp file + `mv`, or stop the running process |
| `Input/output error` | `EIO` | Hardware read/write fault, failing disk, or broken remote block LUN | `dmesg -T -l err,crit` immediately |
| `command not found` | *(shell)* | Binary missing or not located in any `$PATH` directory | `command -v <cmd>` or install its package |

### 2.1 How Exit Status Codes Work

When any child process terminates, the kernel records an 8-bit exit status (`0–255`) collected by its parent via `waitpid(2)`. Bash exposes the most recent status in `$?`. Zero (`0`) means success; any non-zero value signals a failure or condition:

```bash
ls /etc/hosts >/dev/null
echo $?    # 0 (success)

ls /does_not_exist >/dev/null 2>&1
echo $?    # 2 (ls serious error)

./not_executable.sh
echo $?    # 126 (file exists, cannot execute: missing +x or permission denied)

nonexistent_cmd
echo $?    # 127 (command not found in $PATH)
```

Values `128 + N` mean the process was terminated by signal `N` (for example `130` = `128 + 2` `SIGINT`, `137` = `128 + 9` `SIGKILL`, `143` = `128 + 15` `SIGTERM`).

Verify your core tools exist before starting any work:

```bash
for tool in vim nano tmux jq; do command -v "$tool" || echo "missing: $tool"; done

# Ubuntu 26.04 LTS:
sudo apt update && sudo apt install -y vim nano tmux jq

# Rocky / AlmaLinux 10:
sudo dnf install -y vim-enhanced nano tmux jq
```

*(Minimal Rocky/AlmaLinux 10 ships `vi` from `vim-minimal`, lacking syntax highlighting, visual-block convenience, and full Vim features until `vim-enhanced` is installed. Ubuntu images typically ship `nano` and `vim-tiny` or full `vim`.)*

---

## 3. Editing Configuration Files Safely (`nano` and `vim`)

Nearly every Linux administration task involves editing plain-text configuration files under `/etc/`. Pick one fast daily editor, and still learn survival fluency in `vi`/`vim` because `vi` is present even inside minimal rescue environments and stripped containers.

### 3.1 `nano` Essentials

`nano` is modeless: every printable key inserts immediately, while control chords displayed along the bottom bar (`^` = `Ctrl`, `M-` = `Alt`) trigger commands.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+O`, then `Enter` | Write Out (save) file |
| `Ctrl+X` | Exit (prompts if buffer has unsaved changes) |
| `Ctrl+W` | Search forward (`Alt+W` repeats next match) |
| `Ctrl+\` | Search and replace (`y` yes, `n` no, `a` all) |
| `Ctrl+K` / `Ctrl+U` | Cut entire line / paste (uncut) cut lines |
| `Ctrl+_` | Jump to exact line and column |
| `Alt+U` / `Alt+E` | Undo / Redo |
| `Alt+#` (or `nano -l`) | Toggle line numbers |
| `Alt+C` (or `nano -c`) | Show constant cursor line/column position |

`nano` is quick for small files like `/etc/hosts` or `/etc/fstab`. On multi-hundred-line configs (`sshd_config`, `haproxy.cfg`, `nginx.conf`) or repetitive edits, `vim` becomes substantially faster and less error-prone.

### 3.2 `vim` Modal Architecture

`vim` feels confusing at first because keys mean completely different things depending on the active mode. Separating **navigation/structure** from **text entry** lets single keys perform complex edits:

```text
                i, a, o, I, A, O, c
  ┌──────────┐ ────────────────────► ┌──────────┐
  │  NORMAL  │                       │  INSERT  │
  │ (default)│ ◄──────────────────── │  (type)  │
  └────┬─┬───┘          Esc          └──────────┘
       │ │
v,V,^V │ │ : or / or ?
       ▼ ▼
  ┌──────────┐                       ┌──────────┐
  │  VISUAL  │ ──── Esc ────► NORMAL │ CMD-LINE │ (Enter executes, Esc cancels)
  └──────────┘                       └──────────┘
```

Whenever you lose track of your mode, press `Esc` twice. You are guaranteed to be back in Normal mode.

### 3.3 Operator + Motion Grammar and High-Leverage Commands

Most Normal-mode commands compose cleanly as **`[count] + operator + motion/text-object`**:

- **Operators:** `d` (delete), `c` (change: delete and enter Insert), `y` (yank/copy), `>` / `<` (indent/unindent).
- **Motions:** `h`/`j`/`k`/`l` (left/down/up/right), `w`/`b`/`e` (word start/back/end), `0`/`^`/`$` (col 0 / first non-blank / end of line), `gg`/`G`/`42G` (top / bottom / line 42), `f<char>` then `;` (next `<char>` on line, `;` repeats), `%` (jump matching `()`, `[]`, `{}`).
- **Text objects:** `iw`/`aw` (inner/around word), `i"`/`a"` (inside/including double quotes), `i'` (single quotes), `i}` / `i)` (inside braces/parens). Thus `ci"` replaces everything inside quotes without manually moving to the opening quote, and `diw` deletes the whole word under the cursor regardless of which letter the cursor sits on.
- **Entering Insert mode:** `i`/`a` (before/after cursor), `I`/`A` (start/end of line), `o`/`O` (new line below/above).
- **Everyday edits & repeats:** `x` (delete char), `r<char>` (replace single char), `dd`/`3dd` (delete 1/3 lines), `D` (delete to EOL), `yy`/`p`/`P` (yank line / paste below / above), `u`/`Ctrl+R` (undo/redo), **`.`** (repeat the exact last edit!).

**Bulk commenting with Visual Block (`Ctrl+v`):**
1. Move to column 0 of the first target line.
2. Press `Ctrl+v` and move down with `j` across all target lines.
3. Press `I` (capital `i`), type `# `, then press `Esc`. Vim inserts `# ` on every selected line simultaneously.
*(To uncomment: select the `# ` columns with `Ctrl+v` + `j`/`l`, then press `d`.)*

**Search, global commands, and substitutions:**
- `/pattern` (`?pattern` backward), `n`/`N` next/previous match, `*` searches exact word under cursor, `:noh` clears highlights.
- `:%s/old/new/g` replaces globally (`gc` confirms each match; use `|` or `#` when editing paths: `:%s|/var/www|/srv/www|g`).
- `:10,25s/^/# /` comments lines 10–25.
- `:g/^#/d` deletes every line matching `^#` (`:v/pattern/d` keeps **only** lines matching `pattern`, useful for pruning noisy config copies!).

### 3.4 Registers, Buffers, and Macros

Learning three small Vim features saves enormous time on large configuration files:

- **Registers** (inspect anytime with `:reg`):
  - `""` unnamed (default target of `d`, `c`, `y`, `p`).
  - `"0` always holds your last explicit **yank** (`y`), unaffected by subsequent `dd`/`x`.
  - `"_` **black-hole register** (`"_dd` deletes a line without overwriting what you yanked!).
  - `"a`–`"z` named registers (`"ayy` yanks a line into register `a`; `"ap` pastes it back; `"A` appends).
  - `"%` read-only current filename (handy in `:!ls -l %` or `:r`).
- **Buffers** (editing multiple files inside one Vim instance): `vim a.conf b.conf`, then `:ls` (list), `:bn` / `:bp` (next/prev), `:b 2` (jump to buffer 2), `:bufdo %s/old/new/ge | update` (edit and save across all open buffers).
- **Macros** (repeating multi-step edits cleanly):
  1. Press `qa` to start recording into register `a` (`recording @a` appears at bottom).
  2. Perform any repeatable sequence using motions ending cleanly on the next target line (for example `0i# <Esc>j`).
  3. Press `q` to stop recording.
  4. Replay once with `@a`, repeat with `@@`, or run `10@a` to execute ten times.

### 3.5 Display Options, Line Endings, Read-Only Saves, and `.swp` Recovery

- `:set nu` (line numbers), `:set list` (reveals tabs as `^I`, trailing spaces, and Windows CRLF `\r\n` as `^M$`).
- Convert Windows CRLF scripts (causing `/bin/bash^M: bad interpreter` or `cannot execute: required file not found`): `:set ff=unix` then `:w` (or `:%s/\r$//`).
- `:set paste` / `:set nopaste`: needed only on raw serial/legacy terminals lacking bracketed paste when pasted blocks staircase diagonally.

**Forgot `sudo` before opening a system file:** Run inside Vim without losing your edits:

```vim
:w !sudo tee % >/dev/null
```

Why this works: Vim's normal `:w` tries to call `open()`/`write()` under **your** unprivileged UID and fails. Instead, `:w !cmd` pipes the entire in-memory buffer into `stdin` of an external command — here `sudo tee`, which runs as `UID 0` and writes directly to `%` (the current filename). Answer `L` (load) when Vim notices the file changed on disk, then `:q!`.

**Swap-file recovery (`E325: ATTENTION`):** While editing `app.conf`, Vim maintains a binary recovery journal named `.app.conf.swp` in the same directory so unsaved edits survive dropped SSH sessions or crashes. Never press `D` (delete) blindly before checking:

1. Confirm no active `vim` process still owns the file (`ps aux | grep vim`).
2. Recover with `R` (or `vim -r app.conf`), save the recovered buffer to a separate name (`:w /tmp/app.recovered`), and compare with `diff -u app.conf /tmp/app.recovered`.
3. Keep the version you want, then delete `.app.conf.swp` so future opens stay clean.

---

## 4. Persistent Multi-Pane Work with `tmux`

Running separate SSH windows falls apart when you need live logs next to an editor or when unreliable Wi-Fi kills a long task mid-flight. `tmux` solves both problems with a **client-server architecture**:

```text
  [SSH Terminal (client)] ──Unix socket──► [tmux server (background process)]
                                            /tmp/tmux-1000/default (mode 0600)
                                              ├── Session: "ops"
                                              │     ├── Window 0: "edit"  (Pane 0 | Pane 1)
                                              │     └── Window 1: "logs"  (Pane 0)
                                              └── Session: "db"
```

When SSH drops, only the thin client detaches. The `tmux` server and every process running inside its pseudo-terminals keep running until you reconnect.

### 4.1 Sockets, Isolated Servers, and Environment Behavior

Understanding the socket layer avoids subtle surprises:

- By default, `tmux` creates a private Unix domain socket (`mode 0600`) at **`/tmp/tmux-<uid>/default`** (override the parent directory via `TMUX_TMPDIR`).
- Inside every pane, `tmux` sets `$TMUX` to `<socket_path>,<server_pid>,<session_number>` (for example `/tmp/tmux-1000/default,9266,0`) and `$TMUX_PANE` to the pane ID (like `%0`). Print the active socket path anytime with `tmux display -p '#{socket_path}'`.
- Use `-L <name>` (named socket inside `/tmp/tmux-<uid>/<name>`) or `-S <path>` (explicit socket path) to isolate completely independent `tmux` servers — for instance keeping risky experiments separate from main work.
- **Deleted socket recovery:** If a cleanup job removes `/tmp/tmux-<uid>/default` while the server is still alive, send `pkill -USR1 tmux` (as your user) to instruct the running server to recreate its socket file.
- **Environment caveat:** New panes inherit the environment captured when the `tmux` server first started (updated partially on reattach via `update-environment`, such as `SSH_AUTH_SOCK` or `DISPLAY`). If `ssh-agent` or X11 forwarding stops working inside an old session, check `tmux show-environment`.

### 4.2 Sessions, Windows, Panes, and Preset Layouts

Every internal shortcut uses the **prefix key** first: **`Ctrl+b`** (press and release `Ctrl+b`, *then* press the action key).

- **Shell CLI commands (outside or inside `tmux`):**
  ```bash
  tmux new -s ops                # Create named session 'ops' (-d starts detached)
  tmux ls                        # List active sessions
  tmux has-session -t ops        # Exit 0 if 'ops' exists (handy in scripts)
  tmux attach -t ops             # Reattach to 'ops' (short: tmux a -t ops; -r read-only)
  tmux kill-session -t ops       # Terminate 'ops' and every program inside it
  tmux -L iso new -s test        # Separate server socket at /tmp/tmux-<uid>/iso
  ```
- **Session shortcuts:** `Ctrl+b d` (detach cleanly), `Ctrl+b $` (rename session), `Ctrl+b s` (interactive session/window tree picker).
- **Windows (tabs):** `Ctrl+b c` (new window), `Ctrl+b n` / `p` / `0–9` (next / prev / select), `Ctrl+b ,` (rename), `Ctrl+b &` (kill window with confirmation).
- **Panes (splits):**
  - `Ctrl+b "` (horizontal split: top/bottom) and `Ctrl+b %` (vertical split: left/right).
  - `Ctrl+b` + Arrow keys (move focus), `Ctrl+b` + hold `Ctrl+Arrow` (or `Alt+Arrow`) to resize.
  - `Ctrl+b z` (toggle zoom active pane full-screen), `Ctrl+b q` (flash pane numbers), `Ctrl+b Space` (cycle preset layouts: `even-horizontal`, `even-vertical`, `main-horizontal`, `main-vertical`, `tiled`), `Ctrl+b !` (promote pane into its own window), `Ctrl+b x` (close pane, or type `exit`).

### 4.3 Copy Mode, Buffers, Config, and Hazards

Because `tmux` manages its own virtual terminal screen, native terminal scrollback does not hold pane history. Enter **copy mode** with **`Ctrl+b [`** (a line counter `[0/412]` appears top-right):

| Action | Default `emacs` mode | `vi` mode (`set -g mode-keys vi`) |
| :--- | :--- | :--- |
| Scroll page up / down | `PgUp` / `PgDn` | `PgUp`/`PgDn` or `Ctrl+u`/`Ctrl+d` |
| Search upward / downward | `Ctrl+r` / `Ctrl+s` | `?error` / `/error` (`n`/`N` cycle) |
| Start selection | `Ctrl+Space` | `Space` |
| Copy selection into `tmux` buffer | `Alt+w` | `Enter` |
| Quit copy mode | `q` (or `Esc`) | `q` |

Paste the top buffer with `Ctrl+b ]`, inspect saved buffers with `tmux list-buffers`, or pick interactively with `Ctrl+b =`.

Optional personal `~/.tmux.conf` (never rely on it inside fresh exam VMs):

```text
set -g mouse on
set -g mode-keys vi
set -g history-limit 10000
```

**Hazard — `synchronize-panes`:** Running `Ctrl+b :setw synchronize-panes on` broadcasts every keystroke to every pane in that window at once. Great for running identical checks across four hosts; disastrous if forgotten when editing one host or typing `exit`. Turn it off immediately with `:setw synchronize-panes off`.

*(Fallback on older hosts lacking `tmux`: GNU `screen` offers basic detach/reattach with `screen -S ops`, detach `Ctrl+a d`, list `screen -ls`, reattach `screen -r ops`.)*

---

## 5. Structured Data Processing with `jq`

Modern Linux tools (`ip -j`, `lsblk -J`, `journalctl -o json`, `podman inspect`, `docker inspect`) emit JSON so scripts do not break when whitespace alignment or column counts shift. `jq` (version `1.8.1` on Ubuntu 26.04 LTS; `1.7.x` on Rocky/AlmaLinux 10) filters, reshapes, validates, and constructs JSON cleanly.

### 5.1 Under the Hood: Streams and Generators

Unlike traditional expression evaluators returning a single value, `jq` treats **every filter as a stream generator** connected by `|` (pipes). Given one input value, a filter may emit:

- **Zero values** (`empty`, or `select(false)`): drops that item cleanly from the pipeline.
- **One value** (`.name`, `length`): transforms the item one-to-one.
- **Multiple values** (`.[]`, `.a, .b`): fans out a stream passed sequentially to the next filter after `|`.

Thinking in streams explains why `.nodes[] | select(.state=="ready") | .name` emits plain lines directly, while wrapping the same expression in `[ ... ]` collects the whole stream back into a JSON array.

### 5.2 Core CLI Flags, Exit Codes, and Filter Grammar

| CLI flag | Purpose |
| :--- | :--- |
| `-r` (`--raw-output`) | Strip surrounding quotes from output strings (mandatory for shell variables and loops) |
| `--raw-output0` | Like `-r`, terminating each record with NUL `\0` for `xargs -0` *(jq 1.7+)* |
| `-c` (`--compact-output`) | Single-line compact JSON (NDJSON / logs) |
| `-n` (`--null-input`) | Run filter once without reading `stdin` (ideal for generating JSON) |
| `-s` (`--slurp`) | Read all incoming JSON objects (such as NDJSON lines) into one array |
| `-S` (`--sort-keys`) | Sort object keys alphabetically (reproducible diffs) |
| `-e` (`--exit-status`) | Exit `0` only if last output is neither `false` nor `null`; exit `1` for `false`/`null`; exit `4` if zero output |
| `-f file.jq` | Load filter program from a file (allows `#` comments) |
| `--arg name val` | Bind shell value `$val` safely as a **JSON string** variable `$name` |
| `--argjson name json` | Bind shell value `$json` safely as a **typed JSON value** (number, bool, array, object) |
| `--rawfile name file` | Bind raw file contents as string `$name` (`--slurpfile` loads array of JSON values) |

**Exact `jq` exit codes for scripting:**
- `0`: filter ran cleanly (with `-e`, final value was truthy — not `false`/`null`).
- `1`: with `-e`, final value was `false` or `null`.
- `2`: usage error or system I/O error.
- `3`: invalid `jq` filter syntax.
- `4`: with `-e`, filter produced no output at all (`empty`).
- `5`: malformed JSON input on `stdin`/file *(note: older `jq 1.6` returned `4` for invalid JSON input)*.

Essential filter building blocks:
- `.` (identity/pretty-print), `.a.b` (lookup), `.field?` (suppress type errors on missing/null), `(.arr // [])[]` (default missing array cleanly).
- `// "fallback"` (**alternative operator**): falls back only on `null`, `false`, or empty stream — it keeps `0`, `""`, and `[]`!
- `select(expr)` (`==`, `!=`, `<`, `>`, `and`, `or`, `not`), `map(expr)`, `{k: .v}`, `"\(.a) \(.b)"` string interpolation.
- `keys`, `length`, `has("key")`, `del(.secret)`, `sort_by(.field)`, `group_by(.role)`, `unique`, `add`, and formatters `@tsv`, `@csv`, `@sh`, `@uri`, `@base64`.

### 5.3 Safe Shell Parameterization and Atomic Updates

Never interpolate `"$shell_var"` inside a `jq` filter string — quotes, backslashes, or spaces break syntax or inject filters. Pass values via `--arg` / `--argjson`:

```bash
target_role="database"
min_ports=1

# Safe parameterized query using --arg (string) and --argjson (integer)
jq -r --arg role "$target_role" --argjson min "$min_ports" \
  '.nodes[] | select(.role == $role and (.ports | length) >= $min) | [.name, (.ip // "none")] | @tsv' \
  cluster.json

# Boolean gate in shell scripts using -e
if jq -e --arg role "proxy" 'any(.nodes[]; .role == $role and .state == "ready")' cluster.json >/dev/null; then
    echo "PROXY_READY"
fi

# Atomic in-place JSON update (never redirect straight back onto the input file!)
tmp=$(mktemp)
jq '.enabled = false' config.json > "$tmp" && mv "$tmp" config.json
```

### 5.4 Live Linux Administration Examples

```bash
# Interface name, link state, and all assigned IP addresses (surviving interfaces with zero IPs)
ip -j addr show | jq -r '.[] | "\(.ifname) \(.operstate) \([.addr_info[]?.local] | join(","))"'

# Whole block disks only (ignoring partitions and loop devices)
lsblk -J -o NAME,SIZE,TYPE | jq -r '.blockdevices[] | select(.type=="disk") | "\(.name) \(.size)"'

# Last 10 journal entries (sudo ensures kernel entries lacking _COMM are visible on Rocky 10 minimal)
sudo journalctl -n 10 -o json | jq -r '"\(._COMM // "kernel"): \(.MESSAGE)"'

# Validate JSON syntax without printing output (exit 0 = valid, 5 = malformed in jq 1.7+/1.8)
jq empty /etc/docker/daemon.json

# Generate JSON cleanly from scratch with -n (no input file required)
jq -n --arg host "web-01" --argjson port 443 '{host: $host, port: $port, tls: true}'
```

*(If `jq` is absent on a stripped rescue container, `python3 -m json.tool file.json` pretty-prints and validates JSON syntax.)*

---

## 6. How the LFCS Exam Environment Behaves

Knowing the physical constraints of the exam prevents unnecessary friction before Task 1:

- **Format & logistics:** 17–20 hands-on tasks performed on live Linux VMs over 120 minutes (~6 minutes per task on average). Passing score is 67%. Certification remains valid for 24 months; registration grants 12 months to schedule, two exam attempts, and access to two 36-hour `killer.sh` simulator sessions. *(Both `killer.sh` sessions contain the same 20 scenarios and can be reset, so taking one well ahead of exam day and saving the second for final pacing practice works well.)*
- **Remote desktop copy/paste quirk:** The exam runs inside a remote XFCE desktop within the PSI Secure Browser. Inside the XFCE terminal, copy and paste use **`Ctrl+Shift+C`** and **`Ctrl+Shift+V`** (plain `Ctrl+C` sends `SIGINT`). Outside the terminal window, normal `Ctrl+C`/`Ctrl+V` apply.
- **Strictly offline references:** External web searches and personal notes are forbidden. Only locally installed `man`, GNU `info`, shell `help`, `--help`, `/usr/share/doc/`, and existing `/etc/` configs are permitted.
- **Persistence matters:** Grading checks machine state, including after simulated or real reboots. Before leaving any task, verify both live runtime behavior and reboot survival (`systemctl is-enabled`, `findmnt --verify`, saved firewall rules, `sshd -t`/`-T`, exact paths and ownership).
- **Timeboxing:** Solve cleanly, run an independent check, and move on. If a single task stalls past 6–8 minutes, jot down its number and skip it so easy high-value tasks never go untouched at the end.

---

## 7. Common Pitfalls

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `rm: invalid option` on `-test` | Shell passes `-test` as a flag | Run `rm -- -test` or `rm ./-test` |
| `cat` on a binary breaks terminal output | Control bytes altered TTY flags / alternate charset | Run `reset` or `stty sane` |
| `vim` ignores typing or deletes text | Still in Normal mode | Press `Esc` twice, then `i` |
| Pasted block staircases diagonally in `vim` | Raw console lacks bracketed paste with auto-indent on | Undo (`u`), `:set paste`, paste, `:set nopaste` |
| `/bin/bash^M: bad interpreter` | Windows CRLF (`\r\n`) endings | In `vim`: `:set ff=unix` then `:w` |
| `vim` prints `E325: ATTENTION` swap warning | Crash or file already open elsewhere | Check `ps aux \| grep vim`, recover (`R` / `vim -r`), diff, then remove stale `.swp` |
| `vim` prints `'readonly' option is set` | Opened `/etc/` file without `sudo` | `:w !sudo tee % >/dev/null`, then `L` and `:q!` |
| `Ctrl+C` inside `tmux` kills running command | Forgot copy mode (`Ctrl+C` sends `SIGINT`) | Enter copy mode with `Ctrl+b [` first |
| `tmux attach` fails after `/tmp` cleanup | Socket deleted while server still runs | Recreate socket with `pkill -USR1 tmux` |
| `jq` throws `Cannot iterate over null` | Missing or `null` nested field | Append `?` (`.addr_info[]?.local`) or default (`(.arr // [])[]`) |
| `jq` wraps paths/names in `"..."` | Default JSON string output | Pass `-r` (`--raw-output`) |
| `jq` filter exits `0` when field is `false`/`null` | Default `jq` exits `0` whenever JSON parses | Add `-e` (`--exit-status`) for shell `if` checks |
| `jq '.k = "v" ' f.json > f.json` empties `f.json` | Shell truncates `f.json` before `jq` reads it | Write to `mktemp`, then `mv "$tmp" f.json` |

---

## 8. Worked End-to-End Scenario

**Situation:** Over an unstable SSH link, you need to repair `/tmp/demo_app/settings.conf` (switching legacy `/var/www` paths to `/srv/www` and disabling four consecutive `trace_` directives using a Vim macro), strip CRLF endings from `/tmp/demo_app/launch.sh`, verify safely that a specific service role `"ingress"` exists in `/tmp/demo_app/nodes.json` without shell-interpolating variables, and flip `"maintenance": false` atomically — keeping the work protected against a dropped SSH connection.

1. Start an isolated named `tmux` session on its own socket so it stays separate from other tasks:
   ```bash
   tmux -L staging new -s fix-app
   tmux -L staging display -p '#{socket_path}'
   # /tmp/tmux-1000/staging
   ```
2. Split vertically (`Ctrl+b %`). In the right pane, validate JSON, gate on role `"ingress"` safely via `--arg` and `-e`, and update atomically via `mktemp`:
   ```bash
   jq empty /tmp/demo_app/nodes.json
   if jq -e --arg role "ingress" 'any(.nodes[]; .role == $role and .status == "active")' /tmp/demo_app/nodes.json >/dev/null; then
       tmp=$(mktemp)
       jq '.maintenance = false' /tmp/demo_app/nodes.json > "$tmp" && mv "$tmp" /tmp/demo_app/nodes.json
       echo "UPDATED_OK"
   fi
   ```
3. Move to the left pane (`Ctrl+b` + `Left Arrow`). Open both files as buffers in one Vim session:
   ```bash
   vim /tmp/demo_app/launch.sh /tmp/demo_app/settings.conf
   ```
   On buffer 1 (`launch.sh`), inspect hidden characters (`:set list`), fix CRLF, and advance to buffer 2:
   ```vim
   :set ff=unix
   :w
   :bn
   ```
   On buffer 2 (`settings.conf`), switch paths cleanly, move to the first `trace_` line, record macro `a` to comment it and step down, then replay it three times:
   ```vim
   :%s|/var/www|/srv/www|g
   /trace_
   qa0i# <Esc>j
   q
   3@a
   :wq
   ```
4. Detach cleanly (`Ctrl+b d`), confirm the isolated server stays alive (`tmux -L staging ls`), reattach if needed (`tmux -L staging attach -t fix-app`), confirm zero leftover `.swp` files (`ls -la /tmp/demo_app`), verify `file /tmp/demo_app/launch.sh` reports Unix line endings, and shut down the isolated server cleanly (`tmux -L staging kill-session -t fix-app`).

---

## 9. Offline Manual References

- `man 1 vim`, `man 1 nano`, `man 1 tmux`, `man 1 jq`
- `man 1 stty`, `man 5 terminfo`, `man 7 ascii`
- `man 2 unlink`, `man 2 rename`, `man 2 waitpid`, `man 3 errno`