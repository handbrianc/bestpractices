# best-practices-library Specification

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the twenty-one-volume best-practices series as markdown files in `src/`, named `vol-NN-<topic>.md` where NN is the zero-padded two-digit volume number 00-20 and `<topic>` is a kebab-case topic slug (for example `vol-03-security-practices.md`); volumes 0-15 are normative statement volumes and volumes 16-20 are companion volumes governed by the charter's companion-volume classification. The series numbers its classes contiguously: the charter (0), the core statement volumes (1-11), the dark factory and agentic pipeline (12), the AI practice deep-dives of Volume 7 (13-15), and the companion advisory reports (16-20).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-04-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 00 through 20 in zero-padded form, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, prompt engineering practice, context engineering practice, agentic engineering practice, requirements to epics, story mapping, human-centered design, epic to solution architecture, and the legal and regulatory compliance research report

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-15 start with a top-level scope heading, and companion volumes 16-20 start with their report headings (16-19 preserved verbatim from supply, 20 as authored by its adopting change)

#### Scenario: The number line groups volumes by class

- **WHEN** the series is enumerated in number order
- **THEN** no advisory companion volume appears between the charter, the core statement volumes, the dark factory, or the practice deep-dives, and the practice deep-dives are numbered to ascend with the Vol 7 section each deepens (prompt engineering practice 13 for §3, context engineering practice 14 for §4, agentic engineering practice 15 for §5)

### Requirement: Companion documents are advisory

The charter SHALL classify the companion volumes — Volumes 16-20, charter-designated advisory members of the series — as advisory, non-normative context: they carry no `{Domain}-{Class}{Number}` identifiers, make no SHALL claims on implementations, are preserved subject to the registered-correction mechanism of the preservation requirement, and yield to statement-volume guardrails (Volumes 0-15) on conflict.

#### Scenario: A companion report conflicts with a volume guardrail

- **WHEN** guidance in a companion volume conflicts with a guardrail of the statement volumes
- **THEN** the statement-volume guardrail governs, the resolution follows the charter's precedence ladder, and resolving it requires no modification of the companion volume

#### Scenario: An agent loads companion context

- **WHEN** an agent working a task consults a companion volume for background
- **THEN** the agent treats the companion volume as context and evidence, not as a compliance target, and reports adherence only against statement volumes

### Requirement: Charter maps and routes the companion volumes

The charter SHALL extend its document system to the companion volumes: the volume map (Section 2.1) lists Volumes 16-20 with their topics marked as companion; the agent loading map (Section 7.1) routes requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to them as advisory context, and routes legal, regulatory, and jurisdiction-compliance questions to Volume 20 as advisory context; and Section 2.5 defines the companion-volume class — advisory, no identifiers, preservation (as supplied for Volumes 16-19, as authored for Volume 20) subject to registered factual corrections, statement-volume guardrail precedence on conflict.

#### Scenario: The volume map names the companion volumes

- **WHEN** a reader opens the charter's volume map (Section 2.1)
- **THEN** Volumes 16-20 appear with their topics and companion marking, in series order after Volume 15

#### Scenario: The loading map routes method work to companions

- **WHEN** an agent maps a task involving requirements elicitation, epic definition, story mapping, human-centered design, or solution-architecture method work
- **THEN** the loading map sends it to the corresponding companion volumes as advisory context, and adherence is reported only against statement volumes

#### Scenario: The loading map routes legal and regulatory questions

- **WHEN** an agent maps a task involving privacy-law, jurisdiction-compliance, breach-notification-duty, age-assurance, geo-restriction, or accessibility-mandate catalog questions
- **THEN** the loading map sends it to Volume 20 as advisory context, adherence is reported only against statement volumes, and the statement volumes that own the normative obligations (Vol 3 §2.3, Vol 11) still govern

#### Scenario: Companion citations resolve by volume number

