# Spec Delta: best-practices-library

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the twenty-three-volume best-practices series as markdown files in `src/`, named `vol-NN-<topic>.md` where NN is the zero-padded two-digit volume number 00-22 and `<topic>` is a kebab-case topic slug (for example `vol-03-security-practices.md`); volumes 0-15 are normative statement volumes, volumes 16-20 are companion volumes governed by the charter's companion-volume classification, volume 21 is a normative statement volume appended after the companion block per the charter's stable-numbering rule, and volume 22 is a normative statement volume appended after volume 21 (2026-12) per the same rule. The series numbers its classes contiguously: the charter (0), the core statement volumes (1-11), the dark factory and agentic pipeline (12), the AI practice deep-dives of Volume 7 (13-15), the companion advisory reports (16-20), the embedded and edge hardware practice volume (21, appended 2026-12), and the role foundations volume (22, appended 2026-12).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-04-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 00 through 22 in zero-padded form, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, prompt engineering practice, context engineering practice, agentic engineering practice, requirements to epics, story mapping, human-centered design, epic to solution architecture, the legal and regulatory compliance research report, the embedded and edge hardware practice volume, and the role foundations volume

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-15, 21, and 22 start with a top-level scope heading, and companion volumes 16-20 start with their report headings (16-19 preserved verbatim from supply, 20 as authored by its adopting change)

#### Scenario: The number line groups volumes by class

- **WHEN** the series is enumerated in number order
- **THEN** no advisory companion volume appears between the charter, the core statement volumes, the dark factory, or the practice deep-dives, the practice deep-dives are numbered to ascend with the Vol 7 section each deepens (prompt engineering practice 13 for §3, context engineering practice 14 for §4, agentic engineering practice 15 for §5), the hardware-practice statement volume (21) follows the companion block, appended 2026-12 by maintainer decision, and the role-foundations statement volume (22) follows volume 21, appended 2026-12 by maintainer decision

### Requirement: Statement volumes carry section narrative

Each statement volume 1-15, 21, and 22 SHALL carry section-level narrative added around its statements so a cold reader receives a full treatment of each section's subject: a framing paragraph under content headings that governs what the section covers and the failure trajectory it prevents; connective prose between statement groups that carries the reasoning arc and resolves trade-offs toward the charter's precedence ladder without re-deciding it; and grounding passages (technology-agnostic scenarios, consequences-in-operation, small trade-off tables, representative-technology notes) where the statements alone leave the subject incomplete. The narrative SHALL be purely additive: existing lines - statements, bullets, headings, checklists - remain byte-identical, no new `{Domain}-{Class}{Number}` identifiers are introduced by narrative, guidance owned by another volume is pointed to by identifier rather than restated, and sections the charter closes (scope, agent adherence checklist, extensibility and cross-references) gain no narrative duty. Volumes 0 and 16-20 are exempt: the charter is the binding constitution and the companion volumes are preserved as supplied subject to registered factual corrections.

#### Scenario: A statement section opens with framing

- **WHEN** a reader opens a content section of a statement volume 1-15, 21, or 22 that carries numbered statements
- **THEN** the section opens with narrative naming what it governs and the failure it prevents before the statements begin, and the statements themselves are unchanged

#### Scenario: Narrative additions are purely additive

- **WHEN** the narrative clarification is diffed against the prior revision of a statement volume
- **THEN** the diff contains only added lines - zero modified statements, zero deleted lines, zero identifier changes - and markdown remains valid

#### Scenario: Narrative points rather than restates

- **WHEN** narrative prose approaches guidance canonically owned by another volume's statement
- **THEN** the prose cites the owning identifier (for example "QA-G2 (Vol 10)") and states only its own volume-specific delta, and no guidance is restated with divergent meaning

## ADDED Requirements

### Requirement: Role foundations volume is chartered and present

