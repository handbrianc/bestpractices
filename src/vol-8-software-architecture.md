# 1. Scope

This volume governs software architecture: the set of structurally significant decisions whose change is expensive and whose quality consequences reach every feature built upon them. It is language- and stack-agnostic; architectural styles named here are vocabulary for trade-offs, not brands.

- Level distinction: **Vol 1** governs code-level design (units and their contracts); **Vol 4** governs deployment and runtime structure; **this volume** governs the system's structural design - boundaries, responsibilities, dependency direction, and the qualities that structure must deliver.
- Appended after the series' initial publication, per the evolution process (Vol 0, Section 3.4). Its statements use domain code **AR**; existing identifiers are unaffected.
- Pairs with **Vol 0** (precedence, tiers, decision records), **Vol 1** (contracts and code craft), **Vol 6** (eventing structure), **Vol 7** (AI-native structures).

# 2. What Architecture Decides

- Architecture is **decisions, not diagrams**: which parts exist, what each is responsible for, what they may depend on, which qualities they must deliver, and which choices are deliberately deferred. Diagrams describe the decisions; the decisions are the architecture.
- **Structurally significant** means: expensive to reverse, load-bearing for a driving quality attribute, or shared across teams. Everything else is design freedom left to the owning team (AR-P7).
- Architecture outputs are few and high-leverage: boundaries and ownership; contracts between parts; dependency rules; quality-attribute strategies (caching, replication, isolation, abstraction); key technology selections (which are simultaneously dependencies - Vol 2); and the invariants that fitness functions will guard (Section 7).
- Architecture explicitly does **not** decide the internal implementation within a bounded context, library micro-choices, or anything an owning team can change reversibly within a day.

# 3. Principles

