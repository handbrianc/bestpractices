# Spec Delta — best-practices-library

## ADDED Requirements

### Requirement: Round-2 narrative review gaps carry owning statements

The series SHALL close the topic gaps recorded in the 2026-12-04 narrative punch-up review (the review that verified every statement volume 0-15 against the section-narrative requirement) by giving each subject below an owning numbered statement in its listed volume, taking the next unused number in that domain per the charter's additive-evolution rules (Vol 0, Section 3.4): Volume 2 - ongoing upstream health monitoring for Tier 0-1 dependencies and adopted models, feeding DS-G11 and the license-flip rule (Section 4.2); Volume 3 - account recovery and credential-reset flows governed as authentication surface at login's assurance standard or higher (Section 3.3); Volume 6 - consumer-contract validation and staged replay/rebuild exercise as event-flow acceptance evidence (Section 5); Volume 7 - adaptation-method tiering (prompt and context engineering first, retrieval second, custom weights last) as a placement principle (Section 2.1); Volume 8 - estate- and portfolio-level decisions (build versus buy, capability duplication, concentration risk) under the same record-and-review discipline as single-system architecture (Section 6); Volume 10 - coverage bounded as a gap detector with risk-set targets and assertion strength verified by mutation testing (Section 2.2); Volume 11 - offline and intermittent operation as a designed degradation path with client-side storage under declared ownership (Section 4); Volume 12 - periodic outgoing quality sampling of shipped machine-authored changes feeding DF-G24 (Section 7); Volume 15 - ask-versus-proceed decision classes declared per agent for interactive agents (Section 3.1). New statements SHALL state only the owning volume's delta where a sibling volume owns adjacent guidance, citing the canonical identifier.

#### Scenario: Every round-2 gap resolves to an owning statement

- **WHEN** the round-2 register above is enumerated volume by volume
- **THEN** each of the nine subjects carries at least one numbered statement in its owning volume at the section named - DS-G31 in Vol 2, SC-G46 in Vol 3, EV-G32 in Vol 6, AI-P33 in Vol 7, AR-G19 in Vol 8, QA-G44 in Vol 10, UI-G36 in Vol 11, DF-G52 in Vol 12, and AI-G102 in Vol 15, as numbered at proposal time - and no subject is left owned only by unnumbered prose or an incidental mention

#### Scenario: Round-2 statements evolve additively

- **WHEN** a round-2 gap-closing statement is applied to its volume
- **THEN** it takes the next unused number in its domain as verified against the corpus at apply time, no existing identifier changes meaning, adjacent guidance owned by another volume is cited by identifier rather than restated, and no existing line of any volume is modified

#### Scenario: Narrative and statements stay consistent

- **WHEN** the narrative additions applied alongside this change reference a round-2 subject
- **THEN** the narrative cites the owning statement's identifier rather than stating the rule unnumbered, and no narrative passage conflicts with the statement's guidance
