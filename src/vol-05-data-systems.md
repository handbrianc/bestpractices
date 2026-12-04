# 1. Scope

This volume governs databases and data: operational support for data stores, relational modeling, NoSQL access-pattern modeling, caching, data quality, and governance. It is store-agnostic; relational engines, document stores, key-value stores, wide-column stores, graph databases, and vector stores are representative instances of two modeling philosophies - **model around invariants and relationships** (relational) and **model around access patterns** (NoSQL).

- The central decision of this volume: **relational for integrity-first domains, NoSQL for scale-and-access-first domains - chosen by access pattern and integrity needs, not by fashion.** Many systems legitimately use both, each where it fits.
- Pairs with **Vol 1** (code-level data access and N+1 patterns), **Vol 4** (stateful placement and backup), **Vol 6** (events and streams as data), **Vol 3** (data protection and classification).

# 2. Database Operational Support

## 2.1 Lifecycle and Ownership

Every outage investigation eventually arrives at a database, and the questions are always the same: who owns it, what does it promise, what changed, and how is it recovered. This section governs the operational contract that makes those questions answerable: ownership and environment isolation (**DA-G1**), migration discipline (**DA-G2**), connection hygiene (**DA-G3**), and workload monitoring (**DA-G4**), with **DA-P1** setting the frame - a database carries the full operational contract of Vol 4, Section 8. The failure trajectory prevented is the filing-cabinet pattern: a store provisioned once, owned by nobody, grown by accretion, and understood only by whoever provisioned it - CH-A1 (snowflake systems) applied to data.

- **DA-P1 - A database is a production service, not a filing cabinet.** It has an owner, an SLO, monitoring, a change process, and a failure plan - the full operational contract of Vol 4, Section 8.
- **DA-G1** Every database (including those inside managed services) has a named owner, an environment-isolation model, and a documented schema-change process.
- **DA-G2** Schema migrations are versioned, reviewed, tested code, applied by pipeline, with a documented backward-compatibility strategy (Section 5.2) - never hand-edited in production.
- **DA-G3** Connections are pooled, bounded, and instrumented: every service declares its pool size and timeout budget; connection storms are a designed-against failure mode (Vol 4, IR-G27).
- **DA-G4** Query workloads are monitored for slow queries, lock contention, and resource saturation; slow-query review is routine, not emergency work.

These guardrails compound rather than stand alone: an unowned store (**DA-G1**) accumulates hand-edited schema changes (**DA-G2**), which produces the unexplained slowness (**DA-G4**) that nobody is on the hook to investigate, and the connection storm arrives because pool budgets were never declared (**DA-G3**). Review therefore treats them as one gate - the operational contract - rather than five independent ticks.

- Provisioning and sizing are recorded in IaC with capacity rationale; growth projections are revisited on cadence (Vol 4, IR-G21 headroom).

## 2.2 Backup, Recovery, and Continuity

Backups are the last line of defense after every other control has failed, so they are judged by one criterion only: can this store be restored, to a stated point in time, within a stated window, by someone other than the person who configured it? **DA-G5** converts that criterion into cadence and drill, **DA-G6** into per-store RPO/RTO claims verified against reality, the unnumbered provisions cover point-in-time recovery and safeguards for destructive operations, and **DA-A1** names the failure mode that skipping them produces. On the precedence ladder this is operability in direct service of correctness: recovery capability is never the trade made for velocity (Vol 0, Section 3.1).

- **DA-G5** Backups are scheduled, encrypted, access-controlled, kept with at least one copy immutable or offline (3-2-1-1-0, so compromise of the primary estate cannot reach every copy - Vol 4 IR-G38), and **restore-tested on a recurring cadence**; a backup that has never been restored is a rumor (SC-G42).
- **DA-G6** RPO/RTO are stated per store and verified by drill; replication lag is measured and factored into the RPO claim.

The grounding distinction is replication versus backup: replication protects against hardware and site loss, but a logical corruption - a bad migration, a dropped table, a runaway update - replicates to every copy within seconds. Only an independent, restorable copy protects against the data itself being wrong, which is why the RPO claim in **DA-G6** must account for what the restore point actually is, not just how many replicas exist. A restore drill makes the claim concrete: restore into an isolated environment, verify it at the application level (row counts, referential spot checks - the **DA-G22** machinery), and record elapsed time against the RTO.

