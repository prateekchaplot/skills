---
name: clean-git-history
description: Wipe the default branch's history into one fresh root commit and force-push it to origin. Not for removing one file or secret while keeping history — use git filter-repo/BFG.
compatibility: Requires Git 2.23+ (git switch --orphan, git restore).
disable-model-invocation: true
---

Rewrites the checked-out repo into a single new root commit, force-pushed to `origin`. Destructive; irreversible on the remote. Resets **only** the default branch: old commits stay reachable from other branches, tags, forks, and every clone until those are removed too; local objects survive until gc. Removing one file or secret while keeping history → `git filter-repo`/BFG; stop here.

## 1. Preflight (read-only)

```sh
git status --short --branch
git remote -v
git branch -a -v
git log --oneline -5
git rev-parse HEAD
```

Checks — stop on any failure:

- **Clean tree**: `git status --short` empty. `git switch --orphan` refuses dirty tracked files, and keep-files mode restores only committed content — uncommitted work would be lost. User commits/stashes/discards first.
- **Remote**: `git remote` includes `origin`; else stop, ask for the name, substitute it below.
- **HEAD = branch being replaced**: if HEAD is not the default branch (detected in §2), confirm which content to keep and which branch name to replace. Backup and keep-files restore both use HEAD.
- **Backup ref**: `git branch backup/pre-wipe HEAD`; tell the user its name; if taken, pick another and record it. Optionally mirror: `git push origin backup/pre-wipe`. Record the old HEAD SHA (`git rev-parse HEAD`) — the recovery anchor.

## 2. Detect default branch

Never assume `main`. First command that answers wins → `<default>`:

```sh
git symbolic-ref --short refs/remotes/origin/HEAD  # errors "not a symbolic ref" when origin/HEAD unset (empty clones, some CI)
git ls-remote --symref origin HEAD                 # prints ref: refs/heads/<name> HEAD
git remote show origin                             # prints HEAD branch: <name>
```

All fail or disagree → ask the user. Missing local `refs/heads/<default>` is fine; §7 tolerates it.

## 3. Confirm before destroying

Show and get an explicit yes:

- default branch `<default>`; tracked-file count (`git ls-files | wc -l`; PowerShell: `(git ls-files).Count`)
- backup ref name
- mode: **clean slate** (delete all tracked files, commit a new README) or **keep files** (re-commit current files as fresh root)
- force-push rewrites `<default>` on `origin` permanently; other branches, tags, clones keep the old history

## 4. Orphan branch

```sh
git switch --orphan "fresh-<default>"
```

Verify `git status --short --branch`: `## No commits yet on fresh-<default>`, empty index. Tracked files now exist only in `backup/pre-wipe` — keep that ref until commit + push succeed. Untracked/ignored files stay on disk.

## 5. Rebuild the tree

**Keep files** — restore first:

```sh
git restore --source=backup/pre-wipe --worktree --staged -- .
```

Repopulates + stages every tracked file; verify `git status --short`. The orphan tree is empty: `git add -A` alone commits nothing, and the files are already gone from disk.

**Clean slate** — leave tree empty; write a minimal `README.md` (`# <project>` + one line); add a fresh `.gitignore` if the project needs one — with the old one gone, previously ignored files (`.env`, `output/`) are no longer ignored. README-only request → skip `.gitignore`.

## 6. Commit the new root

Keep files:

```sh
git add -A
git commit -m "chore: reinitialize repository"
```

Clean slate:

```sh
git add README.md        # + .gitignore if written
git commit -m "docs: add readme"
```

Verify no parent before touching the old branch:

```sh
git rev-list --count HEAD   # must be 1
git cat-file -p HEAD        # no "parent" line
```

## 7. Replace the default branch

If local `<default>` exists (`git show-ref --verify --quiet "refs/heads/<default>"`):

```sh
git branch -D "<default>"
git branch -m "<default>"
```

Delete first, rename second — the rename collides while `<default>` exists. Missing local `<default>` (remote-only, or different local name) is fine; the rename still works.

## 8. Force-push and verify

```sh
git push --force origin "<default>"
git branch --set-upstream-to=origin/<default> "<default>"
git ls-remote origin "refs/heads/<default>"   # SHA must equal git rev-parse HEAD
```

`--force`, not `--force-with-lease`: the lease check fails by design after a history rewrite, and a concurrent teammate push would block the wipe. Rejected → usually branch protection; user allows force pushes temporarily (or pushes another branch), then retry. The new commit is local and safe.

## 9. Report

- new root SHA + subject; backup ref + old HEAD SHA
- undo: `git switch -C <default> backup/pre-wipe`, then `git push --force origin <default>`
- only `<default>` was reset; other branches, tags, forks, clones keep the old history — remove/reset separately for a full purge
- local purge of sensitive data: `git reflog expire --expire=now --all && git gc --prune=now` (irreversible)

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `Your local changes ... would be overwritten` | dirty tree | stop; commit, stash, or discard first |
| `branch '<default>' not found` | default exists only on remote | ignore; continue to rename |
| `a branch named 'fresh-<default>' already exists` | stale orphan from failed attempt | delete it, switch again |
| `src refspec ... does not match any` | commit or rename not done | steps 6–7 |
| `[...] rejected` on push | branch protection | allow force push, retry |
| keep-files commit empty | skipped `git restore` | restore from `backup/pre-wipe` |