# BriefPilot — Devpost Draft

## Title
BriefPilot — Score the brief before you film it

## Tagline
A Rovo agent that scores UGC / affiliate campaign briefs, tracks video
deliverables, and audits affiliate compliance — before a creator films a
single second.

## Category
Specialized Industries

## Bonus prizes entered
- Best Agents — Rovo / Assignable agents (primary)
- Best Atlassian MCP app (secondary — same read-only actions exposed via rovo:mcp)
- Best Teamwork Graph integration (secondary — one read-only "who is working
  on which deliverable" action)

## Inspiration — the problem, with sources
Creator campaigns fail on operations, not on talent. The research file
(RESEARCH.md in the repo) documents it from real sources:
- A complete influencer brief has ten building blocks — goal, audience,
  product, key messages, deliverables, timeline, dos and don'ts, approval
  process, usage rights, ad disclosure (Kreatory; Khaas Club).
- One consolidated revision round is the professional norm, two at most
  (RQ Media; Nebular Group). Serial feedback rounds restart the clock
  (MANA Creators); feedback scattered across email, chat and Drive is the
  usual cause of delay (Influencity).
- Payment friction is real: about 40% of creators report being paid late or
  not at all for sponsored work, about 10% were never paid for at least one
  completed sponsorship (Lumanu Creator Payments Report 2025, via FourCents).
- Disclosure is law, not etiquette: the FTC Endorsement Guides (16 CFR Part
  255, revised 2023) require a clear and conspicuous disclosure of any
  material connection, close to the recommendation. For beauty — the domain
  this app is built for — the FDA reads a product's intended use from its
  claims: "cure", "treat", "regenerate", "remove wrinkles" turn a cosmetic
  claim into an unapproved drug claim.
- The problem is personal: the app is designed around a real UGC/affiliate
  beauty creator (Andrea Argakusumah) who needs product-specific copy tied
  to affiliate conversion, checkable price and shade claims, and a
  recording-ready package — in about 3 hours of work a day.

No vendor statistic without a primary source is used anywhere in this
submission. Where a source was a vendor blog without a cited study, the
research file says so and the claim is not repeated here.

## What it does
BriefPilot is a Forge Rovo agent for UGC / affiliate campaign operations:
1. **Evaluate brief readiness** — scores any campaign brief 0–100 on four
   published axes: Completeness 0–30 (10 checks), Deliverable Coverage 0–25
   (tracked Jira issues with assignee + due date), Deadline Risk 0–25
   (days left vs. 2 days per remaining video), Compliance 0–20
   (disclosure, affiliate link, banned drug-claim language, checkable
   claims). Verdict: GO (80+), CONDITIONAL (55–79), NO_GO (below 55), each
   with concrete next steps.
2. **Generate shot list** — a 7-shot recording checklist built only from the
   brief's own fields. A missing field is marked NEEDS BRIEF INFO, never
   invented.
3. **Audit deliverables** — done / overdue / missing affiliate link /
   on-time rate across the campaign's Jira issues.
4. **Check affiliate compliance** — disclosure, link, banned phrases,
   claim evidence.
5. **Who is working on deliverables** — Teamwork Graph read of the assignee's
   assigned work items (read-only; failures are reported as incomplete,
   never as "nothing there").
Plus: a Jira issue panel showing the score on the campaign issue, a
`rovo:mcp` server exposing the same four tools, and a reusable
`rovo:skill` (BriefPilot Auditor) with the exact procedure.

## How we built it
- **Deterministic core, zero dependencies** (`src/core/`): the same engine
  powers the Forge agent, the MCP tools, a local CLI, and a static browser
  simulator — so the scoring can be verified without any tenant.
- **Verification:** 10 unit tests pass (`node --test`); an independent
  Python oracle reproduces the scores with **0.0 delta** on all fixtures
  (`python3 scripts/oracle.py`); fixture results: complete brief 100/100 GO,
  vague brief with banned claims 12/100 NO_GO.
- **Architecture for verifiability:** deterministic transparent scoring,
  zero-dependency native core, UI Kit 2 panels, judge quick-start under
  2 minutes, no-install simulator — chosen so a judge can verify the score
  without installing anything or trusting a black box.
- Forge: `nodejs24.x`, `rovo:agent` + 5 read-only GET actions, `rovo:mcp`,
  `rovo:skill`, `jira:issuePanel`. `app.rovo` discovery metadata included.

## Challenges we ran into
- Forge CLI needs an interactive login (`forge login` / API token) and the
  developer site must exist before `forge deploy` — both were done
  16 Dec 2026; the app is deployed to production (v2.4.0) with a live
  installation link, and the panel was verified live on a real Jira issue
  (100/100 GO "Ready to film." on KAN-1).
- The published `@forge/manifest` JSON schema (13.10.0) does not yet contain
  the `rovo` property and flags a manifest the Forge CLI 16.1.0 accepts;
  we trust the CLI/deploy result, not the schema (see forge-rovo-mcp-skill).

## Accomplishments we're proud of
- A scoring engine a judge can verify in under 2 minutes without installing
  anything (static simulator), with a dual-oracle parity proof.
- A compliance axis grounded in real FTC/FDA rules, not vibes — with every
  source cited in RESEARCH.md and every unverified claim explicitly marked.

## What's next
- Deploy to production ✅ (v2.4.0, 16 Dec 2026), judge installation link
  created via Forge Distribution → Sharing ✅, panel verified live on a real
  Jira issue (100/100 GO "Ready to film." on KAN-1, verified 13:33 WIB
  16 Dec 2026, stable after reload; simulator scores the good fixture
  100/100 GO).
- Remaining: submit to Devpost before the 22 Dec 12:00 PT deadline
  (video recorded 16 Dec 2026, 2:16, public: https://youtu.be/RACSuaNLJr4;
  gallery check + category lock first, then submit).
- Marketplace listing as a second, separate app (a listed app cannot be
  shared via installation link — two-app plan from the start).

## Built with
Forge, Rovo, Jira, Confluence, Teamwork Graph, MCP, JavaScript (Node 24)

## Try it out
- Installation link (Forge Sharing, Jira, production v2.4.0): https://developer.atlassian.com/console/install/f0e80b54-78c5-4471-b2e2-71c98c660562?signature=AYABeOx3urmJwkGlVxUCe9DC9pIAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBAsh6nmMK6zF4jhPtueAvOgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMTPGyhsJb18wnvFDQIBEIA7U%2Fd%2B2Oq1mW5StVkfVHXzz22grni%2B6ACa8k71HeqqHUZ9Mw8CfgePmbUHbOgnV06QqqOK06%2B5nUfvOekAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgG9n7rBhRv23LTqUE5F3gmlAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMh5JDVDI3N5XmIdP%2FAgEQgDuTqiOv8YudOSTmZoAGfLrP2HXC5gzMPP1wtIF6r2v77rtz1o68tDMGIlfwJEDjiFtAmtR9vgyA0bTbsgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEART3VkKtLtMiF8ipJpApvtcAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAw7GtMHpHQpx%2By76z4CARCAO%2BAkKZ6hWUJ6Ojf30PXOare80l%2Bs0JPMe7aVl4psnKgiRYlGMQf9%2BnlPEmsbvk9ZfDdsA4bVP7GV4zizAgAAAAAMAAAQAAAAAAAAAAAAAAAAACHzvDAp1yAbewl4CMjMwqr%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADJo30X4IGyVgFGxDH6co9mqPA0S%2FU4KkLnCow5TeCoIVhWtc4hgm6l4iDPgzvEvD9gevyzICE7IF7lbW3LLxZlAZmU%3D&product=jira
- Source code: https://github.com/chaerani152-cloud/briefpilot
- No-install simulator: https://chaerani152-cloud.github.io/briefpilot/docs/index.html (open in any browser; good fixture scores 100/100 GO)
- Video: https://youtu.be/RACSuaNLJr4 (2:16, public, with 3-second closing card)

## How it meets the technology requirement
Forge app (`manifest.yml` + 6 function modules) integrating Jira (issues,
panels, JQL search), Confluence (brief pages), Rovo (`rovo:agent` +
`rovo:skill`), Teamwork Graph (curated query), and MCP (`rovo:mcp`).
