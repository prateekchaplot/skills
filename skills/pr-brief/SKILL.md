---
name: pr-brief
description: Walk through the current git diff in four short sections.
disable-model-invocation: true
---

Read-only: inspect staged and unstaged changes via `git diff HEAD` and leave the working tree untouched. If there are no changes, say so and stop.

Produce a briefing in 4 sections:

1. **Intent and Entry Point**: One sentence on what changed and where execution starts.
2. **Data Flow, 1 Concrete Payload**: Trace one realistic input from entry point to output or state change. For non-runtime changes such as docs or config, trace one reader or consumer path instead.
3. **Decisions and Rejected Alternatives**: Up to 2 bullets on tradeoffs visible in the diff. State if rejected alternatives are not evident from the diff.
4. **AI Smell Check**: Check silent error swallowing, N+1 loops, speculative abstractions, and mock-only tests. Cite `file:line` for each finding, or mark `none found`.
