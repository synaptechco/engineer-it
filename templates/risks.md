# Risk register: <Product name>

> Living record. Started in Stage 0, fed by premortems (Stage 0/2), FMEA and threat models (Stages 3-4), test findings (Stage 5) and field data (Stages 6-7). Append and update only.

| ID | Risk (if <cause>, then <effect> on <what>) | Category | Severity (1-5) | Likelihood (1-5) | Priority (H/M/L) | Owner | Mitigation / action | Action verified? (evidence) | Origin | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| K-001 | | desirability | | | | | | | human | open |

<!--
Category: desirability (people want it) | feasibility (it can work) | viability (it pays / is sustainable) | usability | safety | security | regulatory | schedule | supply / manufacturing | operational | social impact
Severity and likelihood: rated by the decider as one table (AI may propose afterwards, labelled).
Priority (default rule, confirm in Stage 0):
  H if severity = 5, or (severity = 4 and likelihood >= 2), or severity x likelihood >= 12
  M if severity x likelihood >= 6
  L otherwise
For safety, security and regulatory risks, severity 4 is H regardless of likelihood.
Sanity check: if more than about a third of risks are H, revisit ratings with the decider; H should mean "must be closed by verified action before Stage 4's gate".
Origin: human | AI-suggested | AI-suggested, accepted | premortem | FMEA | threat model | test | field
Status: open | mitigating | closed (verified) | accepted (D-xxx) | stale (D-xxx)
A High risk is closed only when the action's effectiveness is verified, not when it is planned.
-->
