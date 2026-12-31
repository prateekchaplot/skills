# Skills

A provider-agnostic collection of agent skills, packaged as a single plugin so installs group under one header in the skills CLI.

## Language

**Skill**:
A directory containing a `SKILL.md` file that agents load. Published skills in this repository live under `skills/`, distinct from local third-party installs in `.agents/skills/`.
_Avoid_: tool, agent, plugin

**Plugin**:
A named collection of **skills** declared by a **manifest**. The unit the skills CLI groups installed **skills** under.
_Avoid_: pack, bundle, extension

**Manifest**:
The file at `.claude-plugin/plugin.json`. Declares the **plugin** name and the directories that hold its **skills**.
_Avoid_: package.json, config file

**Marketplace**:
A manifest variant, `.claude-plugin/marketplace.json`, for repositories that distribute multiple **plugins**. This repository uses a single **plugin**, so it has no marketplace.
_Avoid_: registry, store

**Lock entry**:
A per-skill record in the global lock file, `~/.agents/.skill-lock.json`, written at install time. Carries the source, the skill path, and the **pluginName**. Distinct from project-level `skills-lock.json`.
_Avoid_: manifest, cache

**pluginName**:
The **lock entry** field stamped from the **manifest** at install time. Decides which **header** a **skill** appears under.
_Avoid_: package name, plugin id

**Header**:
A section title in `skills list` output, formed by title-casing the **pluginName**.
_Avoid_: group, category

**General**:
The fallback **header** for a **skill** whose **lock entry** has no **pluginName**.
_Avoid_: uncategorized, other
