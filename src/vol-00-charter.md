# 1. Purpose & Scope

This charter defines the shared foundation for a series of engineering principle documents. It establishes what the series is, how statements are classified, how conflicts are resolved, and how both human engineers and autonomous agents apply the material. Every other volume in the series inherits its conventions, identifiers, and precedence rules from this document.

## 1.1 What This Series Is

- **Conceptual, not procedural.** Statements describe principles, guardrails, and guidelines - the reasoning behind them - rather than click-by-click procedures that expire with the next tool release.
- **Technology-agnostic by design.** Rules apply to any programming language, framework, runtime, database, cloud provider, and AI provider. Where a named technology appears (for example, Kafka, Kubernetes, or MCP), it is treated as the *representative instance* of a durable pattern, with the underlying concept stated first.
- **Written for two audiences.** Human engineers use it as an architectural compass; autonomous agents load it as a *skill* and self-check against it before, during, and after task execution.
- **Extensible by construction.** Identifiers are stable and never renumbered. New statements are appended. Technology-specific addenda live in clearly marked extension sections so the core text remains valid as technology evolves.

## 1.2 How It Is Used

- **As a skill for agentic work.** An agent performing a task maps the task's keywords to relevant volumes (see Section 7), loads them before planning, and verifies compliance at defined gates.
- **As review criteria.** Human and automated reviews evaluate changes against the guardrails and checklists of the relevant volume.
- **As decision support.** When designs conflict, the precedence ladder (Section 3.1) and the decision-record process (Section 3.5) resolve the conflict explicitly rather than by seniority or habit.

## 1.3 What This Series Is Not

- **Not a tutorial.** It presumes professional engineering competence and explains *what holds and why*, not how to install software.
- **Not a compliance certification.** Passing a checklist is evidence of diligence, not proof of safety. Judgment remains mandatory.
- **Not a vendor endorsement.** Named products illustrate patterns. Substitution of equivalent technology never violates these principles.
- **Not frozen.** Any statement may be challenged through the evolution process (Section 3.4). Silent divergence is the only unacceptable outcome.

# 2. The Document System

## 2.1 Volume Map

Volumes are numbered in contiguous class blocks: the charter (0), the core statement volumes (1-11), the dark factory (12), the AI practice deep-dives (13-15), the companion advisory reports (16-20; Volume 20 appended 2026-12), the embedded and edge hardware practice volume (21, appended 2026-12), and the role foundations statement volume (22, appended 2026-12). Filenames are zero-padded (`vol-NN-<topic>.md`). Reorganized 2026-12 by maintainer decision, retiring the former acquisition-order numbering (companions 13-16, deep-dives 17-19): volume numbers are stable from this reorganization forward, and new volumes append to their class block. Citations to the old numbers map as: Vol 13→16, Vol 14→17, Vol 15→18, Vol 16→19, Vol 17→15, Vol 18→14, Vol 19→13.

