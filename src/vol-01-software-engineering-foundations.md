# 1. Scope

This volume governs the daily craft of software engineering: writing, structuring, reviewing, debugging, and tuning code. Its rules are language-agnostic; where a language offers a specific mechanism (exceptions, optionals, async), apply the principle through that mechanism.

- Pairs with **Vol 2** for anything involving third-party dependencies, **Vol 3** for security-relevant code, **Vol 4** for how the artifact is built and run, **Vol 8** for the system-level structural decisions that sit above code-level design, and **Vol 0** for precedence and the agent protocol.
- The **twelve-factor** methodology (Section 7) is treated as the baseline contract for cloud-native services, reinterpreted for modern platforms.

# 2. Writing Code

## 2.1 Clarity and Structure

Code is written once and read for years - by reviewers, maintainers, debuggers, and increasingly by agents - so readability is an economic property, not a stylistic preference (CH-P1). The statements here set the stance (SE-P1, SE-P2), draw hard boundaries around unit scope, dead code, comments, and complexity (SE-G1 through SE-G4), and name the two recurring ways clarity dies (SE-A1, SE-A2). Skip them and the cost does not disappear; it is paid by every later reader, with interest, at every change.

- **SE-P1 - Optimize for the reader.** Code is read far more often than written. Prefer the version that is easiest to understand, verify, and change - even when it is longer.
- **SE-P2 - Naming is design.** Names reveal intent. A name that requires a comment to explain is the wrong name.
- **SE-G1** A unit (function, method, class, module) does one thing at one level of abstraction. Mixing orchestration with detail in the same unit is a defect.
- **SE-G2** No dead code, commented-out code, or debug scaffolding reaches mainline. Version control is the archive.
- **SE-G3** Comments explain **why** (constraints, trade-offs, links to decisions), never narrate **what**. A comment that contradicts the code is a defect; fix either the code or the comment.
- **SE-G4** Respect complexity budgets: keep nesting shallow (about three levels), keep cyclomatic complexity per unit modest (single digits), and replace nested conditionals with table-driven or polymorphic designs when they grow.
- **SE-L1** Prefer standard-library and language-idiomatic solutions over custom frameworks and clever reinterpretations of basic constructs.
- **SE-A1 - Clever one-liners.** Dense expressions that save lines but cost comprehension. Rewrite for clarity; benchmark only if measurably hot.
- **SE-A2 - God objects and kitchen-sink modules.** Units that accumulate unrelated responsibilities until change becomes dangerous. Split along the seams of change.

## 2.2 Functions and Interfaces

Every function is a contract in miniature: the signature is the promise, the body is the implementation, and callers pay for every ambiguity. The rules here push state and behavior to the edges of the signature - explicit inputs (no mode flags), value-returning designs, short parameter lists - because the defects that are hardest to see live in the parts of a unit its signature does not declare: hidden globals (SE-G5), implied modes, and side effects nobody agreed to. Section 3 scales the same discipline up to interfaces consumed across team and service boundaries.

- Make every input explicit; avoid boolean "mode flags" that hide two functions in one signature.
- Prefer returning values to mutating hidden state; isolate side effects to named edges of the system.
- Keep parameter lists short; group related values into domain types rather than long primitive lists.
- **SE-G5** Units do not read or write global mutable state. Where a language makes this unavoidable, the access is wrapped, documented, and single-purpose.

A representative instance of the mode-flag defect, before and after the fix:

```
// One signature hiding two behaviors - every caller must read the body to know what "true" means:
generateReport(rows, /* summaryOnly */ true)

// Two honest signatures - intent is stated at the call site, each path is independently testable:
generateFullReport(rows)
generateSummaryReport(rows)
```

## 2.3 Errors and Failure

Failure is not an exceptional condition to be wished away; it is a design material. The question the statements here answer is where failures are caught and what each layer does with them: invalid input is rejected loudly at the boundary (SE-P3, SE-G6), context travels with the error (SE-G7), nothing is swallowed silently (SE-G8, SE-A10), and absent values are modeled as values rather than as errors or untyped nulls (SE-G9). The trajectory these rules prevent is CH-A3, the silent failure: a system that keeps running while corrupt, converting a small defect into an unrecoverable data problem.

- **SE-P3 - Fail fast at boundaries, recover gracefully inside.** Reject invalid input immediately with actionable messages; inside the system, translate failures into safe degradation rather than corruption.
- **SE-G6** Validate every external input - user, network, file, message, model output - at the boundary where it enters: presence, type, range, format, and authorization (CH-G4).
- **SE-G7** Errors carry context: what failed, where, and why - sufficient for diagnosis without reproducing the fault. Never leak secrets or personal data through error messages (Vol 3).
- **SE-G8** No silent swallowing. Every caught error is handled meaningfully, wrapped with context and re-raised, or deliberately translated - never discarded.

