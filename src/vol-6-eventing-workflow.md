# 1. Scope

This volume governs event-driven architecture, log-based streaming (with Kafka as the representative instance), message delivery semantics, distributed consistency patterns (sagas, outbox), and durable workflow management. The concepts generalize to any broker, stream platform, or workflow engine; where a named technology appears, the underlying pattern is stated first.

- Events are facts about something that happened; commands are requests for something to happen. Confusing them couples producers to consumers' expectations and erodes the autonomy that eventing buys.
- Pairs with **Vol 1** (idempotency, timeouts, backpressure in code), **Vol 5** (event-carried state and derived data), **Vol 3** (event integrity and abuse), **Vol 7** (eventing as context supply for AI systems).

# 2. Event-Driven Architecture

## 2.1 Principles

- **EV-P1 - Announce facts; do not issue orders.** Producers publish what happened, in the producer's vocabulary; consumers decide what it means for them. This inversion is what decouples systems.
- **EV-P2 - Events are contracts.** Schemas are versioned, documented, and validated; a change that breaks a consumer is a contract violation, not an inconvenience (CH-P2 at the event boundary).
- **EV-P3 - Events describe, they do not command - with one deliberate exception:** a dedicated command channel is acceptable when a specific, typed request/response flow is genuinely required; model it as commands with their own contracts, not as fake facts.

## 2.2 Event Design

- **EV-G1** Events are named as past-tense facts ("order-confirmed", "payment-failed") and carry: identity, occurrence time, version, source, and correlation identifiers - the minimum self-description for autonomous consumers.
- **EV-G2** Event payloads are schemas (schema registry or equivalent); producers may add optional fields backward-compatibly; removing or redefining fields requires a version and a migration window (Vol 1, SE-G16 at the event boundary).
- **EV-G3** Events are small and factual; they reference large data rather than embedding it (claim-check pattern), except where atomic snapshot semantics are the explicit design goal (event-carried state transfer, documented per flow).
- **EV-G4** Every event is attributable to a source of truth; an event that cannot be traced to a state change is noise.
- Distinguish granularity deliberately: fine-grained events maximize consumer flexibility; coarse-grained events reduce network and schema churn. Record the choice per event family; it is hard to reverse after consumers depend on it (CH-P6).
- **EV-A1 - The god event.** One mega-event consumed by everyone for different purposes, evolving into an integration database. Remedy: split by bounded context; let each context own its facts.

## 2.3 Topology and Boundaries

- **EV-G5** Event ownership follows bounded contexts: a context owns its topics/events; other contexts consume through declared contracts. Cross-context direct database access is prohibited - the contract, not the schema, is the interface (SC-P4 for data).
- Prefer the **publish-subscribe** relationship for facts; use **request-response** only where a synchronous answer is genuinely part of the calling context's logic; converting every synchronous call to events (or vice versa) without a stated reason is architecture by fashion.
- Event flows are documented as topology (who publishes, who consumes, in what order of dependence); orphaned consumers and producers are decommissioned like dead code (Vol 1, SE-G2 analog).

# 3. Log-Based Streaming (Kafka as Representative)

A log-based stream is an **append-only, ordered, durable, replayable record of events**, partitioned for scale; consumer position is tracked by the consumer, enabling replay and independent pacing. Kafka is the representative instance; the properties below are the durable requirements.

## 3.1 Principles

- **EV-P4 - The log is the system of record for movement, not necessarily for truth.** The log makes events durable and replayable; the authoritative state still lives in the services and stores that consume it (Vol 5).
- **EV-P5 - Partitioning is the unit of parallelism and of ordering.** Order exists within a partition/key; global order is not a property of the system. Design keys for the ordering you actually need.

## 3.2 Guardrails

- **EV-G6** Keys are chosen for the required ordering and for skew: business keys that need ordered processing share a partition; keys checked for hot-partition skew (DA-G15 analog at the stream level).
- **EV-G7** Retention is a designed property: how long events remain replayable, and what consumer-rebuild (compacted topics, snapshot + replay) relies on that retention; retention changes are treated as contract changes for replay consumers.
- **EV-G8** Consumer groups are the scaling unit: consumers scale to partition count, not beyond; rebalances are engineered for (static membership where available, cooperative rebalancing, bounded session timeouts) because uncontrolled rebalancing is the classic streaming outage.
- **EV-G9** Processing is idempotent (SE-G11): consumers tolerate re-delivery after rebalance/restart, using idempotency keys, upserts, or deduplication stores; exactly-once is achieved by transactional processing against the destination, not by hoping the broker sends once.
- **EV-G10** Offsets are committed only after successful processing of a unit of work; commit-per-message or commit-per-batch is a deliberate latency/durability choice, documented.
- **EV-G11** Poison messages go to a dead-letter mechanism with context after bounded retries; they never block a partition indefinitely - and DLQ depth is monitored (a growing DLQ is an incident, not a trash can).
- **EV-G12** Schema compatibility is enforced at the registry: incompatible producer changes are rejected before deployment, not discovered by broken consumers.
- Schema evolution within a topic family: additive forward/backward compatibility as the default policy; breaking changes require a new topic/version and a co-existence window (EV-G2 operationalized).
- **EV-A2 - The endless replay.** Consumers rebuilt by replaying years of history with no snapshot strategy, taking days. Remedy: compacted state topics or snapshot-plus-tail rebuilds.
- **EV-A3 - The partition lottery.** Random or default keys producing hotspots and ordering surprises. Remedy: EV-G6 key design from real ordering and volume requirements.