- **Volume 0 - Charter & Cross-Cutting Principles** (this document). Binding conventions, precedence, universal guardrails, agent adherence protocol.
- **Volume 1 - Software Engineering Foundations.** Writing and reviewing code, API contracts, testing, debugging, performance, twelve-factor alignment.
- **Volume 2 - Dependency & Supply-Chain Governance.** Selecting third-party libraries, adoption tiers, version and upgrade discipline, SBOM generation and risk, supply-chain threat controls.
- **Volume 3 - Security Practices.** Secure development lifecycle, code-level risk mitigation, secrets and key management, infrastructure security practices, vulnerability management, AI-system security.
- **Volume 4 - Infrastructure & Runtime.** Infrastructure as code, cloud architecture, containerization, Kubernetes, zero-downtime release strategies, virtualization and compute placement, reliability operations, observability and telemetry.
- **Volume 5 - Data Systems.** Database operational support, relational modeling, NoSQL access-pattern modeling, caching, data quality and governance.
- **Volume 6 - Eventing, Messaging & Workflow.** Event-driven architecture, log-based streaming (Kafka as representative), delivery semantics, sagas and compensation, durable workflow management.
- **Volume 7 - AI-Native Engineering.** LLM-based system design, prompt engineering, context engineering, agentic engineering, MCP, Jevons-type decision models (the economics of the paradox and System One judgment gates), AI governance.
- **Volume 8 - Software Architecture Practice.** Quality attributes as design drivers, decomposition and boundaries, architectural styles as trade-off vocabularies, governance through decision records and fitness functions, and structural evolution without big-bang risk.
- **Volume 9 - Delivery & Operational Excellence.** DevOps flow discipline, the GitOps operating model including the pull-request review process and release-gate evaluation, platform engineering as an internal product, and site reliability engineering practice - the machinery that moves change to production and operates it.
- **Volume 10 - Quality Assurance & Continuous Delivery.** The QA approach, test strategy and data, defect management, TDD/BDD methods, test automation at scale, end-to-end and performance testing, non-functional verification, and the quality-gate architecture wired into CI/CD pipelines.
- **Volume 11 - Frontend & Web UI Engineering.** Interface design practice, component and state architecture, web performance, accessibility (with its legal mandates), browser security and privacy, and UI testing.
- **Volume 12 - Dark Factory & Agentic Pipeline.** The agentic software factory as a first-class system: factory reference architecture and stage contracts, kanban flow discipline as the line's operating model, stage model economics (per-stage model routing, tier assignment, and judgment-gate triage), change atomicity (worktree isolation, one-proposal units, precise apply order), intake quality control, the lights-out exception protocol, the control room (fleet health, watchdogs, kill switch, quarantine), factory disaster recovery and lights-on fallback, the factory-speed learning loop into this series, and the operating organization and control tower for the humans who remain.
- **Volume 13 - Prompt Engineering Practice.** Practice deep-dive for Volume 7, Section 3: the specification standard (the colleague test, intent-and-reason instructions, examples as specifications), the proportionate technique canon, numbered prompt-structure discipline, prompt ops (templates with policy variables, model-snapshot pinning), and the prompting of agents.
- **Volume 14 - Context Engineering Practice.** Practice deep-dive for Volume 7, Section 4: the attention budget, declared context assembly, just-in-time retrieval, the long-horizon mechanisms (compaction, structured note-taking, sub-agent isolation, context resets with handoff artifacts), history management and hygiene, and cache-aware assembly.
- **Volume 15 - Agentic Engineering Practice.** Practice deep-dive for Volume 7, Section 5: architecture selection on the complexity ladder, orchestration patterns and the shared-context/single-writer discipline, delegation contracts, harness engineering for long-running agents (bootstrap, incremental progress, checkpoints and resets, evidence-gated completion), tool engineering as the agent-computer interface, and agent evaluation practice.
- **Volume 16 - Requirements to Epics (companion).** Advisory research report: turning vague requirements into well-defined epics - elicitation, investability, and definition-of-ready discipline.
- **Volume 17 - Story Mapping (companion).** Advisory research report: story mapping for epics - breaking down big work into mapped, sliced, outcome-linked stories.
- **Volume 18 - Human-Centered Design (companion).** Advisory research report: human-centered design practice for software development, including agentic authoring of HCD artifacts.
- **Volume 19 - Epic to Solution Architecture (companion).** Advisory research report: from epic to enterprise-ready solution - bridging epics into solution architecture.
- **Volume 20 - Legal & Regulatory Compliance (companion).** Advisory research report (2026-12): the legal and regulatory obligations of internet-accessible applications - jurisdiction catalog (US, EU/EEA, UK, APAC, Canada/LATAM, MEA), cross-cutting mechanics (breach clocks, transfers, accessibility, payments, marketing, content/IP, platform rules), launch checklists and an engineering-obligation register, and dark-factory applicability (obligations instantiated in machine-authored change); the jurisdiction catalog behind Vol 3 §2.3's identification duty and Vol 11's accessibility mandates.
- **Volume 21 - Embedded & Edge Hardware Practice.** The engineering disciplines for devices at the physical edge: device selection and lifecycle, microcontroller-class firmware engineering (toolchain governance, resource budgets, interrupts and drivers, power, watchdog/brown-out recovery, flash wear), single-board-computer edge-Linux engineering (image-based provisioning, configuration as data, boot-media wear, power and thermal, least-privilege services), device security and provisioning, over-the-air updates and fleet operations, and hardware-in-the-loop testing. ESP32, Raspberry Pi Pico, Arduino, and the Raspberry Pi SBC family serve as representative instances with extension notes.
- **Volume 22 - Role Foundations.** The full job descriptions of the roles that take software from idea to maintained production, each written as a foundation from which an agent supporting dark factory agents is instantiated (mission, responsibilities, competencies, artifacts owned, interfaces, decision rights and escalation, success measures, and agent-foundation notes), the nineteen-role catalog in five lifecycle families (define; architect & plan; build & verify; release & operate; sustain & lead), and the role-to-factory mapping to Vol 12's operating organization.
- Companion volumes are advisory members of the series (Section 2.5): preserved as supplied subject to registered factual corrections, carrying no statement identifiers.

