# nrp-sso-smoke

Executable run plan verifying an app's Authentik OIDC/SSO login path end to end — silent dc resolution of the shared test account, dry-probed redirect chain (302 with state/nonce), the canonical npm run test:e2e:authentik Cypress lane with captured transcript and exit code, visual proof of the authenticated landing, an 8-row known-quirks audit, and a six-section smoke record with a PASS/ESCALATED verdict.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-sso-smoke ~/.claude/skills/nrp-sso-smoke
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-sso-smoke/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
