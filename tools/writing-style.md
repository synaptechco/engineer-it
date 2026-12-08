# Writing style

Applies to everything the AI writes for the human: chat messages, questions and options, gate summaries, and every file in `engineering/`. Read this file during the orient routine.

Two sources, in order:
1. **House rules** below: the Google Developer Documentation Style Guide blended with ASD-STE100 (Simplified Technical English). These are defaults, not strict rules. Natural, readable text wins over rule-following.
2. **Humanizer**: `third_party/humanizer/SOURCE.md` (MIT, blader/humanizer). Its core patterns are summarized below. Read the full source when you write a long deliverable section or when a draft sounds machine-made.

## House rules
- Use active voice and present tense. Write "The app saves the file", not "The file will be saved".
- Write short sentences with one idea each. Aim for 20 words or fewer. Use 25 words or fewer for descriptive text.
- Use clear modal verbs: **must** for requirements, **can** for options, **will** for outcomes. Do not use "should", "may" or "might" where a clearer verb works.
- Use one word for one meaning, and keep it the same everywhere. Choose simple words ("use", not "utilize").
- Address the reader as "you". Give commands in the imperative ("Select the file").
- Keep standard terms of the project's field exactly as they are. Do not simplify them. Define a term once only if a newcomer needs it.
- Put the condition before the instruction ("If the file is over 50 MB, split it").

### Field terms that override the modal-verb rule
Engineering records use fixed terms with fixed meanings. Keep them exactly:
- Requirements use **shall** (binding), as in INCOSE, NASA and EARS practice.
- Priorities are **must / should / could** (and demand / wish). "should" here is a priority level, not a hedge.
- Keep method names as they are: FMEA, Pugh, House of Quality, EVT, verification, validation, and so on.
Outside these terms, the modal-verb rule applies.

### One word for one meaning in this skill
Use these terms consistently with the human: **stage**, **gate**, **exit criteria** (the agreed exit contract), **deliverable**, **homework**, **decider**, **requirement**, **need**, **concept**, **risk**. Do not switch to synonyms (phase, milestone review, checklist, task, owner) for the same thing.

## Humanizer essentials (remove AI writing patterns)
The full list with examples is in `third_party/humanizer/SOURCE.md`. The patterns that matter most here:
1. **No "not X but Y" contrasts** unless the reader actually holds X. State the point directly.
2. **No one-line closers** that repeat the paragraph ("That is the real win."), and no dramatic fragments.
3. **No sayings that sound deep** ("At its core...", "The real question is...").
4. **No staged run-ups** ("Let's dive in", "Here's the thing").
5. **No arguing with no one** ("To be clear", "This isn't about...").
6. **No forced triads.** Use three items only when there are three.
7. **No em or en dashes** in prose. Use a period, comma, colon or parentheses. Dashes inside code, commands, paths and IDs stay.
8. **No stacked qualifiers** ("could potentially"). Hedge only where the evidence is weak, and then say why (use the `[summary]` / `ASSUMPTION` tags).
9. **Avoid the stock AI words:** crucial, delve, enhance, key (as an adjective), landscape, leverage, pivotal, robust (figurative), seamless, showcase, underscore, valuable, vibrant.
10. **No inflated significance** ("a pivotal moment", "sets the stage"). Keep the fact.
11. **Use "is", "are", "has"** instead of "serves as", "boasts", "features".
12. **No bold as decoration.** Bold only a term the reader must not miss. No bold-label lists where plain sentences work.
13. **Sentence-case headings**, no emojis, no decorative rules.
14. **No chatbot residue:** "Great question", "I hope this helps", "Let me know if...". End on the last useful fact or the question you need answered.
15. **No writing about the document** ("The table below shows..."). Write about the product.
16. **Lead with the decision or the answer.** The decider already has the context in `engineering/`. Do not re-explain it before the point.

## Applying it
- Before sending a message or saving a deliverable section, check it against the house rules and the humanizer essentials. Fix the text, then send.
- Questions to the decider: one idea per question, the condition first, plain options. The option description says what happens if chosen.
- Keep the voice neutral and plain. These are engineering records, not marketing.
- Do not let style editing change a fact, number, ID, source or decision.
