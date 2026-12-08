# Stage 3 — Architecture

**Purpose:** fix the structure of the product and its interfaces, allocate every requirement to a part, and plan verification at each level, so detail work can proceed with clear design-to specifications.

Sources: Pahl & Beitz embodiment design (preliminary → definitive layout; clarity, simplicity, safety), Ulrich & Eppinger system-level design and product architecture (modular vs integral), V-model and NASA Phase B / PDR (allocated baseline, interface control documents), ISO 15288 architecture definition, trade studies, ADRs, threat modeling, system-level DFMEA.

## Inputs
- `engineering/02-concepts.md` — handoff block, selected concept, rejected alternatives.
- `engineering/requirements.md` — requirements with targets.
- `engineering/risks.md`.
- `engineering/00-frame.md` — constraints, ConOps.

## Tools
- `tools/architecture.md` — decomposition, allocation, interfaces, trade studies, ADRs.
- `tools/embodiment.md` — **hardware and hybrids:** preliminary → definitive layout, embodiment rules, principles and checklist (Pahl & Beitz).
- `tools/risk-analysis.md` — system-level FMEA, fault tree for top hazards.
- `tools/threat-modeling.md` — for anything with software, data or connectivity.
- `tools/verification.md` — verification planning (levels, methods, matrix).
- `tools/dfx.md` — early design-for-X decisions that fix structure.
- `tools/prototyping.md` — architecture spikes and integration prototypes.

## Default exit contract (tailor with the decider)
- [ ] Product decomposed into subsystems/modules/service elements with a clear responsibility for each.
- [ ] Every active requirement allocated to at least one element (Allocated to column filled), with derived requirements where needed.
- [ ] Interfaces listed (I-IDs) with what flows across each, owner, and key parameters; critical interfaces specified.
- [ ] Key architecture decisions recorded as ADRs with alternatives (including a trade study where options were close).
- [ ] Hardware/software/service split decided where relevant.
- [ ] **Physical products:** definitive layout produced via `tools/embodiment.md` (layout alternatives sized and selected, checklist run, disturbing factors checked, preliminary parts list).
- [ ] System-level risk analysis done (FMEA and/or threat model); high risks have planned actions.
- [ ] Technology maturity of each critical element assessed; immature ones have a de-risking plan.
- [ ] Verification plan: every requirement has a planned V-ID with level and method.
- [ ] Predicted values for key measures (from first-order analysis) recorded.

## Steps

1. **Orient** on the selected concept and its rejected alternatives.
2. **Human first on structure.** Ask the decider how they picture the product breaking into parts, and which part worries them most.
3. **Decompose** with `tools/architecture.md`: propose 1-2 candidate decompositions (e.g. modular vs integral, monolith vs services, in-house vs outsourced service element). Discuss trade-offs (change, variety, standardization, performance, cost, team structure).
4. **Allocate requirements.** Map every requirement to elements; write derived requirements for elements where a system requirement splits (e.g. mass budget per subsystem, latency budget per service). Update `requirements.md`.
5. **Define interfaces.** List every interface (mechanical, electrical, data/API, human, organizational) with I-IDs. Specify the critical ones in enough detail that two people could build either side independently.
6. **Trade studies** for close decisions: criteria from requirements, weights from the decider, options scored with evidence. Record each as an ADR in `decisions.md`.
7. **Technology maturity.** Rate each critical element's readiness (proven / adapted / new). Plan spikes or prototypes for new ones; these may become homework.
8. **Embodiment (physical products).** Run `tools/embodiment.md` for the physical elements: preliminary layouts of the main function carriers, selection, auxiliary functions, definitive layout, embodiment checklist, check for disturbing factors. Its sizing calculations feed the Predict step.
9. **Early DFX.** Apply the structure-fixing parts of `tools/dfx.md` (part count, modularity for service and upgrade, standard parts, deployability).
10. **Risk analysis.** System-level FMEA via `tools/risk-analysis.md` and, if software/data/connectivity is involved, `tools/threat-modeling.md`. Decider rates severity first. Update `risks.md`.
11. **Predict.** Refine the Stage 2 concept-level predictions with first-order analysis or estimates per element (budgets, back-of-envelope physics, load estimates); update the Predicted column and state the model. Flag any key measure predicted outside its acceptable range: that is a gate blocker or a loop-back.
12. **Verification plan** with `tools/verification.md`: add V-rows to the verification matrix for every requirement (level, method, outline procedure).
13. Review and gate, then hand off.

## Deliverable sections (`engineering/03-architecture.md`)
1. Handoff block
2. Exit contract with evidence
3. Architecture overview (block diagram or structured description) and rationale
4. Element list with responsibilities
5. Embodiment: layout alternatives, definitive layout, checklist findings, preliminary parts list (physical products)
6. Requirement allocation summary and derived requirements
7. Interface list and critical interface specifications
8. Architecture decisions (ADR summaries; full entries in decisions.md) and trade studies
9. Technology maturity and de-risking plan
10. Risk analysis summary (FMEA / threat model highlights)
11. Predicted performance vs targets
12. Verification plan summary
13. Sources

## Gate checks (for the reviewer)
- Any requirement unallocated? Any element with no requirement?
- Are critical interfaces specified enough to build both sides independently?
- Are predicted values within acceptable ranges, with method stated?
- Do ADRs record alternatives and the decider's choice?
- Does every requirement have a planned verification row?
- Are new-technology risks paired with a de-risking plan?
- Physical products: is there a definitive layout with sized main function carriers, a completed embodiment checklist, and a disturbing-factors check?

## Profile adaptations
- **Software:** C4-style context/container/component views, data model, API contracts, deployment topology, SLO budgets, build-vs-buy per component, threat model mandatory.
- **Hardware:** embodiment workflow (`tools/embodiment.md`) is the core of this stage; mass/power/thermal/cost budgets, mechanical/electrical interfaces, make-vs-buy, manufacturing process selection per part; consider looks-like/works-like integration prototype.
- **Service:** service blueprint (frontstage, backstage, support processes, evidence) as the architecture; roles and handoffs as interfaces; systems and tools per touchpoint.
- **Hybrid:** explicit HW/SW boundary and interface (protocols, update strategy); allocate each requirement to HW, SW or service element.
- **Merged 3+4 (small software):** keep the decomposition and interfaces brief, then continue straight into Stage 4.

## Common failures
- Interfaces left implicit until integration.
- Choosing architecture by habit instead of requirements.
- No predicted values, so problems surface only at test.
