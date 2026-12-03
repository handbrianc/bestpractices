# Spec Delta — best-practices-library

## MODIFIED Requirements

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
