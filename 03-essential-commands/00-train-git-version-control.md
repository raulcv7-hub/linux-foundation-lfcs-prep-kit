# Lab: Git Version Control for System Administration

Work entirely inside `/tmp/lab03_git` using local repositories and a local bare remote (no internet or external account needed).

---

## Setup Fixture

```bash
rm -rf /tmp/lab03_git
mkdir -p /tmp/lab03_git/{remotes,work}
cd /tmp/lab03_git
```

---

## Part 1 — Objects, `hash-object`, Packfiles, and Detached `HEAD` Recovery

1. Initialize `/tmp/lab03_git/work/etc-sim` with default branch `main`. Configure repository-local `--local` `user.name` and `user.email`, confirming global config stayed untouched (`git config --list --show-origin`).
2. Create `nginx.conf` (`listen 80;`), stage, and commit (`Initial nginx config`). Inspect `.git/HEAD` directly with `cat`.
3. Walk the internal object chain from `HEAD` via `git cat-file -t`, `-s`, and `-p`: `commit` -> root `tree` -> `blob` holding `nginx.conf`.
4. **Verify Git's blob header hashing:** compare `sha1sum nginx.conf` against `git hash-object nginx.conf` (different!), then reproduce Git's exact hash using `printf 'blob %d\0' "$(wc -c < nginx.conf)" | cat - nginx.conf | sha1sum`.
5. Run `git gc` and inspect `.git/objects/pack/` to confirm loose objects compacted into a `.pack` + `.idx` pair.
6. Edit `nginx.conf` to `listen 8080;` and commit. Detach `HEAD` onto the first commit (`git switch --detach HEAD~1`), verify `.git/HEAD` holds a raw 40-char SHA, commit `orphan.txt` (`Detached experiment`), and switch back to `main`.
7. Confirm `orphan.txt` vanished from the working tree. Recover it via `git reflog` onto new branch `rescued-exp`, switch to it verifying `orphan.txt` returned, then switch back to `main`.

---

## Part 2 — Configuration Hierarchy and `safe.directory`

1. Set `--local` `core.editor` to `vim` inside `etc-sim` and confirm precedence with `git config --show-origin core.editor`.
2. Run `sudo git -C /tmp/lab03_git/work/etc-sim status` (owned by normal user) confirming `dubious ownership` refusal.
3. Confirm `sudo -u "$USER" git -C /tmp/lab03_git/work/etc-sim status` passes cleanly.
4. Temporarily register `/tmp/lab03_git/work/etc-sim` in `root`'s global `safe.directory`, verify `sudo git status` succeeds, then immediately unset it from `root`'s config.

---

## Part 3 — Staging, Committing, Untracking, `.gitignore`, and `git clean`

1. Edit `nginx.conf`, stage it, edit it again without re-staging, and create untracked `notes.tmp`. Verify `MM` and `??` in `git status -s`.
2. Edit top and bottom of a multi-line file, stage strictly one hunk via `git add -p`, inspect `git diff` vs `git diff --staged`, then commit or restore cleanly.
3. Create untracked `firewall.rules`, edit a tracked file, run `git commit -am "Mixed"`, verify `firewall.rules` stayed untracked (`??`), stage it, and fold into the previous local commit with `git commit --amend --no-edit`.
4. Commit dummy `secrets.env` (`DB_PASS=demo`), add `secrets.env`, `*.log`, `/build/`, and `!important.log` to `.gitignore`, and commit `.gitignore`. Create `app.log`, `important.log`, and `build/out.bin`, testing rules via `git check-ignore -v`.
5. Modify `secrets.env`, verify `git status` still tracks it despite `.gitignore`, untrack via `git rm --cached`, commit, verify `secrets.env` remained on disk and `git check-ignore -v secrets.env` now matches.
6. Rename a tracked file with `git mv`, add `*.local_only` to `.git/info/exclude`, create `scratch.tmp` and `private.local_only`, preview **`git clean -ndx`** (confirm both appear), run **`git clean -fd`** (confirm only `scratch.tmp` removed while `private.local_only` survived!).

---

## Part 4 — Diffs, History Search, Attribution, and `git bisect`

1. Put `nginx.conf` in a state where `HEAD`, index, and working tree hold three distinct lines. Compare `git diff`, `git diff --staged`, `git diff HEAD`, `--stat`, `--name-only`, and `-w`.
2. Add commits introducing `"PermitRootLogin yes"` in `sshd_sim.conf`, later removing it, and renaming `sshd_sim.conf` -> `sshd_main.conf`.
3. Run:
   - `git log --oneline --graph --all --decorate`
   - Pickaxe `git log -S "PermitRootLogin yes" -p`
   - Rename history `git log --oneline --follow -- sshd_main.conf`