- Point-in-time recovery is enabled where the engine supports it; destructive operations (bulk updates, drops) run behind safeguards: transaction scoping, row-count assertions, dry-run plans, and a mandatory review for production.
- **DA-A1 - The untested restore.** Backup jobs green for years; the first real restore fails. Remedy: DA-G5 cadence, automated restore verification into a sandbox.

# 3. Relational Modeling

Relational modeling is the discipline of representing the domain's entities, relationships, and - above all - invariants in a schema the engine can enforce.

## 3.1 Principles

Three principles govern every relational design decision that follows: the schema encodes truth (**DA-P2**), integrity comes first and denormalization is a measured exception with an owner (**DA-P3**), and the model reflects the domain rather than the current interface (**DA-P4**). They are ordered by the precedence ladder: integrity is a correctness concern, while denormalization buys velocity or cost and must justify itself against the correctness it spends.

- **DA-P2 - The schema is the contract of truth.** Constraints, keys, and normalization encode what the business guarantees; application code that re-implements what the schema could enforce is duplicated logic and drift risk.
- **DA-P3 - Normalize for integrity; denormalize deliberately for performance.** Start normalized (third normal form as a default discipline); denormalize only with a measured reason, an update strategy, and an owner for the redundancy.
- **DA-P4 - Model the domain, not the current UI.** Screens change quarterly; entities and their invariants persist for years.

## 3.2 Guardrails

The guardrails below share one conviction: the engine is the enforcer. Constraints, keys, and types are cheap to declare and expensive to retrofit, and every integrity rule left to application code is enforced by as many codebases as write the table. The statements group into identity and references (**DA-G7**, **DA-G8**), value-level decisions (**DA-G9**, **DA-G10**, and the type and temporal provisions), change compatibility (**DA-G11**), and access paths; **DA-A2** and **DA-A3** name the two modeling failure modes schema review most often catches.

- **DA-G7** Every table has a declared primary key; natural keys are identified and protected by unique constraints; surrogate keys may coexist but never replace the uniqueness guarantee.
- **DA-G8** Foreign keys with explicit referential actions (cascade rules chosen deliberately) for all real relationships; the engine, not the codebase, is the guarantor of reference integrity.

Referential integrity is where the engine-as-enforcer conviction bites hardest. A foreign key declared in the engine makes orphan rows impossible; the same rule in application code makes them possible whenever any writer skips the check - a batch job, a manual fix, a second service added next year. Cascade rules are chosen deliberately because each option encodes a business decision about what a reference means: restrict, null out, or propagate deletion are answers to a domain question, not defaults to accept silently.

- **DA-G9** Nullability is a decision: columns are NOT NULL unless "absent" is a real domain state; nullable columns that semantically mean "not applicable yet" are modeled as such (status, dates) instead of sentinel values.
- **DA-G10** Enumerated domains (types, statuses) are enforced by check constraints, lookup tables, or engine-native enums - not by application folklore.
- Money, quantities, and measurements use exact or appropriate types (numeric types for money; never floats for currency); identifiers are stable and never recycled.
- Temporal modeling: instants stored in UTC (SE-G10 restated at rest); events that happened once are immutable (append-ledger or event rows), corrections are new rows, not mutations, where auditability matters.
- **DA-G11** Schema changes preserve compatibility with running code (Section 5.2); constraints added to existing data are backfilled and verified in staging with production-shaped data.

Access-path work is where relational performance is actually decided. An index is a contract with the write path: every index accelerates specific reads and taxes every write, so indexes are designed from query plans, documented with their purpose, and pruned when queries retire - the same lifecycle discipline as code. The unindexed foreign key is the classic miss: invisible in development, it turns joins and parent-row updates into scans, and it is found by review precisely because nothing fails until data volume arrives.

- Access paths: indexes are designed from actual queries (and their plans), documented with their purpose, and reviewed for removal when queries change; unindexed foreign keys and columns are found by review, not by outage.
- **DA-A2 - The god table.** One table accumulating heterogeneous meanings with type-flag columns. Remedy: model the specialization honestly (subtypes, related tables) or split by lifecycle.
- **DA-A3 - Object-relational impedance overcorrection.** Wrapping every interaction in exotic abstraction layers until the engine's strengths (set operations, constraints, transactions) are unusable. Use the engine; map pragmatically.

## 3.3 Transactions and Concurrency

