# skills

A collection of agent skills. Provider agnostic. Any agent that understands the `SKILL.md` format can use them.

## Skills

- **[clean-git-history](skills/clean-git-history/SKILL.md)**. Wipe a repo's history and restart with a single commit on an orphan branch, then force-push.
- **[git-commit](skills/git-commit/SKILL.md)**. Build a Conventional Commits message from this session's changes and commit only the files the agent touched.
- **[pr-briefing](skills/pr-briefing/SKILL.md)**. Prepare a concise, senior-engineer-ready walkthrough of the current git diff.
- **[teach-practical](skills/teach-practical/SKILL.md)**. Build and review hands-on coding labs in a `teach` workspace, with briefs, verifiers, coaching, and evidence-backed review.
- **[terse-precise](skills/terse-precise/SKILL.md)**. Reply in an extremely precise, terse register; grammar dropped where it carries no meaning.

## Install

```sh
npx skills add prateekchaplot/skills
```
