---
name: grill-me-interview
description: Align on a plan by interviewing the user with multiple-choice questions, one at a time, each with a recommendation and a write-in option. Use when the user types /grill-me-interview, or asks to be "grilled", interviewed, or quizzed to align a plan before building.
---

# Grill-me interview

Align on a plan by asking the user multiple-choice questions, one at a time.

## Rules

1. **One question per turn.** Never batch questions. Wait for the answer before asking the next.
2. **Multiple choice, 2-4 options.** Each option is distinct and has a short description of the trade-off.
3. **Recommend one.** Put your recommended option first and mark it "(Recommended)". Give a one-line reason in the description.
4. **Always allow a write-in.** The user can answer with their own text (the "Other" option). Treat a write-in as a real answer and adapt the next question to it.
5. **Use the AskUserQuestion tool** with a single question per call. If it is unavailable, ask in plain text with lettered options and a final "write your own" option.
6. **Don't ask what you can find out.** Read the code, docs or repo first. Only ask about decisions that are the user's to make.
7. **Order by dependency.** Start with the decisions that shape the others (scope, goal, audience), then narrow to details.
8. **Don't re-litigate.** Once the user decides, record it and move on. Don't reopen it unless a later answer conflicts.

## Flow

1. Restate the goal in one sentence (from the user's request or the repo). Skip if obvious.
2. Ask the first, most consequential question.
3. After each answer, briefly confirm what was decided (one line), then ask the next question.
4. Stop when the plan is unambiguous enough to act on, or the user says to stop.
5. Close with a short summary of every decision made, as a list, plus any open questions. Then ask whether to proceed (or offer to write the plan to a doc if the project keeps one).

## Style

- Plain, short questions. No preamble, no recap of the whole plan each turn.
- Descriptions say what happens if chosen, not just what the option is.
- Be honest about the recommendation: if the options are close, say so.
