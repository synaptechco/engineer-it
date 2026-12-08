# Stage 0 — Frame the opportunity

**Purpose:** decide whether a real, worthwhile problem exists, for whom, and how success will be measured. Profile the product and tailor the rest of the process. Killing the idea here is a legitimate, cheap outcome.

Sources: NN/g discovery (go/no-go, problem statement), JTBD and story-based interviewing, Mattson's Opportunity Development and "20 Questions" Level I, Ulrich & Eppinger Phase 0 mission statement, NASA Pre-Phase A (ConOps), Torres's opportunity solution tree (root outcome).

## Inputs
- Whatever the human brings: an idea, a problem, a request, a technology, a sponsor brief.
- The orient routine has created `engineering/`. Create the deliverable `engineering/00-frame.md` from `templates/deliverable.md`.

## Shape of this stage
- Stage 0 is the only stage without a profile at the start, so its order is: intake → profile → agree exit contract → the rest.
- Stage 0 usually spans a **homework pause** (talking to real users). Expect two sessions: one up to the interview kit, one after results return.

## Tools
- `tools/interview-human.md` — eliciting the decider's intent, values and constraints.
- `tools/profiling.md` — product profile and stage plan.
- `tools/research.md` — market, competitor, prior-art and standards scan.
- `tools/user-research.md` — planning and synthesizing interviews with real users.
- `tools/risk-analysis.md` — premortem section only.

## Default exit contract (proposed after profiling; tailor with the decider)
- [ ] Problem statement grounded in observed behavior or credible evidence, not only stated wishes (sources cited).
- [ ] Target users/customers and other stakeholders identified (stakeholder table: role, stake, influence).
- [ ] Need statements written verb-first and solution-free, each with stakeholder and evidence, in `requirements.md` → Needs.
- [ ] Landscape scan: existing solutions, workarounds and competitors with strengths and gaps; relevant standards/regulations named; patents scanned, or deferred to Stage 2 with a reason.
- [ ] Outcome and success metrics set (what will be measurably better, for whom, by when), with a named owner for measuring them after release.
- [ ] Constraints and preferences recorded (budget, time, team, must-use / must-avoid, values) — the project "constitution" — and copied to `requirements.md` → Constraints.
- [ ] **If commercial or funded:** business model hypothesis — who uses, who pays, who approves the purchase, price range vs incumbents, and the price or volume below which the project is not worth it.
- [ ] **If hardware or physics-limited:** a first-principles feasibility bound on the key performance measure (energy, force, flow, cost floor) with stated assumptions.
- [ ] Product profile and stage plan approved; risk priority rule confirmed.
- [ ] Light project plan in `state.md`: budget, time box, a planned date per gate.
- [ ] Initial risk register from a premortem.
- [ ] Go / no-go / pivot recommendation, decided at the gate.

## Steps

1. **Intake.** One batched intake turn (see `tools/interview-human.md` → Stage 0 intake): the idea or problem in their words, who it is for, where, budget/time/team, must-haves and must-avoids, what success looks like, their name, and preferred pace. Write name and pace to `state.md`.
2. **Separate problem from solution.** Restate the problem in one sentence and confirm. Record any solution they have in mind as a hypothesis, not a requirement.
3. **Profile the product** with `tools/profiling.md`. Propose the profile, stage plan, risk priority rule and a light project plan (budget, time box, planned date per gate, from the intake) with your recommendation; the decider approves. Log in `decisions.md`.
4. **Agree the exit contract** now: propose the default contract above, tailored to the profile; the decider approves or edits.
5. **Follow-up questions** on intent and constraints, in the chosen pace, only where intake left gaps that matter.
6. **Landscape scan** with `tools/research.md`: existing products and workarounds, competitors, adjacent technologies, prior art/patents where relevant, standards and regulations, and (if commercial) pricing. Do this yourself. Summarize in a comparison table with sources.
7. **Feasibility bound** (hardware or physics-limited products): a back-of-envelope calculation of what is physically or economically possible on the key measure. A bound that rules out the idea is a valid and valuable result.
8. **User evidence.** Check what evidence about real users already exists. If the need is not yet grounded in observed behavior:
   - Plan interviews with `tools/user-research.md` (who, how many, script built on past-behavior questions; for commercial products include who pays and who approves purchases).
   - Park as homework (`handoff.md` → Pausing for homework). Typical homework: 5-8 interviews or observations.
   - On resume: the decider names what stood out first; then you cluster and propose need statements.
   - **If findings change the target segment or problem:** ask the decider to confirm the reframe, log it, tag each need's evidence as in-segment or not, and run a targeted landscape scan for the new segment before go/no-go.
   - If the decider cannot reach users, record that as a High risk and an `ASSUMPTION`, and lower confidence in the gate.
