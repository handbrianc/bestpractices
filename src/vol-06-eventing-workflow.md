# 1. Scope

This volume governs event-driven architecture, log-based streaming (with Kafka as the representative instance), message delivery semantics, distributed consistency patterns (sagas, outbox), and durable workflow management. The concepts generalize to any broker, stream platform, or workflow engine; where a named technology appears, the underlying pattern is stated first.

- Events are facts about something that happened; commands are requests for something to happen. Confusing them couples producers to consumers' expectations and erodes the autonomy that eventing buys.
- Pairs with **Vol 1** (idempotency, timeouts, backpressure in code), **Vol 5** (event-carried state and derived data), **Vol 3** (event integrity and abuse), **Vol 7** (eventing as context supply for AI systems).

# 2. Event-Driven Architecture

## 2.1 Principles

Event-driven architecture buys decoupling by keeping producers ignorant of consumers, and it keeps that property only while events stay factual, contractual, and honest about the rare command case. **EV-P1** states the inversion, **EV-P2** gives events the contract discipline of APIs (CH-P2 at the event boundary), and **EV-P3** fences the one case where commands are legitimate. The trajectory prevented is the integration database: systems coupled through each other's internals because "events" quietly became orders.

- **EV-P1 - Announce facts; do not issue orders.** Producers publish what happened, in the producer's vocabulary; consumers decide what it means for them. This inversion is what decouples systems.
- **EV-P2 - Events are contracts.** Schemas are versioned, documented, and validated; a change that breaks a consumer is a contract violation, not an inconvenience (CH-P2 at the event boundary).
- **EV-P3 - Events describe, they do not command - with one deliberate exception:** a dedicated command channel is acceptable when a specific, typed request/response flow is genuinely required; model it as commands with their own contracts, not as fake facts.

## 2.2 Event Design

An event's design decides what every future consumer can do with it, and consumers arrive years later with needs the producer never imagined. The guardrails set the minimum self-description (**EV-G1**), the schema discipline (**EV-G2**), payload economy (**EV-G3**), and traceability (**EV-G4**); the granularity provision and **EV-A1** govern the event family's shape as it evolves.

- **EV-G1** Events are named as past-tense facts ("order-confirmed", "payment-failed") and carry: identity, occurrence time, version, source, and correlation identifiers - the minimum self-description for autonomous consumers.

A minimally well-formed fact:

```json
{
  "event": "order-confirmed",
  "version": 2,
  "occurred_at": "2026-03-14T09:31:22Z",
  "source": "billing.invoicing",
  "correlation_id": "chk-88123",
  "order_id": "ord-40912"
}
```

The fields let a consumer route, deduplicate, correlate, and audit without ever calling the producer - the property that makes autonomous consumption possible, human or agentic (Vol 7).

- **EV-G2** Event payloads are schemas (schema registry or equivalent); producers may add optional fields backward-compatibly; removing or redefining fields requires a version and a migration window (Vol 1, SE-G16 at the event boundary).
- **EV-G3** Events are small and factual; they reference large data rather than embedding it (claim-check pattern), except where atomic snapshot semantics are the explicit design goal (event-carried state transfer, documented per flow).

Payload economy compounds across the topology: a large event stresses retention, slows deserialization for every consumer - including the ones that ignore the bulk - and tempts consumers to depend on fields they do not need. The claim-check reference keeps facts small while the bulk stays retrievable; the documented exception exists for flows where the consumer must see an atomic snapshot even if the producer's state moves on mid-flight.

- **EV-G4** Every event is attributable to a source of truth; an event that cannot be traced to a state change is noise.
- Distinguish granularity deliberately: fine-grained events maximize consumer flexibility; coarse-grained events reduce network and schema churn. Record the choice per event family; it is hard to reverse after consumers depend on it (CH-P6).

The asymmetry deserves emphasis: consumers can aggregate fine-grained facts into coarse ones, but cannot decompose a coarse fact into the fine-grained ones they later need - so the direction to err, where throughput permits, is fine-grained. The god event (**EV-A1**) is the terminal case: one fact everyone consumes for different purposes, growing fields for each until it is an integration database with a topic name.

- **EV-A1 - The god event.** One mega-event consumed by everyone for different purposes, evolving into an integration database. Remedy: split by bounded context; let each context own its facts.

## 2.3 Topology and Boundaries

