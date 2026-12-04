# best-practices-library Specification

## Purpose
Defines the repository's core content capability: a twenty-volume compilation of IT best practices living as markdown in `src/`, with the volume-0 charter governing its conventions, identifiers, precedence, and evolution.

## Requirements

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