The library SHALL contain `src/vol-22-role-foundations.md` as a normative statement volume governing the role foundations of software delivery — the full job descriptions of the roles that take software from idea to maintained production, each written as a foundation from which an agent supporting dark factory agents can be instantiated — covering at minimum: the role-foundation method (how a human job description becomes an agent foundation: mandate, artifacts owned, interfaces and handoff contracts, decision rights and judgment gates, escalation paths, success measures, and the agent deltas an instantiation must declare — tools, context sources, guardrails, evaluation, and human handoff points); a role catalog of nineteen role sections in five lifecycle families (Define: product manager, UX researcher, product designer; Architect & plan: software architect, delivery manager; Build & verify: software engineer, frontend engineer, data engineer, AI/ML engineer, platform engineer, security engineer, QA engineer, technical writer; Release & operate: DevOps/release engineer, site reliability engineer; Sustain & lead: support engineer, privacy & compliance engineer, engineering manager, head of engineering / CTO), each role carried in its own section under a fixed per-role contract (mission; responsibilities; competencies; artifacts owned; interfaces upstream and downstream; decision rights and escalation; success measures; agent-foundation notes); a role-to-factory mapping section instantiating Vol 12 §8's declared roles (DF-G28) from their nearest catalog foundations; an agent adherence checklist; and extensibility and cross-references. Roles not given their own section SHALL be carried as named variants of their nearest owning section (database administrator → data engineer; tech lead → software engineer; scrum master → delivery manager; product operations → product manager; business analyst → product manager). The volume SHALL use only `{RL}-{Class}{Number}` identifiers under the charter's `RL` domain code (roles and responsibilities), taking numbers from 1 in that new domain; the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) SHALL each reference Volume 22. Practices a role executes SHALL be cited by their owning volumes' identifiers (Vols 1-15, 21) and not restated; the factory's system-level organization, authority limits, and control tower SHALL remain owned by Vol 12 §8 statements and cited, not restated; and agent-engineering mechanics (architecture selection, delegation contracts, harness and tool engineering, evaluation) SHALL cite Vol 15 and bounded agency Vol 7 rather than restating them. Statements in each role section SHALL own that role's normative core — decision boundaries, handoff contracts, and role-level failure modes — while the section narrative carries the full job description.

#### Scenario: The roles volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-22-role-foundations.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a top-level scope heading, carries statements only in the `RL` domain, and the charter's volume map, identifier scheme, and agent loading map each name Volume 22

#### Scenario: A role task maps to the volume

- **WHEN** an agent maps a task involving role definition, job descriptions, or instantiating a supporting agent for a delivery role at charter §7.1
- **THEN** the loading map routes it to Volume 22, and the volume carries owning numbered statements for the role disciplines the task touches

#### Scenario: Every catalog role has its own section

- **WHEN** the role catalog is enumerated
- **THEN** each of the nineteen roles has its own section following the fixed per-role contract (mission; responsibilities; competencies; artifacts owned; interfaces; decision rights and escalation; success measures; agent-foundation notes), and the folded variants (database administrator, tech lead, scrum master, product operations, business analyst) are named in their owning sections

#### Scenario: A role's normative core resolves to statements

- **WHEN** a reviewer checks a role's decision rights or its handoffs to neighboring roles
- **THEN** numbered `RL` statements own the decision boundaries and handoff contracts, the narrative carries the description without stating conflicting guidance unnumbered, and role-level failure modes are named as anti-patterns

#### Scenario: Factory roles resolve to catalog foundations

- **WHEN** a reader follows Vol 12 §8's declared roles (DF-G28) to their foundations
- **THEN** each factory-side role maps to its nearest catalog role's section in Vol 22, and authority limits, exception ownership, and control-tower duties remain owned by Vol 12 statements cited rather than restated

#### Scenario: Role guidance cites canonical owners

- **WHEN** Vol 22 addresses practices another volume canonically owns, such as test strategy (Vol 10), security engineering (Vol 3), delivery and operations (Vol 9), or agent engineering (Vol 15)
- **THEN** the volume cites the owning identifier and states only its role-specific delta, and no guidance is restated with divergent meaning
