---
name: pr-brief
description: Brief a chosen change or code section in four short sections.
disable-model-invocation: true
---

Read-only.

## Target

If no target was given, check current branch and working-tree status, ask the user what to review (uncommitted changes, staged only, branch vs base, commit/range, PR/MR, or specific files/section), and stop until they answer.

Gather the target:

- Include untracked files (`git ls-files --others --exclude-standard`) with working-tree and branch diffs; use `git diff --staged` when `HEAD` is unborn.
- For a branch vs base, use `git diff --merge-base <base>` and `git log <base>..HEAD --oneline` (default `<base>`: `origin/HEAD`, else `main`/`master`).
- For a PR/MR, read diff, title, description, and commits through the repo's forge tool; ask for a local ref if none is available.

Confirm every ref resolves and the target is non-empty before proceeding; if invalid or empty, report it and stop. Inspect `--stat` first and focus on authored files (include lockfiles or generated files only when they are the sole change). Read surrounding code whenever hunks omit the entry point, callers, or exact line numbers.

## Brief

Lead with `Scope: <resolved target>` (e.g., `Scope: main..HEAD (4 commits) + 1 untracked`), then output four sections:

1. **Intent and Entry Point**: One sentence on what the target changes or does and where execution starts.
2. **Data Flow, 1 Concrete Payload**: Trace one concrete input from entry point to output or state change; for docs or config, trace one reader or consumer path.
3. **Decisions and Rejected Alternatives**: Up to 2 bullets on tradeoffs evidenced in the code or commit history; mark rejected alternatives `not evident` when absent.
4. **AI Smell Check**: Audit for silent error swallowing, N+1 loops, speculative abstractions, and mock-only tests. Cite `file:line` per finding, or mark `none found`.