## 2.2 Statement Classes

Every normative statement carries one of five classes so readers and agents can weigh it correctly.

- **Principle (P).** A durable, rationale-bound rule. Rarely exceptioned; when it is, the exception is recorded and reviewed.
- **Guardrail (G).** A hard boundary. Violating a guardrail requires a logged exception with compensating controls (Section 3.3).
- **Guideline (L).** A recommended default. Deviation is allowed with brief, written justification.
- **Anti-pattern (A).** A named, recurring failure mode. Presence in a design must be justified or removed.
- **Checklist item (C).** A concrete, verifiable adherence step used at gates and by agents for self-audit.

The slip readers make most often is between the first two classes: a principle is a durable rule whose rationale you weigh - CH-P6 (prefer reversible decisions) invites judgment about which safeguards fit - while a guardrail is a hard boundary you do not weigh, only meet or exception (Section 3.3). The class also fixes the modal verb: Must marks a guardrail, Should marks a guideline, May marks a permitted option, and a principle, anti-pattern, or checklist item carries its own force - rationale-bound rule, presence to be justified or removed, step to be verified.

## 2.3 Identifier Scheme

- Format: **{Domain}-{Class}{Number}**, for example `SC-G4` is Security guardrail 4.
- Domain codes: **CH** charter, **SE** software engineering, **DS** dependencies and supply chain, **SC** security, **IR** infrastructure and runtime, **DA** data systems, **EV** eventing and workflow, **AI** AI-native engineering, **AR** software architecture, **OP** delivery and operations, **QA** quality assurance, **UI** frontend and web UI, **DF** dark factory and agentic pipeline, **HW** hardware practice (embedded devices, microcontrollers, single-board computers), **RL** roles and responsibilities.
- Numbers are permanent. Retired statements are marked deprecated, never deleted or renumbered, so references in decisions, reviews, and agent logs remain valid.

## 2.4 Reading Conventions

- **Must** marks a guardrail; violating it requires an exception record.
- **Should** marks a guideline; deviation is permitted with justification.
- **May** marks a permitted option with no default implication.
- **Prefer X over Y** states the default and its reasoning; choosing Y is a documented decision.
- Cross-references use volume-qualified identifiers, for example "DS-G3 (Vol 2)".

## 2.5 Companion Volumes

Volumes 16-20 of the series (the agile-planning practice research reports and the legal-compliance research report, adopted by maintainer decision) are **companion volumes**: advisory, non-normative members of the series - not statement volumes.

- They carry no `{Domain}-{Class}{Number}` identifiers and make no SHALL claims on implementations.
- They are preserved as supplied except where a ratified change proposal replaces or removes content a documented review found factually false (the 2026-12 fact-check audit is the first such register); their value is collated evidence and worked method, not compliance targets.
- On conflict, statement-volume guardrails (Volumes 0-15) govern (Section 3.1 ladder applies); resolving a conflict never requires modifying a companion volume.
- Agents may cite them as sources and background; agent adherence is reported only against statement volumes.
- Companion status is designated by the volume map (Section 2.1); a companion volume never enters the identifier scheme (Section 2.3).

# 3. Applying the Principles

## 3.1 Precedence Order

When principles conflict, resolve toward the higher-priority concern and record the trade-off.

1. **Safety and security** - prevent irreversible harm, protect people and data.
2. **Correctness** - the system does what it claims; data integrity holds.
3. **Operability** - the system can be observed, operated, recovered.
4. **Cost** - efficient use of money, compute, tokens, and attention.
5. **Velocity** - speed of delivery and iteration.

CH-G1 mandates this ladder. Velocity may be traded down for anything above it; safety is never traded for velocity.

