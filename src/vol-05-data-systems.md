# 1. Scope

This volume governs databases and data: operational support for data stores, relational modeling, NoSQL access-pattern modeling, caching, data quality, and governance. It is store-agnostic; relational engines, document stores, key-value stores, wide-column stores, graph databases, and vector stores are representative instances of two modeling philosophies - **model around invariants and relationships** (relational) and **model around access patterns** (NoSQL).

- The central decision of this volume: **relational for integrity-first domains, NoSQL for scale-and-access-first domains - chosen by access pattern and integrity needs, not by fashion.** Many systems legitimately use both, each where it fits.
- Pairs with **Vol 1** (code-level data access and N+1 patterns), **Vol 4** (stateful placement and backup), **Vol 6** (events and streams as data), **Vol 3** (data protection and classification).

# 2. Database Operational Support

## 2.1 Lifecycle and Ownership

- **DA-P1 - A database is a production service, not a filing cabinet.** It has an owner, an SLO, monitoring, a change process, and a failure plan - the full operational contract of Vol 4, Section 8.
- **DA-G1** Every database (including those inside managed services) has a named owner, an environment-isolation model, and a documented schema-change process.
- **DA-G2** Schema migrations are versioned, reviewed, tested code, applied by pipeline, with a documented backward-compatibility strategy (Section 5.2) - never hand-edited in production.
- **DA-G3** Connections are pooled, bounded, and instrumented: every service declares its pool size and timeout budget; connection storms are a designed-against failure mode (Vol 4, IR-G27).
- **DA-G4** Query workloads are monitored for slow queries, lock contention, and resource saturation; slow-query review is routine, not emergency work.
- Provisioning and sizing are recorded in IaC with capacity rationale; growth projections are revisited on cadence (Vol 4, IR-G21 headroom).

## 2.2 Backup, Recovery, and Continuity

- **DA-G5** Backups are scheduled, encrypted, access-controlled, and **restore-tested on a recurring cadence**; a backup that has never been restored is a rumor (SC-G42, Vol 4 IR-G38).
- **DA-G6** RPO/RTO are stated per store and verified by drill; replication lag is measured and factored into the RPO claim.
- Point-in-time recovery is enabled where the engine supports it; destructive operations (bulk updates, drops) run behind safeguards: transaction scoping, row-count assertions, dry-run plans, and a mandatory review for production.
- **DA-A1 - The untested restore.** Backup jobs green for years; the first real restore fails. Remedy: DA-G5 cadence, automated restore verification into a sandbox.

# 3. Relational Modeling

Relational modeling is the discipline of representing the domain's entities, relationships, and - above all - invariants in a schema the engine can enforce.

## 3.1 Principles

- **DA-P2 - The schema is the contract of truth.** Constraints, keys, and normalization encode what the business guarantees; application code that re-implements what the schema could enforce is duplicated logic and drift risk.
- **DA-P3 - Normalize for integrity; denormalize deliberately for performance.** Start normalized (third normal form as a default discipline); denormalize only with a measured reason, an update strategy, and an owner for the redundancy.
- **DA-P4 - Model the domain, not the current UI.** Screens change quarterly; entities and their invariants persist for years.

## 3.2 Guardrails

- **DA-G7** Every table has a declared primary key; natural keys are identified and protected by unique constraints; surrogate keys may coexist but never replace the uniqueness guarantee.
- **DA-G8** Foreign keys with explicit referential actions (cascade rules chosen deliberately) for all real relationships; the engine, not the codebase, is the guarantor of reference integrity.
- **DA-G9** Nullability is a decision: columns are NOT NULL unless "absent" is a real domain state; nullable columns that semantically mean "not applicable yet" are modeled as such (status, dates) instead of sentinel values.
- **DA-G10** Enumerated domains (types, statuses) are enforced by check constraints, lookup tables, or engine-native enums - not by application folklore.
- Money, quantities, and measurements use exact or appropriate types (numeric types for money; never floats for currency); identifiers are stable and never recycled.
- Temporal modeling: instants stored in UTC (SE-G10 restated at rest); events that happened once are immutable (append-ledger or event rows), corrections are new rows, not mutations, where auditability matters.
- **DA-G11** Schema changes preserve compatibility with running code (Section 5.2); constraints added to existing data are backfilled and verified in staging with production-shaped data.
- Access paths: indexes are designed from actual queries (and their plans), documented with their purpose, and reviewed for removal when queries change; unindexed foreign keys and columns are found by review, not by outage.
- **DA-A2 - The god table.** One table accumulating heterogeneous meanings with type-flag columns. Remedy: model the specialization honestly (subtypes, related tables) or split by lifecycle.
- **DA-A3 - Object-relational impedance overcorrection.** Wrapping every interaction in exotic abstraction layers until the engine's strengths (set operations, constraints, transactions) are unusable. Use the engine; map pragmatically.

