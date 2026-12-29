# best-practices-library Specification

## Purpose
Defines the repository's core content capability: a twenty-one-volume compilation of IT best practices living as markdown in `src/`, with the volume-0 charter governing its conventions, identifiers, precedence, and evolution.

## Requirements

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

### Requirement: Charter governs the series

The volume-0 charter SHALL define the statement classes (Principle, Guardrail, Guideline, Anti-pattern, Checklist), the `{Domain}-{Class}{Number}` identifier scheme with fixed domain codes, the precedence ladder (safety, correctness, operability, cost, velocity), risk-based tailoring, the exception process, and the agent adherence protocol; all other volumes SHALL use those conventions without redefining them.

#### Scenario: Conflict between volumes is resolved by the ladder

- **WHEN** statements from two volumes conflict on a trade-off
- **THEN** the conflict resolves toward the higher-priority concern of the charter's precedence ladder and the resolution and rationale are recorded

#### Scenario: Identifiers are unambiguous across volumes

- **WHEN** a statement identifier such as `SC-G4` appears in any volume
- **THEN** it maps to exactly one statement whose domain code is declared in the charter, and cross-volume references cite the owning volume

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

### Requirement: Series evolves additively

The series SHALL evolve additively per the charter: new statements take the next unused number in their domain, retired statements are marked deprecated with a replacement pointer and never deleted or renumbered, and structural changes to precedence, classes, or the adherence protocol require a MAJOR version step of the series.

#### Scenario: A new statement is added to a domain

- **WHEN** a new guardrail is added to an existing domain
- **THEN** it receives the next unused number in that domain and no existing identifier changes meaning

#### Scenario: A statement is superseded

- **WHEN** a statement is replaced by a better one
- **THEN** the old identifier remains resolvable, marked deprecated with a pointer to its replacement, for at least one MAJOR cycle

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

### Requirement: Flagged topic gaps carry owning statements

The series SHALL close the topic gaps recorded in the 2026-12 narrative review by giving each subject below an owning numbered statement in its listed volume, taking the next unused number in that domain per the charter's additive-evolution rules (Vol 0, Section 3.4): Volume 1 - cancellation semantics and cleanup of in-flight work as a first-class path (Section 2.4), and characterization/golden-master testing as the stated pin before refactoring poorly understood regions (Section 4); Volume 2 - separation of build-time and development dependencies from the production artifact (Section 7), and internal shared libraries governed as first-class dependencies (Section 2); Volume 3 - a security-incident communications plan (Section 6), and selection criteria for the managed secrets system itself (Section 3.5); Volume 4 - platform-scope disaster-recovery rebuild drills against declared RTO/RPO (Section 8); Volume 5 - the cache-as-source-of-truth anti-pattern (Section 6), and versioned contracts for datasets consumed by others (Section 7); Volume 6 - request-reply over messaging with correlation and fallback semantics (Section 2), producer-side backpressure honoring (Section 5), and declared retention-tier and replication decisions for the log (Section 3); Volume 8 - a designed degradation path and model-snapshot pinning for model-backed components (Section 10); Volume 9 - error-budget burn routing reliability work into the delivery flow (Section 5); Volume 10 - periodic whole-suite decommissioning review (Section 5), portfolio-wide flaky-test root-cause classification (Section 5), and contract-test generation from published API specifications (Section 5); Volume 11 - client-side error and crash observability (Section 5), a consumer-migration path for design-system breaking changes (Section 4), and zoom/reflow accessibility verification (Section 6); Volume 12 - blocked-forever work items aging out of ready by policy (Section 2.3), backup and restore discipline for the factory's own corpus and policy stores (Section 6), energy as a recorded factor in model economics at fleet scale (Section 2.5), and a declared burst policy for intake above triage capacity (Section 3); Volume 14 - per-component token accounting measured in operation against the assembly recipe's budgets, schema versioning of durable notes across model and harness upgrades, and tenant isolation reviewed for shared cached prefixes; Volume 15 - failure semantics in delegation contracts (retry, timeout, partial return, orphaned work), mid-run re-authentication planned for long-running harness sessions, per-sub-agent model tiering as a routing decision, and declared live-progress versus final-return reporting for sub-agents. New statements SHALL state only the owning volume's delta where a sibling volume owns adjacent guidance, citing the canonical identifier.

