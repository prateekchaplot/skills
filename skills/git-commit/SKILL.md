---
name: git-commit
description: Create a Conventional Commits message from the current session's changes, show it for confirmation, and commit only the files the agent worked on. Use when the user wants to commit with a conventional message and ensure only session changes are included.
compatibility: Requires Git 2.23+.
disable-model-invocation: true
---

## Workflow

### 1. Detect session files

Intersect the files the agent created or edited this session (via `write`, `edit`, shell) with `git status --short` output. The intersection is the **session file set** — only these files may be committed.

Run:

```sh
git status --short
git diff --name-only
```

Record the session file list explicitly.

### 2. Detect other modified/untracked files

From `git status --short`, collect all modified/untracked files **not** in the session file set. Present them as a single combined list.

Ask once:

> The following files are modified or untracked but were not touched this session. Include any of them in this commit? (list files, default: no)

Any file you do not explicitly opt into remains completely untouched (unstaged, uncommitted).

### 3. Generate conventional commit message

Read `references/CONVENTIONAL-COMMITS.md` for the full grammar and type list. Draft a message following:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- Type: one of `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- Scope: lowercase, optional, clarifies component (e.g. `git-commit`, `readme`)
- Description: lowercase, imperative, no trailing period, ≤72 chars
- Body: wrap at 72 chars, explain *what* and *why* (not *how*)
- Footer: `BREAKING CHANGE: <description>` for breaking changes; `Closes #123` for issue refs

Use the session file set and diff summary to infer a sensible type/scope/description. If ambiguous, ask.

### 4. Confirm before committing

Show:

- Proposed commit message
- Files that will be staged (session files + any opted-in "other" files)
- For any file that has both session changes and pre-existing unrelated hunks: flag it and show its full `git diff` so you can exclude it.

Ask: **Commit with this message and these files?**

Only proceed on explicit confirmation.

### 5. Stage and commit

```sh
git add <session-files> <opted-in-other-files>
git commit -m "<message>"
```

Report the new commit SHA and message.