## 3.3 Topic Modeling

- **EV-G23** One topic carries one event family - a bounded context's facts of one kind (AR-G5 ownership); per-consumer topics are prohibited because a producer does not know its consumers (EV-P1); consumers differentiate through groups and filtering, not through producer-side fragmentation.
- **EV-G24** Partition counts are planned from arithmetic, not habit: target throughput divided by realistic per-partition consumer throughput, plus growth headroom and consumer-parallelism bounds; partitions are cheap to add and painful to reduce (keyed ordering breaks), so the math is recorded in the topic's registry entry (CH-P7; "we always start with N" without math is folklore).
- **EV-G25** Retention mechanics match semantics: compacted topics (latest-value-per-key) for state/changelog streams whose consumers rebuild state from the log; delete-retention topics for event history requiring full replay. Compacting an event-history topic silently destroys the replay property (EV-G7) and is prohibited without a recorded decision.
- **EV-A7 - The point-to-point sprawl.** N producers x M consumers stitched by per-pair topics - an NxM integration matrix with no owner per seam. Remedy: EV-G23 family topics with consumer-side differentiation; registry audit for orphaned seams.

## 3.4 Topic Naming Conventions

- **EV-G26** Topic names are a governed namespace following one documented pattern. Representative form: `<domain>.<context>.<entity>.<event-family>.<version>` (for example `billing.invoicing.invoice.emitted.v1`); lowercase with dot- or hyphen separators (never mixed with underscores); environment isolation comes from prefix or separate clusters - never from drifted suffixes (`-prd` vs `-prod` divergence is the classic defect).
- **EV-G27** Every topic is registered with its binding: schema family and compatibility policy (EV-G12), owning context (EV-G5), retention/compaction settings (EV-G7, EV-G25), and partition rationale (EV-G24); an unregistered topic is a defect found by inventory reconciliation, not an exception.
- **EV-G28** Internal topics (retry, dead-letter, repartition) follow documented suffix patterns (`-retry`, `-dlq`, `-repartition` as representative), stay owned and monitored (EV-G11), and are excluded from public contract surfaces; version suffixes follow the compatibility policy - additive changes keep the version, breaking changes open a new version with a co-existence window (EV-G2 at topic level).
- **EV-A8 - The topic graveyard.** Orphaned topics with unknown consumers retained forever, costing cluster resources and confusion. Remedy: EV-G27 registry plus periodic usage review and decommissioning (SE-G2 discipline at topic level).

# 4. Delivery Semantics and Reliability

## 4.1 The Delivery Continuum

- **EV-P6 - Choose delivery semantics per flow, explicitly.** At-least-once (with idempotent processing) is the workhorse; at-most-once suits loss-tolerant telemetry; effectively-exactly-once requires transactional sinks. "The platform will handle it" is not a semantic.
- **EV-G13** Every producing and consuming path states its delivery guarantee, its duplicate-handling strategy, and its loss tolerance; unstated defaults are prohibited in design reviews.
- Retries use backoff with jitter and bounded attempts before DLQ (IR-G27, SE-G13 at the messaging layer); retry storms are designed against - cap retries and add circuit breaking for failing consumers.
- **EV-G14** Transactions spanning database writes and event publication use the **transactional outbox** pattern: write state and event in the same database transaction; a relay publishes from the outbox. Dual-write without outbox silently loses events under partial failure and is prohibited for flows where loss matters (DA-G13, EV-G9 combined).
- Ordering guarantees promised to consumers are honored end to end: if a consumer needs per-entity order, the pipeline (keys, processing, destination writes) preserves it; per-entity order with concurrent processing is a contradiction to be resolved in design, not at 3 a.m.
- Backpressure: consumers bound their in-flight work; brokers/queues buffer, consumers signal saturation; unbounded prefetch is the memory-exhaustion classic (CH-G7 bounds everywhere).

## 4.2 Distributed Consistency Patterns

- **EV-G15** Multi-service business transactions use **sagas**: a sequence of local transactions with compensating actions for rollback. Every step of a saga has a defined compensation (or an accepted, documented "no compensation" risk); compensations are themselves idempotent and retryable.
- Orchestration (a coordinator drives steps) vs. choreography (each service reacts to events): orchestrate when the flow is complex, centralized visibility matters, or steps exceed a handful; choreograph for simple, stable, loosely-coupled reactions. Record the choice per flow.
- **EV-G16** Sagas assume interim inconsistency and make it *bounded and visible*: state machines are explicit, stuck sagas alert (timeout-based progress checks), and every saga instance is inspectable (current step, history) - invisible sagas are unownable.
- The outbox relay, saga coordinators, and any polling loop carry bounded rates and jitter to protect downstream systems (CH-G7).
- **EV-A4 - The distributed monolith.** Services that must all be up in a specific order for the business flow to work, coupled by synchronous chains. Remedy: identify the real consistency requirement; decouple everything else with events (EV-P1).

