# Embodiment design (hardware and the physical parts of hybrids)

**When:** Stage 3 for products with physical parts, alongside `architecture.md`. It turns the selected concept into a **definitive layout**: form, arrangement, materials and processes of the main parts, checked against the requirements. Stage 4 then details it. Software-only and service-only products skip this file.

Sources: Pahl & Beitz, *Engineering Design: A Systematic Approach* (embodiment design: preliminary → definitive layout; basic rules clarity, simplicity, safety; embodiment principles; embodiment checklist) and VDI 2221/2223. The research for this skill confirmed the four-phase structure and the basic rules; the step list, principles and checklist below follow the standard text and are background knowledge not re-checked against the book.

## Workflow: preliminary layout → definitive layout
Pahl & Beitz describe embodiment as iterative: work from the parts that determine the overall form outward, and decide or repeat after each step.

**A. Preliminary layout**
1. **Embodiment-determining requirements.** Pick out the requirements that fix size, arrangement, materials and production (loads, envelope, interfaces, mass, cost, environment, volume).
2. **Spatial constraints.** Sketch the envelope, mounting points, interfaces with the user and with existing infrastructure, to scale.
3. **Main function carriers.** Identify the parts that carry the main functions and most affect the overall form (e.g. the pump cylinder and drive linkage; the frame).
4. **Rough layouts for the main function carriers.** Produce two or three alternative layouts (arrangement, rough form, material, process). Size them with first-order calculations (strength, stiffness, flow, heat, power).
5. **Select** the most suitable layout(s) using the requirements (decider decides; log in `decisions.md`).
6. **Remaining main function carriers.** Lay them out to fit the chosen arrangement.
7. **Auxiliary functions.** Find solutions for supporting functions (fastening, sealing, guarding, lubrication, transport handles), using standard parts where possible.

**B. Definitive layout**
8. **Detailed layouts of main function carriers,** made compatible with the auxiliary solutions.
9. **Detailed layouts of auxiliary carriers;** complete the overall layout.
10. **Evaluate** against technical and economic criteria (see `concept-selection.md`, technical/economic option) if alternatives remain.
11. **Optimize forms** using the rules, principles and guidelines below.
12. **Check for errors and disturbing factors:** does it do its function under all operating conditions? What happens with tolerances, wear, temperature changes, misuse, corrosion, manufacturing variation? (Feeds the system FMEA in `risk-analysis.md`.)
13. **Preliminary parts list** and notes for production; update predicted values in `requirements.md`.
The result is the **definitive layout**, the input to Stage 4 detail design.

## Basic rules (apply to every decision)
- **Clarity:** each function has an unambiguous carrier; clear force paths; unambiguous behavior under load, temperature and wear; nothing over-constrained by accident.
- **Simplicity:** fewest parts and simplest shapes that do the job; easy to make, assemble, inspect and maintain.
- **Safety:** in order of preference: (1) direct safety by design (safe-life: parts sized to never fail in service; fail-safe: failure leads to a safe state; redundancy), (2) indirect safety (protective devices and systems), (3) warnings.

## Embodiment principles (use where relevant)
- **Force transmission:** uniform strength along a part; direct and short force paths; matched deformations between connected parts; balanced forces (cancel internal forces inside the part rather than passing them to bearings or the frame).
- **Division of tasks:** give each function its own carrier when that improves performance or reliability; combine functions when it reduces cost and parts without harming clarity.
- **Self-help:** arrange parts so the load itself helps: self-reinforcing (e.g. a seal pressed tighter by the pressure it contains), self-balancing, self-protecting (a part that unloads itself when overloaded).
- **Stability:** prefer arrangements that return to equilibrium after a disturbance; use bistability deliberately where a snap action is wanted.
- **Fault-free design:** make parts that cannot be assembled wrongly, tolerate expected deviations, and reveal faults early.

## Embodiment checklist (Pahl & Beitz headings)
Run through these for the layout before the Stage 3 gate; record findings and changes:
Function · Working principle · Layout (forms, dimensions, materials, spatial compatibility) · Safety · Ergonomics (user-machine relationship, operation, appearance) · Production (processes, standard parts, tolerances) · Quality control (inspection possible?) · Assembly · Transport (product and packaging) · Operation · Maintenance (servicing, inspection, repair) · Recycling and end of life · Costs · Schedule.

## Guidelines to consider
Thermal expansion · creep and relaxation · corrosion · wear · ergonomics and aesthetics · production (see `dfx.md` DFM) · assembly (DFA) · maintenance and repair · recycling · risk minimization · applicable standards.

## Outputs (in the Stage 3 deliverable)
- Preliminary layout alternatives with sizing calculations, and the selection decision.
- Definitive layout: a scaled sketch or CAD description with arrangement, main dimensions, materials, processes, and interfaces.
- Checklist and error/disturbing-factor findings, with the changes made.
- Preliminary parts list.
- Updated predicted values for key measures.

## Human / AI split
- AI: extracts embodiment-determining requirements, proposes alternative layouts with sizing calculations, runs the principles and checklist, flags disturbing factors, drafts the parts list. It can describe geometry in text, sketches as ASCII/SVG, or as instructions/scripts for the decider's CAD tool.
- Human: chooses among layouts, supplies shop and supplier knowledge, makes or reviews CAD, builds rough physical mockups where form must be felt (homework).
