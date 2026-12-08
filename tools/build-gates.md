# Build gates: EVT / DVT / PVT and software/service analogs

**When:** Stage 4 (EVT / alpha), Stage 5 (DVT / beta / release candidate), Stage 6 (PVT / GA / launch). Size and formality follow the profile.

Sources: hardware startup and manufacturing practice (e.g. Formlabs and similar practitioner guides; quantities below are typical ranges from those sources, not standards). The software and service mappings are this skill's synthesis, not an established standard.

## Hardware
| Gate | Question | Typical quantity | Built with | Exit criteria (typical) |
|---|---|---|---|---|
| Proof of concept / prototype | Does the principle work? | ~1-5 | Bench rigs, 3D prints, dev boards | Key function demonstrated |
| **EVT** (engineering validation) | Does the design meet functional requirements? | ~20-50 | Production-intent design, prototype processes | Functional requirements pass on most units; major design issues found and fixed |
| **DVT** (design validation) | Does the design meet all requirements, including environmental, reliability and certification, when built with production tooling? | ~50-200 | First hard tooling, production materials | Full verification passes; certifications under way or done; design frozen |
| **PVT** (production validation) | Can the line build it at rate and yield? | ~500+ or a meaningful share of the first run | Production line, production processes | Yield and cycle time at target on the line; quality plan working |
| **MP** (mass production) | Ramp | volume | | Yield, returns and cost monitored |

Cost of change rises sharply after DVT tooling is cut: front-load analysis and user research before it.

## Software (analog)
| Hardware gate | Software analog | Exit criteria (typical) |
|---|---|---|
| Prototype | Spike / prototype | Key technical risk retired |
| EVT | Alpha (internal) | Core functions work end to end; automated tests in CI |
| DVT | Beta / release candidate | All requirements verified; performance, security and accessibility tested; real users validated |
| PVT | Deployment pipeline and operations proven (canary, staged rollout) | Deploys and rollbacks reliable; monitoring and on-call ready; SLOs met under real load |
| MP | General availability | SLOs and error budgets tracked |

The closest analog of PVT is the delivery and operations pipeline, not the code itself.

## Service (analog)
| Hardware gate | Service analog |
|---|---|
| Prototype | Role-play / desktop walkthrough of the blueprint |
| EVT | Dry run with internal staff |
| DVT | Pilot with real customers in a limited area or time |
| PVT | Operating at intended capacity with normal staff |
| MP | Full rollout |

## Planning a build (homework template)
```
Build: <EVT | DVT | PVT | alpha | beta | pilot> — <product>
Purpose / questions:
Quantity and configuration:
Design version / baseline:
Processes and suppliers:
Tests to run (V-IDs):
Exit criteria:
Schedule and cost:
Results (filled after): pass/fail per criterion, issues found, decisions needed
```
