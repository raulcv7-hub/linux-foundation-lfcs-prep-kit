# Git Version Control for System Administration

## 1. Snapshots, Object Store Internals, and the Four Areas

Tracking server configurations with manual copies (`nginx.conf.bak`, `nginx.conf.2026-12-10`, `nginx.conf.final2`) breaks down the moment two administrators edit the same host or you need to undo one bad change from three weeks ago. Git solves this by storing immutable directory-tree snapshots inside `.git/objects/`, keyed by cryptographic content hashes (40-hex-character SHA-1 by default; optional 64-char SHA-256 via `git init --object-format=sha256`).

Git is fundamentally a **content-addressed filesystem** built from four object types inside `.git/objects/`:

- **`blob`:** raw file bytes (stores neither filename nor permissions).
- **`tree`:** directory listing mapping names, POSIX modes (`100644`, `100755`, `120000` symlink), and pointers to `blob` or child `tree` hashes.
- **`commit`:** pointer to one root `tree`, zero or more parent commit hashes, author/committer timestamps, and message.
- **`tag`:** annotated named object holding tagger metadata, message, target hash, and optional cryptographic signature.

Unchanged files across commits are never duplicated — the new `tree` points directly to the existing `blob` hash. Inspect any object with `git cat-file -t <hash>` (type), `git cat-file -s <hash>` (uncompressed size), and `git cat-file -p <hash>` (pretty-printed content).

### 1.1 Under the Hood: Loose Objects, Packfiles, and the `.git/index` Stat Cache

- **Why `sha1sum file` differs from `git hash-object file`:** before hashing, Git prepends a literal header `"<type> <byte_size>\0"` (for example `"blob 11\0hello\n"`), then compresses the header + payload with `zlib` and writes it to `.git/objects/<first_2_hex>/<remaining_38_hex>`.
- **Packfiles (`.git/objects/pack/*.pack` + `*.idx`):** keeping thousands of loose files wastes inodes and duplicates near-identical config revisions. Periodically (`git gc`, or during network transfers), Git bundles objects into binary **packfiles** storing **deltas** (byte differences against similar objects) alongside an index `.idx` for fast random lookup.
- **How `git status` stays instantaneous (`.git/index`):** the staging index is a compact binary file storing each staged file's path, mode, and object hash — plus a **POSIX `stat(2)` cache** (`mtime`, `ctime`, `ino`, `uid`, `gid`, `size`). When you run `git status`, Git skips opening and re-hashing any file whose `stat` metadata has not changed since it was staged.

### 1.2 The Four Operational Areas

```text
┌───────────────┐   git add    ┌──────────────────┐   git commit   ┌───────────────────┐
│ Working Tree  │ ───────────► │  Staging Index   │ ─────────────► │ Local Repository  │
│ (files on     │ ◄─────────── │  (.git/index)    │ ◄───────────── │ (.git/objects +   │
│  disk)        │ git restore  └──────────────────┘  git restore   │  refs/heads/*)    │
└───────────────┘                                     --staged     └─────────┬─────────┘
                                                                             │ ▲
                                                                git push     │ │ git fetch
                                                                             ▼ │
                                                                   ┌───────────────────┐
                                                                   │ Remote Repo +     │
                                                                   │ refs/remotes/*    │
                                                                   └───────────────────┘
```

1. **Working tree:** checked-out files edited directly on disk.
2. **Staging index (`.git/index`):** draft snapshot of the next commit.
3. **Local repository (`.git/`):** permanent commit DAG, local branches (`refs/heads/*`), tags (`refs/tags/*`), and `HEAD`.
4. **Remote-tracking refs (`refs/remotes/origin/*`):** local read-only cache of remote branch tips updated by `git fetch`, `git pull`, or `git push`.

### 1.3 `HEAD` and Detached `HEAD`

`.git/HEAD` normally holds a symbolic reference: `ref: refs/heads/main`. Each commit creates a new commit object whose parent is the previous tip and advances the branch file forward.

Checking out a raw SHA or tag (`git switch --detach <sha>`) writes that raw hash directly into `.git/HEAD` (**detached `HEAD`**). Inspecting files there is safe, yet new commits created while detached belong to **no branch**. Switching back to `main` makes them unreachable from any branch name (still recoverable through `git reflog` until garbage-collected — default **30 days** for unreachable reflog entries, **90 days** for reachable ones, `gc.pruneExpire` 2 weeks). Rescue detached commits immediately with `git switch -c rescued-work`.

---

## 2. Configuration Hierarchy and the `safe.directory` Ownership Trap

Git merges three scopes from broadest to narrowest (later layers win):