Concurrency defects are the ones that never reproduce in development: two requests milliseconds apart interleave so that a balance goes negative or a booking sells the last seat twice. This section governs the two tools that make interleaving safe - transactions with a deliberately chosen isolation level (**DA-G12**) and an explicit concurrent-update strategy (**DA-G13**) - plus the idempotency provision that makes retry policies harmless at the data layer. The rules bite hardest under load and under retry, when write attempts multiply and every interleaving that "cannot happen" starts happening hourly.

- **DA-G12** Multi-statement invariants run inside transactions with the isolation level chosen for the invariant (and its documented anomalies); long-running transactions are treated as an operational hazard - keep them short, or move the work out (Vol 6 sagas).
- **DA-G13** Concurrent-update safety is explicit: optimistic concurrency (version columns) by default for application-facing updates; pessimistic locking only for short, bounded critical sections, with deadlock analysis done, not assumed away.
- Idempotent writes (SE-G11, Vol 1) are implemented at the data layer where possible: natural idempotency keys, upsert semantics with conflict handling stated.

Isolation is chosen per invariant, not globally. A read-committed default serves most reads, but an invariant like "a balance never goes negative" needs a serializable level, an engine-checked constraint, or an optimistic version check that rejects the interleaving - and the anomalies the chosen level permits are documented, because behavior under test load proves nothing about the interleaving that occurs once a month in production. Optimistic concurrency is the default because it holds no locks across user think-time; pessimistic locking is reserved for short, bounded critical sections with measured contention, since lock queues convert one slow operation into latency for everyone behind it.

## 3.4 Naming Conventions (Relational)

Schema names are contracts (AR-G3): they are read far more often than they are written, and renaming is expensive - so the standard is documented once and applied everywhere, with engine-specific syntax adapted but the discipline kept.

- **DA-G24** One organizational standard governs all relational naming. Representative form: tables are plural snake_case naming entities (`orders`, `order_lines`); columns are singular snake_case attributes (`total_amount`); primary keys are `id` or `<entity>_id`, applied consistently per store; foreign keys are `<referenced_entity_singular>_id` (`customer_id`); booleans are predicate-prefixed (`is_active`, `has_discount`); temporal columns end `_at` for instants and `_date` for calendar dates; constraints and indexes follow `<type>_<table>_<columns>` patterns (`uq_orders_customer`, `ix_orders_created_at`, `ck_orders_status`, `fk_order_lines_orders`).
- **DA-G25** Names carry domain meaning, not system origin: no undocumented abbreviations (SE-G36 analog), no type encodings, no engine-reserved words as identifiers; the domain-vocabulary rule (SE-G34, Vol 1) extends to schema - code, contracts, and database speak the same business language, with any translation documented at the access layer.
- **DA-G26** Renames follow contract-deprecation discipline (SE-G16): consumer usage is evidenced first (CH-G8), compatibility views bridge coordinated migrations, and "nothing reads it" claims are verified against actual access logs, not assumption.
- **DA-A7 - The cryptic schema.** `tbl_cs_amt_xref`-style names surviving decades because "everyone knows". Remedy: DA-G24 standard for new objects plus view-layer compatibility for gradual renaming (SE-L6 cadence at schema level).

The payoff of a naming standard is mechanical rather than aesthetic: review checklists and migration tooling can validate `<type>_<table>_<columns>` patterns, anyone can predict a constraint's name from its definition, and cross-environment schema diffs stay unambiguous. **DA-A7** persists because renaming is disruptive, which is why the standard's compromise is strict governance of new objects and gradual retirement of old names through compatibility views - not one sweeping rename.

## 3.5 Third Normal Form in Practice

Normal forms are integrity machinery: each eliminates a class of update anomaly. Practically, 3NF means every non-key attribute depends on **the key, the whole key, and nothing but the key** - 1NF removes repeating groups, 2NF removes partial dependencies on composite keys, 3NF removes transitive dependencies between non-key attributes.

- **DA-G27** Transactional (OLTP) schemas default to 3NF; every deviation is a recorded denormalization decision with reason, owner, and update path (DA-P3 formalized as practice, enforced at schema review).
- **DA-G28** 1NF violations are defects: repeating groups (comma-separated values, JSON arrays modeling entities, `note1`/`note2` columns) hide cardinality from the engine, break referential integrity, and force linear scans - model the many-side as its own relation. Store-native structured types (JSON columns) are permitted only deliberately: for genuinely schemaless extension attributes, documented per column with access rationale - never as the default design dump.

