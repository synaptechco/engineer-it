# Stage 1 — Requirements

**Purpose:** turn needs into measurable, verifiable targets before any solution hardens. Every requirement traces to a need and knows how it will be verified.

Sources: Pahl & Beitz task clarification (requirements list), Ulrich & Eppinger needs → metrics → target specs, Mattson's requirements matrix (ideal values, acceptable limits), INCOSE Guide to Writing Requirements, EARS (Mavin), NASA SE Handbook Appendix C, QFD/House of Quality, V-model (plan verification at definition time).

## Inputs
- `engineering/00-frame.md` — handoff block, then needs, constraints, ConOps, landscape.
- `engineering/requirements.md` — Needs table.
- `engineering/risks.md` — open desirability/feasibility risks.

## Tools
- `tools/requirements-writing.md` — EARS templates, quality rules, verification methods.
- `tools/qfd.md` — needs-to-measures relationship matrix (full House of Quality when the profile warrants).
- `tools/research.md` — standards, regulations, competitor benchmark values.
- `tools/interview-human.md` — values, priorities and limits.

## Default exit contract (tailor with the decider)
- [ ] Every need has at least one requirement; every requirement traces to a need (or to a standard/constraint).
- [ ] Each requirement has a measure with units, ideal value and acceptable range, priority, rationale, verification method (A/I/D/T) and acceptance criterion.
- [ ] Requirements pass the quality rules (necessary, unambiguous, singular, feasible, verifiable, solution-free unless a constraint).
- [ ] Competitor/benchmark values recorded for key measures (where they exist).
- [ ] Applicable standards and regulations turned into requirements or constraints.
- [ ] Non-functional coverage checked (see checklist in `tools/requirements-writing.md`).
- [ ] Key success measures (3-7) approved by the decider.
- [ ] TBDs converted to TBRs with an owner and date.
- [ ] ConOps updated if requirements work changed the picture.

## Steps

1. **Orient and confirm needs.** Walk the decider through the Needs table briefly. Fix anything stale.
2. **Human first.** Ask the decider to list the measures they personally care about most ("how would you tell a great version from a poor one?"). Record them.
3. **Translate needs to measures.** For each need, propose one or more measurable performance measures with units. Use `tools/qfd.md` to build the need × measure relationship matrix and catch needs with no strong measure, and measures that serve no need.
4. **Benchmark.** Research how existing solutions perform on the key measures (`tools/research.md`). Record values with sources. This anchors realistic ideal and acceptable values.
5. **Write requirements** using `tools/requirements-writing.md` (EARS where behavior is conditional). Put them in `requirements.md`. Keep requirements solution-free unless they are genuine constraints from Stage 0: turn each row of `requirements.md` → Constraints into a requirement with `Origin: constraint`.
6. **Set values with the decider.** For each key measure: propose ideal value and acceptable range with rationale (benchmarks, physics, user evidence). The decider sets or adjusts; priorities (must/should/could) are theirs.
7. **Plan verification now.** Assign each requirement a method (analysis, inspection, demonstration, test) and an acceptance criterion. If you cannot say how to verify it, rewrite it.
8. **Gap check.** For physical products, walk the Pahl & Beitz requirements checklist in `tools/requirements-writing.md` too. Run the non-functional checklist (lifecycle, environment, safety, security, privacy, reliability, maintainability, regulatory, cost, sustainability, accessibility, manufacturability/operability, disposal). Present AI-generated candidate requirements as a gap list labelled `AI-suggested`; the decider accepts, edits or rejects each. Log rejections briefly.
9. **Quality pass.** Check every requirement against the rules. Fix ambiguity ("fast", "user-friendly", "robust"), compound statements, and hidden solutions.
10. **Key success measures.** Propose 3-7; the decider chooses and approves.
11. **Update risks** for requirements that are hard to meet, conflicting (note contradictions for TRIZ in Stage 2), or rest on assumptions.
12. Review and gate, then hand off.

## Deliverable sections (`engineering/01-requirements.md`)
1. Handoff block
2. Exit contract with evidence
3. Summary: counts by priority, key success measures, biggest tensions
4. Needs → measures matrix (QFD) and notes
5. Benchmark table with sources
6. Standards and regulations mapped to requirements
7. Conflicts and trade-offs between requirements (inputs for Stage 2)
8. Gap check results (accepted / rejected AI suggestions)
9. TBR list with owners
10. Sources
(The requirements themselves live in `engineering/requirements.md`.)

## Gate checks (for the reviewer)
- Sample 10 requirements (or all if fewer): are they singular, unambiguous, verifiable, solution-free, traced, with units and acceptance criteria?
- Any need without a requirement? Any requirement without a parent?
- Are values justified (benchmark, physics, user evidence) rather than invented?
- Are AI-suggested requirements labelled until accepted?
- Are key success measures approved by the decider?

## Profile adaptations
- **Software:** include quality attributes (latency, availability/SLOs, security, privacy, data retention, accessibility), and integration requirements. User stories may exist alongside shall-statements but still need acceptance criteria.
- **Hardware:** environmental (temperature, ingress, shock, vibration), mass/size, power, materials, safety standards, manufacturing volume and unit cost targets.
- **Service:** response times, service levels, staff skills, capacity, failure recovery, customer effort.
- **Regulated:** trace each regulatory clause to requirements; keep the full verification matrix from here on.
- **Social impact focus:** turn chosen impacts into requirements per `tools/social-impact.md`.
- **Small/light profile:** a lean list (10-30 requirements) is fine; keep traceability and verification method anyway.

## Common failures
- Writing the chosen solution into requirements.
- Unmeasurable adjectives.
- Leaving verification until Stage 5.
- Letting the AI produce the requirement set instead of a gap list (LLM requirement sets are narrower than human ones).
