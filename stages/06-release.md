# Stage 6 — Release

**Purpose:** show the product can be produced, delivered or operated repeatedly, at quality and at rate, and launch it with support in place.

Sources: Ulrich & Eppinger Production Ramp-Up and Production Approval, Mattson Producibility Refinement and 20 Questions Level IV (packaging, service, disposal), hardware PVT → mass production, Stage-Gate Launch, NASA ORR/FRR, software staged rollout (canary, feature flags, error budgets), service launch readiness.

## Inputs
- `engineering/05-verify-validate.md` — handoff block, open discrepancies and waivers.
- `engineering/04-detail.md` — artifact index.
- `engineering/requirements.md`, `engineering/risks.md`.
- `engineering/00-frame.md` — success metrics, constraints.

## Tools
- `tools/build-gates.md` — PVT and release analogs.
- `tools/risk-analysis.md` — process FMEA (PFMEA), launch premortem.
- `tools/dfx.md` — design for service, sustainability, end of life.
- `tools/verification.md` — acceptance testing of produced units / deployments.

## Default exit contract (tailor with the decider)
- [ ] Production / deployment / operating process validated at intended rate and quality (PVT yield, pipeline reliability, or service capacity).
- [ ] Process risks analyzed (PFMEA or operational risk review); High items closed with verified actions.
- [ ] Acceptance tests defined and run on production units / deployments.
- [ ] Support in place: documentation, training, service and spares, on-call/runbooks, customer support path.
- [ ] Rollout plan with rollback or recall plan, tested where possible.
- [ ] Launch success metrics and monitoring in place (tie to Stage 0 metrics).
- [ ] Legal/compliance items for launch complete (labelling, certifications, terms, privacy).
- [ ] Decider's production/launch approval recorded.

## Steps

1. **Orient** on what is left open from Stage 5 (waivers, deferred discrepancies). Agree with the decider whether any blocks release.
2. **Process readiness.** Hardware: plan PVT on the production line (`tools/build-gates.md`), supplier readiness, quality plan, PFMEA. Software: deployment pipeline, environments, observability, feature flags, backups and restore test. Service: staffing, scheduling, tools, SOP dry runs at capacity.
3. **Process risk analysis** (`tools/risk-analysis.md` PFMEA or operational premortem). Decider rates severity first.
4. **Acceptance testing** for produced units or deployments (`tools/verification.md`).
5. **Support and lifecycle** with `tools/dfx.md`: manuals, training, service plan, spares, warranty, update strategy, end-of-life and disposal/recycling where relevant.
6. **Rollout plan.** Staged release (pilot market, canary percentage, limited service area), with go/rollback criteria set in advance; rollback or recall plan rehearsed where possible.
7. **Monitoring.** Instrument the Stage 0 success metrics and key operational measures; define who watches what, and when Stage 7 will run.
8. **Launch checklist** (legal, compliance, labelling, pricing, communications) reviewed with the decider.
9. Physical production runs, supplier visits and pilot launches are homework.
10. Review and gate (production/launch approval), then hand off.

## Deliverable sections (`engineering/06-release.md`)
1. Handoff block
2. Exit contract with evidence
3. Release readiness summary (process, acceptance, support, compliance)
4. Production / deployment / operating process description and validation results
5. PFMEA / operational risk summary
6. Acceptance test results
7. Support and lifecycle plan
8. Rollout and rollback/recall plan
9. Monitoring plan and Stage 7 trigger (date or data threshold)
10. Launch checklist
11. Sources

## Gate checks (for the reviewer)
- Is rate and quality demonstrated, not assumed?
- Is rollback/recall planned with criteria set in advance?
- Are Stage 0 success metrics actually instrumented?
- Are waivers from Stage 5 consciously accepted by the decider for launch?

## Profile adaptations
- **Software:** canary or phased rollout, error budgets, incident response, data migration rehearsal.
- **Hardware:** PVT quantity and yield targets, first-article inspection, packaging and drop tests, logistics, certification marks.
- **Service:** soft launch, capacity ramp, customer communication, feedback channels.
- **Light profile:** a short readiness checklist and a staged rollout may be enough.

## Common failures
- Launching without a way back.
- No instrumentation, so Stage 7 has nothing to learn from.