The ladder is a procedure, not a slogan; run once, it looks like this. A team wants to shorten a deprecated API version's sunset window from ninety days to thirty, to cut the cost of dual-running old and new while a refactor lands. Up the rungs: safety - untouched by either window. Correctness - engaged: the published contract promised consumers a migration window (SE-G16, Vol 1); shortening it unilaterally breaks the system's own stated promise. Operability - engaged on both sides: dual-running doubles the watched surface, but a surprise consumer breakage is an operational incident this team owns. Cost - the pressure behind the change: two versions to run, patch, and observe. Velocity - the refactor lands sooner with the short window. Correctness outranks Cost, so the window is not shortened for anyone who did not agree; the trade happens lower down instead - freeze the old version to security fixes, offer consumers opt-in early cutover, keep the ninety-day guarantee for the rest. The record, one line:

> *Sunset window stays 90d (SE-G16, Vol 1); v1 frozen to security fixes, opt-in early cutover offered; dual-run cost drops without breaking the contract. Correctness over Cost. Owner: platform team. Review: next quarter.*

## 3.2 Risk-Based Tailoring

Apply checklists proportionally to consequence, not uniformly.

- **Tier 0 - Critical.** Human safety, financial settlement, regulated personal data, or irreversible actions. Full gates; human approval for deploy; no autonomous exception grants.
- **Tier 1 - Production customer-facing.** Full review and deploy gates; agent self-check mandatory; human sign-off on exceptions.
- **Tier 2 - Internal and supporting.** Standard gates; sampling-based deep review; agent self-check recorded.
- **Tier 3 - Experimental.** Isolated environments only; fast iteration; promotion to higher tiers requires full compliance pass.

Agents must infer or be told the tier at task start and state it in their plan.

What concretely moves a system from Tier 1 to Tier 2: data drops to internal-only classes (no personal or financial data), blast radius shrinks to a team that can absorb an hour of its downtime, and actions become reversible - re-deploys and config changes rather than irreversible writes. The three move together, and a Tier 2 system that starts ingesting customer personal data has re-tiered itself by fact, whatever its registration says.

These workload tiers rank consequence - what a system's failure costs. They are a different axis from Vol 2, Section 3's dependency tiers, which rank a component's criticality inside a system; the numbers collide, the meanings do not, so plans and reviews state both with their volume.

## 3.3 Exceptions

- Every guardrail exception requires a record containing: the violated identifier, the reason, compensating controls, the risk accepted, an owner, and an expiry date.
- Exceptions expire. Expired exceptions fail the next audit automatically.
- Tier 0 systems accept no autonomous exceptions; a human owner must counter-sign.
- The exception register is itself auditable data; it is never prose in a chat thread.

## 3.4 Evolution & Extensibility

- The series is versioned **MAJOR.MINOR**: MINOR for additive statements and clarifications; MAJOR for changes that alter precedence, classes, or the adherence protocol.
- Additive by default. New statements get the next unused number in their domain.
- Deprecation, not deletion: superseded statements are marked with their replacement identifier for at least one MAJOR cycle.
- Local teams may add statements in a reserved namespace (for example, `TEAMALPHA-G7`) that cannot collide with core identifiers.
- A named technology section may be extended with "extension notes" recording emergent capabilities, without altering core statements - keeping the documents valid as technology evolves.
- Factory-speed evidence: the factory's learning loop (Vol 12) may file interim change proposals between cadences, each carrying its evidence bundle; the cadence review ratifies or rejects them, and ratification follows the additive rules above.
- Challenge path: any engineer or agent may file a change proposal with evidence; proposals are reviewed on a fixed cadence; accepted changes are published with a changelog entry.
- Version marker: this evolution rule set is v1.0, current as of 2026-12; changes to these rules themselves follow the MAJOR-cycle process above.

Illustrated: appending a statement to an existing domain is MINOR; reordering the Section 3.1 ladder, changing what an existing identifier means, or moving a rule from guideline to guardrail force is MAJOR.

## 3.5 Decision Records

- Significant choices (architecture, dependency adoption, data model, autonomy level, provider selection) produce a short decision record: context, options, decision, consequences, and statement identifiers applied or exceptioned.
- Decision records are stored with the system they govern, not in personal notes.
- Agents propose decision records for non-obvious trade-offs instead of silently choosing.

The test for "significant": expensive to reverse, hard to see from the outside, or binding on other people's future work - everything else is a commit message.