#### Scenario: Every registered gap resolves to an owning statement

- **WHEN** the gap register above is enumerated volume by volume
- **THEN** each listed subject carries at least one numbered statement in its owning volume at the section named, and no subject is left owned only by unnumbered prose or an incidental mention

#### Scenario: New statements evolve additively

- **WHEN** a gap-closing statement is added to a domain
- **THEN** it takes the next unused number in that domain, no existing identifier changes meaning, and any adjacent guidance owned by another volume is cited by identifier rather than restated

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

### Requirement: Dark-factory operations volume is chartered and present

The library SHALL contain `src/vol-12-dark-factory.md` governing the agentic software factory as a first-class system — its reference architecture, kanban flow discipline as the line's operating model, stage model economics (per-stage model routing and tiering as declared policy, cost-per-shipped-change decomposition by stage and model tier, evidence-gated tier assignment, and judgment-gate triage for typed decisions including release-gate determination), change atomicity with worktree isolation, one-proposal units, and a precisely executed apply-order ledger, lights-out exception protocol, control room with kill-switch and quarantine semantics, mechanized intake quality control, factory disaster recovery with a lights-on fallback mode, factory-speed learning loop into the corpus evolution, operating organization, control-tower UX, and factory unit economics — using only `{DF}-{Class}{Number}` identifiers under the charter's `DF` domain code, with the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) each referencing Volume 12. The volume SHALL declare the canonical work-item taxonomy its intake triage (`DF-G5`) resolves against, and its composition map (§10) SHALL include every statement volume 0–11.

#### Scenario: The factory volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-12-dark-factory.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a scope heading, carries statements only in the `DF` domain declared by the charter, and the charter's volume map, identifier scheme, and agent loading map each name Volume 12

#### Scenario: Lights-out subjects are covered

- **WHEN** the factory volume's sections are enumerated
- **THEN** each of the following subjects carries at least one normative statement: factory reference architecture and stage artifacts; kanban flow discipline (flow visualization, pull-based admission and WIP-limit governance, explicit machine-readable policies, bounded classes of service, flow-metric forecasting, mechanized replenishment and review cadences); stage model economics (per-stage routing policy, cost decomposition by stage and model tier, evidence-gated tier assignment, judgment-gate triage including release-gate determination); change atomicity (hypercritical decomposition into independently specifiable, verifiable, revertible units; per-unit worktree isolation with declared stack relationships; one OpenSpec-class proposal per unit; a versioned apply-order ledger executed precisely with hold-on-missing-dependency); lights-out exception protocol (asynchronous approvals, approval-timeout policies, delegated authority, residual attention budget, judgment-triaged release gates); control room (fleet health telemetry, watchdogs, kill switch, quarantine-and-hold); mechanized intake quality control; factory disaster recovery and lights-on fallback; factory-speed learning loop; operating organization and exception-queue ownership; control-tower UX; factory unit economics

#### Scenario: Factory controls resolve to owning volumes

- **WHEN** a reader follows Vol 12's cross-references for agent identity and credential lifecycle, AI-regulation duties, pipeline red-team cadence, cross-run memory governance, fleet capacity and provider-outage posture, machine-authored test verification, or agentic UI generation
- **THEN** the referenced volume (3, 7, 10, or 11) contains the corresponding normative statements, and no factory subject is stated twice with conflicting guidance

#### Scenario: Intake triage resolves against a canonical taxonomy

- **WHEN** Vol 12's intake triage classifies an incoming work item against the epic/story hierarchy on which companion Volumes 13 and 14 give conflicting accounts
- **THEN** the taxonomy applied is the one declared in Vol 12 §3, the companions are treated as advisory sources under the charter's companion-volume class, and the conflict resolves without modifying either companion file

#### Scenario: The composition map covers the statement series

- **WHEN** Vol 12's composition map (§10) is enumerated for the statement volumes routing factory subjects
- **THEN** the map includes Volume 1 (software engineering foundations) and Volume 2 (dependency and supply chain), and every factory subject names an owning statement volume

