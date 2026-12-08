# User research with real people

**When:** Stage 0 (discover needs), Stage 2 (concept tests), Stage 5 (validation, usability), Stage 7 (post-release). The AI plans and synthesizes; the human (or their team) talks to real people. This is the clearest case where homework is the point.

Sources: NN/g (research method landscape, interviewing, usability testing), The Mom Test (talk about their life, specifics in the past, listen), JTBD switch interviews, Torres's story-based interviewing, critical incident technique.

## Choosing a method (NN/g dimensions)
| Goal | Method | Typical n |
|---|---|---|
| Understand current behavior and needs | Story-based interviews about specific past events; contextual observation | 5-8 per user group to start |
| Understand why people switch | JTBD switch interview (first thought, triggers, anxieties, habits) | 5-10 recent switchers |
| Check a concept is wanted | Concept test with sketches/storyboards, asking about past behavior and current workaround cost | 5-8 |
| Find usability problems | Moderated usability test, think-aloud, realistic tasks | ~5 per user group per round, iterate |
| Measure performance | Quantitative usability or field metrics | ~20+ |
| Validate in context | Field trial / beta / pilot | depends on risk |

## Interview rules (non-leading)
- Ask about specific past events: "Tell me about the last time you..." not "Would you use...?"
- Ask about their life and problem, not your idea. Do not pitch.
- Dig into what they did, what it cost them (time, money, effort), what they tried, what they gave up.
- Avoid compliments and hypotheticals as evidence. Commitment (time, money, introductions) is evidence.
- Listen more than you talk. Silence is fine.
- For commercial products, find out who pays and who approves the purchase (often not the user), what they pay today for the current solution or workaround, and how buying decisions are made.

## Procedure
1. **Plan with the decider:** research questions, who to recruit (and screening criteria), method, number, consent, recording.
2. **AI writes** the screener, the discussion guide (opening, past-behavior questions, probes, closing), and a notes template.
3. **Homework:** write the kit to `engineering/research/H-xxx-kit.md`; the human runs sessions and returns notes to `engineering/research/H-xxx-notes.md` (or shares transcripts). Record in `state.md`.
4. **Synthesis, human first:** the human lists what surprised them and what they heard repeatedly. Then the AI codes notes, clusters observations, and proposes insights and need statements with supporting quotes and counts. The human edits.
5. **Record** needs in `requirements.md` (with evidence links) and new risks in `risks.md`.

## Notes template
```
Session: P<n> | Date | Segment | Method
Context: <who they are, situation>
Story: <the specific event, step by step>
Pain points / costs: <with quotes>
Workarounds and tools used:
What they tried and abandoned:
Surprises:
Commitment signals: <offered time, money, intros, data>
```

## Pitfalls
- Asking people to predict future behavior.
- Only talking to friends or enthusiasts.
- Synthesizing by the AI alone (it smooths over the surprising minority view).
- If the human cannot reach users, record it as a high risk and an assumption; do not simulate users and present that as evidence. Simulated personas may help generate questions, never answers.