Handle, propagate, or translate - the three legal dispositions of a caught failure - map onto SE-P3's geography: handle inside the system where a meaningful answer exists, propagate up to a layer that can decide, translate at boundaries that would otherwise leak implementation detail. Choosing none of the three is the SE-A10 pattern, and Section 5 pays its bill: every swallowed error becomes a diagnosis with the cause deleted.

- **SE-G9** Model optionality explicitly (idiomatic option types, sentinel values defined once) instead of returning untyped nulls across boundaries.
- **SE-A10 - Catch-and-log-and-continue.** A catch block that logs and proceeds converts a failure into a mystery. Decide: handle, propagate, or abort.

## 2.4 Time, State, and Concurrency

Two properties of the physical world corrupt otherwise correct code: clocks drift and lie, and state changes concurrently. This section governs both. The time rules (SE-G10) keep stored and transmitted instants comparable and precise; the closing rule keeps ordering decisions off wall-clock readings. The concurrency rules keep shared mutable state rare and, where it exists, disciplined (SE-G12). Between them sit the two realities of distributed operation that every caller must design for: retries (SE-G11, hence idempotency) and slow or dead dependencies (SE-G13, hence timeouts). These are the defects that reproduce once a week in production and never on a laptop - the intermittent faults Section 5.1 warns about - which is why the rules are guardrails rather than guidelines.

The clock vocabulary behind these rules, and what each kind may safely be used for:

| Clock kind | What it measures | Safe uses | Unsafe uses |
| --- | --- | --- | --- |
| Wall clock (UTC) | Civil time on a shared reference | Timestamps for display, audit, and scheduling | Measuring elapsed time; ordering concurrent events |
| Monotonic clock | Elapsed time since an arbitrary origin | Timeouts, benchmarking, rate limiting, elapsed durations | Human-meaningful timestamps; comparison across machines |
| Logical clocks and version counters | Happens-before relationships between events | Ordering concurrent writes, conflict detection | Anything a human reads as a date |

SE-G10's UTC rule governs the first row; the section's closing rule is an assertion about the third - only happens-before evidence supports ordering claims that matter.

- **SE-G10** Store and transmit instants in UTC with explicit precision; convert to local time only at presentation. Store durations as exact values, not calendar guesses.
- **SE-G11** Every externally triggered operation is idempotent or protected by an idempotency key, because retries are a fact of distributed life (reinforced in Vol 5, Vol 6, Vol 7).
- **SE-G12** Minimize shared mutable state. Prefer immutable data and message passing; when shared state is unavoidable, one documented locking discipline governs it, and lock ordering prevents deadlock.
- **SE-G13** Every outbound call - network, queue, lock, subprocess, model - carries a timeout and, where sensible, a retry policy with backoff and jitter (cross EV).
- **SE-G45** Cancellation is a first-class path, not an afterthought: every operation that can outlive its caller's interest defines what cancellation means - what completes, what rolls back, what is orphaned - and in-flight work is cleaned up when its caller goes away: leases and locks released, partial writes reconciled or marked, callbacks and listeners detached, spawned work cancelled or adopted. Process shutdown (factor 9) is the coarse case; per-operation cancellation is the discipline that keeps the coarse case survivable.
  *Micro-case: a caller takes a lease, starts a long operation, and dies mid-operation - crash, cancellation, lost connection. The answer was decided before the operation started: the lease carries a TTL so it expires without its holder, the partial write lands in a state the next caller can detect and finish or discard, and nothing waits on a heartbeat that will never come.*
- Treat clocks as unreliable: never derive security decisions from wall-clock ordering alone; use logical clocks or versioned writes when ordering matters.

## 2.5 Logging and Diagnostics in Code