1. `--system`: `/etc/gitconfig` (host-wide defaults).
2. `--global`: `~/.gitconfig` or `~/.config/git/config` (per-user settings).
3. `--local`: `.git/config` (per-repository overrides; default inside a repo).

Inspect active values and source files:

```bash
git config --list --show-origin
```

Essential identity and defaults:

```bash
git config --global user.name "Alice Admin"
git config --global user.email "alice@example.com"
git config --global init.defaultBranch main
git config --global core.editor vim
```

### 2.1 `safe.directory` Under `sudo`

Modern Git refuses to operate in any repository whose directory owner UID differs from the invoking process's `euid` (for example running `sudo git status` inside a user-owned repo), printing `fatal: detected dubious ownership in repository`. This defends against malicious `.git/config` hooks/core.pager commands executing as `root`.

Clean fixes:

- Run Git as the repository owner (`sudo -u alice git status`) — preferred.
- Explicitly trust that single path in the caller's config:
  ```bash
  sudo git config --global --add safe.directory /srv/configs
  ```

---

## 3. Initializing, Staging, Committing, `.gitignore`, and Cleaning

### 3.1 Creating and Cloning Repositories

```bash
git init -b main /srv/app                  # Working repo with branch 'main'
git init --bare -b main /srv/git/app.git   # Bare repo (no working tree): shared SSH push target
git clone ssh://git@192.168.56.12/srv/git/app.git ./local-app
```

### 3.2 Compact Status Codes (`git status -s`)

Left column compares **Index vs `HEAD`** (staged); right column compares **Working Tree vs Index** (unstaged):

- `M ` staged edit; ` M` unstaged edit; `MM` modified, staged, then edited again on disk.
- `A ` staged new file; `D ` staged deletion; `R ` renamed; `??` untracked file.

### 3.3 Staging, Committing, Amending, and Untracking

```bash
git add app.conf                  # Stage one file
git add .                         # Stage changes below current directory
git add -A                        # Stage entire working tree
git add -p app.conf               # Interactive hunk-by-hunk staging

git commit -m "Enable TLS 1.3"
git commit -am "Update timeout"   # Stages tracked edits only (TRAP: skips untracked '??'!)
git commit --amend --no-edit      # Replaces HEAD with staged changes (ONLY safe before pushing!)

git rm file.conf                  # Removes from disk AND index
git rm --cached secrets.env       # Stops tracking while KEEPING the file on disk
git mv old.conf new.conf          # Renames/moves and stages cleanly
```

*(Optional SSH signing: modern Git signs commits and tags using existing Ed25519 SSH keys instead of GPG — `git config --global gpg.format ssh`, `git config --global user.signingkey ~/.ssh/id_ed25519.pub`, then `git commit -S` and `git log --show-signature`.)*

### 3.4 `.gitignore`, `.git/info/exclude`, and `git clean`

- `.gitignore` is committed and shared across collaborators; `.git/info/exclude` keeps private host-local ignores out of `git status`. Patterns support `*.log`, `/build/` (anchored to repo root), and `!important.log` (negation).
- Listing an already-tracked file in `.gitignore` does **nothing** until untracked via `git rm --cached <file>`.
- Diagnose which exact rule ignored a file: `git check-ignore -v path/to/file`.
- Remove stray untracked files safely (**always dry-run with `-n` first!**):
  ```bash
  git clean -nd         # Preview untracked files and directories to remove
  git clean -fd         # Delete untracked files and directories (-x also deletes .gitignored files!)
  ```

---

## 4. Inspecting Diffs, History, Attribution, and `git bisect`

| Command | Left side | Right side |
| :--- | :--- | :--- |
| `git diff` | Staging index | Working tree (unstaged edits) |
| `git diff --staged` (`--cached`) | `HEAD` | Staging index (ready to commit) |
| `git diff HEAD` | `HEAD` | Working tree (all uncommitted edits) |
| `git diff main..feature` | Tip of `main` | Tip of `feature` |
| `git diff main...feature` | Common ancestor (`merge-base`) | Tip of `feature` (changes unique to `feature`) |

Modifiers: `--stat`, `--name-only`, `-w` (ignore whitespace drift).

History and attribution:

```bash
git log --oneline --graph --all --decorate -n 15
git log -p -n 3 nginx.conf                          # Patch history of one file
git log --author="Alice" --since="2026-01-01"
git log -S "PermitRootLogin" -p                     # Pickaxe: commits adding/removing exact string
git log --oneline --follow -- new_name.conf         # Trace across renames
git show a1b2c3d                                    # Single commit metadata + patch
git show HEAD~1:nginx.conf                          # Read file snapshot from prior commit
git blame -L 10,25 nginx.conf                       # Commit/author attribution per line
```

### 4.1 Finding Regressions Fast with `git bisect`

