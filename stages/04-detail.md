# Stage 4 — Detail

**Purpose:** produce transferable information: everything needed for someone else to build, deploy or operate the product as intended without further help from the designers. Close high-priority risks with verified actions.

Sources: Pahl & Beitz detail design (production documents), Mattson's Subsystem Engineering ("transferable artifacts approved"), Ulrich & Eppinger detail design and DFX, NASA Phase C / CDR (product baseline), AIAG-VDA FMEA 7 steps, Boothroyd-Dewhurst DFA, tolerance analysis, DOE, design docs/code review for software, EVT for hardware.

## Inputs
- `engineering/03-architecture.md` — handoff block, elements, interfaces, verification plan.
- `engineering/requirements.md` — allocated and derived requirements, predicted values.
- `engineering/risks.md`.
- `engineering/decisions.md` — architecture ADRs.

## Tools
- `tools/risk-analysis.md` — design FMEA (detail level), fault tree analysis.
- `tools/dfx.md` — DFM, DFA, design for reliability, service, sustainability, cost; software operability.
- `tools/tolerance-doe.md` — tolerance stack-ups and design of experiments (hardware/process).
- `tools/threat-modeling.md` — revisit at detail level for software.
- `tools/prototyping.md` — EVT builds, engineering prototypes.
- `tools/build-gates.md` — EVT entry/exit and software/service analogs.
- `tools/verification.md` — detail the test procedures.

## Default exit contract (tailor with the decider)
- [ ] Each element detailed to the build-ready level the profile needs (see "Transferable artifacts" below).
- [ ] Interfaces implemented as specified, or changes logged and propagated.
- [ ] Detail-level FMEA (and threat model for software) done; every High-priority item has an action whose effectiveness is verified (not just planned).
- [ ] DFX passes done and recorded, with resulting changes.
- [ ] Predicted values updated from detail analysis; all key measures predicted within acceptable range or decision logged.
- [ ] Test procedures written for every verification row.
- [ ] Engineering prototype / first working build exists and has passed smoke checks (EVT or software alpha), where the profile calls for it.
- [ ] Transferable artifacts reviewed by the decider (and by a builder/manufacturer/operator if available).

## Transferable artifacts (pick per profile)
- **Hardware:** part drawings with tolerances, 3D CAD, assembly drawings and instructions, BOM with suppliers and costs, schematics and PCB files, firmware, materials and finishes, test fixtures, packaging.
- **Software:** source code in version control, design docs/RFCs for non-trivial components, API specifications, data schemas and migrations, infrastructure-as-code, CI/CD pipeline, runbooks, security controls, SBOM.
- **Service:** service blueprint at operational detail, SOPs and scripts, role descriptions and training material, tool configurations, service levels, escalation paths.

## Steps

1. **Orient** on architecture and interfaces. Agree with the decider which elements are detailed in this session and which (if any) are produced outside it (e.g. by a contractor) — those need acceptance criteria instead.
2. **Detail element by element.** For each element: propose the detailed design, discuss key choices with the decider, produce the artifacts. For code, write it in the repository; for hardware, produce drawings/specs as text, CAD instructions or files the decider's tools can use; for services, write SOPs and scripts.
3. **Keep interfaces honest.** Any change to an interface: log a decision, update the interface list, mark affected items stale, follow SKILL.md "Upstream changes".
4. **DFX passes** with `tools/dfx.md`: run the relevant lenses, record findings and changes.
5. **Analysis.** Tolerance stacks, stress/thermal estimates, performance/load estimates, cost roll-up. Plan DOEs where a process or design parameter must be tuned. Update the Predicted column.
6. **Detail FMEA / threat model** with `tools/risk-analysis.md` and `tools/threat-modeling.md`. The decider rates severity; you propose, labelled. For each High item: define an action, then verify its effect (analysis, test, review). Record evidence in `risks.md`.
7. **First build.** Where the profile needs it, plan and run an engineering build (EVT) or software alpha (`tools/build-gates.md`). Physical builds are homework for the decider; give them a build plan and a results template.
8. **Write test procedures** for every V-row (`tools/verification.md`): setup, steps, data to record, pass criterion from `requirements.md`.
9. **Transferability review.** Ask: could someone else build/deploy/operate this from these artifacts alone? If a builder, manufacturer or operator is available, their review is homework. List gaps and close them.
10. Review and gate, then hand off.

## Deliverable sections (`engineering/04-detail.md`)
1. Handoff block
2. Exit contract with evidence
3. Artifact index (every transferable artifact with location, version, status)
4. Element detail summaries and key design choices
5. Interface implementation status and changes
6. DFX findings and changes
7. Analysis results and updated predictions vs targets
8. FMEA / threat model summary and verified actions
9. First build / alpha results
10. Test procedures index
11. Transferability review findings
12. Sources

## Gate checks (for the reviewer)
- Does every element have its artifacts at the stated level? Could a third party build from them?
- Are all High-priority risks closed by verified actions (evidence linked), not by plans?
- Do predictions still meet targets? Any silent drift from Stage 3?
- Does every verification row have a written procedure?
- Were interface changes logged and propagated?

## Profile adaptations
- **Software, small team:** design docs only where a decision is hard to reverse; code review and automated tests are part of detail; threat model and runbook are not optional.
- **Hardware:** DFM/DFA reviews with the intended manufacturer where possible; tolerance analysis on critical fits; EVT build quantity sized per `tools/build-gates.md`.
- **Service:** pilot the SOPs with real staff in a dry run; measure step times.
- **Social impact focus:** update the social impact effects analysis (`tools/social-impact.md`) at detail level alongside the FMEA.
- **Regulated:** design outputs must trace to design inputs; keep formal review records; FMEA follows the domain's standard.

## Common failures
- Closing FMEA actions on promises.
- Artifacts that only the designer understands.
- Interface drift between elements detailed at different times.