Logs are the contract between the code that fails and the people who diagnose it later (CH-P4): Section 5.2 consumes them, so their structure is decided here. Structured events with correlation identifiers make one request followable across every boundary it crosses; the level discipline keeps verbosity from becoming a performance tax (SE-L2, with the cost mechanism detailed in Section 6.2's hidden-I/O entry). What logs must never contain - secrets, raw personal data - is owned by Vol 3 and CH-G9; this section's contribution is the shape that makes those prohibitions enforceable.

- **SE-G14** Emit structured, leveled logs at boundaries and significant decisions, carrying correlation identifiers end to end. Logs contain no secrets and no raw personal data (Vol 3, CH-G9).
- **SE-L2** Debug-level logging must be cheap when disabled (level checks or sampling) so verbosity never becomes a performance tax (Section 6).

## 2.6 Clean Code Practice

Clean code is code that communicates: its structure mirrors the domain, its intentions are legible, and its tests and errors tell the truth. These practices operationalize Section 2.1-2.5 into daily discipline; they are language-agnostic and enforced primarily by review and automated analysis (SE-G27, AR-G7).

- **SE-P9 - Clean code is a collaboration cost decision, not an aesthetic one.** Every unit written is read by reviewers, maintainers, debuggers, agents, and auditors; cleanliness is measured in the cost of those readings (CH-P1 given teeth).
- **SE-G28** Functions do one thing, handle one abstraction level, and are as short as that allows; extraction is guided by the seam of change and reuse, not by line-count quotas (SE-G1 applied).
- **SE-G29** Command-query separation: a unit either performs an action with side effects or returns data - never both under one name; state changes are visible at the type/signature level where the language allows.
- **SE-G30** No defensive bloat: dead parameters, unused flags, speculative generality ("we might need it someday") are removed; generality is added when the second use case arrives (CH-A7 at code level).
- **SE-G31** Guard clauses over nesting: validate-and-return early so the main path reads flat; deeply nested conditionals are restructured before extension, not after (SE-G4 applied at statement level).
- **SE-G32** Comments carry intent, constraints, and links to decisions - never change-history narration (version control owns history), never apologia for convoluted code; a "this is confusing" comment without a cleanup plan is accepted debt with an expiry (SE-P8).
- **SE-L3** Keep the inner loop of iteration tight: prefer small commits that leave the code working, run the fast test suite locally before push, and treat lint/format/analyze output as blocking rather than advisory (QA-G16 commit gate mirrored locally).
- **SE-L4** Structure for testability by default: dependency injection at boundaries, pure logic separated from I/O shells, seams where time/randomness/network enter (Vol 1, Section 4 determinism) - code hard to test is code hard to change.
- **SE-A5 - Lava flow.** Layers of past compromises nobody understands well enough to remove, preserved out of fear. Remedy: characterization tests around the region (Vol 1, Section 4), then small behavior-preserving extractions (SE-G26) until the structure is legible again.
- **SE-A6 - Comment-supported complexity.** Long prose comments justifying convoluted logic instead of restructuring it. Remedy: rewrite the logic; if truly unavoidable, record why in a decision reference, not an apology.

One interlock with Vol 0: SE-G27 permits review by a qualified agent that did not author the change, but the authority is delegated and the accountability is not (CH-P12) - a human defines the policy that allows agent review, and Tier 0-1 changes keep their human approval. The agent can hold the pen; it cannot hold the accountability.

## 2.7 Naming Conventions

Names are the primary interface of code: the densest documentation we write and the cheapest to keep accurate. Conventions below are universal; language-community style guides (PEP 8, gofmt idioms, and equivalents as representative instances) govern casing and formatting details and always win inside their ecosystems.

- **SE-G33** Names describe purpose, not type or mechanism: `invoiceTotal`, not `invoiceInt`; `activeUsers`, not `userList2`. A reader of the name should predict the behavior without reading the body.
- **SE-G34** Match the domain vocabulary exactly: one concept = one term across code, tests, documentation, and schema (if the business says "settlement", the code does not say "payout"); the ubiquitous-language discipline of Vol 8, Section 5.2 applied at identifier level.
- **SE-G35** Consistent grammatical patterns: functions/methods read as verbs (`calculateTax`, `isEligible`), booleans as predicates, variables as nouns, classes/modules as the things they model; async operations and their results are visibly distinguished where the language does not enforce it.
- **SE-G36** Abbreviations are banned except domain-standard ones with a documented glossary entry; a name that needs expansion to be understood is spelled out (CH-A4 applied to identifiers).
- **SE-G37** No encodings in names: no hungarian prefixes, no type suffixes, no scope markers - the type system and IDE carry that information; exceptions (test names, interface conventions of a language community) follow that community's rules.
- **SE-G38** Test names state behavior and expectation: `rejects_expired_tokens`, not `test1`; the test name is the executable specification's title (SE-P5 applied to naming).
- **SE-G39** Boundary identifiers align with contracts: API field names, event names, queue names, and schema names match their published contracts exactly - internal aliases may exist, but the contract-visible name is stable and governed (SE-G15, SE-G16).
- **SE-L5** Boolean naming carries polarity: prefer `isX`/`hasX`/`canX` and positive phrasing (`isValid`, not `isNotInvalid`) so conditionals read naturally; double negatives in conditions are restructured (SE-G31 companion).
- **SE-L6** Rename ruthlessly and cheaply: when understanding of a concept improves, rename via tooling in a dedicated, behavior-preserving change (SE-G26); names that lag behind the design are technical debt in documentation form.
- **SE-A7 - The name-rot codebase.** Several names for one concept, drifting since inception, forcing every reader to build a mental translation table. Remedy: SE-G34 vocabulary alignment plus SE-L6 rename cadence; glossary links in the service front-door document (AR-G8).

# 3. API and Contract Design

Every interface another party consumes - an HTTP API, a library, an event schema, a CLI, a tool an agent calls - is a promise made in writing or a promise made in assumptions, and the second kind is how coupling is born. This section governs the written kind (CH-P2 applied at the interface scale): SE-P4 and SE-G15 require the contract to exist as a schema with documentation, examples, and a version; SE-G16 governs how the contract may change without ambushing consumers; the pagination, idempotency, and error-model rules define the ergonomic baseline consumers build against; SE-A11 and SE-A12 name the two shapes of contract decay. The failure trajectory is familiar: an undocumented assumption holds until the day an internal refactor changes it, and every consumer discovers the contract that never existed.

- **SE-P4 - Explicit contracts over implicit assumptions.** Any interface another party consumes - HTTP API, library, event schema, CLI, or tool exposed to an agent - declares its inputs, outputs, errors, limits, and lifecycle.
- **SE-G15** Public contracts ship with a schema, documentation, executable examples, and a version. Undocumented behavior is not part of the contract and must not be relied upon.
- **SE-G16** Breaking changes require a version change, a documented migration path, and a sunset window; consumers are notified, not surprised.
- Design lists for pagination by default; unbounded collection endpoints are an anti-pattern.
- Make idempotency semantics explicit per operation (safe / idempotent-keyed / at-most-once) - consumers build retries against this contract.
- Return a consistent error model: machine-readable code, human-readable message, stable structure for automation.
- **SE-A11 - Contract leakage.** Internal storage models exposed directly as API models, coupling consumers to implementation. Translate at the edge.
- **SE-A12 - Chatty interfaces.** APIs that require many small calls to assemble one logical answer. Offer coarse-grained operations for the common cases.

Contract stability is a correctness and operability concern, not a courtesy: shortening a sunset window to land a refactor faster trades velocity against higher rungs of the precedence ladder (Vol 0, Section 3.1) and is decided there, with a record - never unilaterally in a review. SE-G16 fixes the obligation (version change, migration path, sunset window); the concrete technique - dual-running versions, deprecation signals, consumer tracking - is a per-contract engineering choice made once and documented, not renegotiated per release.

# 4. Testing and Verification

Tests are where this volume's other sections get verified: a contract (Section 3) is only as real as the tests that hold it, and a refactor (Section 8) is only safe if something detects the behavior it changed. SE-P5 states the stance - tests are the executable specification, so untested behavior is unspecified - and the bullets that follow shape the portfolio (delegated in detail to QA-G2, Vol 10), enforce determinism, and protect the suite from its own two failure modes: suites that break when the implementation moves (SE-G20) and suites whose red becomes wallpaper (SE-G18). The trade-off every suite lives inside is feedback speed against coverage depth; the pyramid resolves it by spending unit-test speed on breadth and end-to-end cost on critical journeys only - it never resolves it by deleting the critical journeys.

- **SE-P5 - Tests are the executable specification.** If behavior matters, a test states it. Untested behavior is unspecified behavior.
- Keep the test portfolio shaped like a pyramid: many fast unit tests, focused contract tests at true boundaries, fewer integration tests, a thin end-to-end layer for critical journeys (canonical portfolio statement: QA-G2, Vol 10).
- Tests are deterministic; randomness is seeded, time is injected, networks are faked at contract level.
- Test data is built through named builders or factories; shared mutable fixtures are avoided.
- **SE-G17** Every defect fix ships with the regression test that would have caught it.
- **SE-G18** Flaky tests are quarantined within one day and fixed or deleted within one iteration; a red-but-ignored suite trains everyone to ignore red.
- **SE-G19** Coverage is a smoke detector, not a target: no vanity percentage goals; critical paths, error paths, and boundaries must be covered.
- **SE-G20** Tests assert observable behavior - inputs to outputs, state transitions, emitted events - not internal implementation details, so refactoring does not shred the suite.
- **SE-G46** Regions too poorly understood to change safely are pinned by characterization tests before refactoring: current observable behavior is captured (golden masters where output is complex), the capture is verified against today's behavior, and structure then changes under the pin - the pin is deleted when the region is legible again (SE-A5's remedy as a standing practice; portfolio placement per QA-G2, Vol 10).
- Property-based tests where invariants exist (round-trips, ordering, idempotency); they find edge cases example tests miss.
- Contract tests guard every consumer-provider boundary; provider changes run consumer suites before release (cross Vol 6).

