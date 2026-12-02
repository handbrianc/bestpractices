# Spec Delta

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the seventeen-volume best-practices series as markdown files in `src/`, named `vol-N-<topic>.md` where N is the volume number 0-16 and `<topic>` is a kebab-case topic slug (for example `vol-3-security-practices.md`); volumes 0-12 are normative statement volumes and volumes 13-16 are companion volumes governed by the charter's companion-volume classification.

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-4-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 0 through 16, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, requirements to epics, story mapping, human-centered design, and epic to solution architecture

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-12 start with a top-level scope heading, and companion volumes 13-16 start with their original report headings preserved verbatim from supply

### Requirement: Companion planning-practice reports are preserved verbatim

The library SHALL include the four agile-planning best-practices research reports supplied by the maintainer as companion volumes in `src/` — `vol-13-requirements-to-epics.md`, `vol-14-story-mapping.md`, `vol-15-human-centered-design.md`, and `vol-16-epic-to-solution-architecture.md` — with their content preserved exactly as supplied; the series naming supersedes the originally recorded supplied-filename guarantee by maintainer decision, with byte fidelity as the preservation anchor.

#### Scenario: A companion report is located and read

- **WHEN** a reader opens any of the four companion reports by its filename under `src/`
- **THEN** the file exists and contains the full original report content, including its original headings, tables, page footers, and inline formatting

#### Scenario: Companion reports sit beside, not inside, the statement series

- **WHEN** `src/` is enumerated
- **THEN** each companion volume carries no `{Domain}-{Class}{Number}` statement identifiers and retains its research-report form (compiled source register rather than normative statements), distinguishing it from statement volumes 0-12

#### Scenario: Companion volumes are byte-faithful

- **WHEN** any companion volume is compared byte-for-byte against its supplied original
- **THEN** the contents are identical

### Requirement: Companion documents are advisory

The charter SHALL classify the companion volumes — Volumes 13-16, charter-designated advisory members of the series — as advisory, non-normative context: they carry no `{Domain}-{Class}{Number}` identifiers, make no SHALL claims on implementations, are preserved verbatim as supplied, and yield to statement-volume guardrails (Volumes 0-12) on conflict.

#### Scenario: A companion report conflicts with a volume guardrail

- **WHEN** guidance in a companion volume conflicts with a guardrail of the statement volumes
- **THEN** the statement-volume guardrail governs, the resolution follows the charter's precedence ladder, and resolving it requires no modification of the companion volume

#### Scenario: An agent loads companion context

- **WHEN** an agent working a task consults a companion volume for background
- **THEN** the agent treats the companion volume as context and evidence, not as a compliance target, and reports adherence only against statement volumes

## ADDED Requirements

### Requirement: Charter maps and routes the companion volumes

The charter SHALL extend its document system to the companion volumes: the volume map (Section 2.1) lists Volumes 13-16 with their topics marked as companion; the agent loading map (Section 7.1) routes requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to them as advisory context; and Section 2.5 defines the companion-volume class — advisory, no identifiers, verbatim preservation, statement-volume guardrail precedence on conflict.

#### Scenario: The volume map names the companion volumes

- **WHEN** a reader opens the charter's volume map (Section 2.1)
- **THEN** Volumes 13-16 appear with their topics and companion marking, in series order after Volume 12

#### Scenario: The loading map routes method work to companions

- **WHEN** an agent maps a task involving requirements elicitation, epic definition, story mapping, human-centered design, or solution-architecture method work
- **THEN** the loading map sends it to the corresponding companion volumes as advisory context, and adherence is reported only against statement volumes

#### Scenario: Companion citations resolve by volume number

- **WHEN** a reader follows a companion citation in a statement volume, such as Vol 12's intake-QC human-method sources or Vol 11's HCD reference
- **THEN** the citation resolves to a companion volume by number under the charter's Section 2.5