1NF violations carry the highest severity for a mechanical reason: a comma-separated list or a JSON array of entities is invisible to the planner's statistics, unjoinable, unindexable, and uncountable by the engine, so every operation that should be a set operation becomes string handling in application code. The engine cannot enforce what it cannot see, which is why the deliberate-JSON allowance in **DA-G28** is bounded to extension attributes the engine is not asked to enforce.

- **DA-G29** 2NF check wherever composite keys exist: attributes depending on only part of the key move to the entity that key part describes (line-item facts belong to lines, not order headers).
- **DA-G30** 3NF check on non-key dependencies: attributes determined by another non-key attribute (`city` determined by `zip_code`; `product_name` determined by `product_id`) live in their owning entity - leaving them in place forks every update across rows.

A minimal worked case: `orders(order_id, customer_name, customer_zip, city)` satisfies 1NF but fails 3NF, because `city` is determined by `customer_zip`, a non-key attribute - one zip-code correction becomes an update across every affected order row, and until it finishes the table contradicts itself. The normalized shape moves each fact to its owning entity:

```text
orders(order_id, customer_id)         -- the relationship
customers(customer_id, name, zip)     -- who the customer is
zips(zip, city)                       -- what the postal system knows
```

- Derived values (totals, counts, balances) are either engine-computed (views, generated columns) or deliberately denormalized with DA-P3 update discipline and reconciliation checks - never half-derived. History requirements ("value as of" questions) are met with designed temporal or history structures, not overloaded flags.
- **DA-A8 - The 3NF cargo cult.** Applying transactional normalization ritually to read/reporting schemas where star-schema denormalization is the correct shape. Normalization serves integrity-critical truth; read models follow Section 6.
- **DA-A9 - JSON-everything.** A relational schema that is mostly untyped JSON blobs, abandoning constraints (DA-G8) and planner statistics. Remedy: DA-G28 deliberate-use rule; model entities as relations, keep structured types for bounded extension attributes.

The two anti-patterns pull in opposite directions - **DA-A8** over-applies transactional normalization to read models, **DA-A9** abandons structure entirely - and the resolution is the same subsystem question for both: which invariants must the engine enforce, and which reads must it serve efficiently? Transactional truth gets 3NF; reporting shapes get the derived-data discipline of Section 6.

# 4. NoSQL Modeling (Access-Pattern First)

NoSQL stores trade some of the engine's general-purpose querying and integrity enforcement for scale, availability, and flexible shape. The modeling discipline compensates by designing around *how data is read and written*.

## 4.1 Principles

Section 3's principles invert here. The relational designer asks what is true and derives tables from the answer; the NoSQL designer asks what will be read, how often, and at what scale, and derives keys and items from the answers. **DA-P5** states that inversion, **DA-P6** assigns the integrity burden the engine dropped back to the application, and **DA-P7** prices the duplication that buys read efficiency. The sequence matters: a team that starts by copying its relational entity model has already skipped all three, which is the failure **DA-A4** names.

- **DA-P5 - Design tables from queries, not from entities.** Enumerate the real access patterns (what is read, how often, with what keys, at what scale) first; then design items/keys/indexes so each pattern is a single, efficient operation.
- **DA-P6 - The application owns integrity that the store will not.** Without engine-enforced foreign keys and joins, cross-entity consistency becomes an application responsibility: design it, test it, and monitor it (or select a store that enforces what you cannot afford to manage).
- **DA-P7 - Duplication is a feature with a maintenance cost.** Denormalize for read efficiency knowingly; every duplicated attribute has a documented update path (single-writer discipline, event-driven propagation - cross Vol 6 - or read-time reconciliation).

## 4.2 Guardrails

These guardrails turn the principles into reviewable artifacts. The access-pattern map (**DA-G14**) is the section's central document - the NoSQL counterpart of the relational schema itself - and the others defend its edges: key skew (**DA-G15**), item size (**DA-G16**), index economics, cross-entity consistency (**DA-G17**), and the query whitelist (**DA-G18**). **DA-A4** and **DA-A5** are the two entry-level failures schema review exists to catch.

