---
name: clean-git-history
description: Wipe a repo's history and start fresh with a single commit on a new orphan branch matching the repo's default branch, then force-push to the remote. Use when the user wants to reset git history, start a clean slate, delete all commits, or reinitialize history.
compatibility: Requires Git 2.23+ (for git switch --orphan) and a remote named origin.
---

## Workflow

Destructive, history-rewriting operation. Follow every step in order; never skip step 2.

### 1. Inspect and record state

Run these read-only commands and show the results:

```sh
git status --short --branch
git branch -a -v
git remote -v
git log --oneline -5
```

Record the current HEAD SHA explicitly and tell the user it is their recovery anchor.

Detect the default branch name — never assume `main`:

```sh
git symbolic-ref --short refs/remotes/origin/HEAD
```

The output looks like `origin/main`; strip the `origin/` prefix. If the ref is missing or ambiguous, ask the user which branch is the default and use their answer. Record the name as `<default>` and use it in steps 5 and 7.

### 2. Confirm before destroying

Ask two questions:

1. **New history content**
   - *Clean slate*: wipe all tracked files and commit only a new README.
   - *Keep files*: fresh history that re-commits the current project files.
2. **Force push**: confirm the user accepts that force-pushing overwrites remote history permanently.

### 3. Create the orphan branch

```sh
git switch --orphan fresh-main
```

On recent git versions this automatically empties the index and removes tracked files from the working tree. Verify with `git status --short --branch` (expect `## No commits yet on fresh-main`).

### 4. Wipe the working tree if needed

Only if step 3 left files staged:

```sh
git rm -rf .
```

If this fails with `fatal: pathspec '.' did not match any files`, that is expected on newer git — the tree is already empty. Continue.

Untracked and ignored files (`.venv/`, `output/`, `.config.json`, ...) always survive; only tracked files are removed.

### 5. Replace the default branch

```sh
git branch -D <default>
git branch -m <default>
```

Substitute the `<default>` name detected in step 1 (for example `main` or `master`). Delete first — the rename collides while the branch still exists.

### 6. Create the first commit

- *Clean slate*: write a minimal `README.md` (`# <project>` plus a one-line description), then:

  ```sh
  git add README.md
  git commit -m "docs: add readme"
  ```

- *Keep files*: `git add -A` and commit everything, or commit the README first and the rest after — follow the user's step-2 answer.

### 7. Force-push and set upstream

```sh
git push --force origin <default>
git branch --set-upstream-to=origin/<default> <default>
```

If the push is rejected, the remote likely has branch protection on `<default>`; tell the user to allow force pushes temporarily in their hosting settings, then retry.

### 8. Report

Summarize for the user:

- The new root commit SHA.
- The old HEAD SHA (recovery anchor).
- That the old history survives only in the local reflog (`git reflog`), not on the remote.
