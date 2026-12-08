# Threat modeling

**When:** Stage 3 (architecture) for anything with software, data, connectivity or physical access control; revisit in Stage 4 at detail level and whenever interfaces change.

Sources: Adam Shostack's four questions; STRIDE (Microsoft); LINDDUN for privacy.

## Four questions
1. **What are we working on?** Draw the system: elements, data stores, data flows, external entities, and **trust boundaries** (where data or control crosses between different levels of trust: device ↔ cloud, user ↔ server, company ↔ supplier).
2. **What can go wrong?** Walk each element and flow across a trust boundary through STRIDE:
   | Threat | Violates | Example |
   |---|---|---|
   | **S**poofing | Authentication | Someone pretends to be the device or user |
   | **T**ampering | Integrity | Firmware or data modified in transit or at rest |
   | **R**epudiation | Non-repudiation | A user denies an action; no audit trail |
   | **I**nformation disclosure | Confidentiality | Personal data leaked from logs or backups |
   | **D**enial of service | Availability | Service flooded; device bricked |
   | **E**levation of privilege | Authorization | Normal user gains admin rights |
   For personal data, also check privacy threats (linkability, identifiability, detectability, unawareness, non-compliance).
3. **What are we going to do about it?** For each threat: mitigate (control), eliminate (remove the feature or data), transfer, or accept (decider decides, logged). Mitigations become requirements or design changes.
4. **Did we do a good job?** Review coverage of every boundary-crossing flow; check mitigations are implemented and tested (Stage 5).

## Records
- Threats go into `risks.md` (category `security` or `privacy`), with mitigation and verification evidence.
- Accepted threats get a decision entry.

## Human / AI split
- Human: confirms system diagram and trust boundaries; decides accept/mitigate for significant threats; rates severity first.
- AI: drafts diagram, walks STRIDE systematically, proposes mitigations and requirements, checks coverage.

## Hardware and service notes
- Hardware: physical tampering, debug ports, supply-chain substitution, update mechanism integrity.
- Service: social engineering of staff, insider threats, process bypass.
