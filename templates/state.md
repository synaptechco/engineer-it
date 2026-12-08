# Engineering state: <Product name>

> Index for the /engineer-it session chain. Every session reads this first and updates it before ending. Keep it under ~100 lines; details live in the linked files.

## Now
- **Current stage:** 0 Frame
- **Status:** in progress | awaiting homework | awaiting gate | handed off | on hold | killed
- **Last updated:** YYYY-MM-DD by session for stage N
- **Next action:** <one line: what the next session or the human does first>

## Settings
- **Decider:** <name of the human who owns gate decisions>
- **Pace:** one-at-a-time   <!-- or: batched -->
- **Stakeholders / reviewers:** <names and roles, or "none recorded">

## Product profile (set in Stage 0)
- **Type:** hardware | software | service | hybrid (<which parts>)
- **Novelty:** market-pull | technology-push | platform/derivative | incremental
- **Risk / safety class:** low | moderate | safety-critical / regulated (<domain, standards>)
- **Cost of late change:** low (ship-and-fix) | medium | high (tooling/certification)
- **Team and resources:** <people, budget, time box, tools/equipment>
- **Volume / scale:** <units per year, users, transactions>
- **Commercial model:** personal/internal | commercial (<who pays, price range>) | nonprofit/funded (<funder>)
- **Environment / jurisdiction:** <where it is used and sold; climate/site; country or market rules>
- **Make, deploy & repair capability:** <manufacturing methods or stack available; who repairs/operates it>
- **Social impact focus:** no | yes (<intended impacts>)   <!-- yes turns on tools/social-impact.md -->
- **Outcome measurement owner:** <who measures Stage 0 metrics after release, and with what funding>

## Gate conditions carried forward
<!-- From "approve with conditions" gates. Each condition names the stage by which it must be met. The orient routine folds these into that stage's exit contract. -->
| From gate | Condition | Must be met by | Status |
|---|---|---|---|

## Project plan (light)
<!-- Set in Stage 0, checked at every gate. Not a full schedule: milestones and money only. -->
- **Budget:** <total>; spent so far: <amount> (as of YYYY-MM-DD)
- **Deadline / time box:** <date>
| Milestone | Planned date | Status |
|---|---|---|
| Stage 0 gate | | |
<!-- One row per gate in the stage plan, plus external milestones (pilot, funding report, launch). -->

## Stage plan
| # | Stage | Plan | Status | Deliverable | Gate (date, decision) |
|---|---|---|---|---|---|
| 0 | Frame | run | in progress | engineering/00-frame.md | |
| 1 | Requirements | run | not started | engineering/01-requirements.md | |
| 2 | Concepts | run | not started | engineering/02-concepts.md | |
| 3 | Architecture | run | not started | engineering/03-architecture.md | |
| 4 | Detail | run | not started | engineering/04-detail.md | |
| 5 | Verify & validate | run | not started | engineering/05-verify-validate.md | |
| 6 | Release | run | not started | engineering/06-release.md | |
| 7 | Learn | run | not started | engineering/07-learn.md | |
<!-- Plan values: run | merged with N | light | skip (with reason in decisions.md) -->

## Exit contract (current stage)
<!-- Agreed with the decider at the start of the stage. Do not change without their agreement. Tick only after the gate: [x] met, [~] partly (reason), [ ] not met. -->
- [ ] <criterion 1, phrased as evidence that must exist>
- [ ] <criterion 2>

## Homework (open)
| ID | For | Task | Why it matters | Bring back | Status |
|---|---|---|---|---|---|
<!-- e.g. | H-001 | Stage 0 | Interview 5 people who did X in the last month | Grounds the need in behavior | Notes per interview (template in 00-frame.md) | open | -->

## Stale items
<!-- Items an upstream change has invalidated. Link the decision. e.g. "R-014, R-015 (D-021): awaiting decision: fix in place or reopen Stage 1" -->
- none

## Records
- Requirements: engineering/requirements.md
- Decisions: engineering/decisions.md
- Risks: engineering/risks.md
- Homework kits and results: engineering/research/
- Gate reviewer reports: engineering/reviews/
- Constitution (standing constraints and preferences): the "Constraints" section of engineering/00-frame.md
