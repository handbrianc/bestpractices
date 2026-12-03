# Design

## Context

The narrative clarification pass is already applied in the working tree (volumes 1-15, ~28k words added, verified purely additive: zero modified or deleted lines, statement counts unchanged except the AR-G6 fill, headings unchanged, `openspec validate --all` green). This change tracks that pass and implements what it deliberately deferred: the gap register. Vol 7's lane was lost to an infrastructure error and its expansion is verified but had no reporter; no gaps were flagged for Vol 7 or Vol 13. See proposal.md for motivation and the delta spec for the requirements.

## Goals / Non-Goals

**Goals:**
- Close every flagged topic gap with an owning numbered statement at the next unused domain number.
- Resolve the two pre-existing cross-reference defects (`AR-G6` undefined; Vol 5 "(Section 5.2)" dangling).
- Keep the whole change additive per charter Section 3.4 (MINOR): no renumbering, no deprecation, no deletion.

**Non-Goals:**
- No charter changes; no statement rewording, reordering (one documented exception below), or deprecation.
- No narrative expansion of Volumes 0 and 16-19.
- No new top-level sections in any volume.

## Decisions

### D1 - The narrative pass is tracked as completed work, not re-executed
Tasks for the narrative pass are recorded as checked items (evidence: `git diff` additions-only across 15 files, 815 lines). Apply executes only the deferred work.

### D2 - AR-G6 is defined by its citations
`AR-G6` was cited three times (twice pre-existing) and never defined; statements jump G5 → G7. The fill restores spec compliance ("a cross-reference resolves") and is already in the tree:

> **AR-G6** Every significant architectural decision is recorded as an explicit trade-off: the qualities improved, the qualities traded away, and why the exchange is acceptable now - a trade left unrecorded is made by production instead of by review (decision records: Vol 0, Section 3.5).

Alternative (leave dangling, report only) rejected: the spec's cross-reference scenario is violated today, and the citations fully determine the content.

### D3 - Vol 5 §5 gains subsections so "(Section 5.2)" resolves
`DA-G2` and `DA-G11` cite "(Section 5.2)"; §5 has no subsections. Plan: insert `## 5.1 Migration as Engineered Change` after §5's framing paragraph (containing `DA-P8`, `DA-G20`, and the backfill/deprecation provisions) and `## 5.2 Backward Compatibility` (containing `DA-G19` and the expand-migrate-contract prose). **Documented exception:** `DA-G19` sits between `DA-P8` and `DA-G20`, so placing it under 5.2 requires relocating that one statement line - byte-identical, identifier unchanged, meaning unchanged. This is a placement move, not a renumbering or rewording; it is recorded here as the change's single deviation from additions-only editing. Alternative (retitle citations instead) rejected: that modifies statement text. **Accepted end-state at apply:** the "The pattern's power..." prose paragraph stays in §5.1 - it is mixed subject matter (its expand-migrate sentence frames the pattern, but its volume-arithmetic and backfill sentences lead directly into the backfill bullet), and §5.2 carries the statement the dangling citations require, which is what the delta spec's scenario checks. Moving the prose would have required a second relocation for no requirement gain.

### D4 - Gap register: 31 statements, pinned identifiers, drafted text
Numbering verified against the corpus (domain-wide next-unused per charter Section 3.4): SE next 45 (max 44), DS 29 (28), SC 44 (43), IR 45 (44), DA 37 (36) with the anti-pattern taking DA-A12 (DA-A max 11 - DA-A10 exists), EV 29 (28), AR 18 (17), OP 30 (29), QA 41 (40), UI 33 (32), DF 48 (47), AI 95 (94). All candidate identifiers verified absent from `src/`. Placement sections and drafted text (corpus voice; apply may adjust cross-reference details to local facts but not meaning):

**Vol 1 - §2.4:**
> **SE-G45** Cancellation is a first-class path, not an afterthought: every operation that can outlive its caller's interest defines what cancellation means - what completes, what rolls back, what is orphaned - and in-flight work is cleaned up when its caller goes away: leases and locks released, partial writes reconciled or marked, callbacks and listeners detached, spawned work cancelled or adopted. Process shutdown (factor 9) is the coarse case; per-operation cancellation is the discipline that keeps the coarse case survivable.