Two of these rules are where teams most often bargain: coverage (SE-G19) and flake (SE-G18). Coverage bargains fail quietly - a percentage target met by asserting nothing over critical paths - which is why the rule fixes the objects of coverage (critical paths, error paths, boundaries) and leaves the number unassigned. Flake bargains fail loudly but slowly: each tolerated red teaches the team to ignore red, and the suite's verdict decays to noise. Both bargains are velocity trades against correctness; they go through the ladder like any other (Vol 0, Section 3.1).

# 5. Debugging and Diagnosis

## 5.1 Method

- **SE-P6 - Diagnose before treating.** No fix without a hypothesis that explains the evidence; no hypothesis without reproduction or strong trace evidence.

The loop's order is the discipline: reproduction before hypothesis prevents explaining evidence that is not yet established, and the written prediction before each experiment keeps one variable per test - which is what separates diagnosis from SE-A13's shotgun debugging. Intermittent faults break the loop at its first step; the standard move is to make the nondeterminism explicit first (the bullet below), because a fault that cannot be reproduced on demand can still be cornered by instrumenting its conditions.

- Standard loop: **reproduce** (deterministically if possible) - **isolate** (bisect commits, inputs, or components) - **hypothesize** (write the prediction before the experiment) - **instrument** (one variable at a time) - **verify** (fix, then prove the fix addresses the cause) - **prevent** (regression test plus, where warranted, a monitor).
- Ask "what changed?" first; consult deploy history, config, and dependency diffs before theorizing.
- "It works on my machine" is data, not an answer: enumerate the differences (version, config, data, environment, time).
- For intermittent faults, suspect concurrency, caching, retries, and time; make the nondeterminism explicit before fixing.
- **SE-G21** Debugging artifacts - scratch logs, temporary code, disabled checks - never reach mainline (restates SE-G2 where it bites hardest).
- **SE-G22** Closure of a defect or incident requires a root cause or an explicitly documented best-known-cause with follow-up actions. "Fixed by restart" is a mitigation, not a diagnosis.
- **SE-A13 - Shotgun debugging.** Changing many things hoping one helps. Each change without a hypothesis adds noise to future diagnosis.
- **SE-A14 - Heisen-fix.** "Fixing" a race by adding a sleep. The fault is masked, not removed; it returns under load.

