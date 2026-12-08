# Stage 7 — Learn

**Purpose:** close the loop from real use back to design. Judge the product against the Stage 0 outcome and metrics, and decide: persevere, pivot, improve (next cycle), or retire.

Sources: Lean Startup Build-Measure-Learn and pivot/persevere, Mattson Post-Release Refinement, NN/g summative research, Torres's continuous discovery (opportunity solution tree), blameless postmortems, error budgets, Stage-Gate post-launch review.

## Inputs
- `engineering/06-release.md` — handoff block, monitoring plan.
- `engineering/00-frame.md` — outcome and success metrics, original problem.
- `engineering/requirements.md` — key success measures and measured values.
- `engineering/risks.md`, `engineering/decisions.md` (to revisit assumptions and rejected alternatives).

## Tools
- `tools/user-research.md` — post-release interviews, summative studies.
- `tools/research.md` — market response, competitor moves.
- `tools/risk-analysis.md` — postmortem on incidents and failures.
- `tools/interview-human.md` — the decider's judgment and priorities for the next cycle.

## Default exit contract (tailor with the decider)
- [ ] Field data collected against the Stage 0 success metrics (usage, sales, returns, incidents, support, reviews).
- [ ] Qualitative evidence from real users after release.
- [ ] Assumptions from earlier stages checked against reality (which held, which failed).
- [ ] Incidents and failures analyzed (blameless), with actions.
- [ ] Lessons about the process itself recorded (what to change next time).
- [ ] Decision recorded: persevere, improve (new cycle), pivot, or retire.
- [ ] If continuing: prioritized opportunities and a seeded next cycle.

## Steps

1. **Orient.** Confirm enough time or data has accumulated (the Stage 6 trigger). If not, park as homework with a date.
2. **Collect data.** Pull metrics, field returns, incidents, support themes, reviews. Data the decider holds is homework; research what is public yourself.
3. **Talk to users.** Plan post-release interviews with `tools/user-research.md` (past behavior: how they actually used it, what they switched from, what they gave up).
4. **Decider first.** Ask for their read on how it went before showing your analysis.
5. **Compare to intent.** Metrics vs Stage 0 targets; key success measures measured in the field vs Stage 5; ConOps vs actual use.
6. **Assumption audit.** List the `ASSUMPTION` items and risk predictions from earlier stages; mark held / failed / unknown with evidence. Revisit rejected concepts whose revisit conditions are now met.
7. **Postmortems** for significant incidents (`tools/risk-analysis.md`): timeline, contributing factors, actions; blameless.
8. **Process retrospective.** What in the /engineer-it process helped, what was wasted, what was missing. Record it; it informs the next cycle's profile and stage plan.
9. **Decide.** Recommend persevere / improve / pivot / retire with reasons. The decider decides.
10. **Seed the next cycle** if continuing: update the opportunity list (new needs, problems, ideas), and set `state.md` to start a new cycle (usually at Stage 0 or 1, with the existing records carried over and a new cycle number). For retirement: plan end-of-life, support wind-down, disposal.
11. Review and gate, then hand off (or close the chain).

## Deliverable sections (`engineering/07-learn.md`)
1. Handoff block
2. Exit contract with evidence
3. Results vs Stage 0 outcome and metrics
4. Field performance vs key success measures
5. User findings after release
6. Assumption audit
7. Incident postmortems and actions
8. Process retrospective
9. Decision and rationale
10. Next cycle: prioritized opportunities, proposed stage plan
11. Sources

## Gate checks (for the reviewer)
- Is the decision tied to the Stage 0 metrics with data?
- Were real users heard after release?
- Were failed assumptions acknowledged, not explained away?
- If continuing, is the next cycle seeded with evidence-backed opportunities?

## Profile adaptations
- **Software:** analytics funnels, cohort retention, A/B results, error budgets, incident reviews.
- **Hardware:** returns and warranty analysis, field failure modes into FMEA, supplier quality, cost-down opportunities.
- **Service:** customer effort and satisfaction, staff feedback, service level history, complaint themes.
- **Social impact focus:** measure intended impacts and look for unintended ones per `tools/social-impact.md`.

## Common failures
- Declaring success on vanity metrics.
- Learning nothing about the process.
- Starting the next cycle from ideas instead of evidence.
