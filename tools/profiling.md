# Product profiling and stage planning

**When:** Stage 0, after the first intent questions. Revisit whenever the product changes character (e.g. a software product gains hardware, or a safety hazard appears).

**Why:** the stage logic is the same for every product, but the right rigor, tools and gates differ. Mattson and VDI 2221:2019 both define stages by outcomes and expect the process to be configured per project; Ulrich & Eppinger name process variants (market-pull, technology-push, platform, process-intensive, customized, high-risk, quick-build, complex systems).

## Profile dimensions
| Dimension | Values | What it changes |
|---|---|---|
| Type | hardware, software, service, hybrid | Tools, artifacts, build gates |
| Cost of late change | low (ship-and-fix), medium, high (tooling, certification, field recall) | How front-loaded analysis must be; whether later stages can run on predicted values |
| Novelty | market-pull, technology-push, platform/derivative, incremental | Depth of Stage 0 and concept exploration |
| Risk / safety class | low, moderate, safety-critical/regulated | Formality, traceability, FMEA depth, reviews, regulatory warning |
| Team and resources | solo / small / larger; budget; time box | How much can be merged; homework load |
| Volume / scale | one-off, low, high volume; users/transactions | DFM/DFA depth, PVT, scaling and operability |
| Commercial model | personal/internal, commercial, nonprofit/funded | Business model hypothesis in Stage 0; Release depth (billing, onboarding, support) |
| Environment / jurisdiction | where used and sold | Standards, environmental requirements, localization |
| Make, deploy & repair capability | available processes, stack, local skills | DFM, DFX lenses, architecture choices |
| Social impact focus | no / yes | `tools/social-impact.md` in Stages 0, 1, 2-4 and 7 (zero cost when no) |

## Risk classes
- **Low:** failure causes inconvenience or modest financial loss; no personal data beyond basic accounts.
- **Moderate:** failure could cause significant financial loss, privacy harm, or indirect safety effects; handles sensitive personal data; supports (but does not make) safety-relevant decisions. Example: a staffing tool in healthcare is moderate unless it makes staffing decisions automatically. Consequences: threat model mandatory; FMEA on decision logic and critical functions; human confirmation on any safety-relevant action; privacy requirements explicit in Stage 1.
- **Safety-critical / regulated:** see the flag below.

## Procedure
1. Infer a draft profile from what the decider has said and from research. Do not ask for what you can infer.
2. Ask only about dimensions you cannot infer (often: budget/time box, risk tolerance, volume).
3. Propose the profile, a stage plan and the risk priority rule (default in `templates/risks.md`; stricter for moderate or regulated), with reasons, as one recommendation. The decider approves or edits. Log in `decisions.md`; write into `state.md`.

## Stage plan recipes (starting points, not rules)
| Profile | Suggested plan |
|---|---|
| Small software, personal or internal tool | 0, 1, 2, 3+4 merged, 5, 6 light, 7 light |
| Small commercial software, solo or small team | 0, 1, 2, 3+4 merged, 5, 6 full (billing, onboarding, support, terms), 7 light |
| Software, moderate risk or larger team | all 8; threat model mandatory |
| Hardware, low volume / prototype / one-off | 0, 1, 2, 3, 4, 5; 6 light (build and hand over); 7 light |
| Hardware, volume production | all 8 at full depth; EVT/DVT/PVT gates |
| Service | all 8; service blueprint central from Stage 0; Stage 4 = SOPs and training |
| Hybrid (HW + SW + service) | all 8; explicit HW/SW/service allocation in Stage 3 |
| Technology-push | deeper Stage 0 (several candidate markets); Stage 2 includes concepts without the technology |
| Safety-critical / regulated | all 8; full traceability from Stage 1; formal review records; regulatory warning at every gate |

"Light" means: same exit-contract shape, fewer criteria, shorter deliverable. "Merged" means one session runs both stage files with one gate. "Skip" needs a reason in `decisions.md` (e.g. Stage 6 skipped for a personal one-off tool).

## Regulated / safety-critical flag
Set it if any of: potential for injury or death; medical, automotive, aviation, space, rail, nuclear, energy or industrial safety; children's products; handling of sensitive personal, health or financial data at scale; legally required certification. When set:
- Tell the decider plainly: /engineer-it adds rigor but does not replace formal design controls, certification, or a qualified engineer's review and sign-off.
- Identify the applicable standards in Stage 0 research (e.g. ISO 13485 / IEC 62304 for medical, ISO 26262 / ASPICE for automotive) as constraints.
- Keep the full verification matrix and traceability from Stage 1.
