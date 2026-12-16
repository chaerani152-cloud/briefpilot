# BriefPilot — Demo Video Script (target 2:30, hard max < 5:00, English narration)

Storyboard follows the proven shape (ContextGraph Guard, 2m32s): live product
first 30 seconds, panel walkthrough, second surface, install proof.
All numbers shown are fixture results from the repo — no invented data.
Sources for every claim: RESEARCH.md.

## 0:00–0:08 — Hook (live Jira board)
[Screen: Jira board with 3 UGC issues]
"Every UGC creator knows this board. Three videos due, one brief, and no
idea whether the brief is even ready to film. BriefPilot answers that in
one score."

## 0:08–0:32 — Live score (the app working in the first 30 seconds)
[Screen: open Jira issue KAN-1, BriefPilot issue panel visible]
"Open any campaign issue and the panel shows the brief readiness score:
100 out of 100 — GO. Four axes: completeness 30, coverage 25, deadline
risk 25, compliance 20. Every point is traceable to a field in the brief."

## 0:32–1:05 — The Rovo agent (Best Rovo/Assignable Agent)
[Screen: repo — manifest.yml `rovo:agent` block, then resources/agent-prompt/prompt.md, then the live Jira panel on KAN-1]
"This is the agent as shipped. One prompt, five read-only tools — evaluate
the brief, generate the shot list, audit deliverables, check compliance,
and see who is working on what — all calling the same deterministic engine.
Ask it: 'Is this brief ready to film?' Here is its answer, live on the
issue: 100 out of 100 — GO, with the axes and the next steps. 'What should
I shoot today?' gives a 7-shot recording checklist built from the brief's
own fields — a missing field is marked as missing, never invented."

[Production note for this segment: show the real manifest, the real prompt
file, and the real live panel. Do NOT mock up a fake Rovo chat window —
the free developer site has no Rovo chat surface, and a staged chat would
be a fabrication. The agent definition plus its live answers are the
honest demo.]

## 1:05–1:40 — The bad brief (why the compliance axis exists)
[Screen: switch to the weak fixture brief in the simulator]
"Now a real failure mode. This brief says the cream will 'cure your acne
in 3 days, guaranteed'. Score: 12 out of 100 — NO_GO. The compliance axis
flags it: under the FDA cosmetic-versus-drug line, 'cure' turns a cosmetic
claim into an unapproved drug claim. And there is no disclosure wording —
the FTC Endorsement Guides require a clear and conspicuous disclosure of
any material connection. Nothing here is invented: the banned phrases come
straight from FDA guidance, listed in our research file."

## 1:40–2:05 — No-install verification
[Screen: docs/index.html simulator in the browser]
"No tenant? No problem. The same zero-dependency engine runs in this
static simulator — pick a fixture brief, score it, same numbers. Ten unit
tests pass, and an independent Python oracle reproduces the scores with
zero delta."

## 2:05–2:30 — Install proof + close
[Screen: developer console → Distribution → Sharing, installation link]
"Judges install from the Forge sharing link — deploy production, share,
install. Full instructions are in the Devpost form. BriefPilot: score the
brief before you film it."

## Production notes
- Narrate in English. No third-party trademarks in visuals beyond the
  Atlassian products themselves; no copyrighted music.
- Captions/subtitles: English (auto-captions verified before upload).
- Upload as public YouTube video; link goes in the Devpost form.
- Re-record the 1:40–2:05 and 2:05–2:30 segments only after `forge deploy`
  succeeds and the installation link is tested (see README.md Blockers).
