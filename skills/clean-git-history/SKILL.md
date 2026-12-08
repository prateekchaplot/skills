---
name: clean-git-history
description: Wipe a repository's commit history and restart it as a single fresh root commit, then force-push the new history to the remote. Use when the user wants to reset git history, start from a clean slate, nuke or erase all commits, reinitialize a repository, make a one-commit repo, or force-push a fresh history over the old one. Do not use to remove one file or a secret while keeping history — that is a git filter-repo/BFG job.
compatibility: Requires Git 2.23+ (git switch --orphan, git restore), a clean working tree, and a remote named origin.
disable-model-invocation: true
---

## What this does

Rewrites the checked-out repository into a single new root commit and force-pushes it to `origin`. It is destructive and irreversible on the remote.

It resets **only** the default branch. Old commits stay reachable from other branches, tags, forks, and every other clone until those are removed too. It also does not delete local objects until garbage collection. If the user wants to remove a specific file or secret while keeping the rest of history, stop — use `git filter-repo` or BFG instead.

## 1. Preflight (read-only)

Run and show:

```sh
git status --short --branch
git remote -v
git branch -a -v
git log --oneline -5
git rev-parse HEAD
```

Then check, and stop if a check fails:

- **Clean working tree.** `git status --short` must be empty. `git switch --orphan` refuses to run over modified tracked files, and *keep files* mode can restore only committed content — uncommitted work would be lost. Ask the user to commit, stash, or discard; do not proceed until clean.
- **Remote exists.** `git remote` must include `origin`. If it does not, stop and ask for the remote name; substitute it for `origin` below.
- **HEAD is the branch being replaced.** If the current branch is not the default branch (detected next), confirm with the user which branch's content to keep and which branch name to replace. The backup and keep-files restore both use HEAD.
- **Backup ref.** Create a delete-proof recovery ref and tell the user its name:

  ```sh
  git branch backup/pre-wipe HEAD
  ```

  If `backup/pre-wipe` already exists, pick another name and record it. Optionally mirror it to the remote with `git push origin backup/pre-wipe`.

Record the old HEAD SHA (`git rev-parse HEAD`) and state that it is the recovery anchor.

## 2. Detect the default branch

Never assume `main`. Try these in order and stop at the first that answers:

```sh
git symbolic-ref --short refs/remotes/origin/HEAD
git ls-remote --symref origin HEAD
git remote show origin
```

The first command fails with `ref ... is not a symbolic ref` when `origin/HEAD` is unset (empty-repo clones, some CI checkouts); the second prints `ref: refs/heads/main	HEAD`; the third prints `HEAD branch: main`. Parse out the branch name and record it as `<default>`. If all three fail or disagree, ask the user. A missing local `refs/heads/<default>` is fine — the swap step tolerates it.

## 3. Confirm before destroying

Show the user:

- Default branch: `<default>`
- Number of tracked files affected: `(git ls-files).Count` (POSIX: `git ls-files | wc -l`)
- Backup ref name
- Mode: **clean slate** (delete all tracked files, commit a new README) or **keep files** (re-commit current files into a fresh root commit)
- That force-pushing rewrites `<default>` on `origin` permanently, while other branches, tags, and clones still contain the old history

Ask for an explicit yes. Proceed only on confirmation.

## 4. Start the orphan branch

```sh
git switch --orphan "fresh-<default>"
```

Verify with `git status --short --branch`: expect `## No commits yet on fresh-<default>` and an empty index.

`git switch --orphan` deletes tracked files from the working tree and empties the index. Untracked and ignored files stay on disk. **From this point the only copy of tracked files is the `backup/pre-wipe` ref** — do not delete it until the new commit and push succeed.

## 5. Rebuild the tree

**Keep files** — restore the committed tree from the backup before anything else:

```sh
git restore --source=backup/pre-wipe --worktree --staged -- .
```

This repopulates and stages every tracked file. Confirm with `git status --short`. Do not skip this: the orphan tree is empty, so `git add -A` would commit nothing and the files are already gone from disk.

**Clean slate** — leave the tree empty. Write a minimal `README.md` (`# <project>` plus one line). Also write a fresh `.gitignore` if the project needs one: previously ignored files (`.env`, `output/`) are no longer ignored once the old `.gitignore` is deleted. Honour a request for a README-only commit by skipping the `.gitignore`.

## 6. Commit the new root

- Keep files:

  ```sh
  git add -A
  git commit -m "chore: reinitialize repository"
  ```

- Clean slate:

  ```sh
  git add README.md        # add .gitignore too if you wrote one
  git commit -m "docs: add readme"
  ```

Verify the commit has no parent before touching the old branch:

```sh
git rev-list --count HEAD          # must be 1
git cat-file -p HEAD               # must not contain a "parent" line
```

## 7. Replace the default branch

Check whether a local `<default>` exists (`git show-ref --verify --quiet "refs/heads/<default>"`), and if it does:

```sh
git branch -D "<default>"
```

Then rename the orphan branch:

```sh
git branch -m "<default>"
```

Delete first, rename second — the rename collides while `<default>` still exists. Tolerating a missing local `<default>` is required: it may exist only as `origin/<default>` or under a different local name.

## 8. Force-push and verify

```sh
git push --force origin "<default>"
git branch --set-upstream-to=origin/<default> "<default>"
git ls-remote origin "refs/heads/<default>"
```

The `git ls-remote` SHA must equal `git rev-parse HEAD`. Use `--force`, not `--force-with-lease`: the lease check fails by design once local history has been rewritten, and it would also let a concurrent teammate push block the wipe.

If the push is rejected, branch protection on `<default>` is the usual cause. Tell the user to allow force pushes temporarily (or push to a different branch), then retry. The new commit is local and safe; nothing is lost.

## 9. Report

Summarize:

- New root commit SHA and subject.
- Backup ref `backup/pre-wipe` and old HEAD SHA.
- How to undo: `git switch -C <default> backup/pre-wipe`, then `git push --force origin <default>`.
- That only `<default>` was reset. Other branches, tags, forks, and existing clones still contain the old history; remove or reset them separately for a full purge.
- If the goal was to purge sensitive data locally: `git reflog expire --expire=now --all && git gc --prune=now` (irreversible).

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `Your local changes ... would be overwritten` | dirty working tree | stop; commit, stash, or discard first |
| `branch '<default>' not found` | default exists only on remote | ignore this error; continue to rename |
| `a branch named 'fresh-<default>' already exists` | stale orphan from a failed attempt | delete it, then switch again |
| `src refspec ... does not match any` | commit or rename not done | go back to steps 6–7 |
| `[...] rejected` on push | branch protection | allow force push, then retry |
| keep-files commit is empty | skipped the `git restore` | restore from `backup/pre-wipe` |
