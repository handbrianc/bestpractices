# 1. Scope

This volume governs the agentic software factory as a first-class system: the pipeline that takes an idea to production with agents executing every stage, the protocol under which it runs unattended, the control room that keeps it healthy, and the organization of the humans who remain. Component disciplines stay in their owning volumes; this volume composes them into one controlled system and adds what "lights-out" changes.

- The dark-factory stance: humans design the factory; agents run it. The design centers are feedstock quality, machine health, and exception handling - not heroics at any stage.
- The factory is itself a Tier 0 system (Vol 0, Section 3.2): it touches production through everything it ships, so its own reliability, security, and auditability are production concerns.
- "Dark" is a dial, not a flag: autonomy is provisioned per stage and per task tier, and lights-on modes are designed, not improvised (Sections 4 and 6).
- Component controls live in their owning volumes and are cross-referenced here, never duplicated: agent capability, bounds, skills, and model economics - Vol 7; agent identity lifecycle, AI-regulation duties, and pipeline red-teaming - Vol 3; machine-authored test verification - Vol 10; agentic UI generation - Vol 11; durable workflow orchestration - Vol 6; the delivery machine and GitOps flow - Vol 9.
- Load this volume for: factory or pipeline design, agent-fleet or exception-protocol work, control-room or factory-organization work, and any change to how the factory itself runs.

# 2. The Factory Line: Reference Architecture

## 2.1 Principles

- **DF-P1 - The factory is one system with one control loop.** The unit of flow is the change - idea to production - with batch size one as the default; optimizing a stage while change flow stalls is the factory-scale form of the handoff relay (OP-A2). (CH-P10, OP-P1 applied at factory scale.)
- **DF-P2 - Stages connect by artifact contracts, not meetings.** Every stage declares its input artifact with acceptance criteria, its output artifact with verification, its bounds, and its owning volume's disciplines; a handoff that requires a conversation is a missing contract.
- **DF-P3 - Autonomy is provisioned per stage.** Each stage declares an autonomy level (observe, suggest, act with confirmation, act within bounds) justified by verified capability and reversibility (AI-P10, Vol 0 Section 3.2 tiers); the factory's overall darkness is the sum of deliberately provisioned stages, never an emergent property.
- **DF-P4 - Feedstock quality outruns machine speed.** Defective intake poisons every downstream stage at machine speed; intake quality control is a stage with gates, not a courtesy (Section 3).

## 2.2 Guardrails

- **DF-G1** The pipeline stages are: **intake** (request → triaged, investable work item) → **specification** (work item → reviewed change proposal with delta specs, design, and tasks - the OpenSpec-class change folder) → **build** (proposal → code with tests) → **verify** (code → evidence bundle through the Vol 10, Section 9.1 gate sequence) → **release** (evidence → reconciled production state via GitOps, Vol 9, Section 3) → **operate** (production → telemetry, exceptions, and improvement evidence). Stage omission, reordering, or contract change is a recorded decision (Vol 8, AR-G13 discipline).
- **DF-G2** Buffers between stages are bounded and monitored: queue depth and oldest-item age are declared per buffer with alarm thresholds; an over-full buffer is a control-room alarm, never a queue to grow (CH-G7 blast radius applied to inventory; EV-P7 durability for work in flight).
- **DF-G3** WIP limits are declared per stage and enforced by the pipeline controller: a stage at its WIP limit pulls no new work (kanban pull discipline; OP-P1 flow over local efficiency).
- **DF-G4** Every artifact is traceable end to end: each stage run records its input artifact, output artifact, the authority that authorized it, and its evidence; the lineage of any shipped change is queryable from request to production (CH-G2, AI-G21 audit discipline at stage granularity).
- **DF-A1 - The handoff meeting.** Stage boundaries implemented as human coordination ceremonies. Remedy: artifact contracts (DF-P2) and bounded buffers (DF-G2).

# 3. Intake Quality Control