Decoupling is bought at the moment of publication and lost one undeclared seam at a time. Producers stay ignorant of consumers only while every connection between contexts is declared, because coupling re-enters through the seams nobody declared: a consumer reading another context's store, a consumer that silently requires another to act first, a topic or endpoint nobody owns anymore. The statements below are one seam discipline for keeping those seams visible: **EV-G5** assigns ownership to bounded contexts, the publish-subscribe-versus-request-response criterion decides how a seam communicates, **EV-G29** makes the synchronous-feeling case a designed pattern, and flow documentation records who publishes, who consumes, and in what order of dependence. The registry (**EV-G27**) makes the discipline auditable; **EV-A7** and **EV-A8** name the sprawl it exists to catch.

- **EV-G5** Event ownership follows bounded contexts: a context owns its topics/events; other contexts consume through declared contracts. Cross-context direct database access is prohibited - the contract, not the schema, is the interface (SC-P4 for data).
- Prefer the **publish-subscribe** relationship for facts; use **request-response** only where a synchronous answer is genuinely part of the calling context's logic; converting every synchronous call to events (or vice versa) without a stated reason is architecture by fashion.
- **EV-G29** Request-reply over messaging is a designed pattern, not an accident: correlation identifiers tie replies to requests, reply routing is explicit (dedicated reply topics or queues), timeout and fallback semantics are declared per call, and the synchronous feel is acknowledged as an implementation of RPC - adopted deliberately where decoupling or buffering earns its latency and complexity, never as a default way to make async feel sync.
- Event flows are documented as topology (who publishes, who consumes, in what order of dependence); orphaned consumers and producers are decommissioned like dead code (Vol 1, SE-G2 analog).

# 3. Log-Based Streaming (Kafka as Representative)

A log-based stream is an **append-only, ordered, durable, replayable record of events**, partitioned for scale; consumer position is tracked by the consumer, enabling replay and independent pacing. Kafka is the representative instance; the properties below are the durable requirements.

## 3.1 Principles

Two principles govern everything that follows: the log's role (**EV-P4**) - durable, replayable movement of facts, with truth still owned by the services and stores that consume it - and partitioning's double duty (**EV-P5**), where the key choice that enables parallel processing also fixes the scope of ordering. Every guardrail in Section 3.2 is a consequence of taking those two seriously.

- **EV-P4 - The log is the system of record for movement, not necessarily for truth.** The log makes events durable and replayable; the authoritative state still lives in the services and stores that consume it (Vol 5).
- **EV-P5 - Partitioning is the unit of parallelism and of ordering.** Order exists within a partition/key; global order is not a property of the system. Design keys for the ordering you actually need.

## 3.2 Guardrails

A log's strengths - replay, independent pacing, ordered delivery per partition - become its failure modes when consumers are not engineered for re-delivery, rebalance, and retention reality. The guardrails cover that engineering: keys and skew (**EV-G6**), retention as a replay contract (**EV-G7**), consumer groups and rebalancing (**EV-G8**), idempotent processing and offset discipline (**EV-G9**, **EV-G10**), poison messages (**EV-G11**), and schema enforcement (**EV-G12**).

- **EV-G6** Keys are chosen for the required ordering and for skew: business keys that need ordered processing share a partition; keys checked for hot-partition skew (DA-G15 analog at the stream level).
- **EV-G7** Retention is a designed property: how long events remain replayable, and what consumer-rebuild (compacted topics, snapshot + replay) relies on that retention; retention changes are treated as contract changes for replay consumers.
- **EV-G31** Retention tiers and cross-region replication of the log are declared operational decisions, not settings: tiering changes what is readable when and at what latency, replication changes which failures are survivable and at what RPO - both are chosen with cost rationale, measured against recovery targets (Vol 4, Section 8), and revisited when traffic or topology changes (Vol 0, Section 3.5).
- **EV-G8** Consumer groups are the scaling unit: consumers scale to partition count, not beyond; rebalances are engineered for (static membership where available, cooperative rebalancing, bounded session timeouts) because uncontrolled rebalancing is the classic streaming outage.

Rebalancing earns the engineering attention **EV-G8** gives it: when a consumer joins, leaves, or dies, the group redistributes partitions, in-flight work is interrupted, and duplicates arrive - an unplanned rebalance during a deploy is the classic streaming incident. Static membership and cooperative rebalancing shrink the blast radius; idempotent processing (EV-G9) makes what remains harmless.

