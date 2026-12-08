# Ideation (divergent concept generation)

**When:** Stage 2 primarily; any step that needs a wide set of options (architecture alternatives, risk mitigations, names, test ideas).

This tool wraps two copied skills and adds an anti-fixation protocol from research on LLM ideation:
- `third_party/claude-creativity/SOURCE.md` and its `references/` (15 techniques, quality gate). MIT, KorroAi.
- `third_party/brainstorming/SOURCE.md` (7 thinking prompts and synthesis). MIT, Keith Teo.

## Why a protocol
Research findings this protocol is built around:
- Groups brainstorming out loud produce fewer and no better ideas than the same people working alone (production blocking). Generate individually first, then combine.
- AI suggestions raise individual idea quality but make ideas across people more similar; LLM sessions fixate on early ideas and converge with each other.
- Sampling heterogeneous personas/lenses widens coverage; a titles → diversify → expand prompting pattern reduces fixation.
- The decider's own early ideas are anchored by AI ideas if shown first.

## Protocol
1. **Brief.** State the essential problem, key success measures, constraints, and the function structure (from `function-decomposition.md`).
2. **Human first.** Ask the decider for their ideas, however rough. Record each as a concept (origin `human`). Do not show AI ideas yet.
3. **Lenses.** Choose 4-6 deliberately different lenses. Mix:
   - Morphological combinations (from the chart).
   - TRIZ (`triz.md`) on the top contradiction.
   - 2-3 claude-creativity techniques chosen by problem type, using the table in `third_party/claude-creativity/SOURCE.md` section 2 (read the technique files from `third_party/claude-creativity/references/techniques/`).
   - Analogies from distant domains (biology, other industries).
   - Personas: sample 2-3 different users or experts (e.g. a field technician, a child, a cost accountant, an engineer from another era) and generate as each.
   - Constraint flips: "half the budget", "no electricity", "no screen", "must be repairable with hand tools".
4. **Titles → diversify → expand,** per lens:
   a. Generate short titles only (5-10 per lens).
   b. Review all titles across lenses; revise to remove near-duplicates and push the set apart (replace look-alikes with something from an unused region of the space).
   c. Expand each surviving title to a 2-4 line concept description: principle, how it meets the essential function, what makes it different.
5. **Quality gate** (from claude-creativity, adapted): drop ideas that are merely surprising but useless, or lukewarm variations of an existing concept. Keep ideas the decider "could have thought of" if they are strong; the goal here is coverage, not novelty for its own sake.
6. **Show the full set unranked**, grouped by lens, origins labelled. Say how many came from each lens and which regions of the space are still empty.
7. **Build together.** Ask the decider which ideas spark something; create hybrids and extensions. Record all with C-IDs.
8. **Stress-test finalists** (optional, before selection) with the 7 thinking prompts in `third_party/brainstorming/SOURCE.md`, applied to each finalist, ending with its synthesis section. Use these to improve concepts, not to select them.

## Settings
- Intensity (claude-creativity 0.3-1.0): default 0.5; use 0.7+ when the space feels narrow or the decider asks for radical options.
- Output style: use claude-creativity's `detailed` style when expanding (adds execution and risk lines).

## Records
- Concept catalogue in the Stage 2 deliverable: ID, title, description, lens/origin, notes.
- Diversity check: list the working principles represented. If all finalists share one principle, generate more before selecting.

## Pitfalls
- Showing AI ideas before the decider contributes.
- Ranking during generation.
- One long generation in one lens (fixation); switch lenses.
