# Spec Delta — best-practices-library

## MODIFIED Requirements

### Requirement: Volumes are self-contained and cross-referenced

Each volume SHALL open with a scope statement, and SHALL close with an extensibility and cross-references section pointing at related volumes; each volume SHALL carry its own agent adherence checklist where the charter's protocol requires one. When guidance is substantively restated across statement volumes, exactly one statement SHALL own the guidance and the restatements SHALL point to the canonical statement while naming only their own volume-specific delta; guidance cited by statement identifier SHALL live in a numbered statement, not unnumbered prose.

#### Scenario: A cross-reference resolves

- **WHEN** a reader follows a cross-reference such as "DS-G3 (Vol 2)" from another volume
- **THEN** the cited statement exists in `src/vol-2-dependency-supply-chain.md` with the meaning the citing volume claims

#### Scenario: Shadow duplication resolves to a canonical statement

- **WHEN** the same guidance appears as statements in more than one volume, such as remediation SLAs stated in Volumes 2, 3, and 10
- **THEN** exactly one statement is canonical, the others point to it and state only their volume-specific delta, and following the pointer yields guidance identical in meaning

#### Scenario: A cited referent is a numbered statement

- **WHEN** a statement cites another volume's guidance by statement identifier
- **THEN** the referent carries that identifier as a numbered statement in its owning volume; guidance that exists only as unnumbered prose is promoted to a numbered statement so the citation resolves

### Requirement: Dark-factory operations volume is chartered and present

The library SHALL contain `src/vol-12-dark-factory.md` governing the agentic software factory as a first-class system — its reference architecture, lights-out exception protocol, control room with kill-switch and quarantine semantics, mechanized intake quality control, factory disaster recovery with a lights-on fallback mode, factory-speed learning loop into the corpus evolution, operating organization, control-tower UX, and factory unit economics — using only `{DF}-{Class}{Number}` identifiers under the charter's `DF` domain code, with the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) each referencing Volume 12. The volume SHALL declare the canonical work-item taxonomy its intake triage (`DF-G5`) resolves against, and its composition map (§10) SHALL include every statement volume 0–11.

#### Scenario: The factory volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-12-dark-factory.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a scope heading, carries statements only in the `DF` domain declared by the charter, and the charter's volume map, identifier scheme, and agent loading map each name Volume 12

#### Scenario: Lights-out subjects are covered

- **WHEN** the factory volume's sections are enumerated
- **THEN** each of the following subjects carries at least one normative statement: factory reference architecture and stage artifacts; lights-out exception protocol (asynchronous approvals, approval-timeout policies, delegated authority, residual attention budget); control room (fleet health telemetry, watchdogs, kill switch, quarantine-and-hold); mechanized intake quality control; factory disaster recovery and lights-on fallback; factory-speed learning loop; operating organization and exception-queue ownership; control-tower UX; factory unit economics

#### Scenario: Factory controls resolve to owning volumes

- **WHEN** a reader follows Vol 12's cross-references for agent identity and credential lifecycle, AI-regulation duties, pipeline red-team cadence, cross-run memory governance, fleet capacity and provider-outage posture, machine-authored test verification, or agentic UI generation
- **THEN** the referenced volume (3, 7, 10, or 11) contains the corresponding normative statements, and no factory subject is stated twice with conflicting guidance

#### Scenario: Intake triage resolves against a canonical taxonomy

- **WHEN** Vol 12's intake triage classifies an incoming work item against the epic/story hierarchy on which companion Volumes 13 and 14 give conflicting accounts
- **THEN** the taxonomy applied is the one declared in Vol 12 §3, the companions are treated as advisory sources under the charter's companion-volume class, and the conflict resolves without modifying either companion file

#### Scenario: The composition map covers the statement series

- **WHEN** Vol 12's composition map (§10) is enumerated for the statement volumes routing factory subjects
- **THEN** the map includes Volume 1 (software engineering foundations) and Volume 2 (dependency and supply chain), and every factory subject names an owning statement volume
