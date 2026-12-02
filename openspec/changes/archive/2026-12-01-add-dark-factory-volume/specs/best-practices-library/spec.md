# Spec Delta

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the thirteen-volume best-practices series as markdown files in `src/`, named `vol-N-<topic>.md` where N is the volume number 0-12 and `<topic>` is a kebab-case topic slug (for example `vol-3-security-practices.md`).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-4-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 0 through 12, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, and dark factory and agentic pipeline

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown starting with a top-level scope heading

## ADDED Requirements

### Requirement: Dark-factory operations volume is chartered and present

The library SHALL contain `src/vol-12-dark-factory.md` governing the agentic software factory as a first-class system — its reference architecture, lights-out exception protocol, control room with kill-switch and quarantine semantics, mechanized intake quality control, factory disaster recovery with a lights-on fallback mode, factory-speed learning loop into the corpus evolution, operating organization, control-tower UX, and factory unit economics — using only `{DF}-{Class}{Number}` identifiers under the charter's `DF` domain code, with the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) each referencing Volume 12.

#### Scenario: The factory volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-12-dark-factory.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a scope heading, carries statements only in the `DF` domain declared by the charter, and the charter's volume map, identifier scheme, and agent loading map each name Volume 12

#### Scenario: Lights-out subjects are covered

- **WHEN** the factory volume's sections are enumerated
- **THEN** each of the following subjects carries at least one normative statement: factory reference architecture and stage artifacts; lights-out exception protocol (asynchronous approvals, approval-timeout policies, delegated authority, residual attention budget); control room (fleet health telemetry, watchdogs, kill switch, quarantine-and-hold); mechanized intake quality control; factory disaster recovery and lights-on fallback; factory-speed learning loop; operating organization and exception-queue ownership; control-tower UX; factory unit economics

#### Scenario: Factory controls resolve to owning volumes

- **WHEN** a reader follows Vol 12's cross-references for agent identity and credential lifecycle, AI-regulation duties, pipeline red-team cadence, cross-run memory governance, fleet capacity and provider-outage posture, machine-authored test verification, or agentic UI generation
- **THEN** the referenced volume (3, 7, 10, or 11) contains the corresponding normative statements, and no factory subject is stated twice with conflicting guidance

### Requirement: Companion documents are advisory

The charter SHALL classify companion documents — the non-`vol-` research reports in `src/` — as advisory, non-normative context: they carry no `{Domain}-{Class}{Number}` identifiers, make no SHALL claims on implementations, and yield to volume guardrails on conflict.

#### Scenario: A companion report conflicts with a volume guardrail

- **WHEN** guidance in a companion report conflicts with a guardrail of the volume series
- **THEN** the volume guardrail governs, the resolution follows the charter's precedence ladder, and resolving it requires no modification of the companion report

#### Scenario: An agent loads companion context

- **WHEN** an agent working a task consults a companion report for background
- **THEN** the agent treats the report as context and evidence, not as a compliance target, and reports adherence only against volume statements
