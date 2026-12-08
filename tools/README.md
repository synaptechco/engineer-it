# Tool index

Load only what the current stage calls for. Each tool says: when to use it, inputs, procedure, outputs, how to split the work between human and AI, and pitfalls.

| Tool | Use in stages | What it produces |
|---|---|---|
| `writing-style.md` | all (read at orient) | House writing rules + humanizer patterns for every message and deliverable |
| `interview-human.md` | all | Decisions and values from the decider (one-at-a-time or batched) |
| `profiling.md` | 0 (revisit any) | Product profile and tailored stage plan |
| `research.md` | 0, 1, 2, 7 | Landscape scans, benchmarks, prior art, standards, with sources |
| `user-research.md` | 0, 2, 5, 7 | Interview/observation plans, scripts, synthesis into needs |
| `requirements-writing.md` | 1 (updates later) | Verifiable requirements (EARS + quality rules), verification methods |
| `qfd.md` | 1 | Needs × measures matrix; optional full House of Quality |
| `function-decomposition.md` | 2, 3 | Function structure, function-means tree, morphological chart |
| `ideation.md` | 2 (any divergent step) | Broad, diverse concept sets with low fixation |
| `triz.md` | 2, 3, 4 | Resolutions of technical/physical contradictions |
| `concept-selection.md` | 2, 3 | Pugh screening rounds, weighted scoring, selection record |
| `prototyping.md` | 2, 3, 4 | Purpose-driven prototype and test plans |
| `architecture.md` | 3 | Decomposition, allocation, interfaces, trade studies, ADRs |
| `embodiment.md` | 3 (physical products) | Preliminary → definitive layout; embodiment rules, principles, checklist |
| `risk-analysis.md` | 0, 2, 3, 4, 6, 7 | Premortems, assumption maps, FMEA, fault trees, postmortems |
| `threat-modeling.md` | 3, 4 | Security/privacy threats and mitigations |
| `dfx.md` | 3, 4, 6 | Design-for-X findings (manufacture, assembly, service, reliability, sustainability, operability) |
| `tolerance-doe.md` | 4, 5 | Tolerance stack-ups; design of experiments plans |
| `verification.md` | 3, 4, 5, 6 | Verification matrix, test procedures, usability and validation plans |
| `build-gates.md` | 4, 5, 6 | EVT/DVT/PVT plans and software/service release analogs |
| `social-impact.md` | 0, 1, 2-4, 7 (only if profile sets social impact focus) | Impact table, impact requirements, social impact effects analysis |
| `service-blueprint.md` | 0, 2, 3, 4 (services/hybrids) | Frontstage/backstage blueprint |

## Universal rules for every tool
- **Human first** on anything that anchors: ideas, weights, scores, severity ratings.
- **AI does the structure:** builds the table, enforces method rules, fills candidates (labelled `AI-suggested`), checks arithmetic and consistency.
- **Results go into records** (`requirements.md`, `decisions.md`, `risks.md`) or the stage deliverable, never only into chat.
