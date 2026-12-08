# Risk analysis

Several methods, one register (`engineering/risks.md`). Use the method the stage calls for.

**Universal rule:** the decider rates severity (and likelihood) first, as one table; the AI proposes candidates labelled `AI-suggested`. Priority follows the rule in `engineering/risks.md` (confirmed in Stage 0). A High risk is closed only by an action whose effectiveness is verified.

Read only the section the stage calls for.

## Premortem (Stages 0, 2, 6)
Source: Gary Klein. Imagining a failure has already happened produces more reasons than asking what might go wrong.
1. "It is <date>. This product/launch failed badly. Write down why." The decider answers first, privately and without filtering.
2. AI adds its own reasons, labelled.
3. Cluster; convert each into a risk statement "If <cause>, then <effect>"; rate; pick mitigations for the top ones.

## Assumption mapping (Stage 2)
Sources: Torres, Lean Startup, Strategyzer.
1. List assumptions behind each leading concept in four categories: **desirability** (they want it), **usability** (they can use it), **feasibility** (we can build it), **viability** (it pays / is sustainable). Add ethical/social impact where relevant.
2. Plot importance (if wrong, does the concept fail?) vs evidence (how much do we know?).
3. Test the important, low-evidence ones first (`prototyping.md`), with pass criteria set in advance.

## FMEA (Stages 3, 4; PFMEA in 6)
Source: AIAG-VDA FMEA Handbook (2019) seven-step structure.
1. **Planning:** scope (system, subsystem, process), team, timing.
2. **Structure:** the element tree (from architecture) or process flow.
3. **Function:** functions and requirements of each element or process step.
4. **Failure:** for each function, failure modes (no function, partial, intermittent, unintended), their effects (on user, system, regulation) and causes.
5. **Risk:** rate Severity (of effect), Occurrence (of cause given prevention controls) and Detection (of the cause or mode before reaching the user) on 1-10 scales. Prioritize by **severity first, then occurrence, then detection** (AIAG-VDA Action Priority logic: High/Medium/Low). Any severity 9-10 (safety or regulatory) with non-trivial occurrence is High. Do not rank by multiplying the three numbers (the old RPN), which hides severe-but-rare failures.
6. **Optimization:** actions to reduce occurrence (design change, prevention) or improve detection; owner and date.
7. **Results:** record re-rated values only after the action's effectiveness is verified.

FMEA table:
| Element / step | Function | Failure mode | Effect | S | Cause | Prevention control | O | Detection control | D | Priority | Action | Owner | Verified evidence | New S/O/D |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Pitfalls: rating before structure and functions are defined; confusing prevention with detection; closing on promises.

## Fault tree analysis (Stages 3, 4)
Top-down from an undesired top event (usually a hazard): decompose with AND/OR gates into contributing events until reaching basic events with known or estimable likelihoods. Find minimal cut sets (smallest combinations causing the top event); single-point failures get priority. Good complement to FMEA (bottom-up).

## Software and service equivalents
- Software: failure mode analysis of components and dependencies (timeouts, partial outages, bad data, retries), chaos/game days, plus `threat-modeling.md`.
- Service: service FMEA on blueprint steps (missed handoff, wrong information, long wait, staff absence), with fail points marked on the blueprint.

## Postmortem (Stage 7, and after any significant incident)
Blameless: timeline, impact, contributing factors (technical, process, organizational), what went well, actions with owners; link to risks and requirements updates.