When a config or script worked 200 commits ago and breaks today, `git bisect` runs a binary search (`O(log2 N)` steps — at most 8 checks across 256 commits!):

```bash
git bisect start
git bisect bad HEAD            # Current commit is broken
git bisect good v1.0           # Known working tag or commit

# Automated test mode: script exits 0 (good), 1..124 or 126..127 (bad), 125 (skip/untestable)
git bisect run ./tests/check_config.sh

git bisect reset               # ALWAYS reset when finished to leave detached HEAD!
```

---

## 5. Branching, Merging, Conflicts, `cherry-pick`, Tags, and Rebase

A local branch is simply a 41-byte text file at `.git/refs/heads/<name>` storing a commit hash plus newline (`65` bytes under SHA-256).

```bash
git branch -a                    # Local and remote-tracking branches
git branch -m old new            # Rename branch
git branch -d feature            # Safe delete (blocks if unmerged)
git branch -D feature            # Force delete

git switch main                  # Switch branch (replaces ambiguous 'git checkout')
git switch -c hotfix             # Create and switch
git switch -                     # Previous branch
```

### 5.1 Fast-Forward vs. 3-Way Merge Internals

- **Fast-forward:** if the target branch gained no new commits since branching, Git simply moves the branch pointer forward (no merge commit). Pass `--no-ff` to record an explicit merge node.
- **3-way merge:** when both branches diverged, Git finds their lowest common ancestor (`git merge-base main feature`) and compares `base -> main` against `base -> feature` hunk by hunk. Edits touching the same lines (or adjacent lines) trigger a conflict and pause before committing.

### 5.2 Resolving Merge Conflicts

1. Identify conflicted files via `git status` (`both modified:`).
2. Inspect markers:
   ```text
   <<<<<<< HEAD
   port = 8080
   =======
   port = 9090
   >>>>>>> feature-port
   ```
   Lines between `<<<<<<<` and `=======` come from the active branch (`HEAD`); lines between `=======` and `>>>>>>>` come from the incoming branch.
3. Keep the intended result and delete all three marker lines. Confirm zero markers remain:
   ```bash
   grep -nE '^(<{7}|={7}|>{7})' <file>
   ```
4. Complete with `git add <file>` and `git commit` (abort anytime via `git merge --abort`).

### 5.3 `git cherry-pick`, Tags, and Rebase

- **`git cherry-pick <sha>`:** applies the patch of a single commit from another branch onto the current branch as a **new** commit (handy for backporting one urgent hotfix without merging an entire feature branch). Pass `-x` to append `(cherry picked from commit ...)` in the message; resolve conflicts with `git cherry-pick --continue` or cancel with `--abort`.
- **Tags:** lightweight (`git tag v1.0` = raw pointer) vs annotated (`git tag -a v1.0 -m "Release 1.0"` = full tag object). `git push` skips tags unless you run `git push origin v1.0` or `--tags`.
- **`git rebase main`:** replays local commits atop `main` for linear history. Never rebase commits already pushed to a shared branch, because changing commit SHAs breaks collaborators' branches.

---

## 6. Undoing Changes, Stashing, and `git reflog`

### 6.1 Modern `git restore`

| Goal | Modern command | Legacy equivalent |
| :--- | :--- | :--- |
| Discard unstaged working-tree edits *(destructive)* | `git restore file.conf` | `git checkout -- file.conf` |
| Unstage file keeping edits on disk | `git restore --staged file.conf` | `git reset HEAD file.conf` |
| Restore file from an earlier commit | `git restore --source=HEAD~2 file.conf` | `git checkout HEAD~2 -- file.conf` |

### 6.2 `git reset` vs. `git revert`

- **`git reset`** moves the active branch pointer backward (rewrites history — unpushed local commits only):
  - `--soft HEAD~1`: keeps staging index and working tree intact.
  - `--mixed HEAD~1` *(default)*: resets staging index, keeps edits on disk.
  - `--hard HEAD~1`: resets index and **overwrites tracked files** in working tree.
- **`git revert <commit>`** creates a **new** commit applying the inverse diff without rewriting history — mandatory when undoing pushed commits. Pass `-m 1` when reverting a merge commit (keeping mainline parent `1`).

### 6.3 `git stash` and `git reflog`

```bash
git stash push -u -m "WIP firewall"   # -u includes untracked files
git stash list
git stash show -p stash@{0}
git stash pop                         # Apply and drop top entry ('apply' keeps it)
git stash drop stash@{0}
```

`git reflog` records every local movement of `HEAD` (`switch`, commits, `reset --hard`, rebase). Even after `git reset --hard HEAD~3` or deleting an unmerged branch, find the prior SHA in `git reflog` and recover cleanly via `git switch -c recovered <sha>`.