# 5. Event Processing Quality

- **EV-G17** Event processors are observable: consumer lag per group/partition is a first-class metric with alerting; processing latency and error rates are charted beside lag (IR-G28 applied to streams).
- Processors handle rebalance and shutdown gracefully: commit on clean stop, resume from committed offsets, complete in-flight units within grace periods (Vol 1, factor 9 at the consumer).
- Exactly-once-style pipelines validate end-to-end: duplicate rates, loss rates, and reconciliation counts between source and destination are measured continuously (SC-C2 spirit - claims carry evidence).
- Event data is subject to data governance: sensitive fields are minimized or encrypted at the event level; retention follows classification (SC-G17, CH-G9 - an event log is a long-lived data copy).

# 6. Workflow Management

Workflows encode multi-step processes - human or machine, synchronous or spanning days - as explicit, durable, inspectable state machines.

## 6.1 Principles

- **EV-P7 - Long-running logic must survive crashes, restarts, and deploys.** Any multi-step process that holds its state in a running process's memory is one deploy away from losing its work. Durable workflow engines (or equivalent persisted state machines) exist for this reason.
- **EV-P8 - The workflow definition is code and versioned; the workflow instance is data and inspectable.** Definitions evolve; in-flight instances state which definition version they follow and how they migrate.

## 6.2 Guardrails

- **EV-G18** Multi-step business processes are implemented as explicit workflows (engine, state machine, or saga) rather than as implicit chains of callbacks, timers, and tribal sequence knowledge (CH-A4 remedy).
- **EV-G19** Every workflow step is idempotent and resumable; step inputs/outputs are recorded so a crashed step can be retried safely and its effects audited.
- **EV-G20** Workflows define timeouts per step and overall; timeout policies (retry, escalate, compensate, fail) are explicit; nothing waits forever silently (CH-G7; SE-G13 at the workflow level).
- Human-in-the-loop steps are modeled as first-class states with assignment, escalation, and deadline semantics - not as "someone will eventually look at the queue."
- Versioning: in-flight instances either complete on their original definition or migrate deliberately (documented per engine capability); ad-hoc mutation of running instances is prohibited.
- Workflow observability: current-step distribution, completion rates, failure histograms, and age-of-oldest-instance are the vital signs; alert on stuck or aging instances (EV-G16 extended).
- **EV-A5 - The zombie workflow.** Instances from a retired definition version, stuck forever, consuming attention and storage. Remedy: retirement policy per definition version with migration or archival.
- **EV-A6 - Cron as workflow.** Business processes glued from crontabs with no state, no retry, and no visibility. Remedy: EV-G18 durable workflows with the same reliability contract as services.

# 7. Agent Adherence Checklist

- [ ] EV-C1 New events are past-tense facts with schema, version, source, and correlation identifiers (EV-G1, EV-G2).
- [ ] EV-C2 Event ownership respects bounded contexts; no cross-context database reading (EV-G5).
- [ ] EV-C3 Topic keys designed for required ordering with skew analysis (EV-G6).
- [ ] EV-C4 Consumers are idempotent; duplicate handling stated; offsets committed after processing (EV-G9, EV-G10).
- [ ] EV-C5 Retention and replay strategy documented for topics we rebuild from (EV-G7).
- [ ] EV-C6 DLQ with bounded retries exists for new consumers; DLQ monitoring wired (EV-G11).
- [ ] EV-C7 State-change + event-publish flows use the transactional outbox, not dual writes (EV-G14).
- [ ] EV-C8 Delivery semantics, retry policy, and backpressure bounds stated per flow (EV-G13, IR-G27).
- [ ] EV-C9 Sagas have compensation for every step and alert on stuck instances (EV-G15, EV-G16).
- [ ] EV-C10 Long-running processes implemented as durable workflows with step timeouts and versioning (EV-G18, EV-G19, EV-G20).
- [ ] EV-C11 Consumer lag, error rates, and duplicate/loss reconciliation metrics exist for new pipelines (EV-G17, Section 5).
- [ ] EV-C12 Sensitive data in events minimized/classified; retention aligned to class (Section 5, SC-G17).

# 8. Extensibility and Cross-References

- New transport paradigms (serverless queues, edge streaming, P2P messaging, agent message buses) extend Sections 3-5 additively: append-only durability, key-based ordering, idempotent consumption, and explicit delivery semantics are the constants.
- **Cross-references:** idempotency and timeouts in code - Vol 1; event stores as data systems - Vol 5; event integrity and abuse - Vol 3; infrastructure for brokers - Vol 4; event streams as AI context and agent coordination - Vol 7; event-driven structure and bounded-context ownership - Vol 8; delivery machinery - Vol 9; consumer-deployment gates - Vol 10; realtime UI data flows - Vol 11.
