# nrp-perf-audit

Executable run plan that audits one web target's performance — per-route Core Web Vitals (LCP/INP/CLS) measured by trace or Lighthouse and mechanically compared against thresholds, network/caching analysis, layout-shift and font snapshot, codebase bundle analysis, and a verdict-per-route audit report.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-perf-audit ~/.claude/skills/nrp-perf-audit
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-perf-audit/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
