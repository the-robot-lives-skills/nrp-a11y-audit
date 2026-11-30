# nrp-threat-model

Executable run plan (noizu.run-plan/v1) that produces a threat model for a target repo, system, or URL: scope record, decomposition into trust boundaries, STRIDE enumeration across all six categories, a validator-checked likelihood-x-impact risk register, a hardening checklist with OWASP/control mappings or user-approved risk acceptances, and a sign-off report.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-threat-model ~/.claude/skills/nrp-threat-model
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-threat-model/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
