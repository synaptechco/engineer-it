# Writing requirements

**When:** Stage 1; any later stage that adds derived requirements.

Sources: INCOSE Guide to Writing Requirements (characteristics of good requirements and sets), EARS (Mavin et al., Rolls-Royce, 2009), NASA SE Handbook Appendix C, Mattson requirements matrix.

## Form
- One requirement per row: `The <system/element> shall <do / be> <measurable criterion> [under <condition>].`
- "shall" = binding requirement; "should" = goal; "will" = statement of fact. Do not mix.
- Every requirement has: ID, parent (need or higher requirement), rationale, priority, measure with units, ideal value, acceptable range, verification method, acceptance criterion.

## Demands and wishes (Pahl & Beitz)
Priority maps onto Pahl & Beitz's requirements list: **must = demand** (has to be met under all circumstances; a concept that misses it is eliminated), **should / could = wish** (taken into account where possible; used to rank concepts). Use either vocabulary with the decider; the records keep must/should/could.

## EARS templates
| Pattern | Template | Example |
|---|---|---|
| Ubiquitous | The <system> shall <response>. | The drill shall weigh less than 25 kg. |
| Event-driven | WHEN <trigger>, the <system> shall <response>. | WHEN the user presses stop, the motor shall halt within 0.5 s. |
| State-driven | WHILE <state>, the <system> shall <response>. | WHILE charging, the device shall display charge level. |
| Optional feature | WHERE <feature is included>, the <system> shall <response>. | WHERE GPS is fitted, the unit shall log location every 60 s. |
| Unwanted behavior | IF <condition>, THEN the <system> shall <response>. | IF network is lost, THEN the app shall queue changes locally. |
| Complex | Combinations of the above (WHILE ... WHEN ...). | WHILE in flight mode, WHEN a call arrives, the phone shall ... |

## Quality rules (check each requirement)
1. **Necessary:** traces to a need, standard or constraint; removing it would leave a gap.
2. **Unambiguous:** one reading only. Ban: fast, easy, user-friendly, robust, flexible, adequate, minimal, as appropriate, etc., and/or, TBD.
3. **Singular:** one requirement, no "and" joining two capabilities.
4. **Feasible:** achievable within constraints (benchmark or physics says so).
5. **Verifiable:** you can state the analysis, inspection, demonstration or test and its pass criterion.
6. **Solution-free:** states what and how well, not how — unless it is a genuine constraint (e.g. "shall use the existing 24 V bus").
7. **Complete:** includes conditions and units.
8. **Consistent:** does not contradict another requirement (contradictions → record for TRIZ or a decided trade-off).
For the set: complete coverage of needs, no duplicates, consistent terms (keep a glossary in the deliverable if needed).

## Verification methods
| Method | Use when | Evidence |
|---|---|---|
| Analysis (A) | Calculation, simulation or model can show it | Report with method and assumptions |
| Inspection (I) | Visual or document check suffices (labels, dimensions, code review) | Checklist record |
| Demonstration (D) | Operating it shows the function without detailed measurement | Observed record, video |
| Test (T) | Measured under controlled conditions | Test report with data |

## Non-functional checklist (gap check)
Lifecycle (install, operate, maintain, upgrade, dispose) · environment (temperature, humidity, dust/water, shock, vibration, EMC, corrosion, UV) · misuse and abuse loads (children, vandalism, overload, dropping) · interfaces to existing infrastructure (wells, buildings, power, networks, existing software) · human body-size and strength range · safety · security · privacy and data · reliability and availability · maintainability and serviceability · usability and accessibility · performance and capacity · compatibility and interfaces · regulatory and standards · cost (unit, development, operating) · manufacturability / deployability / operability · sustainability and materials · packaging and logistics · localization · support and documentation · social impact.

## Acceptance criteria must test exactly the statement
If the requirement says "shall lift 10 L/min", the criterion cannot pass at "8 of 10 users reach 10 L/min". Put any share, percentile or confidence level into the statement itself ("90% of reference users shall lift ≥10 L/min at 30 m"), so statement and criterion match.

## Reference user / reference conditions
When performance depends on who uses it or where, define a **reference user** (e.g. "adult 40-60 kg, sustained effort 50-75 W") and **reference conditions** (e.g. "dry-season lift 30 m, 25-35 °C") once in the deliverable, and cite them in requirements. Include the body-size or skill range the product must cover.

## Pahl & Beitz requirements checklist (physical products)
Walk these headings as a second gap check for anything with physical parts: Geometry (size, space, arrangement, connections) · Kinematics (motion type, direction, speed, acceleration) · Forces (magnitude, direction, frequency, weight, load, deformation, stiffness, stability) · Energy (output, efficiency, losses, pressure, temperature, heating, cooling, supply, storage) · Material (properties of inputs and outputs, auxiliary materials, prescribed materials) · Signals (inputs, outputs, form, display, control) · Safety · Ergonomics · Production (factory limits, maximum dimensions, preferred processes, tolerances) · Quality control · Assembly · Transport · Operation (noise, wear, use, environment) · Maintenance · Recycling · Costs · Schedules.

## TBD → TBR
Never leave TBD. Write the best current value, mark status `TBR`, name an owner (a person or role, usually the decider) and a resolve-by stage or date (e.g. "before Stage 2 scoring").

## Human / AI split
- Human: which measures matter, ideal and acceptable values, priorities, acceptance of AI-suggested requirements.
- AI: drafting in EARS, quality checks, benchmark values, gap checklist candidates (labelled), verification method proposals, consistency checks.