## 3.3 Transactions and Concurrency

- **DA-G12** Multi-statement invariants run inside transactions with the isolation level chosen for the invariant (and its documented anomalies); long-running transactions are treated as an operational hazard - keep them short, or move the work out (Vol 6 sagas).
- **DA-G13** Concurrent-update safety is explicit: optimistic concurrency (version columns) by default for application-facing updates; pessimistic locking only for short, bounded critical sections, with deadlock analysis done, not assumed away.
- Idempotent writes (SE-G11, Vol 1) are implemented at the data layer where possible: natural idempotency keys, upsert semantics with conflict handling stated.

## 3.4 Naming Conventions (Relational)

Schema names are contracts (AR-G3): they are read far more often than they are written, and renaming is expensive - so the standard is documented once and applied everywhere, with engine-specific syntax adapted but the discipline kept.

- **DA-G24** One organizational standard governs all relational naming. Representative form: tables are plural snake_case naming entities (`orders`, `order_lines`); columns are singular snake_case attributes (`total_amount`); primary keys are `id` or `<entity>_id`, applied consistently per store; foreign keys are `<referenced_entity_singular>_id` (`customer_id`); booleans are predicate-prefixed (`is_active`, `has_discount`); temporal columns end `_at` for instants and `_date` for calendar dates; constraints and indexes follow `<type>_<table>_<columns>` patterns (`uq_orders_customer`, `ix_orders_created_at`, `ck_orders_status`, `fk_order_lines_orders`).
- **DA-G25** Names carry domain meaning, not system origin: no undocumented abbreviations (SE-G36 analog), no type encodings, no engine-reserved words as identifiers; the domain-vocabulary rule (SE-G34, Vol 1) extends to schema - code, contracts, and database speak the same business language, with any translation documented at the access layer.
- **DA-G26** Renames follow contract-deprecation discipline (SE-G16): consumer usage is evidenced first (CH-G8), compatibility views bridge coordinated migrations, and "nothing reads it" claims are verified against actual access logs, not assumption.
- **DA-A7 - The cryptic schema.** `tbl_cs_amt_xref`-style names surviving decades because "everyone knows". Remedy: DA-G24 standard for new objects plus view-layer compatibility for gradual renaming (SE-L6 cadence at schema level).

## 3.5 Third Normal Form in Practice

Normal forms are integrity machinery: each eliminates a class of update anomaly. Practically, 3NF means every non-key attribute depends on **the key, the whole key, and nothing but the key** - 1NF removes repeating groups, 2NF removes partial dependencies on composite keys, 3NF removes transitive dependencies between non-key attributes.

