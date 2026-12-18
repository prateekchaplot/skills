---
name: git-commit
description: Commit only this session's files with a Conventional Commits message, after confirmation.
compatibility: Requires Git 2.23+.
disable-model-invocation: true
---

Commit only files this session created/edited, with a Conventional Commits message, after showing the message + exact file list for confirmation. Files staged before this skill ran stay out unless the user opts in.

## 1. Detect session files and index state

**Session set** = files created/edited this session (`write`, `edit`, shell formatters/linters/codegen) ∩ `git status --short`. Only these are committable. A touched file identical to HEAD drops out correctly.

```sh
git status --short             # staged (col 1) | unstaged (col 2) | ?? untracked
git diff --cached --name-only  # pre-staged set: in the index before this skill ran
```

Record both lists. Session set empty → stop: **"Nothing changed this session to commit."** Never commit pre-existing changes.

## 2. Identify other files

Others = every modified/untracked file outside the session set + the pre-staged set. One combined list, ask once:

> Not from this session: <list>. Include any? (default: no)

Non-opted files keep their state: staged stays staged, unstaged stays unstaged, untracked stays untracked.

## 3. Message

Read `references/CONVENTIONAL-COMMITS.md` — authoritative grammar, type list, length limits, validation checklist. Draft `<type>[optional scope]: <description>` from session files + diff. Genuinely ambiguous → ask, don't guess.

## 4. Confirm

Validate the draft against the reference checklist, then show:

- proposed message
- files to commit (session files + opted-in others)
- pre-staged files that will be left out
- deleted tracked files that will be recorded

A file mixing session changes with unrelated hunks: **all-or-nothing** — whole file or drop; show its `git diff -- <file>`, user chooses. Partial staging only on explicit request (patch + `git apply --cached`).

Ask: **"Commit with this message and these files?"** Proceed only on explicit yes.

## 5. Stage and commit

```sh
git add -- "<session-or-opted-in-untracked-files>"
git commit -m "<subject>" -m "<body>" -- "<files-to-commit>"
```

- `-- <paths>` scopes the commit; bare `git commit` commits the whole index, sweeping pre-staged files.
- Untracked files must be `git add`ed first, else: `pathspec '<file>' did not match any file(s) known to git`.
- Deleted tracked files: include in pathspec; deletion recorded.
- `--` before paths, quote them (spaces, leading `-`).
- One `-m` per paragraph (subject, body, footer); shell quoting cannot mangle newlines.

## 6. Verify and report

```sh
git show --stat --oneline HEAD
```

Confirm only intended files landed. Report: SHA + message; only listed files committed; pre-staged files still staged, untouched. On `git add`/commit failure: show the error; nothing was committed.

## Failure modes

| Symptom | Cause | Action |
|---|---|---|
| `nothing to commit, working tree clean` | session set empty or already committed | stop; report nothing to commit |
| commit contains unintended file | whole index committed | ensure `-- <paths>` present; `git reset --soft HEAD~1`, retry |
| `pathspec '<file>' did not match any file(s) known to git` | untracked file not added first | `git add -- "<file>"`, retry |
| `error: pathspec '<file>'` on name starting `-` | missing `--` | put `--` before paths |
| `pre-commit hook failed` / files rewritten | hook | read hook output, re-review changed files, re-confirm before retry |
| commit aborted by hook | index unchanged | fix hook issue; do not assume commit happened |