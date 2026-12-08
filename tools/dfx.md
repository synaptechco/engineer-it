# Design for X (DFX)

**When:** Stage 3 for structure-fixing decisions (part count, modularity, standard parts, deployability); Stage 4 for detailed passes; Stage 6 for service and end of life.

Sources: Boothroyd-Dewhurst DFMA; Ulrich & Eppinger DFM; design for reliability, service, sustainability practices; software operability (SRE).

Run the lenses that matter for the profile. For each: record findings, changes made, and requirements affected.

## Design for manufacture (DFM) — hardware
- Choose process per part to match volume (machining, 3D printing, injection molding, sheet metal, casting, PCB assembly).
- Follow process rules (draft angles, uniform wall thickness, avoid undercuts, standard hole sizes, bend radii).
- Use standard, available materials and parts; minimize unique parts.
- Loosen tolerances wherever function allows (see `tolerance-doe.md`).
- Estimate unit cost: materials + processing + assembly + overhead; compare with the cost target.
- Review with the intended manufacturer when possible (homework).

## Design for assembly (DFA) — hardware
Boothroyd-Dewhurst minimum part count: for each part ask
1. Does it move relative to other parts during operation?
2. Must it be a different material (or isolated) from the others?
3. Must it be separate for assembly, disassembly or service?
If all answers are no, it is a candidate to combine with another part.
Then: design for top-down assembly, self-locating features, symmetric or clearly asymmetric parts, snap fits over fasteners where serviceability allows. Design efficiency ≈ (3 s × theoretical minimum part count) / estimated total assembly time.

## Design for reliability
Derate components; avoid single points of failure on critical functions; consider the environment (thermal cycling, humidity, vibration); plan reliability tests (accelerated life) for Stage 5; feed FMEA.

## Design for service and repair
Access to wear parts; standard tools; modular replaceable units; diagnostics; spare-parts plan; repair documentation. For developing-world contexts: local repairability with local materials and skills.

## Design for sustainability and end of life
Material choice (recyclable, low-impact, no restricted substances), energy use in operation, durability, disassembly for recycling, packaging reduction, take-back. Consider regulatory items (e.g. RoHS, WEEE) where they apply.

## Design for cost
Cost roll-up against target; value analysis (function per cost); cost drivers by part and process.

## Software equivalents
- **Deployability:** automated build/test/deploy, environment parity, configuration as code, rollback.
- **Operability / observability:** logs, metrics, traces, health checks, alerts tied to SLOs, runbooks.
- **Maintainability:** clear module boundaries, tests, documentation, dependency hygiene.
- **Cost:** hosting and third-party costs per user or transaction.
- **Security and privacy by design** (see `threat-modeling.md`).

## Service equivalents
Staff training time, error-proofing steps (poka-yoke), capacity flexibility, standard work, tool support.

## Human / AI split
- AI: runs checklists against the design, proposes changes, estimates costs and part counts, drafts questions for manufacturers or operators.
- Human: decides trade-offs, gets supplier or operator input (homework), approves changes.
