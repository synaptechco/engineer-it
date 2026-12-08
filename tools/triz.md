# TRIZ (resolving contradictions)

**When:** a requirement trade-off where improving one measure worsens another (Stage 1 conflicts, QFD roof "–" pairs), or a physical contradiction (a part must be both X and not-X). Stages 2-4.

Sources: Altshuller's TRIZ; 39 engineering parameters, contradiction matrix and 40 inventive principles; ideal final result; separation principles.

## Procedure
1. **State the contradiction.**
   - Technical: "If we improve <parameter A>, then <parameter B> gets worse." Example: making the frame stronger (A) makes it heavier (B).
   - Physical: "<Element> must be <property> to satisfy X and must be <opposite> to satisfy Y." Example: the lid must be open for filling and closed for transport.
2. **Ideal final result (IFR).** Describe the ideal: the function is performed with no cost, no harm, no added parts ("the system itself" does it). Ask what resources already present (materials, fields, time, space, the user) could deliver it.
3. **Technical contradiction → principles.** Map A and B to the closest of the 39 parameters (e.g. weight of moving object, strength, speed, reliability, ease of manufacture, adaptability). Look up the contradiction matrix cell for suggested principles (research an online matrix if needed and cite it). If the matrix is not available, scan all 40 principles below and pick the ones that plausibly apply.

The 40 inventive principles: 1 Segmentation · 2 Taking out · 3 Local quality · 4 Asymmetry · 5 Merging · 6 Universality · 7 Nesting ("nested doll") · 8 Anti-weight · 9 Preliminary anti-action · 10 Preliminary action · 11 Beforehand cushioning · 12 Equipotentiality · 13 The other way round · 14 Spheroidality / curvature · 15 Dynamics · 16 Partial or excessive action · 17 Another dimension · 18 Mechanical vibration · 19 Periodic action · 20 Continuity of useful action · 21 Skipping (rushing through) · 22 Blessing in disguise (harm into benefit) · 23 Feedback · 24 Intermediary · 25 Self-service · 26 Copying · 27 Cheap short-living objects · 28 Mechanics substitution · 29 Pneumatics and hydraulics · 30 Flexible shells and thin films · 31 Porous materials · 32 Color changes · 33 Homogeneity · 34 Discarding and recovering · 35 Parameter changes · 36 Phase transitions · 37 Thermal expansion · 38 Strong oxidants · 39 Inert atmosphere · 40 Composite materials.
4. **Physical contradiction → separation.** Separate the opposite requirements in **time** (open while filling, closed while moving), **space** (stiff here, flexible there), **condition** (rigid under load, soft at rest), or **scale/system level** (each link flexible, chain rigid).
5. **Generate concepts** from each suggested principle: what would this principle look like in our product? Record them as concepts (origin `TRIZ: <principle>`).

## Software and service analogs
Technical contradictions exist outside hardware: security vs convenience, latency vs consistency, personalization vs privacy, staff cost vs response time. Principles transfer by analogy: segmentation (microservices, tiered service), prior action (precompute, pre-fill), dynamics (adaptive behavior), self-service, feedback, cheap short-living objects (ephemeral environments), another dimension (asynchronous channel).

## Human / AI split
- Human: confirms the contradiction is real and important; judges which resolutions are plausible.
- AI: states contradictions crisply, maps parameters, retrieves principles and examples, generates candidate resolutions (labelled).

## Pitfalls
- Using TRIZ on a trade-off that the decider is happy to settle by priority (just decide it).
- Forcing a principle that does not fit; treat the matrix as prompts, not answers.