- **WHEN** a reader follows a companion citation in a statement volume, such as Vol 12's intake-QC human-method sources, Vol 11's HCD reference, or Vol 3 §2.3's jurisdiction-catalog reference
- **THEN** the citation resolves to a companion volume by number under the charter's Section 2.5

## ADDED Requirements

### Requirement: Legal and regulatory compliance companion volume is chartered and present

The library SHALL contain `src/vol-20-legal-regulatory-compliance.md` as a companion research-report volume collating the legal and regulatory obligations of internet-accessible applications as of its research date (2026-12), covering at minimum: the United States (federal and state, including privacy, minors, breach notification, and AI laws), the European Union/EEA (GDPR, ePrivacy, DSA, NIS2, Cyber Resilience Act, Data Act, AI Act, European Accessibility Act, consumer law), the United Kingdom (UK GDPR/DUAA, PECR, Online Safety Act), Asia-Pacific, Canada and LATAM, the Middle East and Africa, and the cross-cutting mechanics that recur across jurisdictions (breach-notification matrix, cross-border transfer mechanisms, accessibility standards, payments, marketing-consent regimes, content/IP safe harbors, platform-store rules, and the governance artifacts engineering must support). The report SHALL map each obligation class to the engineering surface that implements it (per-region launch checklists and an obligation register of obligation → laws → engineering surface → evidence), SHALL include a dark-factory applicability section mapping the obligations onto machine-authored change — per-work-item obligation instantiation with pipeline-evidence gates (citing SC-G34's evidence-by-pipeline mechanism), provenance and disclosure duties for machine-generated content shipped to end users (citing SC-G40), and the factory's own data-handling duties (citing CH-G9, SC-G47, and QA-G5) — citing owning statements rather than restating them, SHALL carry a source register with per-entry dates, and SHALL state its currency boundary and that it is an engineering input, not legal advice. The volume SHALL carry no `{Domain}-{Class}{Number}` identifiers and make no SHALL claims on implementations; it is preserved as authored subject to the charter's registered-correction mechanism; the charter's volume map (§2.1), companion class (§2.5), and loading map (§7.1) SHALL each reference Volume 20; and Vol 3 §2.3, Vol 11 §6, and Vol 12 §10 SHALL carry additive narrative pointers citing it as the jurisdiction catalog.

#### Scenario: The compliance companion volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-20-legal-regulatory-compliance.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with its report heading, carries no statement identifiers, and the charter's volume map, companion class, and loading map each name Volume 20

#### Scenario: Obligations resolve to engineering surfaces

- **WHEN** a reader consults Vol 20 for an obligation class such as breach notification, data-subject rights, accessibility, cross-border transfers, or age assurance
- **THEN** the report states which jurisdictions and laws impose it, the applicable deadlines and thresholds, and the engineering surface (feature, endpoint, or process) that implements it with the evidence it produces

#### Scenario: A factory work item resolves its compliance obligations

- **WHEN** a dark-factory work item (Vol 12) ships a change to an internet-accessible application
- **THEN** the dark-factory applicability section maps the work item's surfaces (payments, consent, age assurance, geo-restriction, UGC, AI-generated content) to the obligations that bind them, states the evidence the pipeline must produce, and cites the owning statements instead of restating them

#### Scenario: Statement volumes govern on conflict

- **WHEN** guidance in Vol 20 conflicts with a statement-volume guardrail such as SC-G34, SC-G35, or UI-G18
- **THEN** the statement-volume guardrail governs per the charter's companion-volume class, and resolving the conflict requires no modification of Vol 20 beyond registered corrections

#### Scenario: Statement-volume pointers resolve to the catalog

- **WHEN** a reader follows the jurisdiction-catalog pointer in Vol 3 §2.3, Vol 11 §6, or Vol 12 §10
- **THEN** the citation resolves to `src/vol-20-legal-regulatory-compliance.md` by volume number, and no guidance is restated with divergent meaning