- **DA-G14** Every table/collection has a documented access-pattern map: the queries it serves, the key design serving them, expected scale, and hot-key analysis - kept current as the product evolves.
- **DA-G15** Key design avoids pathological hot spots (monotonic leading keys, celebrity-partition skew); when skew is inherent, use salting/sharding keys deliberately and document the trade-off.
- **DA-G16** Item sizes are budgeted: large blobs belong in object storage with references, not inline; documents that grow unboundedly are a designed-against defect (list attributes get bounds).
- Sparse indexes and secondary structures are bounded in number and reviewed for write-cost impact; every index earns its maintenance price (SE-P7 budgeting applied to storage).

Cross-entity consistency is where NoSQL designs succeed or fail, and **DA-G17** is the corresponding gate. A document store guarantees atomicity within an item or partition and is silent across them, so a cart held as one item is trivially consistent while an order spanning cart, inventory, and payment records is a distributed-consistency problem expressed as a schema. The designed escapes - grouping entities that change together into one partition, propagating changes as events (Vol 6), or keeping the invariant in a relational subsystem - each trade latency, cost, or complexity, and the trade chosen is recorded in the access-pattern map, not discovered in production.

- **DA-G17** Cross-entity transactions use the store's native multi-item capabilities where provided; where not provided, consistency across entities is achieved by designed patterns (single-partition grouping, event propagation with reconciliation, or a relational subsystem for the invariant) - never by hope.
- **DA-G18** Query patterns are whitelisted in the data-access layer: ad-hoc scans and unbounded queries are prohibited in service code (they are the classic NoSQL cost-and-latency incident).
- **DA-A4 - The relational mindset ported wholesale.** Designing a document store with fully normalized entities plus application-side joins, collecting the costs of both worlds. Pick the philosophy deliberately per store.
- **DA-A5 - The everything-in-one-table KV.** A single mega-table with undocumented polymorphic keys, unqueryable by anyone but its authors. Remedy: DA-G14 access-pattern map as the entry ticket to schema review.

## 4.3 Choosing Within NoSQL

The scope's central decision has two axes: relational versus access-pattern-first (Sections 3 and 4), and, within the second, which store family fits. Family choice is decided by the dominant access pattern and by what integrity the domain needs the engine to enforce - a family forced outside its native fit pays in application-side machinery, the costs **DA-A4** catalogues. The descriptions below state each family's native fit; the closing provision makes the choice a recorded, per-subsystem decision rather than a platform-wide habit.

- Key-value / cache: point reads/writes at extreme scale; simple TTL semantics.
- Document: self-contained aggregates, evolving shape, read-by-identifier or by a few indexed attributes.
- Wide-column: high write throughput, time-series-ish or sparse rows, range scans by composite keys.
- Graph: relationship traversal is the dominant query; model edges as first-class.
- Vector: similarity search over embeddings (Vol 7); treat dimensionality, distance metric, and index type as performance-critical schema decisions.
- The choice is per-subsystem, recorded with the access-pattern map and the integrity plan (DA-P6), and revisited when access patterns shift (CH-P6 reversibility).

Read as a trade-off summary:

| Family | Native strength | Planned around | Representative instances |
| --- | --- | --- | --- |
| Key-value / cache | Point reads and writes at extreme scale, TTL semantics | No rich queries; cross-key integrity absent | Redis-style, DynamoDB-style stores |
| Document | Self-contained aggregates, evolving shape | Ad-hoc joins; cross-aggregate transactions | MongoDB-style stores |
| Wide-column | High write throughput, range scans on composite keys | Ad-hoc queries; row-level generality | Cassandra-style stores |
| Graph | Relationship traversal as the dominant query | Set-oriented reporting at scale | Neo4j-style stores |
| Vector | Similarity search over embeddings | Approximate retrieval; dimensionality, distance metric, and index type are performance-critical schema decisions (Vol 7) | pgvector-style, FAISS-style engines |

The weakness column is the integrity plan's input: whatever the family will not enforce becomes application machinery under **DA-P6** or moves to a relational subsystem, and the per-subsystem record makes that split auditable.

The scope's central decision permits a move the family table does not show: splitting one subsystem across the two philosophies. The relational core keeps the entities whose invariants the engine must enforce - orders, balances, entitlements - while an access-pattern store beside it serves the reads that would tax the core: profiles, sessions, feed pages, search. The store is a projection, not a second source of truth: fed by events or synchronized writes (Vol 6), its consistency owned under **DA-P6**, and **DA-G17**'s relational-subsystem option names exactly this arrangement. Review reads the core's schema and the projection's access-pattern map as one design, and the per-subsystem record carries both.

