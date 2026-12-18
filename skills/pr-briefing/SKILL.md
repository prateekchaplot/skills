---
name: pr-briefing
description: Prepare a concise, senior-engineer-ready walkthrough of the current git diff.
---

Inspect `git diff`, staged and unstaged. Do NOT edit any files.
Produce a concise briefing in 4 sections:

1. **Intent and Entry Point**: One sentence on what changed and where execution starts.
2. **Data Flow, 1 Concrete Payload**: Trace one realistic input from entry point to output/state change.
3. **Decisions and Rejected Alternatives**: 2 bullets on why this approach was chosen over alternatives.
4. **AI Smell Check**: Explicitly check for silent error swallowing, N+1 loops, speculative abstractions, and mock-only tests. Cite line numbers for each.