4. Read `nginx.conf` from two commits ago (`git show HEAD~2:nginx.conf`) and run `git blame` on a line range.
5. **Automated regression hunt with `git bisect run`:** create a fresh branch `bisect-demo`, commit `val.txt` containing `OK` across 8 commits, injecting `BROKEN` specifically on commit #4 (keeping #5–#8 inheriting `BROKEN`). Run:
   ```bash
   git bisect start
   git bisect bad HEAD
   git bisect good HEAD~7
   git bisect run grep -qx "OK" val.txt
   ```
   Verify `git bisect` pinpoints commit #4 automatically, then exit cleanly with `git bisect reset` and switch back to `main`.

---

## Part 5 — Branching, Conflicts, `cherry-pick`, Tags, and Rebase

1. Check `.git/refs/heads/main` byte count (`wc -c`, expect `41` for SHA-1).
2. Branch `feature-tls` (`git switch -c`), commit `tls.conf`, return with `git switch -`, confirm `git branch -d feature-tls` refuses before merging, merge with `--no-ff`, and check `git log --oneline --graph`.
3. Trigger a real merge conflict on line 1 of `nginx.conf` (`port = 8080` on `main` vs `port = 9090` on `feature-port`). Run `git merge feature-port`, test `git merge --abort`, re-merge, resolve to `port = 8443` deleting all markers, confirm `grep -nE '^(<{7}|={7}|>{7})' nginx.conf` returns empty, stage, and commit.
4. **`git cherry-pick`:** create branch `exp-work` committing `unrelated.txt` then a second commit `hotfix_only.txt` (`FIX=1`). Switch back to `main` and run `git cherry-pick -x <hotfix_sha>`: confirm `hotfix_only.txt` landed on `main` while `unrelated.txt` did **not**!
5. Create lightweight tag `v1.0-light` and annotated tag `v1.0` (`-a -m`), comparing `git show` on both.
6. Create unpushed branch `feature-rebase` from `HEAD~1` committing `rebase_demo.txt`, commit `main_demo.txt` on `main`, rebase `feature-rebase` onto `main`, and verify linear history.

---

## Part 6 — `restore`, `reset`, `revert`, `stash`, and `reflog`

1. Stage an edit to `nginx.conf`, edit again, unstage keeping disk edits (`git restore --staged`), discard working-tree edits (`git restore`), restore from `HEAD~2` (`git restore --source=HEAD~2`), and restore back to `HEAD`.
2. On branch `undo-lab`, commit `c1.txt`, `c2.txt`, and `c3.txt`:
   - `git reset --soft HEAD~1` (verify `c3.txt` stays staged), re-commit.
   - `git reset --mixed HEAD~1` (verify `c3.txt` stays unstaged on disk), re-stage and re-commit.
   - `git reset --hard HEAD~2` (verify `c2.txt`/`c3.txt` vanished), recover with `git reflog`.
   - Undo `c3.txt` safely with `git revert HEAD` (history moves forward).
   - Revert a merge commit using `git revert -m 1 <merge-sha>`.
3. Edit `nginx.conf` and add untracked `wip.txt`. Run `git stash push -u -m "WIP"`, check `git stash show -p`, test `git stash apply` (remains on stack), discard edits, then `git stash pop` (stack cleared).

---

## Part 7 — Bare Remotes, Divergent Pulls, and Push Rejection

1. Create bare remote `/tmp/lab03_git/remotes/configs.git` (`git init --bare -b main`).
2. Add `origin` in `etc-sim`, run `git push -u origin main`, verify tag `v1.0` was omitted, push `v1.0` explicitly (`git ls-remote --tags origin`).
3. Clone into `/tmp/lab03_git/work/clone-b`.
4. Commit and push `alpha.txt` from `etc-sim`; commit `beta.txt` in `clone-b` without pulling first. Run `git fetch -p` in `clone-b`, test bare `git pull` (observing divergent refusal if `pull.rebase` unset), reconcile with `git pull --no-rebase`, and push.
5. Attempt pushing from `etc-sim` directly into non-bare `clone-b`'s checked-out branch `main` and observe `refusing to update checked out branch`.

---

## Part 8 — Config-Tracking Integration Drill

Create `/tmp/lab03_git/sysconf` backed by bare remote `/tmp/lab03_git/remotes/sysconf.git`. Add `.gitignore` (`*.env`, `*.bak`), commit `sshd_config` and `firewall.rules` on `main`, branch `hardening`, trigger and resolve a `Port` conflict merging back to `main`, create annotated tag `prod-v1`, push `main` and tags, and verify empty `git status --porcelain` plus `prod-v1` in `git ls-remote --tags origin`.

---

## Cleanup Checklist

```bash
sudo git config --global --unset-all safe.directory /tmp/lab03_git/work/etc-sim 2>/dev/null || true
rm -rf /tmp/lab03_git
```