## 5.2 Observability-First Debugging

The reproduce step of Section 5.1 is only as fast as the telemetry behind it (CH-P4). These rules keep diagnosis grounded in evidence - logs for events, metrics for symptoms, traces for causality, correlated by request identifier - so the first instrument is the telemetry that already exists, not a new print statement. The observability stack itself (what is collected, retained, and alerted on) is Vol 4's territory; the guarded-endpoint rule keeps diagnostic power from becoming a production attack surface (Vol 3).

- Debug from telemetry before from guesses: logs for events, metrics for symptoms, traces for causality; correlate all three by request identifier.
- Instrument the suspicious path first; prefer structured events with context over scattered prints.
- Expose guarded debug endpoints or diag modes in non-production only; never in Tier 0-1 production without compensating controls (Vol 3).

## 5.3 Postmortems

A postmortem is where debugging becomes institutional memory: the investigation (Sections 5.1-5.2) produced facts, and this section decides what survives the incident. The blameless stance is a design choice, not politeness - people hide from blame, and hidden causes survive to recur. The record's fixed contents (timeline, impact, contributing factors, detection gap, remediation with owners) make incidents comparable across time, and the last rule closes the loop into the series itself (Vol 0, Section 3.4): when an incident revealed a missing or misleading rule, the rule gets fixed, not just the system.

- Blameless by design: examine systems and decisions, not people; a postmortem that names a culprit produces hiding, not learning.
- Record timeline, impact, contributing factors, detection gap, and remediation with owners and due dates; systemic fixes outrank individual heroics.
- Feed systemic fixes back into these principle documents when a rule was missing or misleading (Vol 0, Section 3.4).

# 6. Performance Engineering

## 6.1 Budgets Before Tuning

Performance work has a specific failure mode: optimizing what is measurable instead of what matters, and calling the result improvement. SE-P7 sequences the discipline - budgets first, measurement second, tuning third - and the guardrails make the sequence enforceable: no optimization lands without a demonstrated problem (SE-G23), and regressions beyond budget fail the build like functional failures do (SE-G24), which is the only reason budgets stay true after the quarter they were written. The budget's shape follows CH-P7: median and tail latency, throughput, memory, startup, and cost per unit of work, each with an owner. Tail figures carry special weight because user-perceived quality is governed by the worst requests, not the average one.

- **SE-P7 - Measure first; budget always.** Define budgets for latency (median and tail), throughput, memory, startup time, and cost per unit of work *before* optimizing; optimization without a budget target is decoration.
- **SE-G23** No optimization lands without a reproducible benchmark or trace demonstrating the problem and the improvement.
- **SE-G24** Performance regressions beyond budget fail the build, like functional failures.
- Profile under representative data and load; micro-benchmarks must prove they measure what they claim.

## 6.2 Common Root Causes

Work this list before exotic theories; it accounts for most real-world slowness.

