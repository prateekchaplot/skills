# Lab Format

A lab is one hands-on unit in `labs/`, named sequentially `0001-<dash-case-name>`. It pairs a short brief with runnable starter code and a deterministic verifier so the learner gets immediate feedback.

## Layout

```text
labs/
  README.md
  0001-<slug>/
    BRIEF.md
    <starter code and data>
    <verifier script or tests>
    SOLUTION.md
```

`labs/README.md` indexes labs:

```md
| # | Lab | Skill | Status | Evidence |
| --- | --- | --- | --- | --- |
| 0001 | Eval harness | Design code-checked graders | assigned | - |
```

Status values: `assigned`, `needs-rework`, `passed`.

## BRIEF.md template

```md
# Lab 0001: <Title>

**Skill:** <one observable skill>
**Mission tie:** <one sentence linking the lab to MISSION.md>
**Timebox:** <30-90 minutes>

## Why this matters
<2-3 sentences tying the work to the real mission outcome>

## Scenario
<Realistic problem context and constraints>

## What to build
<The deliverable and where it lives>

## Acceptance criteria
- [ ] <Observable, binary criterion>
- [ ] <Observable, binary criterion>

## Run the check
```sh
<verifier command from the lab directory>
```

## Hint policy
Ask for a hint one rung at a time: nudge, strategy, then targeted snippet.

## Stretch (optional)
<One extension after passing>

## Reflection
- <Question that checks transfer, not recall>
```

## Brief rules

- Every acceptance criterion is observable, binary, and finite.
- Each criterion maps to a verifier check or a stated review item. Review edge cases test only stated criteria.
- The brief states the timebox, check command, and where the work lives.
- Include a primary source only when the lab needs a concept the learner has not read yet.
- Cite only URLs opened this session.

## Verifier rules

- One documented command from the lab directory.
- Fails on the starter for the intended reason; passes the reference solution.
- Tests behavior at public seams, not private internals or implementation details.
- Deterministic; avoid network calls, secrets, and flaky timing unless the skill itself requires them.
- Failure messages name the broken criterion and what behavior was expected.
- Extra edge-case checks run during review cover only stated acceptance criteria.

## Reference solution

- `SOLUTION.md` contains the complete working code and a short explanation of key decisions and rejected alternatives.
- Clearly marked as a spoiler.
- Verified green against the verifier before the lab is assigned.
- Never shown to the learner before a genuine attempt, and only after review.

## Review rubric

| Area | Evidence | Pass condition |
| --- | --- | --- |
| Acceptance criteria | Verifier + edge-case checks | All criteria pass |
| Understanding | Viva answers | Learner explains choices and trade-offs |
| Craft | Diff review | Clear structure, sensible boundaries, appropriate error handling |
| Mission relevance | Artifact review | Output is usable as mission evidence |

Pass requires all acceptance criteria plus a solid viva. Minor stylistic differences are not failures.

## Drills

A drill is a small lab with the same layout, timeboxed 5-15 minutes and centered on one failing test. Use it when a specific error or misconception recurs; keep it separate from the main lab sequence or as the next numbered lab.