Extension note (2026): Kafka 4.0 ships KIP-848's next-generation consumer group protocol - server-side, incremental rebalancing that removes the stop-the-world event - as the default, and KIP-932's share groups add queue-style consumption across the 4.x line. The engineering stance of EV-G8 is unchanged (ordered processing still scales to partition count), but the rebalance blast radius these mechanisms govern is smaller by design, and share groups are the representative instance of work-queue consumption where partition ordering is not required.

- **EV-G9** Processing is idempotent (SE-G11): consumers tolerate re-delivery after rebalance/restart, using idempotency keys, upserts, or deduplication stores; exactly-once is achieved by transactional processing against the destination, not by hoping the broker sends once.
- **EV-G10** Offsets are committed only after successful processing of a unit of work; commit-per-message or commit-per-batch is a deliberate latency/durability choice, documented.

An offset commit is a bookmark, not an acknowledgment that the work succeeded elsewhere. Committing before processing loses work silently on crash; committing after means re-processing on restart - which is exactly why **EV-G9**'s idempotency is not optional. Commit-per-batch trades a larger duplicate window for higher throughput, and the choice is documented per consumer because both costs are real.

- **EV-G11** Poison messages go to a dead-letter mechanism with context after bounded retries; they never block a partition indefinitely - and DLQ depth is monitored (a growing DLQ is an incident, not a trash can).
- **EV-G12** Schema compatibility is enforced at the registry: incompatible producer changes are rejected before deployment, not discovered by broken consumers.
- Schema evolution within a topic family: additive forward/backward compatibility as the default policy; breaking changes require a new topic/version and a co-existence window (EV-G2 operationalized).
- **EV-A2 - The endless replay.** Consumers rebuilt by replaying years of history with no snapshot strategy, taking days. Remedy: compacted state topics or snapshot-plus-tail rebuilds.
- **EV-A3 - The partition lottery.** Random or default keys producing hotspots and ordering surprises. Remedy: EV-G6 key design from real ordering and volume requirements.

## 3.3 Topic Modeling

Topic modeling decides the platform's shape for years: partitions are cheap to add and painful to reduce, topics accumulate consumers, and every early default becomes load-bearing. **EV-G23** sets the ownership unit - one event family per topic - **EV-G24** replaces partition folklore with recorded arithmetic, **EV-G25** matches retention mechanics to semantics, and **EV-A7** names the sprawl that per-pair decisions produce.

- **EV-G23** One topic carries one event family - a bounded context's facts of one kind (AR-G5 ownership); per-consumer topics are prohibited because a producer does not know its consumers (EV-P1); consumers differentiate through groups and filtering, not through producer-side fragmentation.
- **EV-G24** Partition counts are planned from arithmetic, not habit: target throughput divided by realistic per-partition consumer throughput, plus growth headroom and consumer-parallelism bounds; partitions are cheap to add and painful to reduce (keyed ordering breaks), so the math is recorded in the topic's registry entry (CH-P7; "we always start with N" without math is folklore).
- **EV-G25** Retention mechanics match semantics: compacted topics (latest-value-per-key) for state/changelog streams whose consumers rebuild state from the log; delete-retention topics for event history requiring full replay. Compacting an event-history topic silently destroys the replay property (EV-G7) and is prohibited without a recorded decision.

The compaction rule has a sharp edge worth stating: compaction keeps the *latest* value per key, which is exactly right for a changelog consumers replay into local state and exactly wrong for an event history, where the discarded values are the point. Rebuild strategy (EV-A2) depends on which of the two a topic is, so the retention mechanic is part of the topic's contract, not a storage optimization chosen later.

- **EV-A7 - The point-to-point sprawl.** N producers x M consumers stitched by per-pair topics - an NxM integration matrix with no owner per seam. Remedy: EV-G23 family topics with consumer-side differentiation; registry audit for orphaned seams.

## 3.4 Topic Naming Conventions

Topic names are the cluster's public namespace and its de facto registry; a predictable pattern makes inventory, access control, and incident navigation mechanical instead of archaeological. The statements define the pattern (**EV-G26**), bind every topic to a registry entry (**EV-G27**), and govern internal machinery topics (**EV-G28**) so retry and dead-letter plumbing stays owned but out of public contracts.

