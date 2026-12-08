# Interviewing the decider

How the AI asks the human for decisions, values and tacit knowledge. Two paces, chosen by `Pace:` in `engineering/state.md`. The rules below are taken from the copied skills in `third_party/` (`grill-me-interview` for one-at-a-time, `grilling` for batched); the essentials are inlined here so you do not need to read those files unless you want the full source text.

## Pace: one-at-a-time (default)
From `third_party/grill-me-interview/SOURCE.md`:
1. **One question per turn.** Wait for the answer before asking the next.
2. **Multiple choice, 2-4 options**, each distinct, with a short description of what happens if chosen.
3. **Recommend one:** put it first, mark it "(Recommended)", one-line reason.
4. **Always allow a write-in** and treat it as a real answer.
5. **Use the AskUserQuestion tool** with one question per call; if unavailable, plain text with lettered options and a final "write your own".
6. **Don't ask what you can find out.**
7. **Order by dependency:** decisions that shape others first.
8. **Don't re-litigate** a decision unless a later answer conflicts.
After each answer: confirm what was decided in one line, then ask the next question.

## Pace: batched
From `third_party/grilling/SOURCE.md`: map decisions as a design tree. Each round, ask the whole **frontier** (every question whose prerequisites are settled), numbered, each with a recommended answer worded so "yes" accepts it. Questions that depend on another open question wait for a later round. Find facts yourself (subagents if the host allows); decisions are the human's. Recompute the frontier after each round.

## Exceptions that apply in both paces
- **Rating and value tables.** Importance, weights, scores, severity, likelihood, requirement priorities and ideal/acceptable values are asked as **one table per turn** (rows = items, columns = what to rate, with the scale), not one item per turn. Do not pre-fill the table with your ratings (anchoring).
- **Stage 0 intake.** A new product opens with one batched intake turn (problem in their words, who it is for, where, budget/time/team, must-haves and must-avoids, what success looks like, decider name, preferred pace), then continues in the chosen pace. Recommend `one-at-a-time` for people new to the process and `batched` for experienced engineers.

## /engineer-it rules on top of both
1. **Facts are yours, decisions are theirs.** Before asking, check `engineering/`, the repository, and the web.
2. **Anchoring exception.** For ideas, weights, scores, severity ratings and "what stood out" in research, do **not** give a recommendation first. Ask open-ended, record the human's answer, then show yours. Say why ("so my suggestion doesn't anchor you").
3. **Values and tacit knowledge** are asked open-ended with an example of the kind of answer you need.
4. **Record every decision immediately** in `decisions.md` (or the right record) with "Decided by".
5. **Stop when the stage step is unambiguous**, not when you run out of questions.
6. **Flag uncertainty.** If your recommendation rests on weak evidence, say so in the option description.

## Useful question shapes
- Scope: "Which of these is in scope for this product?" (multi-select when not exclusive)
- Priority: "If you could only have one of A or B, which?"
- Threshold: "Below what value of <measure> would this be useless to you?" (acceptable limit)
- Ideal: "What value would make this delightful?" (ideal value)
- Kill criteria: "What would we have to learn to stop this project?"