- **AR-P1 - Quality attributes drive structure.** There is no "good architecture" in the abstract - only fit for stated qualities (availability, latency, security, modifiability, scalability, observability, testability). Name them, rank them, and evaluate every structural decision against them.
- **AR-P2 - Structure follows change.** Elements that change together belong together; boundaries drawn around the axes of change make most future work local (volatility-based decomposition).
- **AR-P3 - Boundaries before technologies.** Correct boundaries keep technology choices swappable; a brilliant framework on a wrong boundary is debt (CH-P6).
- **AR-P4 - Complexity must be earned.** Every component pays ongoing rent in operations, security, and comprehension. Structure is adopted only when a quality requirement demands it (CH-A7 at the structural level).
- **AR-P5 - Architecture is continuous, not a phase.** Running-system feedback, incident findings, and measured qualities revise the structure over time; the architecture that matters is the one that survives contact with production.
- **AR-P6 - Design the organization and the system together.** Communication paths become coupling (Conway's law); team ownership boundaries and system boundaries are one design problem (team-topologies practice as the representative instance).
- **AR-P7 - Classify decisions by reversibility.** Prefer two-way doors made cheaply; give one-way doors (data models, wire protocols, vendor contracts) disproportionate scrutiny, options, and exit sketches (CH-P6, IR-G7).
- **AR-P8 - Design deep where it matters.** For each system, identify the archetypal scenarios - the riskiest, busiest, and most common flows - and design those deeply; let everything else follow established patterns rather than bespoke invention.

# 4. Quality Attributes as Drivers

## 4.1 Scenarios, Not Adjectives

- **AR-G1** Every system and significant change names its driving quality attributes with measurable targets and a priority order; "fast", "secure", and "scalable" without measures are wishes (SE-P7 at the architecture level).
- Quality requirements are written as scenarios: **source - stimulus - artifact - environment - response - measure**. Example: "peak sale event; 50x normal order rate; checkout service; production; sustains throughput with p99 latency under budget and zero order loss."
- Testability, operability, and debuggability are first-class quality attributes: a structure that cannot be tested or operated cheaply fails its other qualities in practice (Vol 1 Section 4, Vol 4 Section 8).

## 4.2 Trade-Off Analysis

- Qualities conflict: consistency vs availability, security vs latency, modifiability vs performance, resilience vs cost. The job is explicit prioritization, not the pursuit of simultaneous maxima; the Vol 0 precedence ladder (Section 3.1) breaks ties.
- For each significant decision, record the qualities improved, the qualities traded away, and why the trade is acceptable now - the raw material of the decision record (AR-G6).
- **AR-G9 - Guard against silent de-scoping.** A quality dropped from the target list without a recorded decision is how systems rot; targets are revisited when product reality shifts, and changes to targets are recorded (CH-A8).

# 5. Decomposition and Boundaries

## 5.1 Cohesion and Coupling

- **AR-G2** Dependencies across boundaries follow one declared direction rule per system, enforced by automated checks; cross-boundary dependency cycles are defects, not conveniences (fitness functions, Section 7).
- **AR-G3** Every boundary exposes a versioned, owned contract (API, schema, or event family); consumers depend on contracts, never on internals (CH-P2, SE-P4).
- **AR-G4** No shared mutable state across boundaries - and no shared integration database; integration happens through contracts (AR-G3) or events (Vol 6).
- **AR-G5** Contexts own their data stores by default; sharing a store across contexts is an exception with recorded justification and expiry (Vol 0, Section 3.3).
- Cohesion test: can the module's responsibility be stated in one sentence without the word "and"? Elements that always change together are one module, however large; elements that change for different reasons are separate, however convenient to merge.
- Prefer **information hiding**: hide what varies behind stable interfaces so algorithms and representations change inside without rippling outward.
- Minimize **temporal, format, and deployment coupling** as deliberately as data coupling: synchronous call chains couple availability (EV-A4); shared file formats couple release trains.
- **AR-G10** Every module, service, or component earns its existence by serving a named quality requirement; structure that serves none is removed (CH-A7 remedy).
- **AR-A1 - Layer-echoing.** Objects passed unchanged through layer after layer, each hop a mechanical copy. Cut pass-throughs; translate only where meaning changes.
- **AR-A2 - Anemic boundaries.** Modules that hold data while all behavior lives in shared "manager" services, making every change cross-cutting. Place behavior where the data and rules co-locate.

## 5.2 Domain Boundaries

- Model boundaries around business capabilities and their language (domain-driven design as the representative discipline): a bounded context owns its vocabulary, its data, and its rules; translations between contexts are explicit mappings (context maps), never silent field copies.
- **AR-G11** External and legacy systems are wrapped in anti-corruption layers: external models must not leak into the domain; the translation lives in one owned place at the boundary.
- **Aggregates** define transactional consistency units: one aggregate = one transaction = one owner (DA-G12, DA-G13); cross-aggregate invariants are either eventual with designed reconciliation (Vol 6 sagas) or explicit synchronous contracts - chosen per flow, not by accident.
- **AR-A3 - The integration database.** Multiple contexts reading one production store directly, coupling every consumer to the schema (EV-A1's failure mode at the architecture level). Remedy: AR-G4/AR-G5 ownership plus contracts; migrate access paths before touching the schema.

# 6. Architectural Styles as Trade-Off Vocabularies

Styles are pre-packaged trade-off answers; know what each buys and what it costs before selecting, and record the selection with its quality justification (AR-G6).

- **Layered / n-tier.** Buys familiarity and separation of concerns; costs layer-echoing (AR-A1) and logic leaking to the "convenient" layer. Fits small, stable domains; guard with dependency rules (AR-G2).
- **Modular monolith.** One deployable with enforced internal boundaries. Buys atomic deployments, simple operations, cheap refactoring; costs the discipline to keep boundaries real. **Default choice for most systems** (AR-G12).
- **Hexagonal / ports-and-adapters (clean architecture).** Domain at the center, dependencies pointing inward. Buys testability and technology swappability; costs translation layers that can become ceremony. Reach for it when domain rules must outlive technologies or testing through infrastructure is painful.
- **Microservices / service-oriented.** Buys independent deployability, team autonomy, and per-service scaling; costs distributed-systems complexity, operational-maturity demands (Vol 4, Vol 6), and data-consistency work (Section 5.2). Justified by organizational scale and proven boundaries, not fashion.
- **Event-driven.** Buys decoupling, auditability, and responsiveness; costs eventual consistency everywhere and strict contract discipline (Vol 6).
- **CQRS / event sourcing.** Buys read/write scaling, temporal queries, and audit; costs schema-evolution complexity, replay infrastructure, and cognitive load. Adopt when temporal or audit requirements are real, never as a default.
- **Serverless / function-per-event.** Buys zero-capacity operations and event-shaped scaling; costs cold starts, statelessness constraints, and distributed-monolith risk when functions are split too finely (Vol 4).
- **Pipelines / flow-based.** Buys transparent, resumable processing for transform-heavy workloads; costs orchestration overhead (Vol 6, Section 6).
- **AR-G12** Extraction to a separate service requires: a stable, versioned contract already exercised by consumers; an owning team; operational readiness (SLOs, dashboards, on-call - Vol 4, IR-G25); and a recorded quality reason. Otherwise, stay modular within the monolith.
- **AR-A4 - Premature microservices.** Extraction before boundaries are proven and operations are ready, converting modular complexity into distributed complexity (the distributed monolith, EV-A4). Remedy: AR-G12 criteria; start modular-monolith, extract on evidence.
- **AR-A5 - Architecture-by-framework.** The framework's assumptions become the domain model, so migrations become rewrites. Frameworks serve the architecture; adapters at the edges (AR-G11) keep the domain sovereign.
- **AR-A6 - Golden hammer.** One pet technology applied to every problem. Selection follows qualities per problem (AR-P1), with Vol 2 evaluation for each adoption.

# 7. Governance: Decisions, Reviews, Fitness Functions

## 7.1 Decision Records

- **AR-G13** Architecturally significant decisions produce decision records (Vol 0, Section 3.5): context and forces, options with trade-offs, the decision, consequences, and explicit revisit triggers. Records are immutable history; a superseding record references its predecessor.
- Significance test: the decision is expensive to reverse, shapes a driving quality, crosses team boundaries, or constrains many future choices. When unsure, write the record - the writing is cheap relative to the ambiguity it removes.

## 7.2 Architecture Review

- **AR-G14** Architecture reviews are risk-proportionate (Vol 0, Section 3.2) and evaluate designs against named qualities and scenarios (AR-G1) - never against pattern-name compliance or diagram aesthetics.
- Review output is decisions and recorded trade-offs, not generic concerns; an unresolved review blocks only the work it guards.

## 7.3 Fitness Functions and Continuous Verification

- **AR-G7** Architectural invariants are enforced by automated fitness functions in CI: dependency-direction and cycle checks, boundary contract tests, module-coupling thresholds, performance budgets (SE-G23, SE-G24), security policy gates (SC-G4), IaC policy checks (IR-G1, IR-G5), and evaluation suites for AI-bearing components (AI-G32).
- Fitness functions make architecture testable and drift visible: they convert "the design says so" into a red build (CH-A5 remedy at the structural level).
- Maintain a small set of structural metrics that matter for the system (coupling ratios, contract-test coverage, cost per transaction, change-rate concentration) with trend visibility; metrics without thresholds are decoration.

## 7.4 Documentation and Communication

- **AR-G8** Structural documentation is generated from source of truth where possible (diagrams-as-code; the C4 view hierarchy of context, containers, components, and code as the representative model) and kept true by automation; a diagram nobody can regenerate is a rumor (CH-A5).
- Every service carries a front-door document: purpose, owned boundaries, contracts consumed and provided, quality targets, and ownership/runbook links (IR-G25) - the entry point for humans and agents alike.
- Document for audiences: a one-page context view for leadership; boundary and contract views for engineers; dependency and failure-domain views for operators (Vol 4).
- **AR-A7 - PowerPoint architecture.** Diagrams that diverged from reality long ago. Remedy: AR-G8 generation plus drift review in retrospectives.

# 8. Evolution and Migration

- Structure changes continuously (AR-P5); this section defines how to change it without big-bang risk.
- **AR-G15** Structural migration follows the strangler-fig pattern (SE-P8, CH-A2): route a slice of traffic, verify new and old in parallel, expand slice by slice, retire the old - with anti-corruption layers (AR-G11) bridging old and new during the transition.
- **AR-G16** Re-architecture is triggered by evidence, not taste: defect clusters at a boundary, change-rate concentration (hot modules absorbing most edits), missed quality targets, onboarding friction, or cost anomalies. Triggers and their evidence are recorded like any decision.
- Maintain a **reversibility inventory**: which structural choices are two-way doors today, which one-way doors could be made two-way with investment, and which exits are already closed (feeds AR-P7 and IR-G7).
- Deprecation of structural elements follows API-deprecation discipline (SE-G16): windows, consumer tracking, and removal only at zero documented usage.

# 9. Data and Integration Architecture

- Data ownership follows context ownership (AR-G5): one writer per datum, contracts for readers, events for propagation (Vol 6); analytics and reporting are separate read-side contexts (CQRS read models - Vol 5, Section 6), never consumers of production internals.
- Integration style follows a per-flow coupling budget: synchronous contracts for logic-dependent answers; events for facts and propagation; batch and file transfer only where latency genuinely permits (Vol 6, Section 2.3).
- Schema evolution is governed at the architecture level: contracts carry compatibility policy (EV-G12), and breaking changes across system boundaries require versioning and migration windows (SE-G16, DA-G19).
- **AR-A8 - The reporting backdoor.** Analytics jobs reading production stores and replicating internal schema assumptions (the integration database's quiet return). Remedy: owned read models and contracts (AR-G4, AR-G5).

# 10. AI-Native Architecture Bridge

AI components change some architectural assumptions; the structural disciplines do not change.

- **AR-G17** Model-backed components are bounded contexts: their contracts declare probabilistic behavior, confidence semantics, and failure modes; anti-corruption layers (AR-G11) keep model vocabularies out of the domain model (AI-P1, AI-G3 implemented structurally).
- Agent topologies are architecture (AI-G20): invocation graphs, accountability points, and capability boundaries are declared and reviewed like any service dependency graph.
- Context pipelines (retrieval, memory, tool results) are data architecture: sources, freshness, classification, and lineage follow the same governance as any other data flow (DA-G23, AI-G11).

# 11. Agent Adherence Checklist

- [ ] AR-C1 Driving quality attributes named, ranked, and measurable for the affected system; the change is evaluated against them (AR-G1).
- [ ] AR-C2 Dependency direction respected; no cross-boundary cycles introduced; automated checks pass (AR-G2).
- [ ] AR-C3 New or changed boundaries have versioned contracts and named owners (AR-G3).
- [ ] AR-C4 No shared mutable state, shared integration database, or cross-context data access introduced (AR-G4, AR-G5).
- [ ] AR-C5 Architecturally significant decisions have decision records with options, trade-offs, and revisit triggers (AR-G13).
- [ ] AR-C6 Fitness functions updated for changed invariants; CI structural checks green (AR-G7).
- [ ] AR-C7 Style and structure choices recorded with quality justification; service extraction meets AR-G12 criteria.
- [ ] AR-C8 Every new component justified by a quality requirement it serves; unjustified structure removed (AR-G10).
- [ ] AR-C9 External and legacy boundaries wrapped by anti-corruption layers; no external model leakage (AR-G11).
- [ ] AR-C10 Structural documentation regenerated from source of truth; stale views corrected (AR-G8).
- [ ] AR-C11 Migrations follow strangler-fig with parallel verification; no big-bang cutover (AR-G15).
- [ ] AR-C12 All deviations from the declared architecture listed with rationale and expiry (Vol 0, Section 3.3).

# 12. Extensibility and Cross-References

- New styles (edge-first, local-first, data-mesh variants, AI-native topologies) and new quality dimensions (sustainability, energy cost, trust metrics) extend Sections 4 and 6 additively; the quality-attribute vocabulary and trade-off framing are the constants.
- When a style or capability becomes a default across the estate, record the shift in an addendum and relax or retire the corresponding guardrails deliberately - never silently (Vol 0, Section 3.4).
- **Cross-references:** code-level design - Vol 1; dependency selection - Vol 2; security architecture - Vol 3; deployment/runtime structure and reliability - Vol 4; data architecture - Vol 5; eventing and workflow structure - Vol 6; AI-native structures - Vol 7; delivery machinery (GitOps, platform, SRE) - Vol 9; quality gates and continuous verification - Vol 10; frontend/UI architecture - Vol 11; precedence, tiers, and exceptions - Vol 0.
