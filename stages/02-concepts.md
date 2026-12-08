# Stage 2 — Concepts

**Purpose:** explore the solution space widely, then converge on one concept with evidence that people want it and that it can work. Keep the rejected alternatives and the reasons.

Sources: Pahl & Beitz conceptual design (abstraction, function structure, working principles, concept variants), morphological analysis, TRIZ, Ulrich & Eppinger concept generation/selection/testing, Pugh controlled convergence, Mattson's evaluation matrix and Concept Development ("desirability demonstrated"), Torres (≥3 solutions, assumption tests), brainstorming research (individual generation beats group), LLM fixation research (titles → diversify → expand, heterogeneous lenses).

## Inputs
- `engineering/01-requirements.md` — handoff block, conflicts/trade-offs section.
- `engineering/requirements.md` — needs, key success measures, requirements.
- `engineering/00-frame.md` — landscape (existing solutions), constraints.
- `engineering/risks.md`.

## Tools
- `tools/function-decomposition.md` — function structure, function-means tree, morphological chart.
- `tools/ideation.md` — divergent generation protocol (uses `third_party/claude-creativity`, `third_party/brainstorming`).
- `tools/triz.md` — resolving the contradictions from Stage 1.
- `tools/concept-selection.md` — Pugh screening rounds, weighted scoring.
- `tools/prototyping.md` — purpose-driven prototypes and concept tests.
- `tools/research.md` — prior art for promising principles.
- `tools/risk-analysis.md` — assumption mapping, premortem on finalists.

## Default exit contract (tailor with the decider)
- [ ] Essential problem stated abstractly (solution-neutral) and function structure built.
- [ ] Concept set generated with the decider contributing first, plus several AI lenses; all concepts recorded with IDs.
- [ ] Contradictions from Stage 1 addressed (TRIZ or explicit trade-off).
- [ ] At least three genuinely different concepts carried into selection.
- [ ] Selection criteria and weights set by the decider before scoring.
- [ ] Screening and scoring matrices recorded; decider's scores entered before AI scores were shown.
- [ ] Riskiest assumptions of the leading concept(s) tested against pass criteria set in advance (prototype, concept test, analysis or user test).
- [ ] Predicted values for each key success measure, for each finalist, from a stated model (calculation, simulation, benchmark scaling or prototype result), compared with the acceptable range.
- [ ] Selected concept with rationale; rejected alternatives and reasons logged in `decisions.md`.
- [ ] Targets set in `requirements.md` for the selected concept.

## Steps

1. **Abstract the problem.** Strip the requirements to the essential problem in one solution-neutral sentence (Pahl & Beitz). Confirm with the decider.
2. **Function structure.** Decompose the overall function into sub-functions (flows of material, energy, information for physical products; user tasks and system functions for software/services) using `tools/function-decomposition.md`. Review with the decider.
3. **Human first.** Ask the decider for their own concept ideas, however rough, before showing any of yours. Record each as a concept (C-IDs, origin `human`). Also record existing solutions from Stage 0 as reference concepts.
4. **Divergent generation** with `tools/ideation.md`: run several deliberately different lenses (morphological combination of sub-function means, TRIZ for contradictions, analogies from other domains, claude-creativity techniques, persona sampling), using the titles → diversify → expand pattern. Show the full set unranked, with origins labelled.
5. **Build on each other.** Ask the decider which ideas spark something; combine and extend. Add hybrids. Aim for breadth before any judgment.
6. **Criteria and weights.** Derive selection criteria from the key success measures and top risks. The decider sets the weights *before* anything is scored. Log them.
7. **Screening (Pugh).** With `tools/concept-selection.md`: pick a datum (often the best existing solution), have the decider rate +/S/– first, then show your ratings. Disagreements are the discussion agenda. Improve weak concepts by borrowing strengths from others; drop clear losers; repeat 2-3 rounds (controlled convergence). Log dropped concepts with reasons.
8. **Prior art check** on the leading concepts (`tools/research.md`): does it exist already? any patents in the way? known failure history?
9. **Test riskiest assumptions.** For the top 2-3 concepts, map assumptions (desirability, feasibility, viability, usability) and pick the riskiest. Choose the cheapest test that answers each (`tools/prototyping.md`): sketch or storyboard test with users, looks-like/works-like prototype, quick analysis or simulation, landing page, Wizard-of-Oz. Set pass criteria **before** running. Physical or user tests become homework.
10. **Predict performance.** For each finalist, build the simplest model that predicts each key success measure (Mattson's product models): first-principles calculation, scaling from a benchmark, a quick simulation, or a prototype measurement. State the model and its assumptions. Do this yourself; ask the decider only for inputs you cannot find. A finalist predicted outside an acceptable range is either improved, dropped, or kept with a logged decision.
11. **Scoring.** Weighted scoring of finalists using the predictions and test evidence; decider scores first. Where cost is a key measure, offer the technical/economic evaluation in `tools/concept-selection.md`.
12. **Select.** Recommend a concept with rationale; the decider decides. Write the decision entry with all alternatives and why they lost. Note conditions under which a rejected concept should be revisited.
13. **Set targets and record predictions.** Fill the Target column in `requirements.md` for the selected concept (between ideal and acceptable), and its Predicted column with the Stage 2 predictions (marked "concept-level"). Update risks.
14. Review and gate, then hand off.

## Deliverable sections (`engineering/02-concepts.md`)
1. Handoff block
2. Exit contract with evidence
3. Essential problem and function structure (diagram or indented list)
4. Concept catalogue: every concept with ID, one-line description, sketch/description, origin (human / AI lens / existing)
5. Morphological chart
6. Contradictions and TRIZ results
7. Criteria and weights (decider-set, dated)
8. Screening rounds (Pugh matrices) and what changed each round
9. Assumption tests: plan, pass criteria, results
10. Predicted performance of finalists vs targets (model, assumptions, values)
11. Scoring matrix and selection rationale
12. Selected concept description, with sketches/diagrams
13. Rejected alternatives and revisit conditions (summary; full entries in decisions.md)
14. Sources

## Gate checks (for the reviewer)
- Were at least three genuinely different concepts compared (not variants of one)?
- Did the decider contribute ideas, weights and scores before seeing the AI's?
- Were pass criteria for tests set before the tests ran?
- Is desirability supported by evidence from real users (or its absence flagged as a risk)?
- Are rejected alternatives and reasons recorded?
- Do targets sit within the acceptable ranges from Stage 1?
- Does each finalist have predicted values for the key success measures, with a stated model? Is the selected concept predicted within range?

## Profile adaptations
- **Software:** concepts may be interaction models, architectures or business models; clickable prototypes and Wizard-of-Oz tests are cheap; include build-vs-buy and open-source options.
- **Hardware:** works-like and looks-like prototypes separately; physics calculations as cheap feasibility tests; consider manufacturing process early for each concept.
- **Service:** concepts as alternative journeys or operating models; test with role-play or a concierge pilot; draft a service blueprint for finalists (`tools/service-blueprint.md`).
- **Social impact focus:** run a concept-level social impact effects analysis (`tools/social-impact.md`) on the finalists before selection.
- **Technology-push:** include concepts that use the technology differently, and at least one that does not use it at all.

## Common failures
- Selecting in one shot with a weighted matrix (Mattson: the matrix doesn't make decisions; use repeated rounds).
- AI ideas anchoring the decider before they contribute.
- All concepts sharing one working principle.
- Throwing away the losing concepts' reasoning.
