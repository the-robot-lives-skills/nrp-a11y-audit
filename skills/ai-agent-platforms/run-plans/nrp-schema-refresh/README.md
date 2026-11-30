# nrp-schema-refresh

Executable run plan that refreshes a repo's docs/PROJ-SCHEMA.md back to conformance with the update-schema-doc maintenance command's contract — inventories schema sources (Liquibase changelogs, migrations, Ecto schemas), registers drift, lands dual Mermaid + PlantUML ERDs, per-domain sections within size bounds, a synced Mermaid-only summary companion, validates mechanically, and opens the docs PR.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-schema-refresh ~/.claude/skills/nrp-schema-refresh
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-schema-refresh/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