## 4.4 Naming Conventions (NoSQL)

Names carry more weight here than in relational stores because the engine enforces less structure: the name plus the access-pattern map is often the entire documentation of what an item means. The statements extend DA-G24's standard across the store boundary and bind names to the map, so the namespace and the documented access patterns tell one coherent story.

- **DA-G31** Collections and key-spaces follow the same organizational standard as relational (DA-G24): plural snake_case entity names from the domain vocabulary; attributes singular snake_case. The name encodes the entity; the access-pattern map (DA-G14) encodes the access - the pair is the documentation.
- **DA-G32** Key and identifier attribute names are uniform and documented (`id` vs `<entity>Id`); partition and sort key names state their semantics (`customer_id`, `order_date`) because they are the access pattern made visible (DA-G15); composite key construction follows one documented ordering convention.
- **DA-G33** Index and secondary-index names state the query they serve (`gsi_orders_by_customer`) and are removed when the query retires - the access-pattern map is the audit trail (DA-G14, DA-G18).
- **DA-A10 - The polymorphic junk drawer.** One collection named `data` holding every entity behind a type field. Remedy: DA-G31 vocabulary alignment, split by entity and lifecycle, access-pattern map as the entry ticket to schema review (DA-A5 companion).

## 4.5 NoSQL Operational Best Practices

Operational discipline for access-pattern-first stores is mostly the discipline of keeping expectations current: the access-pattern map (**DA-G14**) is useful only while it describes reality, and traffic shifts, data grows, and platform defaults change underneath it. **DA-G34** extends map discipline into the write path, **DA-G35** into data lifecycles, **DA-G36** into consistency tuning and posture review, and **DA-A11** records what happens when the map goes stale. The practices bite hardest in year two, when a design's original assumptions have quietly aged.

- **DA-G34** Design reads first, then bound writes: prefer single-partition item design; one logical query maps to one index or one key expression - fan-out gathers in request paths are prohibited in service code (DA-G18 at design level).
- **DA-G35** Lifecycles are modeled deliberately: TTLs for expiring data (sessions, tokens, event copies) set per collection; orphan-reference behavior (referenced item deleted, referrer persists) is handled by designed propagation (Vol 6 events) or documented read-time tolerance rules.

TTLs deserve the deliberate treatment **DA-G35** requires because expiry is deletion performed by infrastructure: a TTL tuned for session data silently truncates any other data later placed in the same collection, and orphaned references accumulate wherever expiring items reference longer-lived ones. The propagation or tolerance rule is therefore part of the design, not an afterthought discovered when a consumer starts reading references to items that no longer exist.

- **DA-G36** Consistency is tuned per access pattern: stores with tunable consistency declare the setting per pattern in the access-pattern map; unexamined platform defaults are prohibited for Tier 0 paths. Backup/PITR capability and multi-region posture are part of the map's review cadence (DA-G5, IR-G21).
- **DA-A11 - The hot-partition surprise.** Maps built once, traffic shifts, throttling reveals the skew. Remedy: DA-G14 map reviews on cadence plus continuous skew monitoring (DA-G15).

# 5. Schema Evolution and Data Migration

Schema changes fail slowly and sideways: nothing breaks the day a migration runs badly, but reports disagree the day after, and a botched backfill resurfaces months later as unexplainable nulls. This section treats schema change as engineered change - **DA-P8** sets the frame (continuous and reversible), **DA-G19** supplies the default pattern for breaking changes, **DA-G20** the rehearsal discipline, and the provisions cover backfills and data retirement. The backward-compatibility strategy that **DA-G2** and **DA-G11** reference as Section 5.2 is the expand-migrate-contract discipline defined here. The trajectory prevented is the big-bang migration (CH-A2 at the schema level): one long freeze, one unrehearsed cutover, one half-migrated state nobody can undo.

## 5.1 Migration as Engineered Change

- **DA-P8 - Schema and data evolve continuously and reversibly.** The schema is code (DA-G2); migrations are engineered changes with rehearsal and rollback.
- **DA-G20** Migrations are rehearsed against production-shaped data volumes; a migration that takes three hours in staging takes nine in production - plan the operational window, locks, and replication lag accordingly.