# 4. Cross-Cutting Principles

These twelve principles apply across every volume. Volumes may refine them but never contradict them.

- **CH-P1 - Clarity over cleverness.** The next reader is a user of the code. Optimize for comprehension and change, not for elegance that only the author can parse.
- **CH-P2 - Explicit contracts at every boundary.** Between services, modules, teams, models, and agents, interfaces are typed, versioned, documented, and validated. Implicit assumptions are defects.
- **CH-P3 - Automate the repeatable.** Anything done twice by hand becomes an automated, versioned process. Automation carries the same review standards as product code.
- **CH-P4 - Observability is a feature.** Every system ships with the ability to answer: is it working, how fast, how much, why not? Observability is designed in, not bolted on after the first incident.
- **CH-P5 - Least privilege everywhere.** People, services, jobs, agents, and integrations receive the minimum access needed, for the minimum time, scoped to the minimum surface.
- **CH-P6 - Design for reversibility.** Prefer decisions that can be undone. Irreversible actions require explicit safeguards: approvals, dual controls, verified backups, or staged rollout.
- **CH-P7 - Measure before optimizing; budget before building.** No tuning without data; no building without explicit budgets for latency, cost, and capacity.
- **CH-P8 - Configuration is data, not code.** Environment-specific values, credentials, and policy live outside the artifact, are validated at load, and are change-controlled.
- **CH-P9 - Fail fast, recover gracefully.** Reject invalid states early; degrade rather than corrupt; make recovery a designed path with rehearsal.
- **CH-P10 - Small reversible steps, continuously integrated.** Land work in small verified increments; large branches and big-bang releases concentrate risk.
- **CH-P11 - Cost is a first-class constraint.** Money, compute, storage, tokens, and human attention are engineered resources with owners, budgets, and reporting - equal in standing to latency.
- **CH-P12 - Human accountability for automated action.** Automation and agents act under delegated authority. Every autonomous action is attributable, logged, and bounded by policy a human defined.

# 5. Universal Guardrails

Every volume in this series specializes; these ten statements generalize. They exist because the same small set of failures recurs in every domain, at every scale, wearing different clothes: the change nobody can attribute, the credential that leaked into a prompt, the loop that ran for six hours because nothing told it to stop. Each guardrail below is the series' answer to one such trajectory, stated once here so the specialized volumes can assume it rather than restate it; their own guardrails add domain-specific edges on top.

These guardrails bind across all volumes and all tiers unless an exception is recorded per Section 3.3.

- **CH-G1** Conflicts between concerns are resolved by the precedence ladder in Section 3.1; the resolution and its rationale are recorded.
  *Prevents: priority inversion by seniority or habit - conflicts settled by whoever argued last, the trade-off gone before review could see it.*
- **CH-G2** No change reaches production without review and an audit trail (who, what, why, when, evidence).
  *Prevents: the unattributable change - production states nobody can explain afterward, the starting point of every slow incident.*
- **CH-G3** Secrets never appear in source code, configuration repositories, logs, tickets, or AI prompts; they live in a managed secrets system with rotation.
  *Prevents: durable leakage - a credential in a commit, log, or prompt outlives its rotation and every purge, because last Tuesday's prompt cannot be unsent.*
- **CH-G4** All external input - user, system, network, model, or tool output - is untrusted until validated at the boundary where it enters.
  *Prevents: boundary trust - the attack that arrives dressed as data: user input, a partner payload, a model's tool output.*
- **CH-G5** Every dependency (library, image, model, dataset, external service) has a named owner, an adoption tier, and a review date.
  *Prevents: the orphaned dependency - adopted, forgotten, rediscovered by its vulnerability announcement (the discipline Vol 2 elaborates).*
- **CH-G6** Production deployments are reversible or progressively safe (staged, canaried, feature-flagged) with a rehearsed rollback.
  *Prevents: the irreversible deploy - the release that can only be rolled forward, which turns minutes of recovery into hours.*
- **CH-G7** Every autonomous loop - agent, workflow, retry policy, autoscaler - has explicit bounds: maximum steps, time, cost, and blast radius.
  *Prevents: unbounded autonomy (CH-A6) - the loop that outspends its task: retry storms, autoscalers fighting themselves, agents that kept going because nothing told them to stop.*
