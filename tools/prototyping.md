# Prototyping

**When:** Stage 2 (concept and assumption tests), Stage 3 (architecture spikes, integration prototypes), Stage 4 (engineering builds).

Sources: Mattson (prototype to answer a specific question; cheapest prototype that answers it; four reasons: show progress, check function, validate desirability, test assumptions), Ulrich & Eppinger (analytical vs physical, focused vs comprehensive), looks-like / works-like practice, Lean MVP, NN/g prototype fidelity.

## Rule
**Every prototype answers a stated question with pass criteria set in advance.** If you cannot state the question, do not build it.

## Planning template
```
Prototype P-<n>
Question: <what we need to learn>
Assumption tested: <link to risk K-ID or ASSUMPTION>
Type: <analytical | physical | digital>; <focused (one aspect) | comprehensive>
Fidelity: <lowest that answers the question>
Form: <sketch, storyboard, paper, foam/cardboard, 3D print, breadboard, clickable mock, Wizard-of-Oz, concierge, landing page, simulation, spike code>
Pass criteria (set before running): <measurable>
Who runs it: <AI in session | decider (homework)>
Cost / time:
Result: <filled after>
Decision it informs:
```

## Fidelity ladder (cheapest first)
| Question type | Cheapest useful prototypes |
|---|---|
| Do people want it? | Storyboard, concept sketch, landing page, concierge or Wizard-of-Oz service |
| Can people use it? | Paper prototype, clickable mock, foam/cardboard model |
| Does the principle work? | Calculation, simulation, breadboard, bench rig, code spike |
| Does it look and feel right? | Looks-like model (appearance only) |
| Does it work as a system? | Works-like integrated prototype (appearance ignored) |
| Is it production-intent? | EVT/DVT builds (see `build-gates.md`), release candidates |

## Human / AI split
- AI: proposes the question and the cheapest form, writes the plan and pass criteria for approval, builds digital prototypes and simulations in-session where possible.
- Human: approves pass criteria, builds/runs physical prototypes and user sessions (homework), reports results using the template.

## Pitfalls
- Building high fidelity to answer a low-fidelity question.
- Setting pass criteria after seeing results.
- Treating a works-like prototype's success as evidence of desirability.