The pattern's power is that every step ships and reverts independently: adding a nullable column and backfilling it deploys on its own while old code keeps running, so no step concentrates the whole risk. Volume arithmetic is what **DA-G20** defends against - copy-and-verify cost grows with rows rather than with schema complexity, and lock windows invisible at ten thousand rows take the store down at ten million. Backfills inherit the same arithmetic, which is why resumability and rate limiting turn a long migration from an outage into an operating parameter with instrumentation.

- Data backfills are resumable and rate-limited; they carry progress instrumentation and abort criteria (Vol 4, IR-G27 backpressure analog).
- Deprecating data: retention decisions are executed technically (TTLs, lifecycle policies) and recorded with the compliance rationale (SC-G19, CH-G9).

## 5.2 Backward Compatibility

Three statements outside this subsection lean on it: **DA-G2** and **DA-G11** require a schema change to name its backward-compatibility strategy (this subsection is that strategy), and Vol 4's **IR-A16** prescribes it as the remedy for the schema-coupled release. The property they all rely on sits in **DA-G19**'s final clause: each step is deployable and revertible alone, so no step concentrates the release's risk. Expand-migrate-contract is what makes a breaking change boring.

- **DA-G19** Expand-migrate-contract is the default pattern for breaking changes: add new structure alongside old, migrate data with verification (counts, checksums, sampled correctness), switch reads and writes, then remove the old - each step deployable and revertible (CH-A2 avoided at the schema level).

# 6. Caching and Data Presentation Layers

A cache is a correctness bet: it asserts that a stored answer still matches its source, and every entry makes that assertion until invalidated. The statements here inherit Vol 1's cache mechanics in full (**DA-G21**) and add what is specific to the data layer - coherence across stores, the write-path strategy, and read models that are caches with a longer memory. The failure trajectory is stale-truth drift: each cache answers correctly for a while, and the system's overall answers become an undocumented blend of vintages that no single alert catches.

- **DA-G21** Caching follows Vol 1, Section 6.3 in full: explicit invalidation, TTLs, size bounds, stampede protection; at the data layer, add coherence rules - which store version a cache entry represents, and how invalidation propagates after writes.
- Write-through vs. write-behind vs. read-through is a per-cache decision with a stated consistency tolerance; "the cache is eventually consistent" is a designed property with a bounded window, not an accident.

The write-path options differ in where they put the risk: write-through keeps cache and store synchronized at write time and costs write latency; write-behind buys fast writes and pays with a loss window on cache failure; read-through pays on first access instead. None is universally right, which is why the choice is per-cache with a stated tolerance - and "eventually consistent" is only honest when the window is bounded and measured. Materialized views and read models scale the same logic up: as derived data they need an owner, a refresh strategy, monitored freshness, and a tested rebuild path, because the rebuild is what separates a maintained read model from a slowly rotting one.

An arithmetic case makes the bound concrete. The cache entry is filled at 09:55 under a five-minute TTL; the price changes in the store at 09:56. With TTL alone, users see the old price until the entry expires at 10:00 - worst-case staleness just under the TTL (approached when a write lands just after a fill), average roughly half. With explicit invalidation, the old entry dies at the write and staleness collapses to the invalidation's propagation time. The window is bounded by declaring the mechanism per cache and measured by recording entry age at read - a staleness nobody measures is a staleness that grows.

- Materialized views / read models: treat as derived data with an owned refresh strategy (incremental where possible), monitored freshness, and a rebuild procedure (they are caches with a longer memory).
- **DA-A12 - The cache as source of truth.** Data that exists only in a cache - behind eviction, expiry, or a rebuild that never re-reads the backing store - is data that can silently vanish. Remedy: the backing store owns truth and the cache is disposable by construction - prove it by deleting the cache in rehearsal and verifying the system repopulates correctly.

# 7. Data Quality and Governance

Data fails differently from services: a failing service says so, while a failing dataset keeps answering - confidently, and wrong. **DA-P9** imports reliability's discipline (specify, measure, own) into that asymmetry; **DA-G22** automates the assertions that catch corruption while it is still small; **DA-G23** records lineage so impact analysis is answerable; and the provisions extend Vol 3's classification and least-privilege rules to every copy, cache, and analytical extract. **DA-A6** names the endpoint of neglect: decision-bearing data whose only implementation is one analyst's laptop.