---

## 7. Remotes, Divergent Pulls, and Transport Security

```bash
git remote -v
git remote add origin ssh://git@server.example.com/srv/git/configs.git
git remote set-url origin https://example.com/org/configs.git
git fetch -p origin                  # Downloads objects/refs & prunes deleted remotes (leaves files alone)
git push -u origin main              # Pushes and records upstream tracking branch
```

- **Divergent `git pull`:** when local and remote branches both advance, modern Git stops bare `git pull` (`Need to specify how to reconcile divergent branches`). Choose `--no-rebase` (merge), `--rebase` (replay), or `--ff-only` (refuse if divergent), or configure `git config --global pull.rebase false`.
- **Non-bare push refusal:** pushing directly into a checked-out branch on a non-bare remote fails (`refusing to update checked out branch`). Initialize shared SSH remotes with `git init --bare`.
- **Transport hygiene:** prefer Ed25519 SSH keys (`~/.ssh/id_ed25519`). For internal HTTPS remotes signed by a private CA, install the Root CA into the OS trust store (`update-ca-certificates` / `update-ca-trust`) instead of setting `http.sslverify false`.

### 7.1 Legacy Shifts and Common Failures

| Symptom / outdated habit | Cause | Fix |
| :--- | :--- | :--- |
| Overloading `git checkout` | Mixes branch switching and destructive file restores | Use `git switch` (branches) and `git restore` (files) |
| `sudo git status` fails (`dubious ownership`) | `euid 0` differs from repo owner UID | Run `sudo -u <owner> git status` or add `safe.directory` |
| `git commit -am` misses new files | `-a` skips untracked (`??`) files | Run `git add <file>` first |
| `.gitignore` ignores nothing on `secrets.env` | File is already tracked in `.git/index` | Run `git rm --cached secrets.env` and commit |
| Bare `git pull` aborts on divergent history | Explicit reconciliation strategy required | Pass `--no-rebase`, `--rebase`, or `--ff-only` |
| Detached `HEAD` commits vanish on switch | No branch ref pointed to them | Locate SHA in `git reflog` and run `git switch -c` |
| Service crashes reading `<<<<<<< HEAD` | Conflict markers committed untouched | Delete markers, validate config syntax, `git add`, `git commit` |
| `git bisect` left repo in detached `HEAD` | Forgot to exit bisect mode | Run `git bisect reset` |

---

## 8. Worked End-to-End Scenario

**Situation:** Inside `/srv/fw-repo` (owned by `ops`, backed by bare remote `/srv/git/fw-repo.git`), a teammate accidentally pushed `api.token` and a bad rule `allow_all.nft` onto `main`. Meanwhile, one single bugfix commit `c9a12b3` sits on `experimental`, and `sudo` triggers `dubious ownership`. Fix everything cleanly without rewriting pushed history.

```bash
# 1. Operate as repo owner rather than disabling ownership protection globally
sudo -u ops git -C /srv/fw-repo status -s

# 2. Untrack api.token without removing it locally, and ignore *.token
sudo -u ops bash -c '
  cd /srv/fw-repo
  git rm --cached api.token
  echo "*.token" >> .gitignore
  git add .gitignore
  git commit -m "Stop tracking api.token and ignore *.token"
'

# 3. Revert the pushed bad rule cleanly (safe for shared history)
bad_sha=$(sudo -u ops git -C /srv/fw-repo log -n 1 --format=%H -- allow_all.nft)
sudo -u ops git -C /srv/fw-repo revert --no-edit "$bad_sha"

# 4. Backport the single fix commit from 'experimental' without merging the whole branch
sudo -u ops git -C /srv/fw-repo cherry-pick -x c9a12b3

# 5. Tag and push branch + tag
sudo -u ops git -C /srv/fw-repo tag -a v1.4 -m "Remove allow_all rule, untrack token, backport fix"
sudo -u ops git -C /srv/fw-repo push origin main
sudo -u ops git -C /srv/fw-repo push origin v1.4

# 6. Verify clean state
sudo -u ops test -f /srv/fw-repo/api.token
sudo -u ops git -C /srv/fw-repo check-ignore -v api.token
sudo -u ops git -C /srv/fw-repo status --porcelain
```

---

## 9. Offline Manual References

- `man 1 git`, `man 1 git-cat-file`, `man 1 git-hash-object`, `man 1 git-gc`, `man 1 git-clean`
- `man 1 git-switch`, `man 1 git-restore`, `man 1 git-revert`, `man 1 git-cherry-pick`, `man 1 git-bisect`
- `man 1 git-reflog`, `man 5 gitignore`, `man 7 gitrevisions`