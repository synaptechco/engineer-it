# QFD and the House of Quality

**When:** Stage 1 to translate needs into measures and prioritize them. Full House of Quality when the product has many needs and measures, strong competition, or high cost of late change; otherwise the relationship matrix alone.

Sources: Akao's QFD; Hauser & Clausing "The House of Quality" (HBR, 1988); Ulrich & Eppinger needs-metrics matrix.

## Level 1: needs × measures matrix (always)
| | M1 <measure, units> | M2 | M3 | ... |
|---|---|---|---|---|
| N-001 <need> (importance 5) | ● | ○ | | |
| N-002 (importance 3) | | ▲ | ● | |

Strength: ● strong (9), ○ medium (3), ▲ weak (1).

Checks:
- A need row with no ● → missing measure.
- A measure column with no marks → measure serves no need (drop or justify).
- Measure priority = Σ (need importance × strength). Use it to rank which measures become key success measures.

## Level 2: full House of Quality (when warranted)
Add, around the matrix:
1. **Competitive assessment (right "wall"):** how users rate us vs competitors on each need (from Stage 0 research and interviews).
2. **Technical benchmarks (basement):** competitor values on each measure (from research), our ideal and acceptable values.
3. **Correlation roof:** pairs of measures that help (+) or fight (–) each other. Every "–" is a contradiction to carry into TRIZ (Stage 2) or a decided trade-off.
4. **Direction of improvement:** ↑ more is better, ↓ less is better, ◎ target value.

## Procedure
1. AI builds the empty matrix from Needs and draft measures.
2. Human marks relationships they are sure of first; AI proposes the rest, labelled.
3. Human confirms; AI computes priorities and flags gaps.
4. Record the matrix in the Stage 1 deliverable; key measures go to `requirements.md`.

## Pitfalls
- Spending hours on weak relationships; the value is in gaps and contradictions.
- Using importance numbers the decider did not set.
- Treating the computed priority as a decision rather than an input.