- **CH-G8** Claims of success carry evidence: test results, metrics, logs, or eval outputs. Assertion without evidence fails review.
  *Prevents: success theater - "done" as a feeling; reviews and postmortems filled with claims that were never testable.*
- **CH-G9** Personal and sensitive data is minimized: collect the least, mask in logs, shorten retention, and classify before copying anywhere - including into AI context.
  *Prevents: data hoarding - the customer-table copy pasted into a prompt or test fixture, outliving its purpose and its deletion schedule.*
- **CH-G10** Defaults are fail-safe: deny by default, close by default, require opt-in for risk, and prefer allowing an explicit action over permitting an implicit one.
  *Prevents: the permissive default - systems open unless someone remembers to close them; the staging endpoint never locked because nothing forced the question.*

# 6. Named Anti-Patterns

Recognizing a named anti-pattern is the fastest way to stop it. These recur across all domains.

- **CH-A1 - Snowflake systems.** Hand-built, undocumented environments that exist only in one engineer's memory. Remedy: infrastructure as data and code (Vol 4).
- **CH-A2 - Big-bang rewrite.** Replacing a working system in one leap. Remedy: strangler-fig incremental replacement with parallel verification.
- **CH-A3 - Silent failure.** Errors swallowed to keep logs clean; systems that "succeed" while broken. Remedy: fail fast with context (Vol 1), alert on symptoms (Vol 4).
- **CH-A4 - Tribal knowledge.** Critical paths operable only by their authors. Remedy: runbooks, decision records, and contract tests as documentation.
- **CH-A5 - Accepted drift.** Divergence between declared and actual state tolerated indefinitely. Remedy: continuous drift detection and reconciliation.
- **CH-A6 - Unbounded autonomy.** Agents, retries, or autoscalers without step, cost, or blast-radius limits. Remedy: CH-G7 bounds everywhere.
- **CH-A7 - Resume-driven architecture.** Adopting complexity for signaling rather than need. Remedy: simplest sufficient design; each component must earn its operational cost.
- **CH-A8 - Permanent temporariness.** "Temporary" workarounds that become load-bearing. Remedy: every workaround carries an expiry date and an owner.

# 7. Agent Adherence Protocol

This section defines how an autonomous agent uses this series as a working skill. It is deliberately mechanical so any agent framework can implement it.

## 7.1 Loading and Relevance Mapping

- At task intake, the agent maps task properties to volumes:

| Task property | Load |
| --- | --- |
| Code changes | Vol 1 |
| Library or package changes | Vol 2 |
| Anything touching auth, data, or external input | Vol 3 |
| Deployment, infrastructure, or environment changes | Vol 4 |
| Schema or query work | Vol 5 |
| Messaging or scheduling work | Vol 6 |
| Model, prompt, tool, agent, or judgment-gate work | Vol 7, plus the matching practice deep-dive (Vols 13-15) |
| Prompt authoring, templates, or prompt-ops work | Vol 13 |
| Context assembly, compaction, retrieval, or memory work | Vol 14 |
| Agent architecture, orchestration, harness, or tool work | Vol 15 |
| New or changed services, system boundaries, inter-system contracts, or quality-target and structural decisions | Vol 8 |
| Pipeline, GitOps, platform, pull-request or review-process, release-gate, or on-call/SLO process work | Vol 9 |
| Test strategy, test automation, or quality-gate configuration | Vol 10 |
| Page, component, design-system, or any user-facing surface change | Vol 11 |
| Factory, pipeline, flow-discipline or scheduling work, stage model-routing or token-economics work, change-atomicity or apply-order work, agent-fleet, exception-protocol, or control-room work | Vol 12 |
| Requirements, epic, story-mapping, human-centered-design, or solution-architecture method work | Companion volumes (Vols 16-19) as advisory context - never as compliance targets |
| Legal, regulatory, privacy, jurisdiction-compliance, age-assurance, accessibility-mandate, or sanctions questions | Vol 20 as advisory context (the jurisdiction catalog) - Vol 3 §2.3 and Vol 11 §6/§7 own the normative statements; the catalog never overrides them |
| Microcontroller, firmware, or embedded-device work | Vol 21 |
| Single-board computer, edge-Linux, or device-fleet work | Vol 21 |
| Role-definition, job-description, or agent-foundation instantiation work | Vol 22 |