9. **Write need statements** (verb-first, solution-free, e.g. "Prevent the drill bit from binding in clay"), each with stakeholder and evidence. Include needs of non-user stakeholders (buyers, maintainers, manufacturers). The decider sets importance (1-5) as one table, before seeing any suggestion of yours.
10. **Outcome and metrics.** Agree the outcome and 1-3 measurable success metrics. Ask who will measure them after release and whether that is funded; record the owner in `state.md`.
11. **Business model hypothesis** (commercial or funded products): who uses, who pays, who approves the purchase, price range vs incumbents (from research), and the kill threshold.
12. **Premortem.** Ask the decider first: "It's a year from now and this failed. Why?" Then add your candidates, labelled `AI-suggested`. The decider rates severity and likelihood as one table. Record in `risks.md` and sanity-check the High count.
13. **Concept of operations (light).** One short narrative of how the product will be used, by whom, in what environment, through its life: for physical products including maintenance and disposal; for software including onboarding, account closure, data export and deletion, and sunsetting.
14. **Go / no-go recommendation.** Summarize the evidence for and against and recommend go, no-go, or pivot, with reasons. This is the content of the gate: at the gate, go = approve (or approve with conditions, e.g. "paid pilot commitment before Stage 4"); pivot = revise or recycle within Stage 0; no-go = kill (set status `killed` and stop).
15. Draft the handoff block, review and gate per SKILL.md, then hand off.

## Deliverable sections (`engineering/00-frame.md`)
1. Handoff block
2. Exit contract with evidence
3. Problem statement (and the original solution hypothesis, labelled)
4. Users, customers and stakeholders (table: role, stake, influence)
5. User evidence summary (interviews/observations; links to `engineering/research/`)
6. Landscape: existing solutions, workarounds, competitors, prior art, standards (table with sources)
7. Feasibility bound (if applicable)
8. Outcome and success metrics (with measurement owner)
9. Business model hypothesis (if commercial or funded)
10. Constraints and preferences (constitution)
11. Concept of operations
12. Product profile and stage plan (mirror of state.md, with rationale)
13. Go / no-go recommendation and decision
14. Sources

## Gate checks (for the reviewer)
- Is every need solution-free and backed by evidence (not just the decider's opinion)?
- Is there at least one source of real-user evidence, or is its absence recorded as a high risk?
- Does the landscape scan include the obvious incumbents and workarounds, with sources?
- Are success metrics measurable and tied to the problem, not to features?
- Does the profile justify any merged or skipped stages?
- Is the go/no-go a recorded human decision?
- If the segment or problem was reframed, was the evidence re-tagged and the landscape re-scanned?
- If commercial: is there a business model hypothesis with a kill threshold, grounded in incumbent pricing?
- How many needs rest only on `[summary]` sources or `ASSUMPTION`?

## Profile adaptations
- **Software:** include analytics, support tickets and app-store reviews as evidence; look at open-source alternatives.
- **Hardware:** include environment of use, physical constraints, supply and manufacturing context, local repair capability; patents matter more; the feasibility bound is mandatory.
- **Service:** map the current journey end to end, including staff and backstage steps.
- **Technology-push:** frame as "who has a problem this technology solves better" and test several candidate markets.
- **Regulated:** identify the regulatory pathway and standards now; flag that formal design controls may start here.
- **Social impact focus (profile):** build the impact table with `tools/social-impact.md` and turn intended impacts into needs and metrics. Developing-world contexts: also local manufacturing and maintenance realities.

## Common failures
- Treating the decider's solution as the problem.
- Interviewing about hypothetical futures ("would you use...?") instead of past behavior.
- Skipping the kill option because effort already went in.
