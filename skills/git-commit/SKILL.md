---
name: git-commit
description: Create a Conventional Commits message from the current session's changes, show it for confirmation, and commit only the files the agent worked on (plus anything you explicitly opt in). Use whenever the user wants to commit their work, make a commit, or stage and commit with a conventional message and make sure only this session's changes are included.
compatibility: Requires Git 2.23+.
disable-model-invocation: true
---

## What this does

Commit **only** the files this session created or edited, using a Conventional
Commits message, after showing the message and the exact file list for
confirmation. Changes that were already staged before this skill ran are never
swept into the commit.

## 1. Detect session files and index state

The **session file set** is the files you created or edited this session (via
`write`, `edit`, or shell commands such as formatters, linters, and codegen)
intersected with `git status --short`. Only these files may be committed. If a
file you touched no longer differs from HEAD it will not appear in status and is
correctly excluded.

Run:

```sh
git status --short
git diff --cached --name-only
```

- `git status --short` lists everything changed: staged (first column),
  unstaged (second column), and untracked (`??`).
- `git diff --cached --name-only` is the **pre-staged set** — files already in
  the index before this skill ran. They stay untouched unless the user opts in.

Record both lists explicitly.

If the session file set is empty, stop and say: **"Nothing changed this session
to commit."** Do not invent a message or commit pre-existing changes.

## 2. Identify other files

From `git status --short`, collect every modified or untracked file that is not
in the session set. Include the pre-staged set too (they are already in the
index). Present them as one combined list.

Ask once:

> These files are modified, untracked, or already staged but were not part of
> this session. Include any of them in the commit? (list files, default: no)

Anything not explicitly opted into stays exactly as it is now — a pre-staged
file stays staged, an unstaged file stays unstaged, an untracked file stays
untracked.

## 3. Generate the commit message

Read `references/CONVENTIONAL-COMMITS.md` for the full grammar and type list.
Draft:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- Type: one of `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
  `build`, `ci`, `chore`, `revert`
- Scope: lowercase kebab-case, optional, clarifies the component (e.g.
  `git-commit`, `readme`)
- Description: lowercase, imperative, no trailing period; keep the first line
  (type + scope + description) **≤ 72 characters**
- Body: wrap at 72 characters; explain *what* and *why*, not *how*
- Footer: `BREAKING CHANGE: <description>` for breaking changes; `Closes #123`
  / `Fixes #45` / `Refs #67` for issue references

Infer type/scope/description from the session files and diff. If it is genuinely
ambiguous, ask rather than guess.

## 4. Confirm before committing

Show:

- Proposed commit message
- Files that will be committed (session files + any opted-in others)
- Any pre-staged files that will be **left out**
- Any deleted tracked files that will be recorded

For a file that contains both session changes and unrelated pre-existing hunks,
default to **all-or-nothing**: either include the whole file or drop it from the
commit. Show its `git diff -- <file>` and let the user choose. Only attempt
partial staging if the user explicitly asks; that requires building a patch and
running `git apply --cached`.

Ask: **Commit with this message and these files?** Proceed only on explicit
confirmation.

## 5. Stage and commit

```sh
git add -- "<session-or-opted-in-untracked-files>"
git commit -m "<subject>" -m "<body>" -- "<files-to-commit>"
```

Why the pathspec matters: a bare `git commit` commits the **entire index**, which
would sweep in pre-staged unrelated files. Passing `-- <paths>` limits the
commit to those paths and leaves everything else staged or unstaged exactly as it
was.

- Untracked files must be `git add`ed before the pathspec commit, or Git errors
  with `pathspec '<file>' did not match any file(s) known to git`.
- Deleted tracked files go in the pathspec; Git records the deletion.
- Always put `--` before paths and quote them (spaces, leading `-`).
- Use one `-m` per paragraph (subject, body, footer) so shell quoting cannot
  mangle newlines.

## 6. Verify and report

Confirm only intended files landed:

```sh
git show --stat --oneline HEAD
```

Then report:

- New commit SHA and message
- That only the listed files were committed
- Any pre-staged files that are still staged and untouched
- If a `git add` or commit failed, the error, and that nothing was committed

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `nothing to commit, working tree clean` | session set empty or already committed | stop; report nothing to commit |
| Commit contains a file you did not intend | committed the whole index | ensure `-- <paths>` is present; `git reset --soft HEAD~1` and retry |
| `pathspec '<file>' did not match any file(s) known to git` | untracked file not `git add`ed before the pathspec commit | `git add -- "<file>"`, then retry the commit |
| `error: pathspec '<file>'` on a name starting with `-` | missing `--` separator | put `--` before the paths |
| `pre-commit hook failed` / files rewritten by a hook | hook | read the hook output, re-review the changed files, and only retry after re-confirming |
| Commit aborted by a hook | index unchanged | fix the hook issue; do not assume the commit happened |