- **DF-P5 - Elicitation is a pipeline stage with an owner, not a mail slot.** Requirements are elicited iteratively, not gathered (the companion volumes' central finding); the factory mechanizes that cycle and measures it (DF-G13 SLAs).
- **DF-G5** Every incoming request is auto-triaged on arrival: duplicate detection, classification (type per DF-G31, candidate tier per Vol 0, Section 3.2, blast radius), investability scoring (INVEST as the scoring frame - user value, testability, size signals), and routing: auto-accept to specification, clarify with the requester, or reject with cited criteria and an appeal path to the exception queue.
- **DF-G6** Agent-run elicitation replaces the human workshop where none is scheduled: the specification agent conducts structured elicitation with the requester asynchronously (question batches with response windows), applies example-mapping discipline to convert answers into rules, examples, and open questions, and records unresolved questions as blocking items - the companion volumes (story mapping - Vol 14; example mapping and three amigos - Vol 13; advisory per Vol 0, Section 2.5) are the human-method source this section mechanizes.
- **DF-G7** A work item enters specification only when its investability score clears the stage threshold and no blocking questions remain; thresholds are per tier and reviewed on cadence (the definition of ready, enforced by machinery).
- **DF-G8** Machine-originated requests (agents filing improvement items, operations findings) enter intake under the same quality control as human requests, with provenance labeled and no intake privilege (CH-G4: agent output is untrusted input like any other).
- **DF-G31** Intake triage classifies work items on the canonical three-level hierarchy: Epic (strategic initiative spanning months; it becomes the backbone context and is kept, not discarded, when decomposed), Feature (a coherent group of stories, 1-2 sprints), Story (the smallest unit of testable, demonstrable value, days); technical, security, and debt intake enter as technical backlog items rather than forced story form. Provenance: the hierarchy is Vol 14's work hierarchy, ratified here as normative for factory intake (companion advisory per Vol 0, Section 2.5), with Vol 13's discipline rules adopted - keep the epic as context, and not everything is a story; where companion terminology conflicts (Vol 13 treats "epic" as merely a big story and "feature" as a tag), this statement governs intake.
- **DF-A2 - The mail-slot intake.** Requests queue untriaged and age until a human hero triages them. Remedy: DF-G5 auto-triage with SLAs and an owned exception queue (DF-G13).

# 4. The Lights-Out Exception Protocol

- **DF-P6 - The factory runs unattended; exceptions, not humans, are on the critical path.** Gates still apply (Vol 0, Section 7.2); this protocol defines their asynchronous operation - what proceeds, what degrades, and what pages a human when nobody is watching.
- **DF-G9** Approvals are asynchronous by default: each gate's approval request enters a queue addressed to a named approver role (not person) with a response SLA and a timeout policy stating what happens on expiry per tier: Tier 0 holds; Tier 1 holds with escalation to the next approver role; Tiers 2-3 proceed with a logged approval-by-timeout under pre-delegated authority - an approval by timeout is an approval, recorded as such (CH-G2).
- **DF-G10** The delegated-authority matrix maps every consequential action class to its authority source - named human role, agent role with pre-granted bounds, or rule-based policy; the matrix is versioned, reviewed on cadence, and the source of truth for the "on whose authority" field of every audit trail (AI-P12, SC-G32 operationalized).
- **DF-G11** The residual attention budget is planned like capacity: exception forecasts come from control-room telemetry (Section 5), the human function is staffed to forecast with headroom, and a forecast breach is a factory defect with an owner (OP-G22 applied to human attention; CH-P11: attention is an engineered resource).
- **DF-G12** Escalations arrive decision-ready: every escalation carries the draft decision record, the evidence bundle, the specific statements implicated, and the options considered - an escalation that requires the receiver to reconstruct context is a protocol defect (CH-A4 remedy applied to escalation design).
- **DF-G13** Stalled work is visible and governed: items waiting beyond their stage SLA escalate automatically; the exception queue has a named owning role per class (DF-G28), and its age distribution is a first-class factory health metric.
- **DF-A3 - The ghost approver.** Approvals routed to roles that no longer exist or humans without current context. Remedy: approver-role validation on cadence (DF-G9) and context-carrying escalations (DF-G12).

# 5. The Control Room

- **DF-P7 - The factory observes itself with the rigor it demands of its products.** (CH-P4 applied reflexively to the factory.)
- **DF-G14** Fleet health telemetry is first-class and owned: per-stage throughput, cycle time, success/abandon/rework rates, retry and repair-loop rates, queue and buffer depths, autonomy activations and human overrides, interventions per hundred runs, and cost per shipped change by change class with a declared ceiling (AI-G27 unit economics at factory granularity; AI-G33 telemetry coverage applied to the fleet).
- **DF-G15** Watchdogs supervise the supervisors: independent monitors verify loop liveness, bound compliance (steps, cost, time - CH-G7), and output-artifact validity; a watchdog holds the privilege to halt the loop it watches and shares no failure modes with it (SC-P3 defense in depth applied to agent supervision).
- **DF-G16** Every agent class has a kill switch: a single, tested control - reachable by humans and watchdogs - that halts new runs of the class, safely parks or drains in-flight runs, and records the halt; kill-switch drills are rehearsed on cadence with the same discipline as rollback rehearsal (OP-G8, IR-G26).
- **DF-G17** Quarantine is the governed middle state between run and stop: a suspect stage, agent class, or artifact lineage is quarantined - outputs blocked from promotion, inputs preserved, investigation queued - without halting unaffected stages; quarantine decisions record cause and exit criteria (SC-G43 containment-first discipline applied to the line).
- **DF-G18** A factory-wide stop is a declared procedure with pre-authorized triggers: integrity-of-supply incidents, compromised agent credentials, cascading quarantine, or control-plane compromise; the capability to stop the line is Tier 0 regardless of the tier of work being processed (Vol 0, Section 3.1: safety outranks velocity).
- **DF-G19** AI-G31's cost circuit breakers (per-run and per-period spend ceilings, automatic halt, escalation) govern the factory at fleet scale; the factory deltas: ceilings are per-stage as well, and a runaway loop anywhere on the line pages - it does not invoice.
- **DF-A4 - The dashboard morgue.** Factory telemetry collected and reviewed never. Remedy: DF-G14 ownership plus DF-G13 SLA escalation, reviewed on the operating cadence (Section 8).

# 6. Resilience: Factory DR and the Lights-On Fallback

- **DF-P8 - The factory's availability is a product feature: delivery stops when it stops.** The factory gets SLOs, error budgets, and DR like any Tier 0 system - it is not exempt from the disciplines it enforces.
- **DF-G20** The factory declares SLOs for itself: time-to-spec, time-to-verify, and time-to-production per change class, and stage availability, with error-budget arithmetic and pre-agreed consequences (Vol 4, Section 8 and OP-G17 applied to the factory; the factory spends its own budget consciously or freezes its own risky changes).
- **DF-G21** Lights-on fallback is designed per stage, not improvised: documented manual mode (who, with what authority, using which artifacts), entry criteria (agent-class outage, provider outage, control-plane failure), and exit criteria (recovery, backlog reconciliation, evidence backfill); manual mode produces the same artifacts and evidence as automated mode (QA-G20 discipline) or it is not a fallback.
- **DF-G22** AI-G57's provider-outage posture governs the line unchanged (dependency maps, quota headroom, stage-level degradation testing, AI-G4 fallback chains, DF-G21 lights-on modes); the factory delta: work in flight survives the failure (DF-G2 durability).
- **DF-G23** Factory DR is rehearsed: full lights-out → lights-on → lights-out transitions are exercised with evidence, and findings are tracked to closure (OP-G20 GameDay discipline applied to the factory; DA-G5 restore-drill evidence for its data stores).

# 7. The Learning Loop: Factory Failures Feed the Corpus

- **DF-P9 - The factory's most valuable output is verified evidence about which best practices hold.** The corpus is the factory's rulebook; a factory that cannot correct its rulebook repeats its failures at machine speed.
- **DF-G24** Every agent failure, guardrail violation, and human override is captured as a structured evidence bundle - what was attempted, which statements applied, what failed, and the cost of the failure class - and triaged on cadence; unverifiable claims are reported unverified per the charter protocol (Vol 0, Section 7.4).
- **DF-G25** The charter's challenge path (Vol 0, Section 3.4) runs at factory speed; the factory delta: recurring failure classes produce interim change proposals for the volume series between cadences, each carrying its evidence bundle, ratified or rejected at the cadence review under the additive rules.
- **DF-G26** The loop closes on both ends: corpus changes publish with changelog entries (Vol 0, Section 3.4), and agents load the current revision at task intake (Vol 0, Section 7.1) - a stale corpus behind a live factory is a defect with an owner (CH-A4/CH-A5 applied to the rulebook itself).
- **DF-A5 - Learning theater.** Incident reports filed, corpus unchanged, the same failure class returns next sprint. Remedy: DF-G24/DF-G25 with closure tracking (Vol 1, Section 5.3 postmortem discipline applied to the rulebook).

# 8. The Operating Organization and the Control Tower

- **DF-P10 - A dark factory is a human organization with an unusual shape: few operators, high leverage, judgment concentrated in exception handling.** The organization is designed like the machinery (OP-P2 adjusted: those who design the factory operate it).
- **DF-G27** The factory has a named owner accountable for its total behavior - throughput, safety, cost, and exception handling - with ownership metadata resolvable by query like any service (OP-G13 applied at factory level).
- **DF-G28** Remaining human roles are declared with authority limits and training paths: exception approvers by class, quarantine investigators, control-room operators, factory engineers (who improve the factory), and corpus editors (who work the learning loop); supervisor onboarding is a designed flow, not shadowing by accident (SC-G23 spirit: authority is bounded and evidenced).
- **DF-G29** The control tower is a product for its operators: stage status, buffer depths, the exception queue with context-carrying escalations (DF-G12), quarantine state, kill-switch access (DF-G16), and cost dashboards - built to the same UI disciplines as product surfaces (Vol 11) for a different user: the operator supervising, not the user served; operator task success and time-to-decision are measured (CH-G8 at the control tower).
- **DF-G30** Human trust in the factory is calibrated by inspectability: operators trace any shipped change end to end (DF-G4 lineage) and replay any run's audit trail (AI-G21) - trust is earned through evidence exposure, not asserted (CH-G8).
- **DF-A6 - The absentee landlord.** A factory owner in name only: no operator holds current authority or context, and exceptions page nobody. Remedy: DF-G27/DF-G28 with on-call-for-the-factory run to OP-G21 rotation discipline.

# 9. Agent Adherence Checklist

- [ ] DF-C1 I stated the stage I am operating in and its input/output artifact contract (DF-P2, DF-G1).
- [ ] DF-C2 My stage's bounds - WIP, buffers, steps, cost, time - held, or I escalated (DF-G2, DF-G3, DF-G19).
- [ ] DF-C3 My output is traceable: input artifact, authorizing authority, and evidence recorded (DF-G4, CH-G2).
- [ ] DF-C4 I processed intake through QC, not around it; unresolved questions stayed blocking (DF-G5, DF-G7).
- [ ] DF-C5 Every consequential action I took maps to the delegated-authority matrix; any approval-by-timeout is logged as an approval (DF-G9, DF-G10).
- [ ] DF-C6 My escalation arrived decision-ready: draft record, evidence, implicated statements, options (DF-G12).
- [ ] DF-C7 I know my class's kill switch and watchdog, and my loop halts cleanly on their signal (DF-G15, DF-G16).
- [ ] DF-C8 Failures and overrides from my runs are captured as structured evidence bundles (DF-G24).
- [ ] DF-C9 I loaded the current corpus revision at task intake and stated the volumes loaded (Vol 0, Section 7.1; DF-G26).
- [ ] DF-C10 Any lights-on mode I executed produced the same artifacts and evidence as the automated mode (DF-G21).

# 10. Extensibility and Cross-References

- Factory stages, agent classes, and control surfaces evolve with tooling; the constants are: artifact-contracted stages, bounded buffers, asynchronous authority, independent supervision, designed fallback, and a closed learning loop. New stage types and control surfaces extend these sections additively without renumbering.
- When a factory capability changes a standing assumption (for example, provably safe autonomous exception grants), record the shift in an addendum and relax the corresponding guardrail deliberately - never silently (Vol 0, Section 3.4).
- **Cross-references:** agent capability, bounds, skills, MCP, and model economics - Vol 7; code-level discipline for machine-authored artifacts (input validation at boundaries, contracts, refactoring budget, documentation duties) - Vol 1; the factory's own dependency supply chain - agent skills, MCP servers, and model artifacts adopted as dependencies (DS-G18, DS-G26-28) - Vol 2; agent identity lifecycle, AI-regulation duties, and pipeline red-team - Vol 3, Sections 4.1, 2.3, and 6; machine-authored test verification - Vol 10, QA-G39/40; agentic UI generation - Vol 11, Section 3.2; durable workflow and delivery semantics - Vol 6; the delivery machine, GitOps, and platform - Vol 9; gate architecture and evidence bundles - Vol 10, Section 9; factory infrastructure and its reliability artifacts - Vol 4, Section 8; factory data stores (queues, audit stores, evidence, memory) - Vol 5; architecture decisions and fitness functions - Vol 8, Section 7; precedence, tiers, exceptions, and the agent protocol - Vol 0; human-method sources for intake QC - the companion volumes (Vols 13-16; advisory, Vol 0, Section 2.5).
