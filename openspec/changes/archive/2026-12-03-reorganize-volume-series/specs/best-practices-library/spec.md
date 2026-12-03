# best-practices-library Specification

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the twenty-volume best-practices series as markdown files in `src/`, named `vol-NN-<topic>.md` where NN is the zero-padded two-digit volume number 00-19 and `<topic>` is a kebab-case topic slug (for example `vol-03-security-practices.md`); volumes 0-15 are normative statement volumes and volumes 16-19 are companion volumes governed by the charter's companion-volume classification. The series numbers its classes contiguously: the charter (0), the core statement volumes (1-11), the dark factory and agentic pipeline (12), the AI practice deep-dives of Volume 7 (13-15), and the companion advisory reports (16-19).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-04-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 00 through 19 in zero-padded form, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, prompt engineering practice, context engineering practice, agentic engineering practice, requirements to epics, story mapping, human-centered design, and epic to solution architecture

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-15 start with a top-level scope heading, and companion volumes 16-19 start with their original report headings preserved verbatim from supply

#### Scenario: The number line groups volumes by class

- **WHEN** the series is enumerated in number order
- **THEN** no advisory companion volume appears between the charter, the core statement volumes, the dark factory, or the practice deep-dives, and the practice deep-dives are numbered to ascend with the Vol 7 section each deepens (prompt engineering practice 13 for §3, context engineering practice 14 for §4, agentic engineering practice 15 for §5)

### Requirement: Volumes are self-contained and cross-referenced

Each volume SHALL open with a scope statement, and SHALL close with an extensibility and cross-references section pointing at related volumes; each volume SHALL carry its own agent adherence checklist where the charter's protocol requires one. When guidance is substantively restated across statement volumes, exactly one statement SHALL own the guidance and the restatements SHALL point to the canonical statement while naming only their own volume-specific delta; guidance cited by statement identifier SHALL live in a numbered statement, not unnumbered prose.

#### Scenario: A cross-reference resolves

- **WHEN** a reader follows a cross-reference such as "DS-G3 (Vol 2)" from another volume
- **THEN** the cited statement exists in `src/vol-02-dependency-supply-chain.md` with the meaning the citing volume claims

#### Scenario: Shadow duplication resolves to a canonical statement

- **WHEN** the same guidance appears as statements in more than one volume, such as remediation SLAs stated in Volumes 2, 3, and 10
- **THEN** exactly one statement is canonical, the others point to it and state only their volume-specific delta, and following the pointer yields guidance identical in meaning

#### Scenario: A cited referent is a numbered statement

- **WHEN** a statement cites another volume's guidance by statement identifier
- **THEN** the referent carries that identifier as a numbered statement in its owning volume; guidance that exists only as unnumbered prose is promoted to a numbered statement so the citation resolves

### Requirement: Companion planning-practice reports are preserved verbatim

The library SHALL include the four agile-planning best-practices research reports supplied by the maintainer as companion volumes in `src/` — `vol-16-requirements-to-epics.md`, `vol-17-story-mapping.md`, `vol-18-human-centered-design.md`, and `vol-19-epic-to-solution-architecture.md` — with their content preserved exactly as supplied; the series naming supersedes the originally recorded supplied-filename guarantee by maintainer decision, with byte fidelity as the preservation anchor.

#### Scenario: A companion report is located and read

- **WHEN** a reader opens any of the four companion reports by its filename under `src/`
- **THEN** the file exists and contains the full original report content, including its original headings, tables, page footers, and inline formatting

#### Scenario: Companion reports sit beside, not inside, the statement series

- **WHEN** `src/` is enumerated
- **THEN** each companion volume carries no `{Domain}-{Class}{Number}` statement identifiers and retains its research-report form (compiled source register rather than normative statements), distinguishing it from statement volumes 0-15

#### Scenario: Companion volumes are byte-faithful

- **WHEN** any companion volume is compared byte-for-byte against its supplied original
- **THEN** the contents are identical

### Requirement: Companion documents are advisory

The charter SHALL classify the companion volumes — Volumes 16-19, charter-designated advisory members of the series — as advisory, non-normative context: they carry no `{Domain}-{Class}{Number}` identifiers, make no SHALL claims on implementations, are preserved verbatim as supplied, and yield to statement-volume guardrails (Volumes 0-15) on conflict.

#### Scenario: A companion report conflicts with a volume guardrail

- **WHEN** guidance in a companion volume conflicts with a guardrail of the statement volumes
- **THEN** the statement-volume guardrail governs, the resolution follows the charter's precedence ladder, and resolving it requires no modification of the companion volume

#### Scenario: An agent loads companion context