- **Unbounded data access:** queries without limits, missing pagination, loading whole tables into memory.
- **N+1 access patterns:** one query per item in a loop; batch or prefetch instead.
- **Chatty networking:** many small synchronous calls where one batched or parallel call would do; account for serialization cost.
- **Synchronous fan-out:** serial calls to independent services; parallelize with bounded concurrency and timeouts.
- **Lock contention:** hot locks serializing what could be partitioned; shrink critical sections.
- **Allocation and GC pressure:** large temporary objects on hot paths; reuse buffers where the language makes it safe.
- **Wrong data structure:** linear scans where sets or maps belong; measure, then choose.
- **Hidden I/O on hot paths:** logging, metrics, or config reads inside loops; move to edges or sample.
- **Cold caches:** first-request storms; warm proactively or accept and budget for warm-up.
- **Unoptimized serialization:** redundant encode/decode hops; normalize payloads at boundaries.

The list is ordered by frequency, not importance, and its entries share a signature: most real-world slowness is work that should not happen at all - redundant access, unbounded scans, hidden I/O - rather than work that needs to be faster. That is why the scaling ladder of Section 6.4 puts waste reduction first: these root causes are usually cheaper to remove than to scale around.

## 6.3 Caching Discipline

Caching converts time into memory and freshness risk, and it is the only lever in Section 6.4 whose failure is data corruption rather than slowness - a stale read is a wrong answer delivered confidently. Hence the hardness of SE-G25: every cache declares how it is invalidated, how long entries live, and how large it may grow, because a cache without those three answers is not a cache but a slow leak. The bullets add the operational refinements - layer choice by hit-rate-to-staleness trade-off, stampede protection, version-keyed invalidation. An HTTP cache, an in-process memoization table, a Redis-style key-value store, and a CDN edge are the same pattern at different layers; the rules apply at each.

- **SE-G25** Every cache has an explicit invalidation strategy, a TTL, and a size bound. Unbounded caches are prohibited (CH-P9, CH-G7 in spirit).
- Cache at the layer with the best hit-rate-to-staleness trade-off; measure hit rate and memory, not just latency.
- Protect against stampedes: request coalescing, jittered expiries, or single-flight fetching.
- Include data version in cache keys so deployments can invalidate atomically.

## 6.4 Scaling Levers, in Order

The levers are ordered by cost and reversibility: each step down the list buys more capacity at the price of more moving parts, and the price is paid permanently in operability. Waste reduction and concurrency are code-level changes with local blast radius; caching adds a consistency surface (Section 6.3); replication, partitioning, and finally architectural escalation add distributed-systems problems - which is why SE-A3 closes this section as the named failure of skipping ahead. The ordering also encodes the precedence ladder of Vol 0, Section 3.1: operability is preserved by exhausting the cheap levers before adopting the expensive ones, and the lever-6 escalation is a recorded architecture decision (Vol 8), not a default.

1. Reduce waste: do less work (lazy load, trim payloads, stop polling).
2. Concurrency: parallelize independent work with bounds.
3. Cache: memoize what is expensive and stable (with 6.3 discipline).
4. Scale out: replicate stateless units horizontally.
5. Partition: shard data or work deliberately, accepting operational cost.
6. Escalate architecture (queues, CQRS, services) only when levers 1-5 are exhausted and the budget demands it (cross Vol 4, Vol 6).
- **SE-A3 - Premature distribution.** Adding queues, services, or shards for scale problems that a loop fix or an index would solve.

# 7. Twelve-Factor Alignment

The twelve-factor methodology remains the baseline contract for services designed to run on cloud platforms. Modern platforms absorb some factors automatically; the *intent* still applies. Each factor below lists the intent and the standing guardrail. Factor interpretation is extensible: platforms evolve, intents do not.

1. **Codebase.** One deployable unit, one authoritative codebase, many deploys. *Guardrail:* environment-specific behavior lives in configuration, never in code branches or build-time edits.
2. **Dependencies.** Declare and isolate everything the unit needs. *Guardrail:* lockfiles are committed; implicit system-level packages are treated as defects (cross Vol 2).
3. **Configuration.** Configuration lives in the environment, not the artifact. *Guardrail:* the unit validates its full configuration schema at startup and fails fast on missing or malformed values; secrets come only from a secrets system (CH-G3).
4. **Backing services.** Databases, queues, caches, and model providers are attached resources addressed by configuration. *Guardrail:* swapping an equivalent backing service requires a config change and no code change.
5. **Build, release, run.** Build once, promote the immutable artifact through stages. *Guardrail:* the artifact promoted to production is bit-for-bit the artifact tested upstream; builds carry a release identifier linking to commit and SBOM (Vol 2).
6. **Processes.** The unit is stateless and share-nothing. *Guardrail:* persistent state lives in backing services; in-process state is cache only and loss is survivable.
7. **Port binding.** The unit is self-contained and listens on its own port. *Guardrail:* no reliance on a host-provided container beyond what the platform standardizes.
8. **Concurrency.** Scale by running more processes/replicas, not by growing one process. *Guardrail:* horizontal scaling is exercised before it is needed; work distribution never depends on a single in-process queue.
9. **Disposability.** Fast startup, graceful shutdown, crash-only design. *Guardrail:* SIGTERM is handled with a bounded drain; in-flight work completes or is safely retried elsewhere; startup is measured and budgeted.
10. **Dev/prod parity.** Keep environments alike. *Guardrail:* all environments run the same artifact and equivalent backing-service types; parity gaps are recorded debt (Section 8).
11. **Logs.** Treat logs as event streams. *Guardrail:* the unit writes to standard streams with structure; aggregation, retention, and rotation belong to the platform, not the process (Vol 4).
12. **Admin processes.** One-off maintenance runs as versioned, repeatable processes. *Guardrail:* administrative tasks run in the same image and configuration as the service, never as unversioned shell sessions against production.

