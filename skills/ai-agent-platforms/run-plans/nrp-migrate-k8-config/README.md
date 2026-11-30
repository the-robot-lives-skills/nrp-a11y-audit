# nrp-migrate-k8-config

Executable run plan migrating a project's legacy k8s DevOps config (config.env, tiers.yaml, namespaces.conf, timeout-overrides.conf, optional .envrc) into the unified k8-util-config.yaml + .k8-secrets.yaml format k8-lib tools consume — secrets split into the gitignored file, count parity validated against the legacy sources, anchored to k8-lib's config-resolver apiVersion check, dry-run by default with user-gated placement.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-migrate-k8-config ~/.claude/skills/nrp-migrate-k8-config
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-migrate-k8-config/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