- **DA-G27** Transactional (OLTP) schemas default to 3NF; every deviation is a recorded denormalization decision with reason, owner, and update path (DA-P3 formalized as practice, enforced at schema review).
- **DA-G28** 1NF violations are defects: repeating groups (comma-separated values, JSON arrays modeling entities, `note1`/`note2` columns) hide cardinality from the engine, break referential integrity, and force linear scans - model the many-side as its own relation. Store-native structured types (JSON columns) are permitted only deliberately: for genuinely schemaless extension attributes, documented per column with access rationale - never as the default design dump.
- **DA-G29** 2NF check wherever composite keys exist: attributes depending on only part of the key move to the entity that key part describes (line-item facts belong to lines, not order headers).
- **DA-G30** 3NF check on non-key dependencies: attributes determined by another non-key attribute (`city` determined by `zip_code`; `product_name` determined by `product_id`) live in their owning entity - leaving them in place forks every update across rows.
- Derived values (totals, counts, balances) are either engine-computed (views, generated columns) or deliberately denormalized with DA-P3 update discipline and reconciliation checks - never half-derived. History requirements ("value as of" questions) are met with designed temporal or history structures, not overloaded flags.
- **DA-A8 - The 3NF cargo cult.** Applying transactional normalization ritually to read/reporting schemas where star-schema denormalization is the correct shape. Normalization serves integrity-critical truth; read models follow Section 6.
- **DA-A9 - JSON-everything.** A relational schema that is mostly untyped JSON blobs, abandoning constraints (DA-G8) and planner statistics. Remedy: DA-G28 deliberate-use rule; model entities as relations, keep structured types for bounded extension attributes.

# 4. NoSQL Modeling (Access-Pattern First)

NoSQL stores trade some of the engine's general-purpose querying and integrity enforcement for scale, availability, and flexible shape. The modeling discipline compensates by designing around *how data is read and written*.

## 4.1 Principles

- **DA-P5 - Design tables from queries, not from entities.** Enumerate the real access patterns (what is read, how often, with what keys, at what scale) first; then design items/keys/indexes so each pattern is a single, efficient operation.
- **DA-P6 - The application owns integrity that the store will not.** Without engine-enforced foreign keys and joins, cross-entity consistency becomes an application responsibility: design it, test it, and monitor it (or select a store that enforces what you cannot afford to manage).
- **DA-P7 - Duplication is a feature with a maintenance cost.** Denormalize for read efficiency knowingly; every duplicated attribute has a documented update path (single-writer discipline, event-driven propagation - cross Vol 6 - or read-time reconciliation).

## 4.2 Guardrails

- **DA-G14** Every table/collection has a documented access-pattern map: the queries it serves, the key design serving them, expected scale, and hot-key analysis - kept current as the product evolves.
- **DA-G15** Key design avoids pathological hot spots (monotonic leading keys, celebrity-partition skew); when skew is inherent, use salting/sharding keys deliberately and document the trade-off.
- **DA-G16** Item sizes are budgeted: large blobs belong in object storage with references, not inline; documents that grow unboundedly are a designed-against defect (list attributes get bounds).
- Sparse indexes and secondary structures are bounded in number and reviewed for write-cost impact; every index earns its maintenance price (SE-P7 budgeting applied to storage).
- **DA-G17** Cross-entity transactions use the store's native multi-item capabilities where provided; where not provided, consistency across entities is achieved by designed patterns (single-partition grouping, event propagation with reconciliation, or a relational subsystem for the invariant) - never by hope.
- **DA-G18** Query patterns are whitelisted in the data-access layer: ad-hoc scans and unbounded queries are prohibited in service code (they are the classic NoSQL cost-and-latency incident).
- **DA-A4 - The relational mindset ported wholesale.** Designing a document store with fully normalized entities plus application-side joins, collecting the costs of both worlds. Pick the philosophy deliberately per store.
- **DA-A5 - The everything-in-one-table KV.** A single mega-table with undocumented polymorphic keys, unqueryable by anyone but its authors. Remedy: DA-G14 access-pattern map as the entry ticket to schema review.

## 4.3 Choosing Within NoSQL

- Key-value / cache: point reads/writes at extreme scale; simple TTL semantics.
- Document: self-contained aggregates, evolving shape, read-by-identifier or by a few indexed attributes.
- Wide-column: high write throughput, time-series-ish or sparse rows, range scans by composite keys.
- Graph: relationship traversal is the dominant query; model edges as first-class.
- Vector: similarity search over embeddings (Vol 7); treat dimensionality, distance metric, and index type as performance-critical schema decisions.
- The choice is per-subsystem, recorded with the access-pattern map and the integrity plan (DA-P6), and revisited when access patterns shift (CH-P6 reversibility).

## 4.4 Naming Conventions (NoSQL)

