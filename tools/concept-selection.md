# Concept selection

**When:** Stage 2 (selecting a concept); Stage 3 (architecture trade studies use the same scoring mechanics).

Sources: Pugh's controlled convergence; Ulrich & Eppinger concept screening and scoring; Mattson's evaluation matrix ("the matrix doesn't make decisions").

## Principles
- Selection is **repeated rounds of narrowing and improving**, not a one-shot score.
- **Criteria come from the key success measures and top risks.** Weights are set by the decider **before** scoring.
- **Decider scores first**; AI scores second; disagreements are the agenda.
- Matrices inform; the decider decides. Record the rationale in words.

## Round type 1: Pugh screening (+ / S / –)
1. Choose a **datum** (reference): usually the best existing solution or the current front-runner.
2. Columns: concepts. Rows: criteria (unweighted).
3. Rate each concept vs the datum: + better, S same, – worse.
4. Sum +, S, – per concept. Do not treat the sum as the answer.
5. **Improve:** for each promising concept, ask what would turn its – into +; can it borrow a strength from another concept? Create improved or hybrid concepts.
6. **Eliminate** clearly dominated concepts (log reasons). Change the datum to the strongest survivor and repeat. 2-3 rounds usually.

| Criterion | Datum: C-00 existing | C-03 | C-07 | C-11 | C-14 |
|---|---|---|---|---|---|
| Lift rate | S | + | – | + | S |
| Unit cost | S | – | + | S | + |
| Repairable locally | S | + | + | – | + |
| Σ+ / ΣS / Σ– | | 2/0/1 | 2/0/1 | 1/1/1 | 2/1/0 |

## Round type 2: weighted scoring (finalists)
1. Criteria with weights (decider-set, sum to 100%).
2. Rate each finalist 1-5 per criterion against defined anchors (write what 1, 3 and 5 mean for each criterion).
3. Use evidence: test results, analyses, benchmarks. Note the evidence per score.
4. Weighted total = Σ weight × rating. Run a sensitivity check: does the winner change if the top weight shifts ±10%? If it does, the decision rests on that weight: discuss it.

## Option: technical and economic evaluation (Pahl & Beitz / VDI 2225)
Use when cost is a key measure or when a single weighted score hides a cost-versus-performance trade-off.
1. Split the criteria into **technical** (performance, reliability, safety, usability...) and **economic** (unit cost, development cost, operating and maintenance cost). Demands are pass/fail filters first: any concept missing a demand is out.
2. Score each finalist on both sets as above (decider first). Normalize each to a rating between 0 and 1: technical rating R_t = weighted score / maximum possible; economic rating R_e likewise (or ideal cost / estimated cost).
3. Plot each concept on a chart of R_t (x) vs R_e (y), or tabulate. The best concepts lie near the top-right; the diagonal R_t = R_e marks a balanced design.
4. Discuss with the decider: a concept with high R_t but low R_e may be worth improving on cost; one with balanced but middling ratings may be the safer choice. Record the chart and the reasoning in the decision entry.

## Human / AI split
- Human: criteria approval, weights, ratings first, final decision.
- AI: builds matrices, proposes criteria from records, rates second with evidence, computes totals and sensitivity, proposes improvements and hybrids, writes the decision record including every eliminated concept and why.

## Records
- Matrices in the deliverable; each elimination and the final selection in `decisions.md` with alternatives and revisit conditions.

## Pitfalls
- Weights adjusted after seeing scores.
- Criteria that double-count the same measure.
- Picking the top score without asking why it won.
