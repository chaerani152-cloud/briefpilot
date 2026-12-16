# BriefPilot — Score the brief before you film it

A Forge Rovo agent for UGC / affiliate creator campaign operations, built for
**Codegeist 2026** (Atlassian hackathon on Devpost).

BriefPilot scores a campaign brief 0–100 on four published axes — Completeness,
Deliverable Coverage, Deadline Risk, and Compliance (FTC disclosure + FDA
cosmetic-vs-drug claim line) — and returns a verdict (GO / CONDITIONAL /
NO_GO) with concrete next steps. It also generates a 7-shot recording
checklist from the brief's own fields (missing fields are marked
NEEDS BRIEF INFO, never invented), audits deliverables, and checks affiliate
compliance.

## What is in this repo

- `briefpilot/` — the Forge app (`manifest.yml`, `src/`, `skills/`,
  `resources/`): `rovo:agent` + 5 read-only GET actions, `rovo:mcp`,
  `rovo:skill`, `jira:issuePanel` (UI Kit 2).
- `docs/index.html` — static no-install simulator: the same
  zero-dependency scoring engine running in the browser.
- `docs/privacy.md`, `docs/support.md`, `docs/terms.md` — privacy policy,
  support contact, and terms of service for the Atlassian app listing.
- `RESEARCH.md` — real research behind the scoring axes, with sources.
- `video-script.md`, `devpost-draft.md` — demo video script and Devpost draft.

## Verification

- 10/10 unit tests pass (`npm test` in `briefpilot/`).
- An independent Python oracle reproduces the scores with **0.0 delta**
  on all fixtures.
- Fixture results: complete brief 100/100 GO; vague brief with banned
  claims 12/100 NO_GO.

## Install (judges)

Use the Forge installation link from the Codegeist 2026 Devpost submission.
The app is read-only: it reads Jira issues and Confluence pages as the
invoking user and stores no personal data (see `docs/privacy.md`).

## Author

Andrea Argakusumah — solo developer, Indonesia. Built for Codegeist 2026.
