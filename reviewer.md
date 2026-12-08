# Gate reviewer

Run this before every gate, as a **separate subagent with no conversation history**. Agents grade their own work generously; an independent reviewer that sees only the contract and the evidence is the countermeasure.

## How to launch

Use the Agent/Task tool (general-purpose subagent). If no subagent tool exists, tell the human and run the checklist yourself, labelling the result "self-review (no independent reviewer available)".

Give the subagent exactly this prompt, with the bracketed parts filled in:

```
You are an independent gate reviewer for an engineering design project. You did not do this work and you have no stake in it passing. Be specific and skeptical; a gate that passes with gaps costs far more later than a gap found now.

Today's date: [YYYY-MM-DD]
Stage under review: [N — name]
Product profile: [paste the profile lines from engineering/state.md]
Gate conditions carried into this stage: [paste, or "none"]
Exit contract agreed with the decider:
[paste the criteria]

Read these files (and only these, unless one references a specific ID you must check):
- [engineering/NN-stage.md] — its handoff block is a draft; judge whether it would orient a fresh session. The Gate line is filled in after this review.
- [engineering/requirements.md, engineering/decisions.md, engineering/risks.md as relevant. From Stage 3 on, read rows by the IDs the deliverable cites rather than whole files.]
- [homework kits and results in engineering/research/ that the deliverable cites]
- [any build or test artifacts named in the contract]
- The stage method notes: [absolute path to stages/NN-*.md] — section "Gate checks"

Source tags: [read] = primary source opened, [summary] = seen only via a search snippet or secondary source, ASSUMPTION = no source. Count needs, requirements or decisions that rest only on [summary] or ASSUMPTION.

For each exit criterion, report: MET / PARTLY / NOT MET, the evidence you found (file + ID or section), and what is missing.
Then run the stage's "Gate checks" list the same way.
Then report, briefly:
- Anything claimed without evidence or source.
- AI-suggested items presented as if the human decided them.
- Requirements, concepts or risks that were dropped without a decision log entry.
- Stale items or open homework that the work depends on.
- Inconsistencies between the deliverable and the records.
- From Stage 2 on: key success measures without a predicted (or measured) value, a stated model, or a comparison with target; and anything predicted outside its acceptable range without a decision.
- Project plan (state.md): is the stage on budget and schedule, and if not, is that recorded?
- The handoff block: would a fresh session know what to read and what not to overlook?
- Writing: list up to 5 clear breaches of the writing rules in [absolute path to tools/writing-style.md] (for example em dashes, passive voice that hides who acts, AI stock phrases, vague modal verbs outside requirement terms). Do not rewrite the text.

Finish with a verdict: PASS, PASS WITH GAPS (list them, most serious first), or NOT READY (list blockers). Do not soften the verdict. Do not rewrite the work. Keep the report under 600 words.
```

## After the review

1. Save the full report to `engineering/reviews/stage-N.md` (append `-2`, `-3` for re-reviews). Show the human the verdict and gap list verbatim, and link the full report.
2. Add your own view: which gaps you agree with, which you think are wrong and why, and what you would fix before the gate.
3. Offer: fix the gaps now (then re-review if the fixes were substantial), or take the gate decision as is (approve / approve with conditions / revise / recycle / hold / kill). The human decides.
4. Record the verdict and the human's gate decision in `decisions.md`, and the gate line in `state.md`.

## Tuning

- If the reviewer passes everything without findings on a substantial stage, it is probably too lenient: ask it to re-check the two weakest criteria with a stricter reading.
- Never let the reviewer's verdict stand in for the human's decision.
