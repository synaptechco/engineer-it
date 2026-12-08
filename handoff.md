# Handoff and next-session launch

Read this at gate time, not before. The goal: a fresh session with no memory can pick up exactly where this one stopped, by reading files alone.

## 1. Draft the handoff block (before the gate review)

At the top of this stage's deliverable (template in `templates/deliverable.md`). The reviewer judges it, so it must exist before review. Rules:
- About 1-2k tokens. Point to IDs and sections; do not repeat their content.
- "Do not overlook" holds the 1-3 things a fresh session is most likely to miss. Rejected alternatives that might come back belong here.
- Say plainly what is NOT done or NOT verified.
- Truthfulness rules (from `third_party/passoff/SOURCE.md`; its one-paragraph format does not apply here): derive everything from the actual files, never invent files or results, verify a path exists before naming it, synthesize rather than narrate history.

## 2. After the gate decision: bring the records up to date

- `engineering/requirements.md` — every change this stage made (new values, statuses, allocations, verification rows).
- `engineering/decisions.md` — gate outcome entry (decision, reviewer verdict and link to `engineering/reviews/stage-N.md`, conditions), plus any decision made during the stage that is not yet logged. Include rejected alternatives.
- `engineering/risks.md` — new and updated risks, with verification evidence for anything closed.
- The stage deliverable — exit contract table with evidence; finalize the handoff block's Gate line and anything the gate changed.

## 3. Update `engineering/state.md`

- Current stage → the next stage per the stage plan (skip stages marked `skip`, run merged stages together). For recycle: the stage named.
- Status → `handed off` (or `on hold` / `killed` / `recycled to N` / `awaiting homework`).
- Stage plan row → gate date and decision.
- Project plan → mark this gate's milestone, update budget spent (ask the decider if unknown), and flag slips; if the plan no longer holds, propose a re-plan to the decider.
- Gate conditions carried forward → add any conditions from this gate, with the stage they must be met by.
- Gate conditions carried forward → **always** use this table for conditions (never only the Next action line); mark earlier conditions met when they are.
- Exit contract → after marking results in the deliverable's exit contract table (see SKILL.md), clear this section for the next stage.
- Confirm the reviewer report is saved at `engineering/reviews/stage-N.md` and homework files are under `engineering/research/`.
- Next action → one line, e.g. "Stage 2: start by asking the decider for their own concept ideas before AI ideation."
- Last updated → today, this stage.

Then re-read `state.md` once and confirm it is accurate and under ~100 lines.

## 4. Launch the next session (with approval)

Decide your recommendation first:
- If open homework or a carried condition blocks the next stage, recommend **stopping until it is resolved**, and say what resumes it.
- Otherwise recommend launching now.

Ask the human, as a single question with your recommendation: launch Stage N+1 now in a new session, or stop here.

If they approve the launch:
- **If you have a tool that starts a new session** (for example the Claude desktop app's `start_session`): start it with fresh context (not a fork of this conversation), in the same working directory, titled `engineer-it: <product>, Stage N+1 <name>`, with this prompt:
  ```
  /engineer-it
  Continue <product> at Stage N+1 (<name>). Read engineering/state.md first, then the handoff block in engineering/<previous deliverable>.
  ```
  The human started this chain and approved this launch in their own words, so tell the tool the user asked for it.
- **Otherwise**, tell the human exactly how to continue:
  - Claude Code CLI: open a terminal in the product folder and run `claude "/engineer-it"`.
  - Desktop or web: start a new session in the product folder and type `/engineer-it`.

If the human wants to stop, leave `state.md` as written; `/engineer-it` resumes from it at any time.

## Pausing for homework (mid-stage)

When the stage needs real-world input the human must gather:
1. Write the kit (guide, template, procedure) to `engineering/research/H-xxx-<name>.md`.
2. Add a row to the Homework table in `state.md`: ID, task, why it matters, what to bring back and where (`engineering/research/H-xxx-results.md` or the human's own files), status `open`.
3. Save all work in progress into the deliverable and records.
4. Set status `awaiting homework` and next action "Collect H-xxx results, then continue <step>".
5. Tell the human what to do and that `/engineer-it` will pick up when they return. Do not launch a new session for homework; the next `/engineer-it` resumes this stage.

On resume: orient as usual, collect the results, have the decider say what stood out first, then synthesize and continue from the named step.