- **EV-G26** Topic names are a governed namespace following one documented pattern. Representative form: `<domain>.<context>.<entity>.<event-family>.<version>` (for example `billing.invoicing.invoice.emitted.v1`); lowercase with dot- or hyphen separators (never mixed with underscores); environment isolation comes from prefix or separate clusters - never from drifted suffixes (`-prd` vs `-prod` divergence is the classic defect).
- **EV-G27** Every topic is registered with its binding: schema family and compatibility policy (EV-G12), owning context (EV-G5), retention/compaction settings (EV-G7, EV-G25), and partition rationale (EV-G24); an unregistered topic is a defect found by inventory reconciliation, not an exception.
- **EV-G28** Internal topics (retry, dead-letter, repartition) follow documented suffix patterns (`-retry`, `-dlq`, `-repartition` as representative), stay owned and monitored (EV-G11), and are excluded from public contract surfaces; version suffixes follow the compatibility policy - additive changes keep the version, breaking changes open a new version with a co-existence window (EV-G2 at topic level).
- **EV-A8 - The topic graveyard.** Orphaned topics with unknown consumers retained forever, costing cluster resources and confusion. Remedy: EV-G27 registry plus periodic usage review and decommissioning (SE-G2 discipline at topic level).

# 4. Delivery Semantics and Reliability

## 4.1 The Delivery Continuum

Every message can be lost, duplicated, or both: networks partition, consumers crash mid-processing, producers time out unsure whether the publish landed. Delivery semantics is the discipline of choosing, per flow, which outcomes are tolerable and what machinery absorbs the rest. **EV-P6** makes the choice explicit, **EV-G13** requires it stated at design review, and the provisions that follow cover retries, state-plus-event atomicity, ordering, and backpressure. The trajectory prevented is the unstated default - a team discovering its platform's actual guarantee during the first incident.

- **EV-P6 - Choose delivery semantics per flow, explicitly.** At-least-once (with idempotent processing) is the workhorse; at-most-once suits loss-tolerant telemetry; effectively-exactly-once requires transactional sinks. "The platform will handle it" is not a semantic.
- **EV-G13** Every producing and consuming path states its delivery guarantee, its duplicate-handling strategy, and its loss tolerance; unstated defaults are prohibited in design reviews.

The continuum, read as a trade-off table:

| Semantics | Loss | Duplicates | Requires | Representative use |
| --- | --- | --- | --- | --- |
| At-most-once | Possible | None | Fire-and-forget paths | Loss-tolerant telemetry and metrics |
| At-least-once | None | Expected | Idempotent consumers (EV-G9) | The default for business events |
| Effectively-exactly-once | None | None at the sink | Transactional processing and sinks | Settlement, ledgers, billing |

The workhorse is at-least-once with idempotent processing because it needs no transactional machinery end to end: for almost every business flow, duplicates are cheaper than loss, and idempotency converts duplicates into no-ops. Effectively-exactly-once is not a broker feature but a property of the destination - it holds where processing and state/offset commits share a transaction, which is why **EV-G9** says transactional processing against the destination rather than trusting the broker's send behavior.

- Retries use backoff with jitter and bounded attempts before DLQ (IR-G27, SE-G13 at the messaging layer); retry storms are designed against - cap retries and add circuit breaking for failing consumers.
- **EV-G14** Transactions spanning database writes and event publication use the **transactional outbox** pattern: write state and event in the same database transaction; a relay publishes from the outbox. Dual-write without outbox silently loses events under partial failure and is prohibited for flows where loss matters (DA-G13, EV-G9 combined).

The rule exists because of a specific failure: the service commits the database write and crashes before publishing (or publishes and fails to commit), and dual writes make the two outcomes independent - every combination eventually occurs. Writing the event into the same transaction as the state change makes publication a consequence of the commit; the relay's at-least-once delivery then feeds the consumer's idempotency, already required by **EV-G9**. Loss-tolerant flows may skip the outbox, but that tolerance is stated per **EV-G13**, not assumed.

- Ordering guarantees promised to consumers are honored end to end: if a consumer needs per-entity order, the pipeline (keys, processing, destination writes) preserves it; per-entity order with concurrent processing is a contradiction to be resolved in design, not at 3 a.m.
- Backpressure: consumers bound their in-flight work; brokers/queues buffer, consumers signal saturation; unbounded prefetch is the memory-exhaustion classic (CH-G7 bounds everywhere).

