# Tolerance analysis and design of experiments

**When:** Stage 4 (detail) for hardware fits and process parameters; Stage 5 when tests show sensitivity to parameters. Software analog: performance tuning experiments and A/B tests (see notes at the end).

## Tolerance stack-up
1. Identify the critical dimension (gap, alignment, preload) and the chain of part dimensions that contribute to it (draw the loop).
2. For each contributor: nominal, tolerance (±), and sign (+ if increasing it increases the gap).
3. **Worst case:** gap range = Σ nominals ± Σ tolerances. Guarantees fit for every part; often forces tight, costly tolerances.
4. **Statistical (RSS):** gap tolerance = √(Σ tolerance²). Allows looser tolerances when parts are independent and processes centered; underestimates risk when means drift or few parts are in the stack.
5. Choose the method per risk (worst case for safety or low volume; RSS with margin for high volume with process control).
6. Adjust tolerances: tighten only the contributors that matter most; loosen the rest to cut cost.
Record the stack in the Stage 4 deliverable; feed predicted values into `requirements.md`.

## Design of experiments (DOE)
Source: NIST/SEMATECH e-Handbook of Statistical Methods.
1. **Objective:** which response (output) to improve or make robust; which factors (inputs) might matter; ranges.
2. **Screening:** many factors, few runs (fractional factorial or Plackett-Burman) to find the vital few.
3. **Characterize:** full factorial on the vital few to estimate main effects and interactions.
4. **Optimize:** response surface designs (central composite, Box-Behnken) if you need the best setting.
5. **Confirm:** run at the chosen setting to confirm the predicted response.
Rules: randomize run order, replicate to estimate noise, block nuisance factors, record everything.
AI designs the run table and analyzes results; the human runs the experiments (homework) and records data in the provided sheet.

## Software and service notes
- Performance tuning: treat configuration parameters as factors; run controlled load tests.
- A/B tests: one primary metric decided in advance, sample size calculated before starting, no peeking-driven stopping, guardrail metrics.
- Service: pilot variants of a process in comparable locations or time periods.
