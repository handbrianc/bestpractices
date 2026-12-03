# Spec Delta

## MODIFIED Requirements

### Requirement: Volumes are self-contained and cross-referenced

Each volume SHALL open with a scope statement, and SHALL close with an extensibility and cross-references section pointing at related volumes; each volume SHALL carry its own agent adherence checklist where the charter's protocol requires one. When guidance is substantively restated across statement volumes, exactly one statement SHALL own the guidance and the restatements SHALL point to the canonical statement while naming only their own volume-specific delta; guidance cited by statement identifier SHALL live in a numbered statement, not unnumbered prose. Internal section references SHALL resolve the same way identifier citations do: a statement that cites a section of its own volume (for example "(Section 5.2)") SHALL find that section present, carrying the guidance the citation claims.

#### Scenario: A cross-reference resolves

- **WHEN** a reader follows a cross-reference such as "DS-G3 (Vol 2)" from another volume
- **THEN** the cited statement exists in `src/vol-02-dependency-supply-chain.md` with the meaning the citing volume claims

#### Scenario: Shadow duplication resolves to a canonical statement

- **WHEN** the same guidance appears as statements in more than one volume, such as remediation SLAs stated in Volumes 2, 3, and 10
- **THEN** exactly one statement is canonical, the others point to it and state only their volume-specific delta, and following the pointer yields guidance identical in meaning

#### Scenario: A cited referent is a numbered statement

- **WHEN** a statement cites another volume's guidance by statement identifier
- **THEN** the referent carries that identifier as a numbered statement in its owning volume; guidance that exists only as unnumbered prose is promoted to a numbered statement so the citation resolves

#### Scenario: An internal section reference resolves

- **WHEN** a statement cites a section of its own volume by number, such as Vol 5's `DA-G2` and `DA-G11` citing "(Section 5.2)"
- **THEN** the referenced section exists in that volume and carries the backward-compatibility guidance the citations claim

## ADDED Requirements

### Requirement: Statement volumes carry section narrative

Each statement volume 1-15 SHALL carry section-level narrative added around its statements so a cold reader receives a full treatment of each section's subject: a framing paragraph under content headings that governs what the section covers and the failure trajectory it prevents; connective prose between statement groups that carries the reasoning arc and resolves trade-offs toward the charter's precedence ladder without re-deciding it; and grounding passages (technology-agnostic scenarios, consequences-in-operation, small trade-off tables, representative-technology notes) where the statements alone leave the subject incomplete. The narrative SHALL be purely additive: existing lines - statements, bullets, headings, checklists - remain byte-identical, no new `{Domain}-{Class}{Number}` identifiers are introduced by narrative, guidance owned by another volume is pointed to by identifier rather than restated, and sections the charter closes (scope, agent adherence checklist, extensibility and cross-references) gain no narrative duty. Volumes 0 and 16-19 are exempt: the charter is the binding constitution and the companion volumes are preserved verbatim.

#### Scenario: A statement section opens with framing

- **WHEN** a reader opens a content section of a statement volume 1-15 that carries numbered statements
- **THEN** the section opens with narrative naming what it governs and the failure it prevents before the statements begin, and the statements themselves are unchanged

#### Scenario: Narrative additions are purely additive

- **WHEN** the narrative clarification is diffed against the prior revision of a statement volume
- **THEN** the diff contains only added lines - zero modified statements, zero deleted lines, zero identifier changes - and markdown remains valid

#### Scenario: Narrative points rather than restates

- **WHEN** narrative prose approaches guidance canonically owned by another volume's statement
- **THEN** the prose cites the owning identifier (for example "QA-G2 (Vol 10)") and states only its own volume-specific delta, and no guidance is restated with divergent meaning

### Requirement: Flagged topic gaps carry owning statements

The series SHALL close the topic gaps recorded in the 2026-12 narrative review by giving each subject below an owning numbered statement in its listed volume, taking the next unused number in that domain per the charter's additive-evolution rules (Vol 0, Section 3.4): Volume 1 - cancellation semantics and cleanup of in-flight work as a first-class path (Section 2.4), and characterization/golden-master testing as the stated pin before refactoring poorly understood regions (Section 4); Volume 2 - separation of build-time and development dependencies from the production artifact (Section 7), and internal shared libraries governed as first-class dependencies (Section 2); Volume 3 - a security-incident communications plan (Section 6), and selection criteria for the managed secrets system itself (Section 3.5); Volume 4 - platform-scope disaster-recovery rebuild drills against declared RTO/RPO (Section 8); Volume 5 - the cache-as-source-of-truth anti-pattern (Section 6), and versioned contracts for datasets consumed by others (Section 7); Volume 6 - request-reply over messaging with correlation and fallback semantics (Section 2), producer-side backpressure honoring (Section 5), and declared retention-tier and replication decisions for the log (Section 3); Volume 8 - a designed degradation path and model-snapshot pinning for model-backed components (Section 10); Volume 9 - error-budget burn routing reliability work into the delivery flow (Section 5); Volume 10 - periodic whole-suite decommissioning review (Section 5), portfolio-wide flaky-test root-cause classification (Section 5), and contract-test generation from published API specifications (Section 5); Volume 11 - client-side error and crash observability (Section 5), a consumer-migration path for design-system breaking changes (Section 4), and zoom/reflow accessibility verification (Section 6); Volume 12 - blocked-forever work items aging out of ready by policy (Section 2.3), backup and restore discipline for the factory's own corpus and policy stores (Section 6), energy as a recorded factor in model economics at fleet scale (Section 2.5), and a declared burst policy for intake above triage capacity (Section 3); Volume 14 - per-component token accounting measured in operation against the assembly recipe's budgets, schema versioning of durable notes across model and harness upgrades, and tenant isolation reviewed for shared cached prefixes; Volume 15 - failure semantics in delegation contracts (retry, timeout, partial return, orphaned work), mid-run re-authentication planned for long-running harness sessions, per-sub-agent model tiering as a routing decision, and declared live-progress versus final-return reporting for sub-agents. New statements SHALL state only the owning volume's delta where a sibling volume owns adjacent guidance, citing the canonical identifier.

#### Scenario: Every registered gap resolves to an owning statement

- **WHEN** the gap register above is enumerated volume by volume
- **THEN** each listed subject carries at least one numbered statement in its owning volume at the section named, and no subject is left owned only by unnumbered prose or an incidental mention

#### Scenario: New statements evolve additively

- **WHEN** a gap-closing statement is added to a domain
- **THEN** it takes the next unused number in that domain, no existing identifier changes meaning, and any adjacent guidance owned by another volume is cited by identifier rather than restated
