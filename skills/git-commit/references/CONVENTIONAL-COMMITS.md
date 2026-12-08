# Conventional Commits 1.0.0 — Ruleset

This document is the authoritative source for commit message formatting used by the `git-commit` skill.

---

## Grammar

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

---

## Types

| Type | Purpose |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `style` | Formatting, missing semi-colons, etc.; no code change |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Code change that improves performance |
| `test` | Adding missing tests or correcting existing tests |
| `build` | Changes affecting build system or external dependencies |
| `ci` | Changes to CI configuration files and scripts |
| `chore` | Other changes that don't modify src or test files |
| `revert` | Reverts a previous commit |

---

## Scope

- Optional, lowercase, kebab-case (e.g. `git-commit`, `readme`, `skills/clean-git-history`)
- Used when it adds clarity about which component changed
- Omit when the change spans multiple components or the component is obvious

---

## Description

- Lowercase, imperative mood ("add", "fix", "remove", not "added", "fixes", "removes")
- No trailing period
- Keep the whole first line — `<type>` + `(<scope>)` + `: <description>` — to
  **≤ 72 characters**. This is a repo convention (the Conventional Commits spec
  itself sets no length), chosen to match `git log --oneline` and common tooling.

---

## Body (Optional)

- Wrap at 72 characters
- Explain **what** and **why**, not **how**
- Separate from subject with a blank line

---

## Footer(s) (Optional)

- `BREAKING CHANGE: <description>` — required for breaking changes (also indicated by `!` after type/scope)
- Issue references: `Closes #123`, `Fixes #45`, `Refs #67`
- Multiple footers separated by blank lines

---

## Breaking Changes

Two equivalent forms:

```
feat(api)!: remove deprecated endpoint

BREAKING CHANGE: endpoint /v1/users removed; migrate to /v2/users
```

or

```
feat(api): remove deprecated endpoint

BREAKING CHANGE: endpoint /v1/users removed; migrate to /v2/users
```

---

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

---

## Validation Checklist

- [ ] Type is one of the allowed list
- [ ] Scope (if present) is lowercase kebab-case
- [ ] Description is lowercase, imperative, no period
- [ ] First line (type + scope + description) ≤ 72 chars
- [ ] Blank line between subject and body (if body exists)
- [ ] Body wrapped at 72 chars
- [ ] Breaking changes have `BREAKING CHANGE:` footer or `!`
- [ ] Issue refs use `Closes #`, `Fixes #`, `Refs #` format