- **DA-P9 - Data quality is specified, measured, and owned like service reliability.** Consumers receive data with declared completeness, freshness, and correctness expectations - not vibes.
- **DA-G22** Critical datasets carry automated quality assertions (row counts in expected ranges, nullability of key fields, referential spot checks, freshness SLAs) that alert on violation; silent corruption is the worst failure class in data systems.
- **DA-G23** Lineage is recorded for derived data: what sources, what transformations, what version of logic produced this dataset - so impact analysis ("what breaks if this column changes?") is answerable (CH-P2 contracts at the data boundary).
- **DA-G37** Datasets consumed by other systems carry a versioned contract - schema, semantics, quality expectations, and change policy - governed like any API (SE-G15/SE-G16 applied to data): breaking changes to a consumed dataset follow the compatibility discipline of DA-G11, because a schema is a contract even when the consumer is a nightly job nobody remembers writing.

The two guardrails are ordered: assertions (**DA-G22**) say *that* a dataset is wrong; lineage (**DA-G23**) says *why* and *what else* is affected. Without lineage, every assertion failure is investigated from scratch and every upstream schema change surprises every consumer; together they convert silent corruption - the worst failure class in data systems - into a pageable event with a known blast radius. A representative failure shows the difference: an upstream team renames a column, a downstream aggregation silently receives nulls and reports zeros, and a month later a finance review asks why the numbers dropped. With nullability and freshness assertions the failure pages within hours; with lineage, the list of affected consumers is already written down.

- Classification precedes copying: regulated data entering analytics, caches, or AI contexts follows the handling rules of its class (SC-G17, SC-G31); pseudonymization is the default for analytical copies (CH-G9).
- Access to data is granted per purpose with review; broad read access is the quiet enabler of most data incidents (SC-P4 least privilege applied to data).
- **DA-A6 - The undocumented dashboard dataset.** A derived dataset feeding decisions, whose logic lives in one analyst's laptop. Remedy: lineage (DA-G23) and ownership (DA-G1) for anything decision-bearing.

# 8. Agent Adherence Checklist

- [ ] DA-C1 New/changed stores have owner, environment isolation, and migration process noted (DA-G1, DA-G2).
- [ ] DA-C2 Schema changes follow expand-migrate-contract; no breaking change in one step (DA-G19).
- [ ] DA-C3 Constraints: primary keys, foreign keys with deliberate cascade rules, nullability decisions, and enum domains enforced by the engine where relational (DA-G7, DA-G8, DA-G9, DA-G10).
- [ ] DA-C4 New queries have supporting indexes verified by plan review; no unindexed foreign keys introduced (Section 3.2).
- [ ] DA-C5 NoSQL access-pattern map created/updated for new tables or query patterns; key design checked for hot spots (DA-G14, DA-G15).
- [ ] DA-C6 All queries bounded: no unbounded scans; pagination or keyset bounds present (DA-G18).
- [ ] DA-C7 Transactions and concurrency: isolation level and optimistic/pessimistic choice stated for new invariants (DA-G12, DA-G13).
- [ ] DA-C8 Money uses exact types; timestamps UTC; identifiers never recycled (Section 3.2).
- [ ] DA-C9 Backups/restores verified for affected stores; RPO/RTO statements still true (DA-G5, DA-G6).
- [ ] DA-C10 New caches/materialized views have invalidation, bounds, and freshness monitoring (DA-G21, Section 6).
- [ ] DA-C11 Data quality assertions added/updated for changed critical datasets (DA-G22).
- [ ] DA-C12 Regulated data handling verified before new copies, caches, or AI-context exposure (SC-G17, CH-G9).

# 9. Extensibility and Cross-References

- New storage paradigms (multi-model stores, embedded engines, lakehouse formats, specialized vector/graph hybrids) extend Sections 3-4 additively: every store gets an access-pattern map, an integrity plan, an operational contract, and a migration story - the philosophy boundary (invariant-first vs access-pattern-first) is the constant.
- **Cross-references:** connection/timeouts in code - Vol 1; stateful infrastructure and backup - Vol 4; evented data propagation and outbox - Vol 6; embeddings and RAG stores - Vol 7; data ownership and integration architecture - Vol 8; operational delivery and backup drills - Vol 9; data-related quality gates - Vol 10; UI-facing data contracts - Vol 11; data protection - Vol 3.
