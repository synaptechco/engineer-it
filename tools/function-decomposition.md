# Function decomposition and morphological charts

**When:** Stage 2 (concept generation), Stage 3 (architecture). Forces thinking in *what the product must do* before *how*.

Sources: Pahl & Beitz (abstraction, function structure, working principles, morphological box), Zwicky morphological analysis, function-means trees (Andreasen), Otto & Wood.

## 1. Abstract the essential problem
Remove requirement details that do not drive the solution until one solution-neutral sentence remains. Example: not "design a better hand pump" but "lift water from 30 m to the surface for a household". Confirm with the decider.

## 2. Function structure
- Overall function as a verb + noun ("lift water", "notify user of delay").
- Break into sub-functions until each could be solved by a known principle or component.
- Physical products: track flows of **material, energy, information** between sub-functions (block diagram: boxes are functions, arrows are flows).
- Software: user tasks and system functions (input, process, store, output, notify), with data flows.
- Services: customer actions, frontstage steps, backstage steps, support processes.
- Mark which sub-functions are essential and which are auxiliary.

## 3. Function-means tree
Under each sub-function list alternative **means** (working principles, components, technologies, process steps). Under some means, new sub-functions appear; continue as needed.

## 4. Morphological chart
| Sub-function | Means 1 | Means 2 | Means 3 | Means 4 |
|---|---|---|---|---|
| Store energy | Battery | Spring | Flywheel | Compressed air |
| Convert to motion | DC motor | Ratchet | Pneumatic piston | |
| Transmit to tool | Gear train | Belt | Direct drive | |

A concept = one path picking one means per row. Rules:
- Combinations explode (4 × 3 × 3 = 36 here); do not enumerate blindly. Pick combinations that are compatible and span the space (e.g. one "low-tech", one "high-performance", one "cheapest", one "wildcard").
- Mark incompatible pairs to prune.
- Each selected combination becomes a concept with a C-ID.

## Human / AI split
- Human: confirms the abstraction and function structure; contributes means they know from experience first.
- AI: drafts the structure, fills the chart widely from research and other domains (labelled), checks compatibility, proposes spanning combinations.

## Pitfalls
- Function names that smuggle in a solution ("rotate the shaft" when the need is "transmit torque").
- Stopping at the first level of decomposition.
- Treating the morphological chart as the only source of concepts; also use `ideation.md`.