## 4.2 Distributed Consistency Patterns

A business transaction spanning services cannot use a database transaction, and distributed transactions rarely justify their cost. The remaining choice is the saga: a sequence of local transactions with compensating actions for rollback. **EV-G15** requires the compensation design per step, **EV-G16** requires sagas to be bounded, visible, and alerting when stuck, and the provisions govern the orchestration-versus-choreography choice and relay rates. **EV-A4** names what sagas exist to replace: synchronous service chains that couple availability across the flow.

- **EV-G15** Multi-service business transactions use **sagas**: a sequence of local transactions with compensating actions for rollback. Every step of a saga has a defined compensation (or an accepted, documented "no compensation" risk); compensations are themselves idempotent and retryable.
- Orchestration (a coordinator drives steps) vs. choreography (each service reacts to events): orchestrate when the flow is complex, centralized visibility matters, or steps exceed a handful; choreograph for simple, stable, loosely-coupled reactions. Record the choice per flow.
- **EV-G16** Sagas assume interim inconsistency and make it *bounded and visible*: state machines are explicit, stuck sagas alert (timeout-based progress checks), and every saga instance is inspectable (current step, history) - invisible sagas are unownable.

A representative saga: an order service creates the order, an inventory service reserves stock, a payment service charges the card. If payment fails, compensations run in reverse - release the reservation, mark the order cancelled - and each compensation is itself idempotent, because the failure that triggered it may recur mid-compensation. Interim inconsistency is visible by design: between reservation and payment the order genuinely sits in a "reserving" state, which the state machine exposes, the timeout monitors, and any operator can inspect (**EV-G16**).

- The outbox relay, saga coordinators, and any polling loop carry bounded rates and jitter to protect downstream systems (CH-G7).
- **EV-A4 - The distributed monolith.** Services that must all be up in a specific order for the business flow to work, coupled by synchronous chains. Remedy: identify the real consistency requirement; decouple everything else with events (EV-P1).

# 5. Event Processing Quality

Processing quality is measured at the seam between broker and destination: lag says whether consumers keep up, error rates say whether processing succeeds, and reconciliation says whether the destination actually matches the source. **EV-G17** makes lag a first-class metric; the provisions cover graceful shutdown, end-to-end validation, and governance of event data - an event log is a long-lived copy of everything it carries, so classification and minimization apply (SC-G17, CH-G9).

