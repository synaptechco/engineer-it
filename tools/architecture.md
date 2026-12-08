# Architecture

**When:** Stage 3. Also when a later stage must change structure (then reopen Stage 3).

Sources: Ulrich & Eppinger product architecture (modular vs integral, chunks, interactions), Pahl & Beitz embodiment (clarity, simplicity, safety), ISO 15288 architecture definition, NASA PDR (allocated baseline, interface control documents), C4 model for software, ADRs (Nygard), trade studies.

## 1. Decompose
- Group functions from the function structure into **elements** (chunks, subsystems, modules, services, service elements). Each element has one clear responsibility.
- Consider **modular** (one function per element, clean interfaces: easier change, variety, parallel work, outsourcing) vs **integral** (functions shared across elements: better performance, size, cost at volume). Choose per product goals.
- Software: context → containers (apps, services, data stores) → components; decide monolith vs services by team size and change pattern, not fashion.
- Service: frontstage roles, backstage roles, support systems, physical evidence (see `service-blueprint.md`).
- Note make/buy/reuse per element.

## 2. Allocate requirements
- For each requirement, the element(s) responsible. Fill "Allocated to" in `requirements.md`.
- Split system requirements into **derived requirements** with budgets: mass, power, cost, latency, error rate, staff time. Budget totals must meet the system requirement with margin.
- Elements with no requirement are suspicious (gold-plating) or reveal a missing requirement.

## 3. Interfaces
List every interface:
| I-ID | Between | Type (mechanical, electrical, thermal, fluid, data/API, human, organizational) | What crosses (and direction) | Key parameters | Owner | Status |
|---|---|---|---|---|---|---|
Specify **critical interfaces** (those that are hard to change, cross team/supplier boundaries, or carry safety functions) in enough detail that both sides can be built independently: dimensions and tolerances, connectors and pinouts, protocols, message schemas, timing, error behavior, versioning.

## 4. Trade studies
For close or high-impact choices:
1. Define options (≥2, including the "obvious" one).
2. Criteria from requirements and risks; weights from the decider.
3. Evidence per option (analysis, benchmarks, spikes).
4. Score (use `concept-selection.md` weighted scoring), check sensitivity.
5. Record as an ADR.

## 5. ADR format (in `decisions.md`)
Use the decision log template; title "ADR: <decision>". Must include context, options considered, decision, consequences (positive and negative), and which requirements/interfaces it affects.

## 6. Embodiment checks (Pahl & Beitz)
- **Clarity:** each function has an unambiguous carrier; load paths, data paths and responsibilities are clear.
- **Simplicity:** fewest elements and interfaces that do the job.
- **Safety:** direct safety by design first, then protective measures, then warnings.

## Human / AI split
- Human: picture of the structure and biggest worry (asked first), weights, final architecture decisions.
- AI: candidate decompositions, allocation tables, interface lists, budgets, trade-study evidence, ADR drafting, consistency checks (every requirement allocated; budgets add up).

## Pitfalls
- Architecture mirroring the org chart by accident.
- Interfaces discovered at integration.
- Budgets without margin.