# 8. Technical Debt and Refactoring

Every system accrues debt; the difference between a healthy and a dying codebase is whether the debt is on the books. SE-P8 makes it a managed liability - interest estimate, owner, review date - and the surrounding rules define the repayment instruments: bounded opportunistic improvement when touching a file, scheduled refactors as first-class work, the strangler-fig pattern for replacement (the remedy for CH-A2), and behavior-preserving discipline (SE-G26) that keeps structural change separable from behavioral change. Deprecation windows close the loop for retired surfaces. The trajectory being prevented is SE-A5 (Section 2.6): debt compounding silently until nobody dares change the code at all.

- **SE-P8 - Debt is a managed liability, not a moral failing.** Deliberate debt carries an interest estimate (time or risk added per change), an owner, and a review date.
- Bound opportunistic improvement: when touching a file, leave it cleaner within a small, reviewable budget (roughly ten percent of the change); deeper refactors are scheduled as first-class work with tests and review.
- Replace systems with the strangler-fig approach: route a slice of traffic to the new implementation, verify in parallel, expand slices, retire the old - never a cliff-edge cutover (CH-A2).
- **SE-G26** Refactors are behavior-preserving and proven so by tests; any behavior change is a separate, separately reviewed change.
- Deprecations have windows and consumers are tracked to zero before removal; "nobody uses it" requires evidence (CH-G8).
- **SE-A4 - Refactor-by-rewrite-in-place.** Mixing structural and behavioral changes in one large diff, making review and rollback impossible.

The interest estimate in SE-P8 is what turns debt arguments from taste into arithmetic: a liability that adds an hour to every change in its path, across hundreds of changes, prices itself. Velocity remains a legitimate reason to take on debt - the ladder (Vol 0, Section 3.1) permits trading cost and velocity downward for everything above them - but the trade is only legitimate when written down with the repayment trigger, which is what the review date supplies.

# 9. Code Review Standards

Review is the last gate before mainline (CH-G2) and the one place where the whole corpus meets a single diff: the evaluation bullet below spans correctness, security (Vol 3), dependency impact (Vol 2), observability, performance budgets (Section 6), deployment impact (Vol 4), and contract documentation, because a change can be locally correct and globally wrong in any of those dimensions. The remaining rules govern the mechanics that keep the gate honest - comments as problem-reason-suggestion, mandatory author responses, disagreement escalated to decision records rather than silence - and the diff-hygiene rule exists because review quality collapses on large diffs: a reviewer who cannot hold the change in their head approves it on faith, and the rubber-stamp approval is precisely the failure SE-G27 exists to prevent.

- **SE-G27** Every change to mainline receives independent review and a recorded approval - by a qualified human or, where policy allows, a qualified agent that did not author the change. Tier 0-1 changes additionally require human approval of agent-authored work (CH-P12).
- Review evaluates, at minimum: correctness, test adequacy, security posture (Vol 3), dependency impact (Vol 2), observability, performance budgets (Section 6), configuration and deployment impact (Vol 4), and documentation of contracts.