- **EV-G17** Event processors are observable: consumer lag per group/partition is a first-class metric with alerting; processing latency and error rates are charted beside lag (IR-G28 applied to streams).
- **EV-G30** Backpressure is honored on the producer side, not only measured on the consumer side: in-flight work is bounded, acknowledgment-based flow control propagates upstream, and a producer that cannot slow down declares what happens instead - buffering with an expiry, load shedding, or failing fast - because a producer that never pauses converts consumer slowness into broker pressure, data loss, or an outage somewhere downstream (CH-G7's bounds apply to producers as loops).
- Processors handle rebalance and shutdown gracefully: commit on clean stop, resume from committed offsets, complete in-flight units within grace periods (Vol 1, factor 9 at the consumer).

Reconciliation is the distinctive practice here: lag and error rates can both be green while a destination silently misses records, leaving a pipeline that is working and wrong. Continuous duplicate-rate, loss-rate, and count reconciliation between source and destination is what turns "the pipeline works" from a hope into a measurement - and it is the acceptance evidence for any exactly-once-style claim (SC-C2's spirit: claims carry evidence).

- Exactly-once-style pipelines validate end-to-end: duplicate rates, loss rates, and reconciliation counts between source and destination are measured continuously (SC-C2 spirit - claims carry evidence).
- Event data is subject to data governance: sensitive fields are minimized or encrypted at the event level; retention follows classification (SC-G17, CH-G9 - an event log is a long-lived data copy).
- **EV-G32** Event-flow compatibility is verified like a restore, not assumed like a schema: consumer contracts are validated against producer schemas on change (EV-G12's contract tests; the registry as source of truth), and rebuild/replay paths are exercised in staging against real retention windows as acceptance evidence - a replay contract that has never been replayed is DA-A1's untested restore in event-driven clothing (EV-G7's retention promise kept by drill, per DA-G5's discipline).

Schema-compatibility gates prove consumers can parse what producers emit; only a replay exercise proves the whole chain - producer, log, consumer, destination - rebuilds state within the retention window that EV-G7 promises. The drill is cheap in staging and catastrophic to discover in recovery, which is the same arithmetic that makes DA-G5's restore drills mandatory.

Lag, error rate, and reconciliation are not three views of one health metric but three guards against three different silent failures, which is why no two substitute for the third. Lag guards pace: a consumer falling behind breaks nothing and alerts nothing - it simply arrives later, until retention expires under it. Error rate guards processing: records can flow on schedule and still be wrong at the destination. Reconciliation guards loss, the failure in which the other two sit green and nothing else sees it. Read together, they are data quality specified, measured, and owned like service reliability (**DA-P9**) applied at the event seam, and **DA-G22**'s automated assertions - counts, nullability, freshness, reconciled between source and destination - are what turn that ownership into an audit trail.

# 6. Workflow Management

Workflows encode multi-step processes - human or machine, synchronous or spanning days - as explicit, durable, inspectable state machines.

The failure trajectory is quiet: business logic spread across callbacks, timers, and process memory runs correctly right up until the deploy that discards every in-flight instance it was holding - orders half-approved, payments half-compensated, retries forgotten. Durable workflows are the sibling discipline of Section 4.2's sagas: a saga carries one distributed transaction through to compensation, while a durable workflow carries a business process across days with the same resumability and the same visibility into where every instance stands.

## 6.1 Principles

Two principles define the durable-workflow contract: logic survives crashes, restarts, and deploys (**EV-P7**), and the definition-versus-instance split (**EV-P8**) keeps versioned code separate from inspectable data - the same separation as schema and rows in Vol 5. Together they make a multi-step process operable the way a service is operable, rather than a mystery held in one process's memory.

- **EV-P7 - Long-running logic must survive crashes, restarts, and deploys.** Any multi-step process that holds its state in a running process's memory is one deploy away from losing its work. Durable workflow engines (or equivalent persisted state machines) exist for this reason.
- **EV-P8 - The workflow definition is code and versioned; the workflow instance is data and inspectable.** Definitions evolve; in-flight instances state which definition version they follow and how they migrate.

## 6.2 Guardrails

The guardrails convert those principles into reviewable practice: explicit workflows over implicit chains (**EV-G18**), idempotent resumable steps (**EV-G19**), timeouts with declared policies (**EV-G20**), human-in-the-loop as modeled states, deliberate versioning of in-flight instances, and observability of the workflow fleet. **EV-A5** and **EV-A6** name the two ends of the neglect spectrum - instances outliving their definitions, and business processes glued from crontabs.

- **EV-G18** Multi-step business processes are implemented as explicit workflows (engine, state machine, or saga) rather than as implicit chains of callbacks, timers, and tribal sequence knowledge (CH-A4 remedy).
- **EV-G19** Every workflow step is idempotent and resumable; step inputs/outputs are recorded so a crashed step can be retried safely and its effects audited.
- **EV-G20** Workflows define timeouts per step and overall; timeout policies (retry, escalate, compensate, fail) are explicit; nothing waits forever silently (CH-G7; SE-G13 at the workflow level).

Timeout policies are where workflows earn their keep: a step that can hang converts the engine into expensive cron (**EV-A6**) unless retry, escalation, compensation, and failure paths are declared per step. Human-in-the-loop steps get the same discipline as machine steps - assignment, deadline, escalation - because "waiting for a person" is a state the system must observe and act on, not a queue someone checks when they remember.

- Human-in-the-loop steps are modeled as first-class states with assignment, escalation, and deadline semantics - not as "someone will eventually look at the queue."
- Versioning: in-flight instances either complete on their original definition or migrate deliberately (documented per engine capability); ad-hoc mutation of running instances is prohibited.

The versioning provision is schema-compatibility discipline applied to process definitions: a definition is a contract with its in-flight instances, and every running instance holds state written against the version that started it. Additive changes ride the existing definition, the way **EV-G2** permits optional event fields; redefining steps is a breaking change and takes the path **DA-G19** gives schema change - a new definition version, verification that the new version behaves, and old instances that either complete on their original definition or migrate deliberately. Skip the migration window and the definition mutates underneath running instances - which is the zombie workflow (**EV-A5**), not versioning.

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
