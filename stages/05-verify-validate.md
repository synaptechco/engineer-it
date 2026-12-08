# Stage 5 — Verify and validate

**Purpose:** prove the product was built right (verification: meets every requirement) and that it is the right product (validation: works for real users in the real environment, as the ConOps described).

Sources: V-model right side, NASA Phase D (SIR, TRR, SAR), INCOSE/ISO 15288 verification and validation processes (analysis, inspection, demonstration, test; qualification vs acceptance), Mattson System Refinement (measured values vs targets), NN/g usability testing (small iterative rounds), hardware DVT, software beta/release candidate, SLO validation.

## Inputs
- `engineering/04-detail.md` — handoff block, artifact index, test procedures index.
- `engineering/requirements.md` — verification matrix, targets, predicted values.
- `engineering/00-frame.md` — ConOps, users, success metrics.
- `engineering/risks.md`.

## Tools
- `tools/verification.md` — running and recording verification; usability testing; validation trials.
- `tools/build-gates.md` — DVT and software/service analogs.
- `tools/user-research.md` — validation sessions with users.
- `tools/risk-analysis.md` — updating risks from test findings.
- `tools/tolerance-doe.md` — DOE for tuning, if tests show sensitivity.

## Default exit contract (tailor with the decider)
- [ ] Integration complete: all elements assembled/deployed together per the architecture.
- [ ] Every requirement has verification evidence via its stated method, linked in the verification matrix.
- [ ] Measured values recorded; each key success measure meets target, or a waiver/redesign decision is logged.
- [ ] Validation with real users in a realistic environment against the ConOps; findings recorded.
- [ ] Usability testing done in iterative rounds where people interact with the product.
- [ ] Discrepancies logged, dispositioned (fix / waive / defer) by the decider, and fixes re-verified.
- [ ] Certification or compliance evidence gathered where the profile requires it.
- [ ] Risks updated from findings.

## Steps

1. **Orient** on the verification matrix. Confirm with the decider what can be verified in-session (analysis, inspection, code tests, simulations) and what needs physical work or users (homework).
2. **Plan the campaign.** Order verification bottom-up (unit → subsystem → system), cheapest and riskiest first. Produce a test schedule and data-recording templates. For hardware, define the DVT build (`tools/build-gates.md`).
3. **Run what you can.** Analyses, inspections of artifacts, automated software tests, simulations. Record results and evidence links in the verification matrix.
4. **Homework for the rest.** Physical tests, field trials, user sessions: give the decider precise procedures and templates; park the stage; collect results on return.
5. **Record measured values** in `requirements.md` and compare with targets and acceptable ranges.
6. **Discrepancies.** For every failure: log it, analyze root cause with the decider, propose fix/waive/defer. The decider decides. Fixes that touch earlier stages follow SKILL.md "Upstream changes". Re-verify after fixes.
7. **Validate.** Plan validation with `tools/user-research.md` and `tools/verification.md`: real users, real tasks, realistic environment, against the ConOps and success metrics. Usability rounds of about 5 users per user group, fix, repeat. The decider reads raw findings first, then you synthesize.
8. **Compliance evidence** where needed (test reports, certifications, accessibility audits, security testing).
9. **Update risks** with new findings; close those verified.
10. Review and gate, then hand off.

## Deliverable sections (`engineering/05-verify-validate.md`)
1. Handoff block
2. Exit contract with evidence
3. Verification summary: counts passed/failed/waived by level and method
4. Key success measures: target vs predicted vs measured
5. Test reports index (links)
6. Validation findings (users, environment, tasks, results, quotes with consent)
7. Usability rounds and changes made
8. Discrepancy log and dispositions
9. Compliance evidence
10. Sources

## Gate checks (for the reviewer)
- Does every requirement have evidence via its stated method? Any marked verified without evidence?
- Do measured values meet targets, and are waivers decided by the decider with rationale?
- Was validation done with real users in a realistic setting (not only by the team)?
- Were fixes re-verified?
- Are verification and validation kept distinct?

## Profile adaptations
- **Software:** automated test suites, staging environment, load and security tests, beta or release candidate with real users, SLO measurement; accessibility checks.
- **Hardware:** DVT on production-intent parts and processes; environmental, reliability (accelerated life), safety and certification tests; qualification (design) vs acceptance (each unit).
- **Service:** pilot with real customers and staff; measure service levels, errors, customer effort; adjust SOPs.
- **Regulated:** formal verification and validation protocols and reports; traceability matrix complete.

## Common failures
- Treating verification as validation (passing specs, failing users).
- Testing only the happy path.
- Waiving failures informally.
