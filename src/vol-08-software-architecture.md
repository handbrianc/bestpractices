# 1. Scope

This volume governs software architecture: the set of structurally significant decisions whose change is expensive and whose quality consequences reach every feature built upon them. It is language- and stack-agnostic; architectural styles named here are vocabulary for trade-offs, not brands.

- Level distinction: **Vol 1** governs code-level design (units and their contracts); **Vol 4** governs deployment and runtime structure; **this volume** governs the system's structural design - boundaries, responsibilities, dependency direction, and the qualities that structure must deliver.
- Appended after the series' initial publication, per the evolution process (Vol 0, Section 3.4). Its statements use domain code **AR**; existing identifiers are unaffected.
- Pairs with **Vol 0** (precedence, tiers, decision records), **Vol 1** (contracts and code craft), **Vol 6** (eventing structure), **Vol 7** (AI-native structures).

# 2. What Architecture Decides

Every system has an architecture whether or not anyone chose one deliberately - the structure that emerges from defaults, framework assumptions, and accumulated fixes. This section draws the line between the decisions worth making deliberately and the ones worth leaving to the owning team, because both failure directions are real: under-deciding leaves load-bearing structure to chance, and over-deciding spends teams' design freedom without buying quality. The statements that follow define what counts as structurally significant, what the outputs of architecture work actually are, and what architecture must explicitly not decide.

- Architecture is **decisions, not diagrams**: which parts exist, what each is responsible for, what they may depend on, which qualities they must deliver, and which choices are deliberately deferred. Diagrams describe the decisions; the decisions are the architecture.
- **Structurally significant** means: expensive to reverse, load-bearing for a driving quality attribute, or shared across teams. Everything else is design freedom left to the owning team (AR-P7).
- Architecture outputs are few and high-leverage: boundaries and ownership; contracts between parts; dependency rules; quality-attribute strategies (caching, replication, isolation, abstraction); key technology selections (which are simultaneously dependencies - Vol 2); and the invariants that fitness functions will guard (Section 7).
- Architecture explicitly does **not** decide the internal implementation within a bounded context, library micro-choices, or anything an owning team can change reversibly within a day.

A worked contrast makes the boundary concrete. Deciding that order fulfillment is its own bounded context with a versioned contract, and that inventory reservations settle transactionally inside it, is architecture: both choices are expensive to reverse and load-bearing for consistency and throughput. Whether fulfillment validates orders with a rule engine or plain conditionals, or which serialization library the service imports, is design freedom - wrong choices there cost days, not quarters. The exclusion bullet above is not modesty; it is where architecture's leverage ends and its interference begins.

# 3. Principles

The principles below are the durable rules the rest of the volume applies. They share one stance: structure exists to deliver named qualities under constraint, so every architectural claim must trace to a quality requirement (AR-P1), a change pattern (AR-P2), or an organizational reality (AR-P6) - never to taste, fashion, or resume value. Read as a set: AR-P1 supplies the evaluation standard the others apply, AR-P4 and AR-P8 keep the cost of structure proportional to what it buys, and AR-P7 keeps the set revisable by classifying decisions by how hard they are to undo.

