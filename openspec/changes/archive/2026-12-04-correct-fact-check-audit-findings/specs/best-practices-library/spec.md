# Spec Delta — best-practices-library

## ADDED Requirements

### Requirement: Fact-check audit corrections are registered and applied

The series SHALL carry the corrections registered by the 2026-12 fact-check audit (eight review lanes against first-party sources; every high-impact finding spot-verified), grouped in the maintainer's order: confirmed errors first, then AI-currency updates, then contested framings reworded with both sides. The register: **Vol 5 §6 line 219** - cache-TTL staleness example reworked so the price change lands just after a fill (fill 09:55, change 09:56, stale until 10:00) and the stated worst case matches the arithmetic; **Vol 19 §9 line 838** - ISO/IEC 25010:2023 nine characteristics stated correctly (functional suitability, performance efficiency, compatibility, interaction capability, reliability, security, maintainability, flexibility, safety) with the 2011/2023 mixing noted; **Vol 17 §15 register [3]** - Patton's "The New User Story Backlog is a Map" (jpattonassociates.com, 8 Oct 2008) no longer misattributed to Mountain Goat Software; **Vol 1 §12 line 312** - cross-reference corrected to (Vol 3, SC-G29); **Vol 10 QA-G40 (line 114) and Section 11 (line 244)** - the same wrong "(Vol 7, SC-G29)" cross-reference corrected to (Vol 3, SC-G29), found during apply's cross-reference sweep; **Vol 7 AI-G5** - re-anchored after the Anthropic API's 2026-10-21 removal of temperature/top-p/top-k onto pinning (AI-G93), structural output constraint (AI-G1), and output verification; **Vol 7 §3.3 and Vol 13 AI-G87** - in-prompt verification closers applied on evidence rather than unconditionally (over-verification on strong reasoning models), enforcement kept in the harness (AI-G90); **Vol 7 §6.3** - consumer-side tool-description pinning extension note (rug-pull defense; Cursor CVE-2025-54136; OWASP ASI04 pin-by-content-hash); **Vol 13 AI-G86 and technique table** - reasoning-control rung set via effort/reasoning-budget parameters on reasoning models rather than CoT prompting; **Vol 13 AI-G88** - few-shot value stated as task-type-dependent; **Vol 13 §7** - prescriptiveness-decreases-with-capability recorded as a prior re-tested per upgrade, with the uneven-across-task-types counterpoint; **Vol 2 §1** - third-party incident-origin claim softened to the DBIR 2025 framing (roughly 30% third-party involvement; credential abuse the leading initial access vector); **Vol 2 §7** - package hallucination (slopsquatting) added as an attack class with a verify-package-exists gate (USENIX Security 2025: 5.2% commercial, 21.7% open-weight suggestion rates); **Vol 2 §8** - triage ranking named over KEV/EPSS/SSVC with CVSS 3.1/4.0 non-comparability flagged; **Vol 3 §7** - agent egress control added as SC-G47 (next unused number in the domain), allowlisted per principal and purpose with DS-G19 cross-referenced (OWASP ASI02); **Vol 3 SC-G40** - EU AI Act operative dates added (Article 50 from 2 Aug 2026; Annex III from 2 Dec 2027; Annex I from 2 Aug 2028; AI Omnibus Regulation (EU) 2026/1744); **Vol 0 glossary, Vol 9 OP-G1 and its metrics table** - DORA five-metric set (failed deployment recovery time renamed from time to restore, 2023; rework rate added, 2024) with Vol 9 §6's "time to restore" wording updated to recovery time; **Vol 9 §6** - DORA 2024/2025 AI findings provision (2024: ~25% adoption associated with -1.5% throughput and +7.2% instability; 2025: throughput positive, instability still elevated; AI as amplifier), adoption routed through OP-G24's cadence; **Vol 6 EV-G8** - Kafka 4.0 extension note (KIP-848 next-generation consumer groups default; KIP-932 share groups; EV-G8's partition-count stance unchanged); **Vol 4 IR-G30** - PSS stated as not covering resource requests/limits, with LimitRange or validating admission policy named as the enforcement mechanism (IR-G15 cross-referenced); **Vol 4 IR-G38 and Vol 5 DA-G5** - immutable/offline backup copy added (3-2-1-1-0); **Vol 14 AI-G85** - clearing-invalidates-prefix interaction stated, with AI-G79 clearing sequenced at cache breakpoints and replaced in place; **Vol 14 §3.1** - retrieval's per-user permission-filtering advantage added with its limit; **Vol 18 §8.3** - Norman's principles restated from the 2013 seven (discoverability, feedback, conceptual model, affordances, signifiers, mappings, constraints) with the 1988 four noted as first-edition; **Vol 19 §9.14, Vol 19 §8.3, and Vol 17 §6.3** - WCAG 2.2 AA as the default (EN 301 549 v4.1.1 adopts WCAG 2.2; EAA applies 28 Jun 2025); **Vol 10 QA-G2 and Vol 1 §4** - test-portfolio shape following where the system's logic lives, pyramid as default (honeycomb/trophy/SMURF named); **Vol 10 QA-G43** - spec-first generation and consumer-driven contracts (Pact) layered rather than opposed, specification remaining source of truth; **Vol 17 §6.2/§7.5** - story-points/velocity controversy caveat (Jeffries 2019; #NoEstimates; velocity gaming; team-local relative measure); **Vol 16 Executive Summary** - 64% provenance traced (Johnson XP 2002, four internal applications; Cohn 2015 caveat; Pendo 2019 ~80% same direction); **Vol 12 DF-G36** - fourth class of service stated as intangible (deferred-cost/tech-debt archetype), replacing "investigative"; **Vol 12 §8** - approval-by-timeout timeout-rate metric and non-response-training risk added after the DF-G10 discussion; **Vol 19 §2** - SEI 60-80% rework estimate footnoted as a 2001-era, methodology-criticized figure treated as illustrative; **Vol 19 register [6]** - Michael Nygard (2011) credited as ADR originator; **Vol 17 §13** - dual-track lineage credited (Lynn Miller 2005, Desirée Sy 2007, popularized by Marty Cagan).

#### Scenario: Every registered defect resolves to its named fix

- **WHEN** the register above is enumerated location by location
- **THEN** each named location carries the registered correction at apply time - the confirmed errors corrected, the currency anchors updated to the named sources and dates, and the contested framings carrying both sides with the specification stated as the surviving constant - and no location named in the register is left unchanged

#### Scenario: Statement edits are clarification-class

- **WHEN** a fix edits the text of a numbered statement (AI-G5, AI-G86, AI-G87, AI-G88, OP-G1, QA-G2, QA-G43, DF-G36, DA-G5, IR-G30, IR-G38, AI-G85, SC-G40)
- **THEN** the statement's intent and force are preserved while the invalidated mechanism, term, or anchor is corrected, no identifier changes meaning in the charter's sense, no identifier is deprecated or renumbered, and the one added statement (SC-G47) takes the next unused number in its domain as verified against the corpus at apply time

#### Scenario: Companion corrections are inline replacements confined to the register

- **WHEN** a correction lands in a companion volume (16-19)
- **THEN** the false statements are replaced inline and the offending content removed per the maintainer decision of 2026-12-04, the edit is confined to the passages the register names, and no restructuring or restyling accompanies the correction

#### Scenario: Charter and glossary stay consistent with the corrections

- **WHEN** the corrections change a series-wide term or the companion-class definition
- **THEN** the charter's Section 2.5 states the registered-correction mechanism, its volume-map bullet aligns with it, and the glossary's DORA entry carries the five-metric set

### Requirement: Companion planning-practice reports are preserved with registered corrections

The library SHALL include the four agile-planning best-practices research reports supplied by the maintainer as companion volumes in `src/` — `vol-16-requirements-to-epics.md`, `vol-17-story-mapping.md`, `vol-18-human-centered-design.md`, and `vol-19-epic-to-solution-architecture.md` — with their content preserved as supplied, except where a ratified change proposal replaces or removes content that a documented review found factually false (the 2026-12 fact-check audit and its registered corrections are the first such case, per the maintainer decision of 2026-12-04); the series naming supersedes the originally recorded supplied-filename guarantee by maintainer decision. Correction edits are confined to the registered corrections: no restructuring, no restyling, and no unregistered content changes.

#### Scenario: A companion report is located and read

- **WHEN** a reader opens any of the four companion reports by its filename under `src/`
- **THEN** the file exists and contains the full original report content, including its original headings, tables, page footers, and inline formatting, with the registered corrections applied where the register names them

#### Scenario: Companion reports sit beside, not inside, the statement series

- **WHEN** `src/` is enumerated
- **THEN** each companion volume carries no `{Domain}-{Class}{Number}` statement identifiers and retains its research-report form (compiled source register rather than normative statements), distinguishing it from statement volumes 0-15

#### Scenario: Companion volumes are content-faithful except registered corrections

- **WHEN** any companion volume is compared against its supplied original
- **THEN** the contents are identical except the passages the registered corrections replace or remove, and every such passage traces to an entry in a ratified change's register

## REMOVED Requirements

### Requirement: Companion planning-practice reports are preserved verbatim

**Reason:** the byte-fidelity anchor is superseded by the maintainer decision of 2026-12-04 (false content in companion volumes is replaced inline and offending content removed, per a documented review's registered corrections); replaced by the ADDED requirement "Companion planning-practice reports are preserved with registered corrections".

## MODIFIED Requirements

### Requirement: Companion documents are advisory

The charter SHALL classify the companion volumes — Volumes 16-19, charter-designated advisory members of the series — as advisory, non-normative context: they carry no `{Domain}-{Class}{Number}` identifiers, make no SHALL claims on implementations, are preserved as supplied subject to the registered-correction mechanism of the preservation requirement, and yield to statement-volume guardrails (Volumes 0-15) on conflict.

#### Scenario: A companion report conflicts with a volume guardrail

- **WHEN** guidance in a companion volume conflicts with a guardrail of the statement volumes
- **THEN** the statement-volume guardrail governs, the resolution follows the charter's precedence ladder, and resolving it requires no modification of the companion volume

#### Scenario: An agent loads companion context

- **WHEN** an agent working a task consults a companion volume for background
- **THEN** the agent treats the companion volume as context and evidence, not as a compliance target, and reports adherence only against statement volumes

### Requirement: Charter maps and routes the companion volumes

The charter SHALL extend its document system to the companion volumes: the volume map (Section 2.1) lists Volumes 16-19 with their topics marked as companion; the agent loading map (Section 7.1) routes requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to them as advisory context; and Section 2.5 defines the companion-volume class — advisory, no identifiers, preservation as supplied subject to registered factual corrections, statement-volume guardrail precedence on conflict.

#### Scenario: The volume map names the companion volumes

- **WHEN** a reader opens the charter's volume map (Section 2.1)
- **THEN** Volumes 16-19 appear with their topics and companion marking, in series order after Volume 15

#### Scenario: The loading map routes method work to companions

- **WHEN** an agent maps a task involving requirements elicitation, epic definition, story mapping, human-centered design, or solution-architecture method work
- **THEN** the loading map sends it to the corresponding companion volumes as advisory context, and adherence is reported only against statement volumes

#### Scenario: Companion citations resolve by volume number

- **WHEN** a reader follows a companion citation in a statement volume, such as Vol 12's intake-QC human-method sources or Vol 11's HCD reference
- **THEN** the citation resolves to a companion volume by number under the charter's Section 2.5

### Requirement: Statement volumes carry section narrative

Each statement volume 1-15 SHALL carry section-level narrative added around its statements so a cold reader receives a full treatment of each section's subject: a framing paragraph under content headings that governs what the section covers and the failure trajectory it prevents; connective prose between statement groups that carries the reasoning arc and resolves trade-offs toward the charter's precedence ladder without re-deciding it; and grounding passages (technology-agnostic scenarios, consequences-in-operation, small trade-off tables, representative-technology notes) where the statements alone leave the subject incomplete. The narrative SHALL be purely additive: existing lines - statements, bullets, headings, checklists - remain byte-identical, no new `{Domain}-{Class}{Number}` identifiers are introduced by narrative, guidance owned by another volume is pointed to by identifier rather than restated, and sections the charter closes (scope, agent adherence checklist, extensibility and cross-references) gain no narrative duty. Volumes 0 and 16-19 are exempt: the charter is the binding constitution and the companion volumes are preserved as supplied subject to registered factual corrections.

#### Scenario: A statement section opens with framing

- **WHEN** a reader opens a content section of a statement volume 1-15 that carries numbered statements
- **THEN** the section opens with narrative naming what it governs and the failure it prevents before the statements begin, and the statements themselves are unchanged

#### Scenario: Narrative additions are purely additive

- **WHEN** the narrative clarification is diffed against the prior revision of a statement volume
- **THEN** the diff contains only added lines - zero modified statements, zero deleted lines, zero identifier changes - and markdown remains valid

#### Scenario: Narrative points rather than restates

- **WHEN** narrative prose approaches guidance canonically owned by another volume's statement
- **THEN** the prose cites the owning identifier (for example "QA-G2 (Vol 10)") and states only its own volume-specific delta, and no guidance is restated with divergent meaning
