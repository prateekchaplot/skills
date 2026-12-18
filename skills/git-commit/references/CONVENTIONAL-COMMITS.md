# Conventional Commits 1.0.0 — ruleset

Authoritative commit-message format for the `git-commit` skill.

## Grammar

```
<type>[optional scope]: <description]

[optional body]

[optional footer(s)]
```

## Types

| Type | Purpose |
|---|---|
| `feat` | new feature |
| `fix` | bug fix |
| `docs` | documentation only |
| `style` | formatting, missing semi-colons; no code change |
| `refactor` | code change: not a bug fix, not a feature |
| `perf` | performance improvement |
| `test` | add missing tests, correct existing ones |
| `build` | build system, external dependencies |
| `ci` | CI configuration, scripts |
| `chore` | changes that don't modify src or test files |
| `revert` | reverts a previous commit |

## Scope

- Optional; lowercase kebab-case (`git-commit`, `readme`, `skills/clean-git-history`)
- Use when it names the component changed
- Omit when the change spans components or the component is obvious

## Description

- Lowercase, imperative mood ("add", "fix", "remove" — not "added", "fixes", "removes")
- No trailing period
- First line (`<type>` + `(<scope>)` + `: <description>`) ≤ **72 chars** — repo convention matching `git log --oneline` and common tooling; the spec sets no length

## Body

- Optional; blank line after subject; wrap at 72
- Explain what and why, not how

## Footers

- `BREAKING CHANGE: <description>` — required for breaking changes (also marked by `!` after type/scope)
- Issue refs: `Closes #123`, `Fixes #45`, `Refs #67`
- Multiple footers separated by blank lines

## Breaking changes — two equivalent forms

```
feat(api)!: remove deprecated endpoint

BREAKING CHANGE: endpoint /v1/users removed; migrate to /v2/users
```

```
feat(api): remove deprecated endpoint

BREAKING CHANGE: endpoint /v1/users removed; migrate to /v2/users
```

## Examples

```
feat: add search to user list

fix(api): handle empty response body

docs(readme): clarify setup instructions

refactor(skills): extract common validation logic

perf(db): add index on created_at column

test(git-commit): add session-file detection tests

chore: update dependencies

revert: restore previous session-file detection

Refs #12

feat(skills)!: rename skill IDs to kebab-case

BREAKING CHANGE: skill IDs changed from camelCase to kebab-case; update all references
```

## Validation checklist

- [ ] type in the list above
- [ ] scope lowercase kebab-case
- [ ] description lowercase, imperative, no period
- [ ] first line ≤ 72 chars
- [ ] blank line between subject and body; body wrapped at 72
- [ ] breaking change: `!` or `BREAKING CHANGE:` footer
- [ ] issue refs use `Closes/Fixes/Refs #`