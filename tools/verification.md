# Verification and validation

**When:** planned in Stage 1 (method per requirement) and Stage 3 (verification matrix), procedures in Stage 4, executed in Stage 5, acceptance in Stage 6.

Sources: V-model; INCOSE / ISO 15288 verification and validation processes; NASA SE Handbook (verification methods, qualification vs acceptance); NN/g usability testing.

## Definitions
- **Verification:** did we build it right? Evidence that each requirement is met, by its stated method.
- **Validation:** did we build the right thing? Evidence that the product meets user needs in the intended environment, against the ConOps.
- **Qualification:** verifying the design once (often with margins beyond normal use).
- **Acceptance:** checking each produced unit or deployment meets spec.

## Verification matrix
Lives in `requirements.md`. Each requirement gets one or more V-rows:
| V-ID | Requirement | Method (A/I/D/T) | Level (system / subsystem / unit) | Procedure | Evidence | Result | Date |
Plan bottom-up: unit and subsystem verification before system. Every requirement covered; every V-row traces to a requirement.

## Test procedure template
```
V-<id> — verifies R-<id>
Objective:
Method: Analysis | Inspection | Demonstration | Test
Item under test (version/serial/build):
Setup and equipment (with calibration where relevant):
Steps:
Data to record:
Pass criterion (from requirements.md acceptance criterion):
Result: pass | fail | blocked   Evidence link:
Run by / date:
```

## Executing
- Run in order of risk and dependency; stop and disposition failures promptly.
- Record measured values in `requirements.md`. A requirement is `verified` only with linked evidence.
- Failures: log a discrepancy (what, where, severity), root cause, disposition (fix / waive / defer) by the decider, re-verify after fixes.

## Usability testing (validation-flavored, iterative)
- About 5 participants per distinct user group per round finds most major problems; fix and run another round rather than one large round.
- Realistic tasks derived from the ConOps; think-aloud; observe, do not help.
- Record task success, time, errors, and problems with severity.
- Human runs or observes sessions (homework); decider reviews raw findings first, then AI synthesizes and proposes fixes.

## Validation trials
- Real users, real tasks, realistic environment (field trial, beta, pilot).
- Measure against Stage 0 success metrics and the key success measures.
- Capture unexpected uses and failures; they feed Stage 7 and risks.

## Software specifics
Automated unit, integration and end-to-end tests in CI; load and soak tests; security testing; accessibility audits; staged environments; release candidates with beta users.

## Hardware specifics
Environmental, mechanical, electrical safety and EMC tests as required; accelerated life testing; certification testing at accredited labs where required (homework); DVT on production-intent builds (see `build-gates.md`).