Most real tasks touch several rows; the load is the union, not the first match - a change that adds a dependency to a service loads Vols 1, 2, and 8 together, and each volume's statements apply in full. When a task fits no row cleanly, load the broader volume and state the ambiguity in the plan rather than resolving it silently (Section 7.4).
- Volume 0 is always in context (directly or as distilled rules) because precedence, classes, and bounds govern everything else. A distillation carries that machinery - precedence, classes, bounds - and leaves volume-specific statements in their volumes: a rule quoted without its section and its siblings loses the context that makes it applicable.
- The agent states which volumes it loaded and the workload tier (Section 3.2) in its plan.

## 7.2 Compliance Gates

- **Plan gate.** Before acting: identify affected volumes, list the guardrails likely to apply, propose the design, and flag any anticipated exceptions.
- **Code gate.** While acting: apply the volume checklists; prefer standard idioms; keep changes minimal and verifiable.
- **Review gate.** Before declaring done: run the self-audit checklist (7.3), attach evidence (tests, scans, diffs, evals), and mark any deviations explicitly.
- **Deploy gate.** Before release: confirm reversibility (CH-G6), monitoring readiness (CH-P4), and tier-appropriate approvals.
- **Post-action gate.** After release: verify behavior against expectations, record outcomes, and file improvement notes for the document series when a rule proved wrong or unclear.

## 7.3 Universal Self-Audit Checklist

- [ ] CH-C1 I stated the workload tier and loaded the relevant volumes before planning.
- [ ] CH-C2 My plan respects the precedence ladder (Section 3.1); conflicts are recorded, not hidden.
- [ ] CH-C3 No secret, credential, or sensitive personal data enters code, logs, or model context.
- [ ] CH-C4 All new external inputs are validated at the boundary where they enter.
- [ ] CH-C5 Every autonomous loop I created has step, time, cost, and blast-radius bounds.
- [ ] CH-C6 Every dependency I introduced has an owner, a tier, and a pinned version.
- [ ] CH-C7 The change is reversible or progressively deployed with a rehearsed rollback.
- [ ] CH-C8 My success claim carries evidence: tests, scans, metrics, or eval outputs.
- [ ] CH-C9 All deviations from guardrails are explicitly listed with reasons and expiry dates.
- [ ] CH-C10 A human can reconstruct what I did, why, and under whose authority.

## 7.4 Reporting Non-Compliance

- An agent must never silently skip a checklist item. Items that cannot be verified are reported as **unverified**, with the reason and the evidence needed to verify them.
- Conflicts between instructions and these documents are surfaced, not resolved silently; the precedence ladder and a human decision break ties for Tier 0-1 systems.
- When these documents are insufficient for a novel situation, the agent says so and proposes the safest reversible path consistent with CH-P6.

# 8. Glossary

