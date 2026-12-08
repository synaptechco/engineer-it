# engineer-it

`/engineer-it` is a product-agnostic AI skill by [Synaptech](https://synaptechco.com/) that develops an idea through the full engineering design process. You can use it for software, hardware, services, or any other product.

You and the AI work together in an iterative loop. You do not hand the whole project to the AI, and the AI does not just assign you steps. Both of you contribute at every stage, from framing the opportunity and clarifying requirements to generating concepts, building, and releasing.

Engineering design takes many steps, so running everything in one chat wastes tokens. To save tokens, each stage runs in a new AI session. When a stage finishes, it saves its deliverables and context in `engineering/` so the next session can pick up in series.

Each stage uses focused tasks such as competitive analysis, customer needs research, and ideation tools built for AI agent creativity. The process draws on engineering design best practices from Dr. Chris Mattson, Pahl and Beitz, the V-model, Nielsen Norman Group, and others.

## Install

If you use the Skills CLI, run:

```bash
npx skills add synaptechco/engineer-it
```

If you install manually for Claude Code, clone this repository into your user skills folder:

```bash
git clone https://github.com/synaptechco/engineer-it.git ~/.claude/skills/engineer-it
```

If you use another agent that supports `SKILL.md`, clone the repository into that agent's skills folder.

## Usage

Open a session in your product directory and run one of these commands:

- `/engineer-it new <product name>` starts Stage 0 for a new product. If `engineering/state.md` already exists, the skill will not overwrite it.
- `/engineer-it` resumes the current stage from `engineering/state.md`. If no state file exists, it starts Stage 0.
- `/engineer-it status` reads `engineering/state.md` and summarizes current progress, open homework, stale items, and the next step.
- `/engineer-it stage <N>` reopens or jumps to stage `N` after you confirm the change.

## How a session works

Each session follows seven steps:

1. The AI reads `engineering/state.md` and the current stage file.
2. You and the AI agree on the exit contract and activity plan for the stage.
3. You work through the stage tools together. For ideas, weights, scores, and ratings, you give your input before the AI shares suggestions.
4. If the stage requires real-world testing or user interviews, the AI writes a homework kit to `engineering/research/` and pauses the session.
5. Before a stage gate, a separate reviewer subagent checks the deliverable against the exit contract and saves a report to `engineering/reviews/`.
6. You own the gate decision: approve, approve with conditions, revise, recycle to an earlier stage, hold, or kill.
7. The AI updates `engineering/state.md` and hands off to a fresh session for the next stage.

## The eight stages

| Stage | File | Main output | Gate evidence |
|---|---|---|---|
| 0. Frame | `stages/00-frame.md` | `00-frame.md`, product profile, stage plan | Evidence-backed problem, go/no-go, approved profile |
| 1. Requirements | `stages/01-requirements.md` | `01-requirements.md`, `requirements.md` | Verifiable requirements traced to needs, approved measures |
| 2. Concepts | `stages/02-concepts.md` | `02-concepts.md` | Three or more alternatives, user-set weights, desirability evidence |
| 3. Architecture | `stages/03-architecture.md` | `03-architecture.md` | Allocated requirements, defined interfaces, verification plan |
| 4. Detail | `stages/04-detail.md` | `04-detail.md` and build files | Transferable build files, high-priority risks closed |
| 5. Verify and validate | `stages/05-verify-validate.md` | `05-verify-validate.md` | Verification for every requirement, validation with real users |
| 6. Release | `stages/06-release.md` | `06-release.md` | Repeatable production, deployment, or operation shown |
| 7. Learn | `stages/07-learn.md` | `07-learn.md` | Persevere, pivot, improve, or retire decision |

Stage 0 profiling can merge or skip stages when a product does not need all eight separately.

## Repository structure

- `SKILL.md` defines the core rules, commands, and session loop.
- `stages/` contains the eight stage guides (`00-frame.md` through `07-learn.md`).
- `tools/` contains method guides for requirements writing (EARS), QFD, TRIZ, Pugh concept selection, FMEA, threat modeling, DFX, and verification.
- `templates/` contains starting files for `state.md`, `requirements.md`, `decisions.md`, `risks.md`, and stage deliverables.
- `reviewer.md` defines the independent gate reviewer prompt.
- `handoff.md` defines how a session closes and starts the next session.
- `third_party/` contains bundled MIT-licensed skills and their original license files.

## License and attribution

Synaptech LLC licenses its original files in this repository under the Apache License 2.0. See `LICENSE` and `NOTICE` for details.

The Apache License 2.0 does not grant permission to use Synaptech trademarks, trade names, or product names.

Files under `third_party/` keep their original MIT licenses and copyright notices. See `third_party/README.md` for upstream sources.
