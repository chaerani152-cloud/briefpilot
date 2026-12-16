# BriefPilot — Differentiation vs Visible Codegeist 2026 Competitors

Checked 15 Dec 2026 (web research; Devpost gallery not yet public).
Competitors visible: ContextGraph Guard, Deciorva, Rovo-World-Model,
Spec-to-Code Trace & Linter, MintGuard.

## 1. Different category and domain — Specialized Industries, creator economy
All five visible competitors are **Apps for Software Teams**: PR blast-radius
gates, decision-review workflows, schedule Monte-Carlo simulation, spec-to-code
linting, NFT contract vetting. BriefPilot enters **Specialized Industries**
for the creator economy: UGC / affiliate campaign operations for individual
creators and small creator teams. No visible competitor touches this domain.

## 2. Different persona and workflow — creator, not engineer
Competitors serve engineering teams (merge gates, release readiness, sprint
schedules, code review). BriefPilot serves a creator: a brand brief arrives
(Confluence page / Jira issue) → BriefPilot scores its readiness → generates
a recording-ready shot list → tracks each video deliverable as a Jira issue →
audits affiliate links and disclosure before posting. Different persona,
different data (briefs, videos, affiliate links, payouts vs PRs, tickets,
code diffs), different output (a shoot checklist, not a merge gate).

## 3. Different scoring object — brief readiness, deadline risk, compliance
Competitors score code/PR risk or simulate delivery dates. BriefPilot scores
a campaign brief on four published axes (Completeness 0–30, Deliverable
Coverage 0–25, Deadline Risk 0–25, Compliance 0–20) into GO / CONDITIONAL /
NO_GO, and pairs every score with concrete next steps plus a shot list.
The compliance axis (affiliate disclosure present, claims checkable, no
banned claims such as "guaranteed" / "cure") is an audit no visible
competitor performs.

## 4. Different demo path — no-install verification
Like the leaders, BriefPilot ships a zero-dependency deterministic core.
Unlike them, the same core also powers a static browser simulator
(`docs/index.html`) with fixture briefs, so a judge can verify the scoring
numbers in under 2 minutes without installing anything or owning a tenant —
plus the Forge Rovo agent, the MCP server, and a local CLI all run the
identical engine (dual-oracle parity: Python oracle vs TypeScript engine,
0.0 delta on fixtures).

## 5. Bonus targeting is deliberate, not stacked for its own sake
Primary target: **Best Rovo/Assignable Agent** (`rovo:agent` + reusable
`rovo:skill`). Secondary, only because the same read-only actions qualify:
**Best Atlassian MCP app** (`rovo:mcp`) and **Best Teamwork Graph**
(one read-only "who is working on which deliverable" action). The core demo
path needs only Jira + Confluence, so the app still works end-to-end on a
site without Rovo paid plan or Teamwork Graph admin rights.