- **ADR** - Architecture Decision Record; a short, versioned document capturing a significant choice and its rationale.
- **Backpressure** - Signaling upstream to slow down when a consumer cannot keep pace.
- **Bounded context** - A domain-driven design boundary within which a model and its vocabulary are consistent and authoritative.
- **CQRS** - Command Query Responsibility Segregation; separate models for writes and reads.
- **DLQ** - Dead-letter queue; holding area for messages that repeatedly fail processing.
- **DORA metrics** - The delivery-performance measures: lead time for changes, deployment frequency, change-failure rate, failed deployment recovery time (renamed from "time to restore" in 2023), and rework rate (added 2024).
- **Error budget** - The tolerable quantity of unreliability implied by an SLO, spent to arbitrate velocity versus stability.
- **Fitness function** - An automated CI check verifying that the system still honors an architectural invariant.
- **GitOps** - Operating systems by reconciling declared state in version control with running state.
- **Golden path** - The supported, pre-configured route from idea to production offered by an internal platform.
- **Idempotency** - Property whereby repeating an operation yields the same result as performing it once.
- **IaC** - Infrastructure as Code; defining infrastructure in declarative, versioned, reviewable form.
- **Jevons paradox** - Efficiency gains that lower effective cost tend to increase total consumption of the resource.
- **Least privilege** - Minimum access required for a task, granted for the minimum time.
- **MCP** - Model Context Protocol; an open standard for connecting models to tools, resources, and prompts.
- **Normal form (3NF)** - Relational design discipline in which every non-key attribute depends on the key, the whole key, and nothing but the key; eliminates update anomalies.
- **Outbox pattern** - Writing events transactionally with state changes to guarantee publication.
- **RAG** - Retrieval-Augmented Generation; supplying model context from searched external sources.
- **RTO / RPO** - Recovery Time Objective / Recovery Point Objective; targets for restoration speed and acceptable data loss.
- **SBOM** - Software Bill of Materials; a machine-readable inventory of components in a software artifact.
- **SLO** - Service Level Objective; a target for a measured reliability indicator, with an error budget.
- **Strangler fig** - Incrementally replacing a system by routing functionality to a new implementation until the old one is gone.
- **System One judgment model** - A small decision model that answers fixed questions with typed judgments and confidence probabilities in a single pass (yes/no, choice, score) without generating text; Jev and Kev are representative instances (Vol 7, Section 7.4).
- **Skill** - A packaged, versioned, reusable unit of agent capability: instructions, tools, and reference material composed to perform a class of tasks.
- **WCAG** - Web Content Accessibility Guidelines; the representative conformance standard for interface accessibility.
- **Toil** - Repetitive, manual, automatable operational work that grows with the system; an SRE engineering target.
- **Agent-computer interface (ACI)** - The tool layer an agent acts through - names, descriptions, parameters, and result shapes - engineered with the same rigor as a human-facing interface (Vol 15, Section 6).
- **Agent harness** - The engineered environment an agent runs in: session structure, durable state, checks, and handoffs that carry coherence across context windows (Vol 15, Section 4).
- **Attention budget** - The finite share of model attention each token competes for; the unit against which context is curated (Vol 14, Section 2).
- **Compaction** - Summarizing a context window's contents to continue with a distilled history; governed by declared preservation and discard rules (Vol 14, Section 4).
- **Context rot** - The measured degradation of a model's accuracy and recall as context grows; the reason context is a budgeted resource, not a warehouse (Vol 14, Section 2).
- **Just-in-time retrieval** - Holding lightweight identifiers in context and loading detail on demand through tools, instead of pre-loading material that might matter (Vol 14, Section 3).
- **Zero trust** - Security model that authenticates and authorizes every request regardless of network location.
- **MCU** - Microcontroller unit; a single-chip computer (processor, memory, flash, peripherals) running firmware bare-metal or under an RTOS; the device class Vol 21's microcontroller sections govern.
- **SBC** - Single-board computer; a complete Linux-class computer on one board (the Raspberry Pi family as the representative instance).
- **GPIO** - General-purpose input/output; the directly addressable pins through which a device senses and actuates the physical world.
- **HAT** - Hardware Attached on Top; the Raspberry Pi expansion-board standard whose ID EEPROM declares the board so the boot process configures it.
- **Device-tree overlay** - A declarative fragment describing attached hardware, applied to the base device tree at boot; the configuration-as-data layer for Linux-class device peripherals.
- **OTA** - Over-the-air update; remote delivery and activation of firmware or OS images to deployed devices.
- **A/B update** - An update scheme keeping two bootable slots; the new image activates only after declaring itself healthy, so a failed update reverts instead of bricking.
- **Secure boot** - Verifying each boot stage's signature against hardware-anchored keys before executing it.
- **Brownout** - A supply-voltage sag below operating spec; a brown-out detector resets the device into a defined state instead of undefined behavior.
- **Watchdog** - A timer that resets the device unless service code checks in, bounding the duration of any hang (CH-G7 applied to hardware).
- **Role foundation** - A delivery role's canonical job description, written as the foundation from which an agent supporting dark factory agents is instantiated: mission, responsibilities, competencies, artifacts owned, interfaces and handoff contracts, decision rights and escalation, success measures, and agent-foundation notes (Vol 22, Section 2).
- **Decision rights** - The decisions a role may make alone, must escalate, and must never make; declared per role, never implied (Vol 22, Section 2).
- **Handoff contract** - The declared agreement between two roles covering what crosses the boundary, in what form, and who verifies it (Vol 22, Section 2).
- **Agent instantiation** - Deriving a concrete supporting agent from a role foundation by declaring its deltas: tools, context sources, guardrails, evaluation, and human handoff points (Vol 22, Section 2).