- **AR-P1 - Quality attributes drive structure.** There is no "good architecture" in the abstract - only fit for stated qualities (availability, latency, security, modifiability, scalability, observability, testability). Name them, rank them, and evaluate every structural decision against them.
- **AR-P2 - Structure follows change.** Elements that change together belong together; boundaries drawn around the axes of change make most future work local (volatility-based decomposition).
- **AR-P3 - Boundaries before technologies.** Correct boundaries keep technology choices swappable; a brilliant framework on a wrong boundary is debt (CH-P6).
- **AR-P4 - Complexity must be earned.** Every component pays ongoing rent in operations, security, and comprehension. Structure is adopted only when a quality requirement demands it (CH-A7 at the structural level).
- **AR-P5 - Architecture is continuous, not a phase.** Running-system feedback, incident findings, and measured qualities revise the structure over time; the architecture that matters is the one that survives contact with production.
- **AR-P6 - Design the organization and the system together.** Communication paths become coupling (Conway's law); team ownership boundaries and system boundaries are one design problem (team-topologies practice as the representative instance).
- **AR-P7 - Classify decisions by reversibility.** Prefer two-way doors made cheaply; give one-way doors (data models, wire protocols, vendor contracts) disproportionate scrutiny, options, and exit sketches (CH-P6, IR-G7).
- **AR-P8 - Design deep where it matters.** For each system, identify the archetypal scenarios - the riskiest, busiest, and most common flows - and design those deeply; let everything else follow established patterns rather than bespoke invention.

# 4. Quality Attributes as Drivers

Quality attributes are the requirements architecture actually serves; boundaries, styles, and governance are machinery for hitting them. The failure mode this section prevents is the adjective requirement - systems described as "fast", "scalable", and "secure" that no one can verify, prioritize, or defend when trade-offs arrive. Adjectives cannot be traded against each other; scenarios can. The subsections supply the vocabulary for stating qualities verifiably (4.1) and for resolving their conflicts honestly (4.2), and the conflicts always arrive: qualities pull against each other by nature, so an architecture that claims no trade-offs has hidden them, not avoided them.

## 4.1 Scenarios, Not Adjectives

"Fast" and "scalable" cannot fail a test; a scenario can. The statements here convert quality wishes into verifiable claims (AR-G1), supply the scenario form that makes the conversion mechanical, and close the loophole through which most architectures rot - the qualities nobody named. Testability, operability, and debuggability carry first-class status because they are enablers: a structure that resists testing or operation silently caps every other quality it claims, so they are evaluated alongside the headline attributes rather than after them.

- **AR-G1** Every system and significant change names its driving quality attributes with measurable targets and a priority order; "fast", "secure", and "scalable" without measures are wishes (SE-P7 at the architecture level).
- Quality requirements are written as scenarios: **source - stimulus - artifact - environment - response - measure**. Example: "peak sale event; 50x normal order rate; checkout service; production; sustains throughput with p99 latency under budget and zero order loss."
- Testability, operability, and debuggability are first-class quality attributes: a structure that cannot be tested or operated cheaply fails its other qualities in practice (Vol 1 Section 4, Vol 4 Section 8).

A ranked pair for one checkout system shows the arbitration the ranking exists for:

| Rank | Scenario |
| --- | --- |
| 1 | Peak sale event; 50x order rate; checkout service; production; p99 latency under budget, zero order loss |
| 2 | Disputed charge, months after the fact; any order; audit trail; production; every accept/reject decision reconstructable with its inputs and rule version |

Writing the full decision trail synchronously inside the checkout path taxes every order to serve a query that happens months later; deferring the trail to the event log protects rank 1's latency and makes rank 2's reconstruction asynchronous. Rank 1 takes the critical path, and **AR-G6** records precisely what rank 2 lost - not its completeness, which the event log preserves, but its synchrony, with the exchange accepted now rather than litigated by the first dispute. The loser keeps its scenario and its measure; what it surrenders is a claim on the critical path. That record is what keeps the next ranking honest.

## 4.2 Trade-Off Analysis

Trade-offs are not an occasional event in architecture - they are the job. Every structural choice raises some qualities and lowers others, and the choice that matters is whether the exchange is made explicitly or discovered later by production. The statements below require the exchange to be recorded per decision and then guard the target list itself: qualities drift out of scope by silence far more often than by decision, and AR-G9 makes silence impossible.

- Qualities conflict: consistency vs availability, security vs latency, modifiability vs performance, resilience vs cost. The job is explicit prioritization, not the pursuit of simultaneous maxima; the Vol 0 precedence ladder (Section 3.1) breaks ties.
- **AR-G6** Every significant architectural decision is recorded as an explicit trade-off: the qualities improved, the qualities traded away, and why the exchange is acceptable now - a trade left unrecorded is made by production instead of by review (decision records: Vol 0, Section 3.5).
- For each significant decision, record the qualities improved, the qualities traded away, and why the trade is acceptable now - the raw material of the decision record (AR-G6).
- **AR-G9 - Guard against silent de-scoping.** A quality dropped from the target list without a recorded decision is how systems rot; targets are revisited when product reality shifts, and changes to targets are recorded (CH-A8).

A representative resolution shows the shape: a checkout flow needs strong consistency on inventory and low latency under peak load. Serving reads from a cache buys latency and costs staleness, so the resolution is not a compromise between adjectives but a decision about which flows tolerate which staleness for how long, recorded with the qualities improved and traded away (AR-G6). Where the Vol 0 precedence ladder applies, safety and correctness outrank operability, cost, and velocity (Vol 0, Section 3.1) - the ladder decides which concern wins a conflict; a quality that loses is recorded as traded, never erased.

# 5. Decomposition and Boundaries

Boundaries are architecture's primary artifact: where one part ends, who owns what, and which dependencies are legal. Drawn well, most future change is local; drawn poorly, every feature pays rent on the mistake in coordination overhead, merge conflicts, and cascading failures. This section gives the mechanical tests for internal boundaries (5.1) and the discipline for boundaries drawn around business meaning (5.2). The anti-patterns closing each subsection (AR-A1 through AR-A3) are the recurring shapes the tests catch - pass-through layers, anemic modules, the integration database - and each forms gradually, which is why the tests are automated (Section 7.3) rather than remembered.

## 5.1 Cohesion and Coupling

- **AR-G2** Dependencies across boundaries follow one declared direction rule per system, enforced by automated checks; cross-boundary dependency cycles are defects, not conveniences (fitness functions, Section 7).
- **AR-G3** Every boundary exposes a versioned, owned contract (API, schema, or event family); consumers depend on contracts, never on internals (CH-P2, SE-P4).
- **AR-G4** No shared mutable state across boundaries - and no shared integration database; integration happens through contracts (AR-G3) or events (Vol 6).
- **AR-G5** Contexts own their data stores by default; sharing a store across contexts is an exception with recorded justification and expiry (Vol 0, Section 3.3).

The first four guardrails are one rule read from four angles: a boundary is real only if what is inside can change without permission from what is outside. Declared dependency direction (AR-G2) keeps influence one-way; versioned contracts (AR-G3) make outsiders depend on promises rather than internals; banning shared mutable state and shared stores (AR-G4, AR-G5) removes the channels through which internals leak anyway. When a change requires editing three contexts to stay consistent, one of these guardrails is violated or one boundary is drawn wrong - the cohesion test below is how to tell which.

- Cohesion test: can the module's responsibility be stated in one sentence without the word "and"? Elements that always change together are one module, however large; elements that change for different reasons are separate, however convenient to merge.

The split in miniature: a fulfillment module whose responsibility statement reads "validates orders and renders packing slips" - the "and" is the diagnosis. Validation changes when business rules change; packing slips change when warehouse hardware or carrier label formats change; the two have never changed together. Split along that seam of change and the units are honest: an order-validation module owning the rules, a fulfillment-documents module owning the render, each stated in one sentence without the "and". Split along any other line - by layer, by team convenience - and both halves still carry both reasons to change: a module with two responsibilities has become two modules with the same two.

- Prefer **information hiding**: hide what varies behind stable interfaces so algorithms and representations change inside without rippling outward.
- Minimize **temporal, format, and deployment coupling** as deliberately as data coupling: synchronous call chains couple availability (EV-A4); shared file formats couple release trains.
- **AR-G10** Every module, service, or component earns its existence by serving a named quality requirement; structure that serves none is removed (CH-A7 remedy).

The anti-patterns below are the two shapes the tests above fail into: AR-A1 is coupling expressed as ceremony - behavior passed through unchanged, so every layer must be touched - and AR-A2 is cohesion expressed as anemia - data here, behavior in shared managers, so every change is cross-cutting. Both feel productive while being built: layers get filled, services get shared. Both are caught cheaply by the cohesion test, and expensive only after they have spread.

- **AR-A1 - Layer-echoing.** Objects passed unchanged through layer after layer, each hop a mechanical copy. Cut pass-throughs; translate only where meaning changes.
- **AR-A2 - Anemic boundaries.** Modules that hold data while all behavior lives in shared "manager" services, making every change cross-cutting. Place behavior where the data and rules co-locate.

## 5.2 Domain Boundaries

Technical boundaries keep code manageable; domain boundaries keep the model truthful. This subsection uses domain-driven design as the representative discipline for drawing boundaries around business capabilities, each owning its vocabulary, its data, and its rules. The stakes are semantic as much as structural: when two contexts share vocabulary implicitly, "order" silently means two different things, and every integration built on the ambiguity is a latent defect. The statements below make translations explicit, protect the domain from external models (AR-G11), and scope transactional consistency to aggregates so consistency choices are made per flow rather than inherited by accident.

- Model boundaries around business capabilities and their language (domain-driven design as the representative discipline): a bounded context owns its vocabulary, its data, and its rules; translations between contexts are explicit mappings (context maps), never silent field copies.
- **AR-G11** External and legacy systems are wrapped in anti-corruption layers: external models must not leak into the domain; the translation lives in one owned place at the boundary.
- **Aggregates** define transactional consistency units: one aggregate = one transaction = one owner (DA-G12, DA-G13); cross-aggregate invariants are either eventual with designed reconciliation (Vol 6 sagas) or explicit synchronous contracts - chosen per flow, not by accident.

Aggregate design is where correctness gets decided structurally. One aggregate per transaction keeps invariants enforceable locally; cross-aggregate rules then become either eventual with designed reconciliation - which costs reasoning about intermediate states - or explicit synchronous contracts - which cost availability (EV-A4). Neither is free, so the choice is made per flow against AR-G1's scenarios. The integration database (AR-A3 below) is what happens when the choice is made by nobody and the schema becomes the contract instead.

- **AR-A3 - The integration database.** Multiple contexts reading one production store directly, coupling every consumer to the schema (EV-A1's failure mode at the architecture level). Remedy: AR-G4/AR-G5 ownership plus contracts; migrate access paths before touching the schema.

# 6. Architectural Styles as Trade-Off Vocabularies

An architectural style is a pre-priced bundle: a package of structural decisions that experience shows go together, priced in operational complexity, consistency semantics, and organizational demand. Treating styles as a vocabulary - a way to name what a design buys and what it costs - keeps selection honest; treating them as brands to belong to is how estates accumulate five technologies solving the same problem differently. This section inventories the common styles with explicit price tags, then concentrates selection discipline in AR-G12 and the anti-patterns.

Styles are pre-packaged trade-off answers; know what each buys and what it costs before selecting, and record the selection with its quality justification (AR-G6).

- **Layered / n-tier.** Buys familiarity and separation of concerns; costs layer-echoing (AR-A1) and logic leaking to the "convenient" layer. Fits small, stable domains; guard with dependency rules (AR-G2).
- **Modular monolith.** One deployable with enforced internal boundaries. Buys atomic deployments, simple operations, cheap refactoring; costs the discipline to keep boundaries real. **Default choice for most systems** (AR-G12).
- **Hexagonal / ports-and-adapters (clean architecture).** Domain at the center, dependencies pointing inward. Buys testability and technology swappability; costs translation layers that can become ceremony. Reach for it when domain rules must outlive technologies or testing through infrastructure is painful.
- **Microservices / service-oriented.** Buys independent deployability, team autonomy, and per-service scaling; costs distributed-systems complexity, operational-maturity demands (Vol 4, Vol 6), and data-consistency work (Section 5.2). Justified by organizational scale and proven boundaries, not fashion.

The first four styles answer the deployment-and-ownership question: how many deployables exist, who owns each, and which way dependencies point. The remaining four reshape how work moves and how state is handled - asynchronous communication, separate read and write models, execution without owned servers, staged transforms - and the two groups compose rather than compete: a modular monolith can host event-driven flows internally, and microservices typically lean event-driven because independent deployables need asynchronous contracts to stay decoupled. Mixing vocabularies is normal; the discipline is pricing each layer of the choice separately instead of accepting a bundle because it arrives pre-assembled.

- **Event-driven.** Buys decoupling, auditability, and responsiveness; costs eventual consistency everywhere and strict contract discipline (Vol 6).
- **CQRS / event sourcing.** Buys read/write scaling, temporal queries, and audit; costs schema-evolution complexity, replay infrastructure, and cognitive load. Adopt when temporal or audit requirements are real, never as a default.
- **Serverless / function-per-event.** Buys zero-capacity operations and event-shaped scaling; costs cold starts, statelessness constraints, and distributed-monolith risk when functions are split too finely (Vol 4).
- **Pipelines / flow-based.** Buys transparent, resumable processing for transform-heavy workloads; costs orchestration overhead (Vol 6, Section 6).

Selection discipline concentrates in the statements that follow: AR-G12 sets the price of admission for extracting a service, and the anti-patterns name the recurring selection failures - extracting before the criteria hold (AR-A4), letting a framework's assumptions become the domain model (AR-A5), applying one favored technology to every problem (AR-A6). The common shape is a style chosen for reasons other than the qualities it serves, which is why every remedy routes back through AR-P1 and evidence. And whatever the selection, boundaries stay real only when enforced - the fitness functions of Section 7.3 turn the chosen style's dependency rules into CI checks rather than conventions.

- **AR-G12** Extraction to a separate service requires: a stable, versioned contract already exercised by consumers; an owning team; operational readiness (SLOs, dashboards, on-call - Vol 4, IR-G25); and a recorded quality reason. Otherwise, stay modular within the monolith.
- **AR-A4 - Premature microservices.** Extraction before boundaries are proven and operations are ready, converting modular complexity into distributed complexity (the distributed monolith, EV-A4). Remedy: AR-G12 criteria; start modular-monolith, extract on evidence.
- **AR-A5 - Architecture-by-framework.** The framework's assumptions become the domain model, so migrations become rewrites. Frameworks serve the architecture; adapters at the edges (AR-G11) keep the domain sovereign.
- **AR-A6 - Golden hammer.** One pet technology applied to every problem. Selection follows qualities per problem (AR-P1), with Vol 2 evaluation for each adoption.

A selection in miniature shows the vocabulary at work: a mid-size ordering system with four teams ships as a modular monolith - the AR-G12 default - with hexagonal separation where pricing rules must outlive framework churn. When a fulfillment component's change rate and team count start arguing for extraction, AR-G12's criteria decide; until they all hold, the component stays internal and the pressure expresses itself as cleaner internal boundaries instead of a second deployable. The failure the criteria prevent is AR-A4: extraction as status, producing a distributed system with all of microservices' costs and none of its autonomy.

The vocabulary scales up one level, to the estate: the same pricing discipline applies to decisions made above any single system.

- **AR-G19** Estate- and portfolio-level decisions - build versus buy, capability duplicated across systems, concentration risk in shared platforms or providers - are architecture decisions with the same record-and-review discipline (Section 7): each names its qualities, its price, and its owner (AR-G6), and concentration is recorded and reviewed as the reversibility bet it is (CH-P6) - a platform half the estate depends on is a dependency in CH-G5's sense, whether or not it is packaged as one.

# 7. Governance: Decisions, Reviews, Fitness Functions

Architecture that lives only in decision meetings decays the day the meeting ends; governance is how structure stays true between them. The instruments divide the work by timescale: decision records answer "why is it this way" for years (7.1), reviews arbitrate the individual change (7.2), fitness functions check every commit against declared invariants (7.3), and documentation keeps the human and agent picture congruent with the running system (7.4). They are load-bearing together - a record without fitness functions is intention, fitness functions without records are unexplained gates, and both without documentation leave newcomers and agents to reverse-engineer the design from source.

## 7.1 Decision Records

Decision records are architecture's memory. Code shows what the system is; only a record shows what it could have been and why it is not - the information every future maintainer and every future agent needs before proposing change. The statements below define what significance requires a record and what the record must contain; Vol 0, Section 3.5 owns the general practice, and AR-G13 adds the revisit triggers that turn records into re-decision points instead of tombstones.

- **AR-G13** Architecturally significant decisions produce decision records (Vol 0, Section 3.5): context and forces, options with trade-offs, the decision, consequences, and explicit revisit triggers. Records are immutable history; a superseding record references its predecessor.
- Significance test: the decision is expensive to reverse, shapes a driving quality, crosses team boundaries, or constrains many future choices. When unsure, write the record - the writing is cheap relative to the ambiguity it removes.

## 7.2 Architecture Review

Review is where the declared structure meets the individual change: does this design fit the boundaries, honor the quality targets, and leave recorded trade-offs intact? Because review consumes senior time, it is risk-proportionate by design (Vol 0, Section 3.2) - the statements below spend that time on quality evidence rather than on pattern-name compliance or diagram aesthetics.

- **AR-G14** Architecture reviews are risk-proportionate (Vol 0, Section 3.2) and evaluate designs against named qualities and scenarios (AR-G1) - never against pattern-name compliance or diagram aesthetics.
- Review output is decisions and recorded trade-offs, not generic concerns; an unresolved review blocks only the work it guards.

Worked contrast, two changes the same morning: one adds a retry decorator to an internal admin tool's export button - no sensitive surface, fully reversible - and its review is a skim: walkthrough read, checks green, merged, senior attention unspent. The other moves money-movement logic behind a new public endpoint and reorders how balances are computed - expensive to reverse, load-bearing for correctness - and its review is deep: scenario evidence against **AR-G1**, trade-offs against **AR-G6**, boundary contracts against **AR-G3**, a specialist lens on the computation, and the migration and rollback path walked. The depth is declared before review starts, from the change's risk, not negotiated from who is available. A representative depth ladder:

| Risk | Depth | Reviewer |
| --- | --- | --- |
| Low: internal surface, reversible, no sensitive data or contract | Skim: walkthrough, green checks | Owning team's reviewer |
| Medium: crosses a declared boundary or changes a contract | Design evaluated against named scenarios (AR-G1) and recorded trade-offs (AR-G6) | Owning team plus architecture review |
| High: money movement, authentication, public contracts, infrastructure; hard to reverse | Deep: scenario evidence, trade-off record, migration and rollback path, specialist lenses | Senior architect plus the relevant specialists |

Where architecture review ends and delivery review begins is routing, not re-litigation: Vol 9's **OP-G26** fixes the risk class at PR-open from a versioned rubric and drives reviewer scope, seniority, and specialist lenses from it, and **OP-G28** triages attention so low-risk changes clear on their tier's normal path while uncertain or sensitive ones escalate with findings attached. The structural verdicts made here travel with the change; the delivery pipeline re-derives none of them.

## 7.3 Fitness Functions and Continuous Verification

A fitness function is a small automated check that fails the build when an architectural invariant breaks: a dependency-direction rule run over the module graph, a contract test asserted at a boundary, a module-coupling threshold, a performance budget asserted on a benchmark run. Named tools and frameworks come and go; the durable pattern is that every invariant someone cares about acquires a red-build consequence, so drift is caught by CI within minutes instead of by an audit within quarters. The statements below enumerate the invariant families and add the trend layer: individual builds catch violations, tracked structural metrics reveal the slow decay no single check encodes.

- **AR-G7** Architectural invariants are enforced by automated fitness functions in CI: dependency-direction and cycle checks, boundary contract tests, module-coupling thresholds, performance budgets (SE-G23, SE-G24), security policy gates (SC-G4), IaC policy checks (IR-G1, IR-G5), and evaluation suites for AI-bearing components (AI-G32).
- Fitness functions make architecture testable and drift visible: they convert "the design says so" into a red build (CH-A5 remedy at the structural level).
- Maintain a small set of structural metrics that matter for the system (coupling ratios, contract-test coverage, cost per transaction, change-rate concentration) with trend visibility; metrics without thresholds are decoration.

## 7.4 Documentation and Communication

Documentation here has one job: keeping the human and agent picture of the system congruent with the running system. Everything else - generation from source of truth, audience tailoring, front-door documents - follows from that congruence requirement, because a structurally sound system with an inaccurate map still produces wrong decisions at every review, on-call shift, and agent plan built on the map.

- **AR-G8** Structural documentation is generated from source of truth where possible (diagrams-as-code; the C4 view hierarchy of context, containers, components, and code as the representative model) and kept true by automation; a diagram nobody can regenerate is a rumor (CH-A5).
- Every service carries a front-door document: purpose, owned boundaries, contracts consumed and provided, quality targets, and ownership/runbook links (IR-G25) - the entry point for humans and agents alike.
- Document for audiences: a one-page context view for leadership; boundary and contract views for engineers; dependency and failure-domain views for operators (Vol 4).
- **AR-A7 - PowerPoint architecture.** Diagrams that diverged from reality long ago. Remedy: AR-G8 generation plus drift review in retrospectives.

# 8. Evolution and Migration

Structure that cannot change safely will not change - it calcifies around whatever was built first, and every later quality target gets negotiated against the freeze. This section is the safety apparatus for structural change: how to migrate incrementally (AR-G15), what evidence justifies re-architecture at all (AR-G16), how to keep exits open (the reversibility inventory), and how to retire structure without breaking consumers. The failure prevented throughout is CH-A2's big-bang rewrite, whose defining property is that it is all-or-nothing; every rule here converts all-or-nothing into slice-by-slice with verification at each step.

- Structure changes continuously (AR-P5); this section defines how to change it without big-bang risk.
- **AR-G15** Structural migration follows the strangler-fig pattern (SE-P8, CH-A2): route a slice of traffic, verify new and old in parallel, expand slice by slice, retire the old - with anti-corruption layers (AR-G11) bridging old and new during the transition.
- **AR-G16** Re-architecture is triggered by evidence, not taste: defect clusters at a boundary, change-rate concentration (hot modules absorbing most edits), missed quality targets, onboarding friction, or cost anomalies. Triggers and their evidence are recorded like any decision.

A strangler-fig migration in outline: traffic for one slice - say, refund processing - is routed to the new implementation while the old one keeps serving everything else; both paths run in parallel with output comparison until confidence is earned; the slice widens; the old path is retired. Two properties make this safe where a rewrite is not: reversibility at every step, because routing can shift back, and continuous comparison between old and new behavior, which turns semantic drift into evidence instead of a post-launch surprise. AR-G16 is the admission control on the other side: migration effort is expensive and disruptive, so triggers must be measured rather than felt, and the recorded evidence protects the investment when priorities shift mid-migration.

- Maintain a **reversibility inventory**: which structural choices are two-way doors today, which one-way doors could be made two-way with investment, and which exits are already closed (feeds AR-P7 and IR-G7).

The inventory connects this section back to AR-P7: it is the living list of which structural doors remain open. Maintaining it is cheap while exits exist and expensive once they close, so it is updated whenever structure changes rather than reconstructed when an exit is suddenly needed - the moment an exit is first needed is the worst time to discover it is gone.

- Deprecation of structural elements follows API-deprecation discipline (SE-G16): windows, consumer tracking, and removal only at zero documented usage.

# 9. Data and Integration Architecture

Data outlives code: schemas, ownership arrangements, and integration habits persist through rewrites, which is why data architecture is its own section rather than a footnote to boundaries. This section applies the boundary discipline of Section 5 to data - one writer per datum, contracts for readers, events for propagation - and extends it to the two places architecture is most often eroded in practice: analytics reading production stores (AR-A8) and schema evolution across system boundaries. The integration-style statement adds a per-flow coupling budget, because the default integration choice - a synchronous call to whatever store is nearest - is how the integration database returns.

- Data ownership follows context ownership (AR-G5): one writer per datum, contracts for readers, events for propagation (Vol 6); analytics and reporting are separate read-side contexts (CQRS read models - Vol 5, Section 6), never consumers of production internals.
- Integration style follows a per-flow coupling budget: synchronous contracts for logic-dependent answers; events for facts and propagation; batch and file transfer only where latency genuinely permits (Vol 6, Section 2.3).
- Schema evolution is governed at the architecture level: contracts carry compatibility policy (EV-G12), and breaking changes across system boundaries require versioning and migration windows (SE-G16, DA-G19).
- **AR-A8 - The reporting backdoor.** Analytics jobs reading production stores and replicating internal schema assumptions (the integration database's quiet return). Remedy: owned read models and contracts (AR-G4, AR-G5).

The coupling budget in practice: an order-confirmation call needs its answer before proceeding - synchronous contract; an order-placed fact feeds six downstream consumers that must not couple the order service to their uptime - event; a nightly warehouse export tolerates hours of latency - batch. Classifying flows this way makes availability coupling explicit (EV-A4) and gives every integration a recorded reason for its latency and consistency semantics, so the budget stays auditable rather than folk wisdom.

# 10. AI-Native Architecture Bridge

AI components change some architectural assumptions; the structural disciplines do not change.

The bridge is the point: model-backed components are new material for the old disciplines, not an exemption from them. A model is a dependency with unusual properties - probabilistic outputs, version drift, behavior that shifts with prompts and context - and the statements below map each unusual property onto an existing instrument: AR-G17 treats model-backed components as bounded contexts whose contracts declare probabilistic behavior; agent topologies are declared and reviewed like any dependency graph; context pipelines are governed as data architecture. Where a rule seems to bend, the bend is declared in the contract - never absorbed silently into the domain.

- **AR-G17** Model-backed components are bounded contexts: their contracts declare probabilistic behavior, confidence semantics, and failure modes; anti-corruption layers (AR-G11) keep model vocabularies out of the domain model (AI-P1, AI-G3 implemented structurally).
- **AR-G18** Components backed by a model declare their degradation path and pin their model snapshots: behavior when the model is unavailable, degraded, or upgraded is a designed outcome (fail-closed, queue-and-retry, or a deterministic fallback), and the snapshots are pinned and re-verified under the dependency discipline of Vol 2 (DS-G26-28) - CH-P9's graceful recovery applied to the probabilistic component.
- Agent topologies are architecture (AI-G20): invocation graphs, accountability points, and capability boundaries are declared and reviewed like any service dependency graph.
- Context pipelines (retrieval, memory, tool results) are data architecture: sources, freshness, classification, and lineage follow the same governance as any other data flow (DA-G23, AI-G11).

The failure trajectory this bridge prevents is familiar in shape: model vocabularies leaking into domain types until every domain object carries a confidence field nobody uses; agent invocation chains nobody can reconstruct after an incident; retrieval pipelines rebuilt ad hoc per feature until lineage is unknowable. Each is an ordinary boundary failure (Sections 5.1-5.2) in new materials, and each is prevented by the same ownership and contract rules - which is why this section is short.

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