**Vol 1 - §4:**
> **SE-G46** Regions too poorly understood to change safely are pinned by characterization tests before refactoring: current observable behavior is captured (golden masters where output is complex), the capture is verified against today's behavior, and structure then changes under the pin - the pin is deleted when the region is legible again (SE-A5's remedy as a standing practice; portfolio placement per QA-G2, Vol 10).

**Vol 2 - §7:**
> **DS-G29** Build-time and development dependencies never ship: the production artifact carries only its runtime dependencies - build tools, test frameworks, type stubs, and dev utilities are excluded from the artifact, its image layers, and its install surface - because every dependency shipped is attack surface, license exposure, and SBOM noise that guards nothing (CH-P5's minimum-surface rule applied to the artifact). *(Citation corrected at apply: originally cited CH-G5, which is dependency ownership - the minimum-surface rule is CH-P5.)*

**Vol 2 - §2:**
> **DS-G30** First-party shared libraries are dependencies like any other: a named owner, a versioned release cadence, an adoption tier (Section 3), and a deprecation path - "we wrote it" removes the supply-chain distance, not the governance; an internal library without an owner or version contract is an external dependency nobody would accept, consumed unknowingly and upgraded never.

**Vol 3 - §6:**
> **SC-G44** Security-incident communications are planned before the incident: who may speak externally and internally, what may be disclosed and when, regulator and customer notification obligations with their clocks, and who authorizes disclosure - rehearsed as part of incident readiness (SC-G34's privacy obligations are one input to the plan, not the plan itself; a breach discovered mid-incident is not the time to discover the notification requirements).

**Vol 3 - §3.5:**
> **SC-G45** The managed secrets system is selected against stated criteria, not adopted by default: auditability of every access, support for rotation without application downtime, per-consumer least privilege, break-glass recovery that is itself dual-controlled, and availability under incident conditions - a secrets store that cannot restore access during an outage is a single point of failure for the entire estate (SC-G14 presumes this selection happened).

**Vol 4 - §8:**
> **IR-G45** Disaster recovery is rehearsed at platform scope, not only per backup: on cadence, an environment is rebuilt from its IaC and backups - region loss, account compromise, and control-plane outage are the drill scenarios - and measured RTO/RPO are compared against the declared targets (IR-G38 covers backup/restore cadence; this covers the rebuild path the backups exist to serve).

**Vol 5 - §6:**
> **DA-A12 - The cache as source of truth.** Data that exists only in a cache - behind eviction, expiry, or a rebuild that never re-reads the backing store - is data that can silently vanish. Remedy: the backing store owns truth and the cache is disposable by construction - prove it by deleting the cache in rehearsal and verifying the system repopulates correctly.

**Vol 5 - §7:**
> **DA-G37** Datasets consumed by other systems carry a versioned contract - schema, semantics, quality expectations, and change policy - governed like any API (SE-G15/SE-G16 applied to data): breaking changes to a consumed dataset follow the compatibility discipline of DA-G11, because a schema is a contract even when the consumer is a nightly job nobody remembers writing.

**Vol 6 - §2:**
> **EV-G29** Request-reply over messaging is a designed pattern, not an accident: correlation identifiers tie replies to requests, reply routing is explicit (dedicated reply topics or queues), timeout and fallback semantics are declared per call, and the synchronous feel is acknowledged as an implementation of RPC - adopted deliberately where decoupling or buffering earns its latency and complexity, never as a default way to make async feel sync.

**Vol 6 - §5:**
> **EV-G30** Backpressure is honored on the producer side, not only measured on the consumer side: in-flight work is bounded, acknowledgment-based flow control propagates upstream, and a producer that cannot slow down declares what happens instead - buffering with an expiry, load shedding, or failing fast - because a producer that never pauses converts consumer slowness into broker pressure, data loss, or an outage somewhere downstream (CH-G7's bounds apply to producers as loops).

**Vol 6 - §3:**
> **EV-G31** Retention tiers and cross-region replication of the log are declared operational decisions, not settings: tiering changes what is readable when and at what latency, replication changes which failures are survivable and at what RPO - both are chosen with cost rationale, measured against recovery targets (Vol 4, Section 8), and revisited when traffic or topology changes (Vol 0, Section 3.5).

**Vol 8 - §10:**
> **AR-G18** Components backed by a model declare their degradation path and pin their model snapshots: behavior when the model is unavailable, degraded, or upgraded is a designed outcome (fail-closed, queue-and-retry, or a deterministic fallback), and the snapshots are pinned and re-verified under the dependency discipline of Vol 2 (DS-G26-28) - CH-P9's graceful recovery applied to the probabilistic component.

**Vol 9 - §5:**
> **OP-G30** Error-budget burn routes reliability work into the delivery flow: sustained burn or breach opens a prioritized reliability backlog with owners and due dates, sourced from the same postmortem and alerting machinery that declares the burn (OP-G24's improvement loop; Vol 1, Section 5.3's closure discipline) - the budget does not only pace change (OP-G17), it schedules the work that restores it, and reliability work competes for capacity explicitly rather than waiting for a quiet week.

**Vol 10 - §5 (three statements):**
> **QA-G41** The test portfolio is reviewed for retirement on cadence, not only for growth: suites past their purpose - superseded layers, retired features, coverage made redundant by a stronger statement - are decommissioned deliberately with the same review rigor as their creation (QA-G10's rotting-suite decay prevented at the portfolio level), because a suite that only ever grows is a tax that compounds. *(Citation corrected at apply: originally cited QA-A4, which is "Gate inflation" - QA-G10 is the rotting-suite statement.)*

> **QA-G42** Flaky tests are classified by root cause at quarantine time - timing and asynchrony, ordering and interdependence, environment and configuration, test data, or a genuine race - because the class determines the fix and "flaky" is a symptom category, not a cause (SE-G18's quarantine SLA applied portfolio-wide; QA-G31's E2E-specific discipline generalized).

> **QA-G43** Contract tests are generated from the published API specification where the toolchain allows, so the suite and the contract cannot drift silently; hand-written contract tests are justified where generation cannot express the consumer's real usage - and the specification, not the test, remains the source of truth (Vol 6's contract discipline (EV-P2, EV-G12) made mechanical). *(Citation corrected at apply: originally cited Vol 6 Section 4, which is delivery semantics - the contract discipline lives at EV-P2/EV-G12 in Section 2.)*

**Vol 11 - §5:**
> **UI-G33** Client-side errors and crashes are observable in production, with the same discipline performance is: unhandled errors and rejections, crash signals, and error-rate-per-release are captured with browser, release, and user-flow context, triaged through the defect flow (Vol 10, Section 4), and treated as a quality signal at review and release gates (CH-P4 applied to the client runtime - a surface whose errors nobody sees is unmonitored, whatever its dashboards claim).

**Vol 11 - §4:**
> **UI-G34** Design-system breaking changes ship with a consumer-migration path: codemods or a documented step-by-step migration, a compatibility window with published sunset (SE-G16's contract discipline applied to the design system), and adoption tracked per consuming surface - the migration is part of the release, not an act of goodwill afterward (UI-G2's deprecation duty completed).

**Vol 11 - §6:**
> **UI-G35** Zoom and reflow are first-class accessibility checks, not edge cases: layouts survive 200%+ zoom and 320px-equivalent widths without loss of content or function (WCAG 1.4.10-class reflow), verified with the same discipline as the keyboard and screen-reader paths (UI-G20/UI-G21's verification set extended to the viewport axis).

**Vol 12 - §2.3:**
> **DF-G48** Work items blocked past their question's resolution horizon age out of ready by policy: retriage (re-decompose, re-route, or re-ask the question to a human) or kill with the reason recorded - nothing waits indefinitely for an answer nobody owes (DF-G13's stall SLAs bound the stall; this bounds the stall that outlives the SLA - CH-A8's permanent temporariness at flow level).

**Vol 12 - §6:**
> **DF-G49** The factory's own corpus and policy stores carry the DR discipline the factory enforces on others: versioned, backed up, and restore-drilled per DA-G5 and IR-G38 - a factory that loses its rulebook loses its policy, so the rulebook is production data with an owner, a recovery target, and a rehearsed restore (DF-G23's restore discipline applied to the factory itself).

**Vol 12 - §2.5:**
> **DF-G50** Model economics account for energy as well as money and tokens at fleet scale: routing policy records the energy-relevant factors where they are decision-relevant (model size class, batching efficiency, cache hit share), and cost-per-shipped-change reporting names its basis so energy is a visible constraint rather than a hidden conversion of CH-P11's compute line into dollars by fiat.

**Vol 12 - §3:**
> **DF-G51** Intake declares a burst policy for arrivals above triage capacity: buffer growth is bounded (DF-G2), priority classes are honored under load, and the degradation mode is explicit - deferred intake with a backpressure signal to submitters, or triage-quality degradation declared and accepted - never silent queue bloat that converts a spike into unbounded readiness debt (CH-G7's bounds applied to the intake queue).

**Vol 14 - §2:**
> **AI-G95** The assembly recipe's budgets are measured in operation, not assumed: per-component token accounting (system, history, retrieved material, tool output) runs on representative real runs, and the measurements feed the recipe's revision as evidence (AI-G15's budget discipline made operational for assembled contexts) - a recipe whose budgets are never observed is a guess with version numbers.

**Vol 14 - §4.2:**
> **AI-G96** Durable notes carry a schema version: notes written under one harness or model generation must remain readable after an upgrade, so format evolution is a migration with a compatibility path, not a silent rewrite (AI-G80 governs note structure; this governs its stability across the upgrades that would otherwise orphan the note store).

**Vol 14 - §5.2:**
> **AI-G97** Sharing cached prefixes across tenants is an isolation decision, not a caching detail: tenant material must not be recoverable from shared prefix state, the sharing boundary is reviewed under Vol 3's data-isolation rules before adoption, and the review is repeated when the cache topology or tenant mix changes (CH-G9's minimization applied to infrastructure-level reuse).

**Vol 15 - §3 (three statements):**
> **AI-G98** Delegation contracts state failure semantics: retry and timeout policy, what a partial return means and who reconciles it, and who owns the orphaned work when a sub-agent fails mid-task (AI-G67 contracts the happy path; this contracts the unhappy one) - a delegation whose failure mode is undefined converts one agent's error into an unrecoverable middle state (CH-G7's bounds apply to the delegation loop).

> **AI-G99** Long-running harness sessions plan credential expiry: mid-run re-authentication is a designed checkpoint - sessions resume from checkpoints with fresh credentials (Vol 3 owns identity, rotation, and the secret boundary) rather than dying at hour nine or, worse, continuing on a cached secret that should have rotated.

> **AI-G100** Model selection applies within an orchestration, not only across pipeline stages: each sub-agent's model tier is a routing decision on the same evidence discipline as the fleet's (AI-P18, AI-G49-53) - capability matched to the sub-task, cost attributed per agent, and "inherits the orchestrator's model" is a default to justify, not a law.

> **AI-G101** Sub-agent reporting is contract-bound like return values: what streams live (progress signals, interim findings) versus what arrives only at completion (the final structured result) is declared in the delegation contract - consumers that assume live reporting build on signals that may never come, and consumers that assume silence miss early failure (CH-P2's explicit contracts applied to the agent boundary).

### D5 - Apply mechanics
Four parallel lanes with disjoint write scopes (vols 1-3+5, 4+6+8-9, 10-12, 14-15), the same purely-additive contract as the narrative pass, and per-lane self-validation (additions-only diffs, statement-count deltas matching exactly the lane's assigned new statements, heading identity except the Vol 5 §5 subsection headings). Full-suite validation (`openspec validate --all`, identifier sweep, cross-reference spot checks) runs once centrally after reconciliation.

## Risks / Trade-offs

- [New statements could shadow adjacent guidance owned by sibling volumes] → Each drafted statement cites the canonical identifier where one exists (verified: AI-G15, AI-G67, AI-G80, SC-G14, SC-G34, DA-G5, DA-G11, DF-G2, DF-G13, DF-G23, IR-G38, OP-G17, OP-G24, QA-G31, SE-G15/16/18, UI-G2, UI-G20/21, DS-G26-28, AI-P18, AI-G49-53); lanes flag any statement whose neighbor makes it redundant rather than silently dropping it.
- [Cross-references inside new statements may cite numbers whose content differs slightly from the claim] → Central verification pass checks each new citation resolves to a statement with matching meaning; corrections go back to the owning lane.
- [The DA-G19 relocation is the change's only non-additive edit] → Byte-identical line, documented in D3; verified by diff that the line content is unchanged.
- [Vol 7 expansion was applied by a lane that died before reporting] → Its diff was reviewed centrally (framing/connective/grounding present §2.1-§7.2, §3.3 pointer respected, counts and headings intact); no further action needed.

## Migration Plan

Documentation-only change: no deployment, no rollback beyond `git revert`. Validation gates: `openspec validate --all` before completing the change; statement-identifier sweep to confirm only the 31 new identifiers (plus AR-G6) were added.

## Open Questions

None - gap dispositions, numbering, and statement text are pinned in D4.