- **WHEN** an agent working a task consults a companion volume for background
- **THEN** the agent treats the companion volume as context and evidence, not as a compliance target, and reports adherence only against statement volumes

### Requirement: Charter maps and routes the companion volumes

The charter SHALL extend its document system to the companion volumes: the volume map (Section 2.1) lists Volumes 16-19 with their topics marked as companion; the agent loading map (Section 7.1) routes requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to them as advisory context; and Section 2.5 defines the companion-volume class — advisory, no identifiers, verbatim preservation, statement-volume guardrail precedence on conflict.

#### Scenario: The volume map names the companion volumes

- **WHEN** a reader opens the charter's volume map (Section 2.1)
- **THEN** Volumes 16-19 appear with their topics and companion marking, in series order after Volume 15

#### Scenario: The loading map routes method work to companions

- **WHEN** an agent maps a task involving requirements elicitation, epic definition, story mapping, human-centered design, or solution-architecture method work
- **THEN** the loading map sends it to the corresponding companion volumes as advisory context, and adherence is reported only against statement volumes

#### Scenario: Companion citations resolve by volume number

- **WHEN** a reader follows a companion citation in a statement volume, such as Vol 12's intake-QC human-method sources or Vol 11's HCD reference
- **THEN** the citation resolves to a companion volume by number under the charter's Section 2.5

### Requirement: AI practice deep-dive volumes are chartered and present

The library SHALL contain `src/vol-13-prompt-engineering-practice.md`, `src/vol-14-context-engineering-practice.md`, and `src/vol-15-agentic-engineering-practice.md` as normative statement volumes under the charter's `AI` domain code, deepening Vol 7's Sections 3, 4, and 5 respectively: Volume 13 owns prompt engineering practice statements (the newcomer-executable specification standard; the proportionate technique canon; prompt structure discipline as numbered statements; few-shot curation; prompt templates with policy variables; model-snapshot pinning), Volume 14 owns context engineering practice statements (attention budget and degradation management; context assembly and anatomy; just-in-time retrieval versus pre-loading; compaction governance; structured note-taking and external state; sub-agent context isolation; history management; context hygiene; cache-aware assembly), and Volume 15 owns agentic engineering practice statements (architecture complexity ladder and when not to agentify; orchestration patterns as representative instances; shared-context and single-writer discipline; delegation contracts; harness engineering for long-running agents including incremental progress, clean-state session exits, checkpoint/resume, context resets with structured handoffs, evidence-gated completion contracts, and fresh-context evaluation; agent-computer-interface tool engineering; agent evaluation practice). Each practice volume SHALL cite Vol 7's canonical statements rather than restate them, SHALL use only identifiers continuing Vol 7's `AI` number ranges without collision, and SHALL close with an agent adherence checklist, extensibility notes, and cross-references; the charter's volume map (§2.1), loading map (§7.1), and glossary (§8) SHALL each reference the practice volumes.

#### Scenario: A practice volume is located and chartered

- **WHEN** a reader or agent opens any of `src/vol-13-prompt-engineering-practice.md`, `src/vol-14-context-engineering-practice.md`, or `src/vol-15-agentic-engineering-practice.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a scope heading, carries statements only in the `AI` domain continuing Vol 7's number ranges without collision, and the charter's volume map, loading map, and glossary each name the practice volumes

#### Scenario: Practice guidance cites canonical principles without restating them

- **WHEN** a practice-volume statement overlaps guidance Vol 7 owns (prompts as versioned evaluated artifacts, context as a budgeted resource, bounded agency, untrusted model output, judgment-model independence, cross-run memory governance)
- **THEN** the practice statement cites the canonical Vol 7 identifier and states only its own practice delta, and no guidance is stated twice with conflicting meaning across Volumes 7 and 13-15

#### Scenario: A factory stage agent loads its executor discipline

- **WHEN** an agent operating a dark-factory stage (Vol 12) loads practice guidance for harness engineering, context assembly and compaction, or prompt artifacts
- **THEN** the guidance resolves to the matching practice volume — harness engineering to Volume 15, context assembly and compaction to Volume 14, prompt artifacts to Volume 13 — Vol 12's composition map names those volumes, and the factory's own deltas (worktrees, apply order, stage routing, flow discipline) remain owned by Vol 12 statements

#### Scenario: Vol 7 unnumbered discipline is promoted, not duplicated

- **WHEN** a reader consults prompt structure discipline (Vol 7 §3.3)
- **THEN** the numbered practice statements for structure live in Vol 13, Vol 7 §3.3 points to them, and no unnumbered prose is cited by statement identifier anywhere in the series
