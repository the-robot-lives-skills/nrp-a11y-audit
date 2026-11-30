# nrp-theme

Executable run plan (noizu.run-plan/v1) that realizes a styleguide-engine theme from a design treatise: treatise intake as contract, seed extraction into theme-{slug}/style-guide.vars.yaml with base-theme inheritance, delta-only facet overrides each citing its treatise section, serve + iterate in the styleguide viewer to a clear validation punch list, the mode-verification matrix (WCAG contrast per configured mode, tool-quoted ratios), and a conformance-{slug}.md terminal artifact — with an optional user-confirmed apply-to-frontend step.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-theme ~/.claude/skills/nrp-theme
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-theme/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