- **DA-G31** Collections and key-spaces follow the same organizational standard as relational (DA-G24): plural snake_case entity names from the domain vocabulary; attributes singular snake_case. The name encodes the entity; the access-pattern map (DA-G14) encodes the access - the pair is the documentation.
- **DA-G32** Key and identifier attribute names are uniform and documented (`id` vs `<entity>Id`); partition and sort key names state their semantics (`customer_id`, `order_date`) because they are the access pattern made visible (DA-G15); composite key construction follows one documented ordering convention.
- **DA-G33** Index and secondary-index names state the query they serve (`gsi_orders_by_customer`) and are removed when the query retires - the access-pattern map is the audit trail (DA-G14, DA-G18).
- **DA-A10 - The polymorphic junk drawer.** One collection named `data` holding every entity behind a type field. Remedy: DA-G31 vocabulary alignment, split by entity and lifecycle, access-pattern map as the entry ticket to schema review (DA-A5 companion).

## 4.5 NoSQL Operational Best Practices

- **DA-G34** Design reads first, then bound writes: prefer single-partition item design; one logical query maps to one index or one key expression - fan-out gathers in request paths are prohibited in service code (DA-G18 at design level).
- **DA-G35** Lifecycles are modeled deliberately: TTLs for expiring data (sessions, tokens, event copies) set per collection; orphan-reference behavior (referenced item deleted, referrer persists) is handled by designed propagation (Vol 6 events) or documented read-time tolerance rules.
- **DA-G36** Consistency is tuned per access pattern: stores with tunable consistency declare the setting per pattern in the access-pattern map; unexamined platform defaults are prohibited for Tier 0 paths. Backup/PITR capability and multi-region posture are part of the map's review cadence (DA-G5, IR-G21).
- **DA-A11 - The hot-partition surprise.** Maps built once, traffic shifts, throttling reveals the skew. Remedy: DA-G14 map reviews on cadence plus continuous skew monitoring (DA-G15).

# 5. Schema Evolution and Data Migration

- **DA-P8 - Schema and data evolve continuously and reversibly.** The schema is code (DA-G2); migrations are engineered changes with rehearsal and rollback.
- **DA-G19** Expand-migrate-contract is the default pattern for breaking changes: add new structure alongside old, migrate data with verification (counts, checksums, sampled correctness), switch reads and writes, then remove the old - each step deployable and revertible (CH-A2 avoided at the schema level).
- **DA-G20** Migrations are rehearsed against production-shaped data volumes; a migration that takes three hours in staging takes nine in production - plan the operational window, locks, and replication lag accordingly.
- Data backfills are resumable and rate-limited; they carry progress instrumentation and abort criteria (Vol 4, IR-G27 backpressure analog).
- Deprecating data: retention decisions are executed technically (TTLs, lifecycle policies) and recorded with the compliance rationale (SC-G19, CH-G9).

# 6. Caching and Data Presentation Layers

- **DA-G21** Caching follows Vol 1, Section 6.3 in full: explicit invalidation, TTLs, size bounds, stampede protection; at the data layer, add coherence rules - which store version a cache entry represents, and how invalidation propagates after writes.
- Write-through vs. write-behind vs. read-through is a per-cache decision with a stated consistency tolerance; "the cache is eventually consistent" is a designed property with a bounded window, not an accident.
- Materialized views / read models: treat as derived data with an owned refresh strategy (incremental where possible), monitored freshness, and a rebuild procedure (they are caches with a longer memory).

# 7. Data Quality and Governance

- **DA-P9 - Data quality is specified, measured, and owned like service reliability.** Consumers receive data with declared completeness, freshness, and correctness expectations - not vibes.
- **DA-G22** Critical datasets carry automated quality assertions (row counts in expected ranges, nullability of key fields, referential spot checks, freshness SLAs) that alert on violation; silent corruption is the worst failure class in data systems.
- **DA-G23** Lineage is recorded for derived data: what sources, what transformations, what version of logic produced this dataset - so impact analysis ("what breaks if this column changes?") is answerable (CH-P2 contracts at the data boundary).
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