The breadth is deliberate, and it is also why review takes time: each dimension in the list has a volume and a checklist behind it, and review is where they are applied to real changes rather than consulted in the abstract (Vol 0, Section 7.2's review gate operationalizes this). A review that checks only style is not a lighter version of review; it is a missed gate.

- Review comments state the problem, the reason, and - where possible - a suggestion; purely stylistic comments are labeled non-blocking and enforced by automated formatting instead.
- Authors respond to every comment: change, or explain; unresolved disagreements escalate to a decision record, not silence.
- Keep diffs reviewable: small, single-purpose changes; mechanical reformatting is isolated from semantic changes.

# 10. Agent Adherence Checklist

An agent changing code verifies each item before declaring the task complete; unverifiable items are reported per Vol 0, Section 7.4.

- [ ] SE-C1 All external inputs touched by this change are validated at their boundaries (SE-G6).
- [ ] SE-C2 No silent catches; every error path carries context and a deliberate decision (SE-G8).
- [ ] SE-C3 New behavior is covered by tests, including a regression test for each defect fixed (SE-G17).
- [ ] SE-C4 New outbound calls have timeouts and deliberate retry policies (SE-G13).
- [ ] SE-C5 New externally triggered operations are idempotent or idempotency-keyed (SE-G11).
- [ ] SE-C6 No secrets or personal data in code, logs, or test fixtures (CH-G3, CH-G9).
- [ ] SE-C7 Time handling uses UTC storage with explicit conversion at presentation (SE-G10).
- [ ] SE-C8 Performance-sensitive changes include a before/after measurement against a stated budget (SE-G23).
- [ ] SE-C9 New caches have invalidation, TTL, and size bounds (SE-G25).
- [ ] SE-C10 Service-level changes satisfy twelve-factor factors 3, 9, and 11 (config validation, graceful shutdown, stream logging).
- [ ] SE-C11 Public contract changes are versioned with migration notes (SE-G16).
- [ ] SE-C12 Review approval recorded; all deviations listed with reasons and expiry dates (CH-G8, CH-C9).

# 11. Code Documentation

Documentation is part of the artifact, produced by the same pipeline, reviewed by the same standards, and held to the same truth as code (CH-P2, CH-G8). Its purpose is decision-reuse: the next engineer - or the next agent - needs to understand intent, constraints, and operation without reading every line (CH-A4 remedy).

- **SE-P10 - Documentation has a job: transfer understanding at minimum cost.** Every document earns its existence by serving a named audience and decision; prose nobody consumes is debt like dead code (CH-A7).
- **SE-G40** What must be documented is enumerated and owned: public contracts (SE-G15), non-obvious *why* decisions (SE-G3), operational characteristics (startup/shutdown, limits, failure modes), setup/run/debug instructions (SE-G42 covers README as entry point), and safety-relevant behavior (Vol 3). Undocumented public behavior is contract fiction (SE-G15).
- **SE-G41** Documentation lives with the code, in the same repository and pipeline, updated in the same change; documentation PRs referencing "code to come" are prohibited - drift between doc and code is a defect class caught by review (AR-G7 fitness-function spirit: doc-code deltas fail review).
- **SE-G42** README as front door: every repository/service carries a README stating purpose, quickstart, contracts, ownership, and links to deeper docs (AR-G8 companion at repo level); the one-page front-door document rule extends from services to repositories (IR-G25, OP-G13).
- **SE-G43** Formats serve the audience: API references generated from source where possible (docstrings/comments as single source of truth - never hand-parallel copies that drift), architecture decision records for significant choices (Vol 8, AR-G13), runbooks for operations (IR-G25), and ADR-adjacent prose kept short and linked rather than duplicated.
- **SE-G44** Doc quality is checked like code: examples compile/run in CI where feasible, code samples carry the lint rules they teach, prose passes review for audience-fit and accuracy, and stale-doc findings are defects with owners (QA-G7 lifecycle applies to doc defects).
- **SE-L7** Prefer diagrams-as-code with regeneration pipelines over hand-drawn artifacts (AR-G8); prefer task-oriented guides over feature narration; prefer examples over abstraction in teaching docs.
- **SE-A8 - The doc-monolith.** A thousand-line wiki page nobody maintains, mixing setup, architecture, runbook, and history. Remedy: SE-G40 audience decomposition; content finds its home per SE-G43.
- **SE-A9 - Doc-drift.** Documentation describing a system that no longer exists - the most corrosive failure mode in documentation, because it is actively misleading (worse than absent). Remedy: SE-G41 same-change updates; drift findings from incidents and onboarding feed doc defects (QA-G9 escape analysis applied to docs).

# 12. Extensibility and Cross-References

- New language capabilities (new concurrency models, new type features, new runtime guarantees) extend Section 2 through additive guidelines; existing identifiers never change meaning.
- When a platform absorbs a twelve-factor concern (for example, managed config injection), record the platform mapping in an addendum; the intent stays normative.
- New documentation tooling (generated references, AI-assisted drafting) enters through the same evidence rules: AI-drafted docs are reviewed like any change (Vol 3, SC-G29), with accuracy owned by the code's maintainers (SE-G41).
- **Cross-references:** dependency choices - Vol 2; secure coding specifics - Vol 3; build/run/deploy - Vol 4; data access and modeling - Vol 5; messaging and workflows - Vol 6; model/tool integration and agent loops - Vol 7; system-level structural design - Vol 8; delivery practice - Vol 9; quality gates - Vol 10; frontend and UI engineering - Vol 11; precedence and protocol - Vol 0.
- Identifier collision resolution (2026-12): duplicate anti-pattern IDs found in the library audit were renumbered per the charter's additive rules (Vol 0, Section 3.4): SE-A1 Catch-and-log-and-continue → SE-A10; SE-A1 Contract leakage → SE-A11; SE-A2 Chatty interfaces → SE-A12; SE-A1 Shotgun debugging → SE-A13; SE-A2 Heisen-fix → SE-A14. SE-A1 (Clever one-liners) and SE-A2 (God objects) retain their original identifiers.