#### Scenario: Flow discipline is the line's stated operating model

- **WHEN** a reader or agent consults Vol 12 for how work is admitted, sequenced, limited, or scheduled on the line
- **THEN** the flow-discipline section states the kanban-derived rules — a single true board rendering the real pipeline state, pull-based admission under capacity-derived WIP limits, explicit machine-readable policies, bounded classes of service with cost-of-delay profiles, flow-metric forecasting from measured distributions, and mechanized replenishment and review cadences — and cites `DF-G3`, `DF-G14`, and `DF-G5` where those statements are canonical, restating no conflicting guidance

#### Scenario: Change atomicity and apply order are stated

- **WHEN** a reader or agent consults Vol 12 for how a change is decomposed, isolated, proposed, or ordered for application
- **THEN** the atomicity section states the atomic-unit tests (independently specifiable, verifiable, revertible, reviewable in one sitting), per-unit worktree isolation with declared stack relationships, one OpenSpec-class proposal per unit, and a versioned apply-order ledger executed precisely with hold-on-missing-dependency, citing `DF-P1` and `DF-G1` where those statements are canonical and restating no conflicting guidance

#### Scenario: Stage model economics are stated with pointers to the owning volume

- **WHEN** a reader or agent consults Vol 12 for which model tier runs a stage's task classes, how a tier assignment is decided or revised, how token cost is attributed on the line, when a judgment gate may stand in for a generative pass, or how the release stage's gate is determined
- **THEN** the model-economics section states the factory rules — per-stage, per-task-class model routing as declared versioned policy the controller executes; token cost attributable per stage, agent class, and model tier against cost per shipped change; tier assignment changes decided by evidence (shadow runs beside current routing, quality at the stage's exit gate plus cost per accepted unit); judgment-gate triage confined to typed questions — proposal triage, review-risk classification, evidence-bundle completeness, and release-gate determination whose verdicts route through the lights-out approval protocol — with fail-closed routing and an expansion gate; and the routing policy degraded along declared chains on provider outage — citing Vol 7's model-selection statements (`AI-P18`, `AI-G49`–`AI-G53`) and judgment-model statements (`AI-P19`, `AI-G58`–`AI-G61`) as canonical for the method, and restating no conflicting guidance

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

### Requirement: Embedded and edge hardware volume is chartered and present

The library SHALL contain `src/vol-21-embedded-edge-hardware.md` as a normative statement volume governing embedded and edge hardware practice — the engineering disciplines for devices at the physical edge — covering at minimum: device selection and lifecycle discipline (platform chosen from workload requirements, errata and revision awareness, hardware supply-chain and end-of-life discipline, the lab-to-field transition gate, and a designed decommissioning path); microcontroller-class firmware engineering (pinned reproducible toolchains and vendor SDK governance, declared release channels and versioned flash layout, resource budgets measured in operation, a declared concurrency model with priority, ISR/DMA-buffer, and error-surfacing discipline, power budgets, watchdog/brown-out/fault recovery with a recovery path per device and safe-state design for actuating devices, schema-versioned persistent storage, and persistent-storage wear discipline); single-board-computer edge-Linux engineering (image-based provisioning that is repeatable, auditable, and registered, configuration as data including boot configuration and device-tree overlays, boot-media wear management, power and thermal discipline, least-privilege device services under the estate's packaging discipline); device security and provisioning (per-device identity and keys, maintenance-interface control, secure boot and signed firmware proportional to the device's threat tier, fleet-scale credential lifecycle, and device attestation); over-the-air update and fleet operations (end-to-end-signed A/B rollback-capable updates with downgrade protection, fleet segmentation with per-segment rollout bounds, a rehearsed fleet incident path, fleet telemetry with store-and-forward for intermittent links); and hardware-in-the-loop testing on owned infrastructure with soak/endurance testing and field telemetry feeding the test suite. The volume SHALL use only `{HW}-{Class}{Number}` identifiers under the charter's `HW` domain code (hardware practice), taking numbers from 1 in that new domain; the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) SHALL each reference Volume 21. Platform-specific guidance SHALL live in clearly marked extension notes naming ESP32, Raspberry Pi Pico (RP2040/RP2350), Arduino, and the Raspberry Pi SBC family as representative instances; extension notes SHALL carry no new `{Domain}-{Class}{Number}` identifiers per the charter's extension-note rule (§3.4), and guidance canonically owned by other volumes (secrets, dependency governance, telemetry schema, test strategy) SHALL be cited by identifier and not restated.

#### Scenario: The hardware volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-21-embedded-edge-hardware.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a top-level scope heading, carries statements only in the `HW` domain, and the charter's volume map, identifier scheme, and agent loading map each name Volume 21

#### Scenario: A device task maps to the volume

- **WHEN** an agent maps a task involving microcontroller, firmware, embedded-device, single-board-computer, edge-Linux, or device-fleet work at charter §7.1
- **THEN** the loading map routes it to Volume 21, and the volume carries owning numbered statements for the device disciplines the task touches

#### Scenario: Every deepened subject resolves to an owning statement

- **WHEN** the deep-treatment subjects are enumerated - lab-to-field transition gate, decommissioning path, declared release channels, versioned flash layout, declared concurrency model, priority discipline, ISR/DMA buffer ownership, error surfacing, safe-state design, schema-versioned persistent data, auditable registered provisioning, estate packaging discipline for device software, fleet-scale credential lifecycle, device attestation, signed updates with downgrade protection, fleet segmentation, rehearsed fleet incident path, owned HIL infrastructure, soak/endurance testing, field telemetry feeding the test suite
- **THEN** each subject carries at least one numbered `HW` statement in Vol 21 taking the next unused numbers in the domain, and no subject is left owned only by unnumbered prose or an incidental mention

#### Scenario: Platform extension notes carry the named families

- **WHEN** a reader consults Vol 21 for ESP32, Raspberry Pi Pico, Arduino, or Raspberry Pi SBC practice
- **THEN** a platform extension note covers that family's durable deltas (dated 2026-12 with first-party sources), introduces no statement identifiers, and the durable-pattern statements it illustrates remain the normative owners

#### Scenario: Device guidance cites canonical statements

- **WHEN** Vol 21 addresses guidance another volume canonically owns, such as secrets (CH-G3, Vol 3), dependency governance (Vol 2), telemetry schema discipline (Vol 4, Section 9), or test strategy (Vol 10)
- **THEN** the volume cites the owning identifier and states only its device-specific delta, and no guidance is restated with divergent meaning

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

### Requirement: Role-foundations conformance audit corrections are registered and applied

The series SHALL carry the corrections registered by the 2026-12-05 role-foundations conformance audit (Volume 22 verified against the charter, the capability spec, and every cross-volume citation it makes), grouped by defect class: miscited statements first, then contract-shape alignment, then additive anti-patterns, then citation qualification. The register: **Vol 22 §6.1 responsibilities row and RL-G21** - the `OP-G5 (Vol 9)` citation removed from the break-glass clause ("restrict, log, and reconcile"), whose owning statement is `OP-G10` (Vol 9) alone; **Vol 22 §2 worked example** - the "customer commitments and billing exceptions escalate" decision-rights row cites `(RL-G3)` (declared human handoff points) instead of `(RL-G23)` (the evidence-channel statement); **Vol 22 §2 role-contract prose** - the eight fields enumerated as mission, responsibilities, competencies, artifacts owned, interfaces, decision rights and escalation, success measures, and agent-foundation notes, citing `RL-P1` as the canonical shape (previously six items labeled "the eight fields"); **Vol 22 §2 worked example** - the condensed foundation carries all eight parts (Responsibilities and Competencies rows added; "Mandate" renamed "Mission"); **Vol 0 §2.1 Volume 22 bullet and §8 glossary "Role foundation" entry** - "mandate" reads "mission" and "decision rights and judgment gates" reads "decision rights and escalation" (terminology alignment only; no precedence, class, or protocol change); **Vol 22 §3.2, §5.3, §5.4, §5.5, §7.1** - one new anti-pattern per role whose failure trajectory lived only in unnumbered narrative: `RL-A11` the loudest-opinion decision, `RL-A12` the once-trusted dataset, `RL-A13` the demo that became a dependency, `RL-A14` the platform project, `RL-A15` support as apologetics, each numbered in document order from the next unused number in the class and citing its section's owning guardrails as remedy; **Vol 22 §8, RL-C9, and §10** - `DF` citations carry the `(Vol 12)` volume qualifier per charter §2.4.

#### Scenario: Every registered defect resolves to its named fix

- **WHEN** the register above is enumerated location by location
- **THEN** each named location carries the registered correction at apply time - the miscited citations removed or re-pointed, the eight-field enumeration aligned with `RL-P1` everywhere it appears (Vol 22 §2 prose and worked example; Vol 0 volume map and glossary), the five new anti-patterns present in their sections, and the `DF` citations volume-qualified - and no location named in the register is left unchanged

#### Scenario: Statement edits are additive and clarification-class

- **WHEN** a fix edits the text of a numbered statement (`RL-G21`) or adds statements (`RL-A11`-`RL-A15`)
- **THEN** the edited statement's intent and force are preserved, the new statements take the next unused numbers in the `RL` anti-pattern class as verified against the corpus at apply time, no existing identifier changes meaning in the charter's sense, no identifier is deprecated or renumbered, and the class counts remain contiguous with no duplicates

#### Scenario: The corrections close the spec scenarios they failed

- **WHEN** the corrected volume is re-checked against the capability spec's scenarios
- **THEN** every `(Vol N)` citation in Vol 22 resolves to a numbered statement in the named volume with the meaning the citation claims (including the break-glass clause resolving to `OP-G10` alone), each of the nineteen roles has its role-level failure mode named as an anti-pattern (its own or by citation), the worked example renders all eight contract parts, and all `DF` citations in §8, `RL-C9`, and §10 are volume-qualified

### Requirement: Dark-factory conformance audit corrections are registered and applied

The series SHALL carry the corrections registered by the 2026-12-05 dark-factory conformance audit (Volume 12 verified for internal consistency, every cross-volume citation resolved against its owning volume, and every checkable factual claim verified against current internet sources), grouped by defect class: accuracy corrections first (citation mismatches, walkthrough arithmetic), then completeness corrections (worktree reaping, tour completion, checklist coverage). The register: **Vol 12 Section 2.3 worked example** - the DF-G33 derivation walkthrough reads as one checkable arithmetic thread (20 x 1.5 = 30; 25 x 1.5 = 37.5, rounded up to 38; 25 x 1.0 = 25), replacing "a target tightened to 1.0 day drops it to 20"; **Vol 12 Section 2.5** - the Jevons-economics citation reads "Vol 7, Sections 7.1-7.2: AI-P15, AI-P16, AI-P18, AI-G49-G53" (AI-P15/P16 are Section 7.1 statements); **Vol 12 Section 5 DF-G16** - kill-switch drills rehearse "with the same discipline as failure-injection game days (IR-G26) and rollback rehearsal (OP-G8)", each statement labeling its own discipline; **Vol 12 Section 2.4 DF-G40** - worktree reaping is policy: a unit's worktree is reclaimed when its run ends (completed, failed, or timed out), uncommitted state recorded or discarded by declared rule, stranded changes named as shadow work (DF-A7) and unreaped checkouts as unbounded inventory (CH-G7); **Vol 12 Sections 3, 6, 7 opening tours** - each names every statement its section carries (Section 3 adds DF-G51, Section 6 adds DF-G49, Section 7 adds DF-G52); **Vol 12 Section 9** - `DF-C18` (next unused DF-C number) covers the filing side of DF-G8: filed requests carry labeled provenance and claim no intake privilege.

#### Scenario: Every registered defect resolves to its named fix

- **WHEN** the register above is enumerated location by location
- **THEN** each named location carries the registered correction at apply time - the walkthrough arithmetic exact and its rounding stated, both citations resolving with the meaning they claim, the reaping rule present in DF-G40, the three tours naming their sections' statements in document order, and DF-C18 present after DF-C17 - and no location named in the register is left unchanged

#### Scenario: Statement edits are additive and clarification-class

- **WHEN** a fix edits the text of a numbered statement (DF-G16, DF-G40) or adds a statement (DF-C18)
- **THEN** the edited statements' intent and force are preserved, DF-C18 takes the next unused number in the DF checklist class as verified against the corpus at apply time, no existing identifier changes meaning in the charter's sense, no identifier is deprecated or renumbered, and the class counts remain contiguous with no duplicates

#### Scenario: The corrections close the audit's standards

- **WHEN** the corrected volume is re-checked against the audit's three checks
- **THEN** every citation in Vol 12 resolves to a numbered statement in the named volume with the meaning the citation claims (including AI-P15/P16 under Vol 7 Section 7.1 and IR-G26/OP-G8 each labeling its own discipline), the WIP-limit walkthrough's arithmetic is exact under its own reading, each section's opening tour names every statement the section carries, and the DF scheme (DF-P1-P13, DF-G1-G52, DF-A1-A12, DF-C1-C18) is contiguous with no gaps, duplicates, or dangling references

### Requirement: Lean proof-carrying quality gate is present in Volume 10

`src/vol-10-quality-assurance.md` SHALL carry a new Section 9.3, "Proof-Carrying Gates with Lean", placed after Section 9.2 and before Section 10, presenting Lean 4 as the representative proof assistant for a three-link machine-checked verification chain: (1) intent to proposal, where the idea's acceptance criteria and domain model are formalized in Lean and the OpenSpec proposal is shown to refine or entail that model, with an accountable owner's attestation that the formalization captures the intent and a non-vacuity witness; (2) proposal to code, where the logic-dense core's Lean model is proved to satisfy the proposal and the production code is either compiled/extracted from the proved Lean source or tied to it by a machine-checked refinement relation, with any unverified shell explicitly declared; and (3) code to tests, where acceptance criteria and tests map to Lean theorems/examples, the test oracle is proved to agree with the Lean specification, and fault injection or mutation evidence shows the tests detect violations. The section SHALL state the trust boundary honestly - Lean kernel-checks the stated formal claims under a pinned toolchain with no `sorry`/`admit` and an audited axiom set, not natural-language intent equivalence or arbitrary unmodeled code - and SHALL make the per-link machine-readable outcomes part of the quality gate that blocks or advances the ticket to its next step, bound to the commit, proposal version, formal model, theorem identifiers, toolchain pin, and axiom audit.

The volume SHALL add new statements `QA-G45` (proof-carrying verification chain), `QA-G46` (proof outcomes gate ticket advancement), `QA-A13` (proof theater), `QA-C18`, and `QA-C19` taking the next unused identifiers in their QA classes, with all existing Volume 10 lines remaining byte-identical (purely additive).

#### Scenario: Reader finds the proof-carrying gate narrative and statements

- **WHEN** a reader opens `src/vol-10-quality-assurance.md`
- **THEN** Section 9.3 exists between Section 9.2 and Section 10, carries framing narrative, the three-link obligation table, gate outcome discipline, and a worked example, and states QA-G45, QA-G46, QA-A13, QA-C18, and QA-C19 with the next unused QA numbers

#### Scenario: Proof outcomes gate the ticket transition

- **WHEN** the quality gate evaluates a proof-required change
- **THEN** each link emits `proved`, `failed`, `incomplete`, or `out-of-scope` bound to the commit, proposal version, formal model, theorem identifiers, toolchain pin, and axiom audit, and QA-G46 advances the ticket to its next step only when every in-scope link is `proved` in the evidence bundle; failed or incomplete outcomes block advancement; exceptions follow Vol 0 Section 3.3 with compensating controls and expiry

#### Scenario: Proof limits and trust boundary are explicit

- **WHEN** a reader checks what the Lean gate claims to prove
- **THEN** Section 9.3 states that the kernel checks formal claims relative to an explicit formal model under a pinned toolchain free of `sorryAx` and undeclared axioms, that the prose-to-formal intent link requires an owner attestation, and that unmodeled code or test surface must be declared rather than implied proved; proof theater (QA-A13) names the failure mode of overclaiming

#### Scenario: New statements evolve additively and existing lines stay intact

- **WHEN** the applied Volume 10 diff is checked
- **THEN** QA-G45, QA-G46, QA-A13, QA-C18, and QA-C19 take the next unused numbers in their classes, no existing identifier changes meaning, is deprecated, or is renumbered, and the diff contains only added lines with zero existing statements, headings, or narrative lines modified or deleted

#### Scenario: Cross-references resolve and the volume stays structurally valid

- **WHEN** the new section and checklist items are reviewed
- **THEN** every cited identifier resolves to an existing statement with the claimed meaning, all internal section references exist, headings render as valid GitHub-flavored Markdown, Section 10 and Section 11 remain the closing checklist and extensibility/cross-references sections, and `openspec validate --all` passes

### Requirement: Root manifests role bundles deterministically

The library repository SHALL publish a deterministic role bundle manifest at its repository root as `bundles.json`, outside `src/`: valid JSON with schema version `1`, a `universal` array of exact piece ids, and a `roles` object mapping role slugs to arrays of exact piece ids, carrying no prose guardrail text and no repository guidance. The manifest SHALL cover all sixteen factory role slugs used by Unicron: `planner`, `ux_researcher`, `product_designer`, `gatekeeper`, `implementer`, `frontend_engineer`, `data_engineer`, `ai_ml_engineer`, `platform_engineer`, `security_engineer`, `technical_writer`, `verifier`, `devops_release_engineer`, `site_reliability_engineer`, `support_engineer`, and `privacy_compliance_engineer`. Every id SHALL be an exact id from the indexed `src/` library, formed from the document key and cleaned heading slug of an existing Markdown heading outside a code fence; unknown ids, malformed JSON, unsupported schema, non-array entries, or a missing manifest SHALL fail closed in the consumer, and the root `AGENTS.md` SHALL remain outside the library and manifest. Resolved bundles SHALL preserve manifest order, deduplicate repeats preserving first occurrence, and let ancestor selections subsume descendants. Resolved counts SHALL respect the consumer caps: universal at most 20 pieces and 8,000 characters; each role at most 25 pieces and 10,000 characters; each combined universal-plus-role bundle at most 40 pieces and 18,000 characters. The manifest bytes and resolved structure SHALL participate in the deterministic library fingerprint so a manifest-only change invalidates stored memory. The manifest contract and maintenance duty SHALL be documented in repository documentation, and manifest changes SHALL be validated against the indexed library and caps before landing.

#### Scenario: Valid manifest resolves universal and role bundles

- **WHEN** `bundles.json` at the repository root names existing exact piece ids in `universal` and in all sixteen `roles` entries with valid schema `1`
- **THEN** the manifest parses, every listed id resolves to an indexed `src/` piece without unknown-id errors, and the universal plus per-role bundles preserve manifest order within all caps

#### Scenario: Unknown or non-library ids are refused

- **WHEN** `bundles.json` lists a malformed piece id, an id from the root `AGENTS.md`, prose text, or an id absent from the indexed `src/` library
- **THEN** validation fails closed with a named bundle error identifying the offending id and no project memory is written from the manifest

#### Scenario: Caps bound resolved bundles

- **WHEN** the universal array, any role array, or their combination is resolved after deduplication and ancestor subsumption
- **THEN** universal pieces are at most 20 and at most 8,000 characters, each role is at most 25 pieces and at most 10,000 characters, and each combined bundle is at most 40 pieces and at most 18,000 characters, with counts measured on verbatim piece text

#### Scenario: Manifest covers every factory role

- **WHEN** the `roles` object is enumerated against Unicron's sixteen role slugs
- **THEN** every role slug is present and maps to an array of exact existing piece ids (possibly empty but recorded), and no role entry is prose, a path, or an unresolved placeholder

#### Scenario: Repository guidance stays outside library and manifest

- **WHEN** the repository root and `src/` are inspected
- **THEN** `bundles.json` lives at the root outside `src/`, root `AGENTS.md` is neither indexed as a piece nor named anywhere in the manifest, and no manifest field carries guardrail prose

#### Scenario: Manifest changes are validated and fingerprinted

- **WHEN** only `bundles.json` changes between consumer runs
- **THEN** the manifest bytes and resolved structure change the deterministic library fingerprint, and the sidecar documents the requirement to revalidate every id and cap before merging the change
