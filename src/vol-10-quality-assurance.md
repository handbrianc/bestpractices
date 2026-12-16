# 1. Scope

This volume governs quality assurance as an engineering system: the QA approach (strategy, test design, test data, defect management), development-integrated testing methods (TDD, BDD), test automation at scale, end-to-end testing, performance testing and tuning, non-functional verification, and - critically - how quality gates are wired into DevOps CI/CD pipelines so that quality is enforced continuously by the delivery machine rather than inspected in at the end.

- Division of labor: **Vol 1** defines the testing craft of individual changes (the pyramid, deterministic tests, regression discipline); **this volume** defines the *system* of quality - strategy, methods, gates, metrics, and the pipeline contract. **Vol 9** provides the delivery machinery these gates run inside.
- Load this volume for: test strategy or plan work, TDD/BDD method adoption, test automation design, E2E suite design, performance test and tuning work, defect process design, and CI/CD quality-gate configuration.
- Technology-agnostic: CI engines, test frameworks, BDD tools, and load generators are representative instances; the gate architecture and method discipline are the durable content.

# 2. The QA Approach

Quality assurance is the discipline that makes quality claims falsifiable before customers do the falsifying. This volume treats QA as an engineered system rather than a phase: a strategy decides where verification depth is spent, test design and data make verification repeatable and honest, defect management turns every escape into systemic prevention, and Sections 5-9 build the machinery that runs all of it on every change without anyone remembering to. Skipping the work does not remove it - it defers it to production, where defects are found without the context that produced them and cost more to diagnose, repair, and explain.

## 2.1 Principles

The four principles order the volume: **QA-P1** and **QA-P2** place quality activities in time (built in, moved left, repeated at every stage), **QA-P3** allocates their depth by consequence rather than uniformly, and **QA-P4** assigns ownership so the strategy has someone accountable for keeping it true. Every guardrail that follows is one of these principles made concrete and enforceable.

- **QA-P1 - Quality is built in, not inspected in.** Testing verifies quality was engineered; it cannot retrofit it. Prevention (design review, static analysis, pair review) outranks detection; detection outranks escaped defects (Deming's principle operationalized for software).
- **QA-P2 - Shift left, verify continuously.** Quality activities move as early as possible (requirements testability, design review, developer-run tests) and repeat at every stage; "QA at the end" is a schedule risk, not a phase (CH-P10).
- **QA-P3 - Risk-based depth.** Test effort is allocated by consequence and probability of failure (Vol 0, Section 3.2 tiers applied to test design): critical paths get exhaustive treatment, edge features get sampling, experiments get smoke coverage.
- **QA-P4 - Whole-team quality.** Quality is every role's accountability - engineers, product, and QA specialists together; specialists set strategy, coach, and guard the gates rather than act as a downstream bottleneck (OP-P2 for quality).

## 2.2 The Test Strategy

A test strategy is the written answer to three questions: what could break this system in a way that matters, how will we know before users do, and who owns the knowing. The guardrails below turn the answers into artifacts - a versioned strategy document (QA-G1), a deliberately balanced portfolio of test types (QA-G2), acceptance criteria that trace to tests (QA-G3), and scheduled exploratory coverage for what no script can specify (QA-G4).

- **QA-G1** Every system has a written, versioned test strategy: its quality risks, the test types employed (including the methods of Section 3), coverage targets by risk, environments and data approach, gate policy (Section 9), and owners. A strategy living in someone's head is not a strategy (CH-A4).
- **QA-G2** The test portfolio is deliberately balanced across types, with the shape following where the system's logic lives: the classic pyramid - unit (majority, fast, developer-owned - Vol 1 Section 4), contract tests at every true boundary (Vol 1, SE-G20; Vol 6, EV-G12), integration for service assemblies, end-to-end for the few critical user journeys (Section 6) - is the default for logic-rich code, while portfolios whose logic concentrates elsewhere justify a different center of gravity (rich service logic: the honeycomb; rich UI logic: the trophy; heavy SQL or analytics: testing at the data layer); specialized suites (performance, security, accessibility, recovery) stay proportionate to the driving quality attributes (AR-G1). The constant is the balance discipline - deliberate, risk-based, rebalanced when the register changes - not any one shape.

Balance is a budget as much as a plan: every layer added to the portfolio displaces something else, because suite runtime, maintenance attention, and flake surface are finite (QA-G18, QA-A4). The portfolio is rebalanced when the risk register changes - a new boundary, a new tier, a new driving quality attribute - not whenever a test is convenient to write.

- **QA-G3** Acceptance criteria are defined before implementation, are testable as written, and trace to tests; criterion without a verifying test is a wish, test without a criterion is wandering (CH-G8 at the requirement level).

Scripted suites verify what someone thought to specify; **QA-G4** exists because the unlisted failures - the confusing flow, the unhandled combination, the misread requirement - surface only through exploration. UAT then closes the loop with the judge no synthetic test replaces: the user's own judgment exercised against production-like reality (Vol 9, OP-G2).

- **QA-G4** Exploratory testing is a scheduled, chartered activity for Tier 0-1 systems - time-boxed investigations with documented charters and findings - because scripted suites only verify what is already specified.
- User acceptance testing (UAT) runs against production-like data and environments (Vol 9, OP-G2), with entry/exit criteria; UAT sign-off is evidence, not ceremony.

One number in the strategy needs its meaning bounded before review weaponizes it: coverage.

- **QA-G44** Coverage is a gap detector, not a quality measure: it names the code no test executed - a map of where the portfolio is silent - and nothing more. High coverage over weakly-asserting tests measures execution, not verification (QA-G39 measures the difference); coverage targets are set by risk (QA-P3), and chasing the number produces tests that execute code without testing anything - the suite grows while its detection power does not.

## 2.3 Test Data and Environments

Tests are only as trustworthy as the reality they stand in for. This section governs the two substances every test consumes - data and environments - and draws the volume's one hard line: production personal data never enters test contexts (QA-G5). The line is not a compliance preference; test environments historically carry weaker access controls than production, so a "copy of prod with real customer rows" is an unmonitored secondary data store - a breach with the original's blast radius and none of its defenses (CH-G9).

- **QA-G5** Test data is synthetic or irreversibly masked; production personal data never enters test environments, lower environments, or AI context (CH-G9, SC-G17 - this is a hard line, not a preference).
- **QA-G6** Test data management is engineered: generators and factories are versioned code (Vol 1, Section 4), datasets cover boundary and negative classes, and data setup is fast enough that tests stay hermetic.
- Environments for testing are provisioned by the same IaC and GitOps flows as production (Vol 4, Vol 9); an environment that cannot be recreated is not a test environment, it is a liability (IR-P3).

Environment parity is the other half of honesty: a defect reproducible only in a hand-assembled environment is evidence about the environment, not the system (CH-A1) - which is why the provisioning rule above matters: it is what makes "works in staging" a statement about the system.

# 3. Development-Integrated Testing Methods

These methods move verification into the act of writing: Section 3.1 covers TDD as a design method, and Section 3.2 covers BDD as a collaboration method built on top of it. Both draw their material from Section 2 - the test list and the scenarios derive from acceptance criteria (QA-G3), not from invention at the keyboard.

## 3.1 Test-Driven Development (TDD)

TDD is a design method that happens to produce tests: write the failing test that expresses the next small behavior, make it pass with the simplest sufficient implementation, then refactor under the test's protection (red - green - refactor).

- **QA-P5 - Test-first is a design activity.** The value of TDD is the design pressure: tests written first force units to be small, decoupled, and consumed through their interface before they exist (SE-P4 enforced by construction). Tests written after the fact verify, but cannot retroactively provide that design pressure.
- **QA-G21** TDD is the default method for logic-dense, rule-bearing code (calculations, state machines, parsers, validation, policy): the test list is built from acceptance criteria (QA-G3), one behavior at a time, and each cycle ends with a refactor pass before the next test is added.
- **QA-G22** TDD discipline: observe the cycle's order (red first - a test that cannot fail is not a test), assert one behavior per test, keep the steps minutes-sized, and let the growth of tests drive extraction of design seams rather than pre-planned architecture (SE-G1, SE-G4 in feedback loop form).

The cycle in miniature: an acceptance criterion reads 'an overdrawn account cannot withdraw', and from it a test list - overdraw blocks the withdrawal, exactly-at-limit blocks, a withdrawal that itself causes the overdraft blocks. The first test runs red, and red-by-absence is the point: the behavior does not exist yet, which is what makes it a test rather than a check. The simplest sufficient code that passes it forces a decision about where authorization lives; the second test - the boundary at exactly the limit - pushes that rule out of the transaction flow and into a seam, an authorization check consumed through its interface. The tests are the residue; the seam is the product. Each pass buys one decision, not an architecture.

- **QA-G23** TDD applicability is judged honestly: it excels for deterministic logic; it is inappropriate (or is reduced to scaffolding tests) for exploratory UI styling, throwaway scripts, and spike work - spikes are explicitly disposable and get characterization tests only if promoted (SE-P8; CH-A8).
- **QA-A6 - Test-first dogma.** Mandating TDD mechanically on unsuitable work, producing ritual red-green cycles with no design benefit and brittle over-specified tests. Remedy: QA-P5 judgment on where the method pays; QA-P3 risk-based depth.
- **QA-A7 - The mock avalanche.** TDD practiced with heavy mocking of everything, pinning tests to implementation and making refactoring (QA-G21 step three) impossible. Mock boundaries only; prefer contract-level doubles (SE-G20).

## 3.2 Behavior-Driven Development (BDD)

BDD extends TDD by writing the behavioral specification first, in a shared human-readable language (Given/When/Then scenarios as the representative format), collaboratively refined with product and QA, then executed against the implementation.

- **QA-G24** BDD scenarios are written in the ubiquitous language of the domain (Vol 8, AR-G11 companion; SE-G34), derived from user stories and acceptance criteria before implementation; product, engineering, and QA refine scenarios together - the conversation is the point, the tooling is the residue.
- **QA-G25** Scenarios are executable specifications: bound to the automation layer as living documentation, run in the appropriate suite, and kept green like any test; a scenario that stops running is a lapsed specification, a defect in the documentation system (CH-G8, SE-G2 discipline applied to specs).
- **QA-G26** Scenario hygiene: declarative intent over imperative UI scripting - scenarios state *what* the business expects, not *how* pages are clicked; implementation detail (selectors, wait calls, navigation mechanics) lives in step definitions (which are production code - QA-G10), never in the scenario text.
- **QA-G27** The BDD layer is placed honestly: Given/When/Then suites sit at the integration or E2E layer for the flows that justify them (Section 6), with unit-level TDD beneath - BDD does not replace the pyramid, it gives the top a shared language (QA-G2).
- **QA-G28** Scenario curation: scenarios are reviewed for redundancy and value like tests (SE-G19 anti-vanity rule); the suite grows by acceptance criterion traceability, not by scenario accumulation.
- **QA-A8 - BDD-as-scripting.** Cucumber-class tools used merely as an E2E scripting dialect, with scenarios reading like UI automation logs and no product involvement - all ceremony, none of the shared understanding. Remedy: QA-G24 collaboration-first; if the conversation never happens, drop the Gherkin and write plain suites (QA-G26 separation retained).
- **QA-A9 - Scenario explosion.** Hundreds of near-duplicate scenarios with combinatorial data stuffed into prose. Remedy: QA-G28 curation plus data-driven examples tables outside the narrative text.

# 4. Defect Management

Defect management is where detected failure becomes institutional learning. The lifecycle below exists to prevent two decay modes: the graveyard (findings accumulating until triage is hopeless - QA-A1) and the silent fix (a defect closed without its regression test, so the same failure can return unnamed - QA-G7). Severity and priority are separated deliberately (QA-G8): severity measures what the defect does to users, priority measures when the organization chooses to act; a triage that merges the two loses the ability to say "high impact, scheduled deliberately" or "low impact, fix now because it is cheap". **QA-G9** feeds the results back into strategy: every escaped defect is evidence about where the portfolio of Section 2 is too thin.

- **QA-G7** Every defect has a lifecycle with recorded state (new, triaged, in-progress, verified, closed) and every closed defect links its verifying test (SE-G17).
- **QA-G8** Severity measures user impact; priority measures fix urgency; both are assigned in triage by named owners with SLAs by severity tier (SC-G27 pattern applied to defects: actively-exploitable/sev-1 within days, sev-2 within the sprint, high within a policy window, the rest batched).
- **QA-G9** Defect escape analysis runs on cadence: where did defects originate, where should they have been caught, and which gate/phase upgrade prevents the class - individual findings feed systemic prevention (Vol 1, Section 5.3 blameless discipline).

One case makes the loop concrete. A pricing defect escapes: the unit suite exercised the discount rule as written, but a rounding edge surfaced only in a customer's invoice. The analysis asks its three questions in order. *Origin*: the rounding edge was absent from the acceptance criterion itself - the defect was born in the requirement, not the code. *Catch-point*: the criterion's owning test would have caught it had the edge been listed - QA-G3's traceability was satisfied on paper and hollow in substance, a criterion testable as written but incomplete. *Gate upgrade*: the fix is not one more test but a class-level gate - a property-based check that every discount composition reconciles to the invoice total - added at the merge gate for the pricing module (QA-G16's depth by tier). The next rounding defect dies at the gate instead of in an invoice.

- **QA-A1 - The defect graveyard.** A backlog of stale tickets nobody triages, decaying into noise. Remedy: triage cadence with owners and SLAs (QA-G8); anything older than policy is re-triaged or closed with rationale.
- **QA-A2 - Test-the-ticket QA.** Verifiers manually re-checking what an automated test already proves. Reserve human verification for judgment (exploratory, UAT, acceptance) - automation covers the repeatable (CH-P3).

# 5. Test Automation at Scale

Section 2 balanced the portfolio; this section governs what happens when the automated share grows past what any individual can hold in mind. At that scale the suite is a production system with its own reliability, duration, and ownership problems, and it decays in characteristic ways: tests rot because nobody refactors them, flake accumulates until red means nothing, and suites grow until feedback takes hours and developers batch their commits. The guardrails below apply production-code discipline to the suite itself to interrupt exactly that trajectory.

- **QA-G10** Automated tests are production code by every standard of Vol 1: reviewed, versioned, owned, refactored, and covered by the same hygiene (a test suite is a system; rotting suites get decommissioned like services).
- **QA-G41** The test portfolio is reviewed for retirement on cadence, not only for growth: suites past their purpose - superseded layers, retired features, coverage made redundant by a stronger statement - are decommissioned deliberately with the same review rigor as their creation (QA-G10's rotting-suite decay prevented at the portfolio level), because a suite that only ever grows is a tax that compounds.
- **QA-G11** Flake is engineered down with a quarantine-and-fix policy: newly flaky tests are quarantined automatically within a day (SE-G18), quarantined counts are a tracked metric with a budget, and chronic flakers are deleted or rewritten - a suite with unmanaged flake trains humans to ignore red (the most corrosive failure mode in CI).
- **QA-G42** Flaky tests are classified by root cause at quarantine time - timing and asynchrony, ordering and interdependence, environment and configuration, test data, or a genuine race - because the class determines the fix and "flaky" is a symptom category, not a cause (SE-G18's quarantine SLA applied portfolio-wide; QA-G31's E2E-specific discipline generalized).
- **QA-G12** Automation selection is deliberate: automate what is repeatable, high-frequency, and objective (regression, contracts, non-functional thresholds); keep humans on what needs judgment (exploratory, usability, acceptance); never automate what cannot be maintained (an unmaintainable test is negative value).
- **QA-G43** Contract tests are generated from the published API specification where the toolchain allows, so the suite and the contract cannot drift silently; consumer-driven contract tests (Pact as the representative tool) verify the provider against each consumer's recorded expectations and are layered with specification-generated tests where both directions of drift matter - and the specification, not the test, remains the source of truth (Vol 6's contract discipline (EV-P2, EV-G12) made mechanical).

Selection (QA-G12) and layering work together: automating everything is how suites become unmaintainable, and layering is how the automated subset stays fast enough to run on every change. The budget that matters most is the commit-gate one, because it is spent on every change - its duration is an engineering constraint like latency, not an accident of suite growth.

- Suites are layered for speed: fast suites gate every commit; heavier suites gate merges or nightly runs; the slowest suites (full E2E, performance) gate releases - gate depth matched to suite cost (Section 9).
- Test parallelization, sharding, and result caching are standard infrastructure; suite duration is a tracked budget like build time (Vol 9, OP-G1).

Two guardrails address trust in the suite itself. Coverage and green runs prove tests executed; they do not prove tests would catch a defect - mutation testing (QA-G39) measures the difference. And as machine-authored tests arrive from agentic pipelines (Vol 12), the question shifts from "did a human verify this?" to "what does this test actually assert?" - **QA-G40** keeps generated tests on the same evidence discipline as every other generated artifact.

- **QA-G39** Test strength is verified, not assumed: mutation testing (or equivalent fault injection) periodically measures whether suites actually detect defects, with mutation scores tracked for critical modules; a suite that kills few mutants is documentation, not defense.
- **QA-G40** Machine-authored tests are verified like generated code (Vol 3, SC-G29): they enter the suite only after review of what they assert, demonstration that they fail on injected defects (mutation or fault-injection evidence), and ownership assignment - generated tests are reviewed like code, not trusted like oracles (QA-G10 and CH-G8 applied to generation; the factory's verify stage depends on this, Vol 12 DF-G1).

# 6. End-to-End Testing Practice

E2E tests exercise complete user journeys through the assembled system. They are the most realistic and the most expensive, brittle-prone tests in the portfolio; the discipline is keeping them few, critical, and trustworthy (QA-G2 pyramid placement).

- **QA-G29** E2E suites cover only the critical user journeys (the archetypal scenarios of Vol 8, AR-P8): the flows whose failure means business harm. Every E2E test must justify itself against the alternative of faster layers; duplication of lower-layer coverage is removed on review.

The brittleness **QA-G30** engineers against has a mechanical source: an E2E test drives a distributed system through an asynchronous interface, so every wait, fixture, and teardown is a synchronization problem. Fixed sleeps "solve" it by guessing a duration - failing under load and slowing the suite even when they work. State-signal waits are not style; they are the determinism mechanism.

- **QA-G30** Determinism is engineered, not hoped for: waits driven by state signals (element presence, response completion, data visibility), never fixed sleeps; fixtures seed known state per run; tests run in isolation with unique data and clean teardown (QA-G6 hermetic discipline at E2E scale).
- **QA-G31** E2E failures are triaged with ownership: on failure, the first question is "product defect or test defect?" - triage is time-boxed, environment vs code causes are distinguished by evidence (the same hypothesis discipline as Vol 1, Section 5.1), and flaky E2E tests are quarantined with the same policy as unit flake (QA-G11).
- **QA-G32** The browser/device/platform matrix is chosen from real user analytics and support data, reviewed on cadence; coverage of the top-used configurations is verified for Tier 0-1 journeys (UI-G29 companion).

The **QA-G32** matrix is a budget like everything else in this section: covering every configuration ever shipped is unachievable, so the analytics-derived top configurations are the claim being tested, and the review cadence keeps that claim aligned with a user base that shifts - devices bought this year, browsers updated last month.

- **QA-A10 - The E2E iceball.** A thousand E2E tests as the primary regression defense: hours of runtime, chronic flake, failures ignored by habit. Remedy: QA-G29 justification purge; push coverage down the pyramid; keep only critical journeys (QA-G2).

# 7. Performance Testing and Tuning

Performance work follows the budget-first doctrine of Vol 1, Section 6 and Vol 4, Section 8: targets exist before testing, and tuning follows measurement. This section defines the verification loop that proves the budgets hold.

The loop has two halves. Testing (Section 7.1) asks whether the system holds its budgets under production-shaped conditions; tuning (Section 7.2) changes the system one measured variable at a time until it does. Both halves fail the same way when rushed: with numbers that cannot be compared to anything and changes that cannot be attributed to anything (CH-P7).

## 7.1 Testing

The four test types below are not variants of one test; they answer four different questions about the same system - sustained peak, failure beyond peak, degradation over time, and sudden demand. Each names the budget it guards, because a performance test without a budget produces anecdotes, not verification (SE-G24).

- **QA-G33** Test types are matched to the quality scenarios they verify (AR-G1): **load** tests expected peak, **stress** tests beyond-peak failure behavior and recovery, **soak** tests duration-dependent defects (leaks, queues, caches), **spike** tests elasticity and cold-start response; each names the budget it guards (SE-G24 enforced by machinery).

The four types in one view:

| Type | Question it answers | Typical defect caught |
| --- | --- | --- |
| Load | Does the system hold budget at expected peak? | Saturated pools, degraded tail latency |
| Stress | How does it fail past peak, and does it recover? | Cascading failure, resources unreleased after overload |
| Soak | What degrades only with time? | Memory leaks, queue growth, cache decay |
| Spike | How does it respond to sudden demand? | Cold-start collapse, autoscaler thrash |

- **QA-G34** Tests run against production-shaped conditions: production-like data volumes and distributions (synthetic or masked - QA-G5), realistic traffic models derived from actual access patterns (including the hot paths and the tail), and environment topology representative of production (Vol 9, OP-G2); a test of 10k rows validating a system serving 10B is fiction.

Realism (QA-G34) is where performance suites quietly fail: real traffic includes hot keys, skewed distributions, and the tail whose latency users actually feel. A benchmark of averages validates a system that will never exist (QA-A12).

- **QA-G35** Every performance test produces comparable evidence: environment and build identity, dataset identity, the measured distributions (median and tail percentiles - means hide the experience), and the budget deltas (CH-G8; results without build/dataset context are unrepeatable noise).

## 7.2 Tuning

Tuning is measurement with a decision attached. Performance intuition is unreliable - the profile routinely contradicts the hypothesis, and unmeasured "improvements" often move cost rather than remove it (QA-A11) - so the statements below sequence the work: baseline first, one variable per cycle, verification at scale. The lever ordering in **QA-G37** is economics, not preference: each level of the sequence is cheaper than the next, so skipping ahead buys complexity before exhausting structure.

- **QA-G36** Tuning follows the measurement loop: establish baseline, profile to find the actual bottleneck (Vol 1, Section 6.2 root-cause list first), change **one** variable, re-measure against baseline, keep or revert with evidence (SE-G23); parallel unmeasured changes make future tuning impossible.
- **QA-G37** Levers are applied in the ordered sequence of Vol 1, Section 6.4 (reduce waste, concurrency, cache, scale out, partition, escalate architecture) - each level exhausted before the next is adopted; workload-specific levers (query plans, index design - DA-C4; cache stampede protection - SE-G25; connection pooling - DA-G3) follow their volume's guidance.
- **QA-G38** Tuning outcomes are verified at scale and fed back: post-change load tests confirm the budget improvement (QA-G33), capacity/headroom targets are updated (IR-G21, OP-G22), and the change is documented in the decision record with before/after evidence (AR-G13).
- **QA-A11 - Tuning theater.** Optimizations driven by intuition (premature caching, speculative queues) without baseline or re-measure, frequently degrading tail latency while improving a dashboard number. Remedy: QA-G36 loop with distribution evidence.
- **QA-A12 - The happy-path benchmark.** Load tests that exercise only the average user and average data, missing the locks, skews, and edge distributions that cause real incidents. Remedy: QA-G34 realism requirements.

# 8. Non-Functional Verification

Non-functional properties - performance, security, recovery, accessibility - fail differently from functional ones: nothing crashes loudly when latency drifts up or a scan policy lapses, so without gates these qualities decay silently until an incident or an audit surfaces them. The statements below wire each quality attribute's verification into the pipeline of Section 9 at the depth its risk tier deserves.

- **QA-G13** Performance verification matches the quality budgets of Vol 1, Section 6 and Vol 4, Section 8, executed per the practice of Section 7; regressions beyond budget fail the gate (SE-G24 enforced by machinery, not memory).
- **QA-G14** Security verification is a gate, not a review-note: SAST, dependency scanning, secret scanning, IaC scanning, and DAST run in-pipeline with tiered blocking policy (SC-G4); AI-bearing flows additionally gate on evaluation suites (AI-G32) and injection-resistance tests (SC-G30).
- **QA-G15** Recovery verification is exercised in-pipeline where feasible and in drills always: restore drills (DA-G5), failover tests (IR-G26), and rollback rehearsal (OP-G8) carry evidence like any other gate (CH-G8).
- Accessibility conformance is part of the definition of done for user-facing change, verified by automated checks plus targeted manual review (Vol 11, Section 6).

The four attributes above decay on different clocks, and verification depth scales with tier (Vol 0, Section 3.2; QA-G16's depth-by-tier rule) - compressed to one view:

| Attribute | What decays silently | Which gate catches it | Verification depth by tier |
| --- | --- | --- | --- |
| Performance | Tail latency creeps and budgets erode; nothing crashes when p99 drifts | Deploy-gate smoke against budget; regression beyond budget blocks promotion (QA-G13) | Full load/stress/soak/spike suites (QA-G33) at Tier 0-1; deploy-gate budget smoke at Tier 2; isolated-environment smoke at Tier 3 |
| Security | Scan coverage lapses, dependency debt accumulates, secrets sprawl | In-pipeline SAST, dependency, secret, and IaC scans, DAST (QA-G14) | Scans run on every change at every tier; blocking thresholds and DAST depth scale by tiered policy (SC-G4) |
| Recovery | Restore paths rot as state and topology change; decay surfaces only when the drill runs | Restore drills, failover tests, and rollback rehearsal carried as gate evidence (QA-G15) | Rehearsal currency checked at the Tier 0-1 release gate (QA-G16); drills always, not tiered away (QA-G15) |
| Accessibility | Automated checks pass while keyboard traps, contrast regressions, and screen-reader failures accumulate | Definition-of-done automated checks plus targeted manual review (Vol 11, Section 6) | Automated checks on every user-facing change at all tiers; manual review depth weighted by risk (QA-P3) |

The common shape: none of these decays loudly, which is why each row's gate lives at pipeline depth rather than audit depth, and QA-P3's risk-based allocation moves the depth where consequence lives.

# 9. Quality Gates in CI/CD

The pipeline is the *enforcement point* of this whole volume: every statement above becomes real by being a gate in the delivery flow (Vol 9 machinery; OP-G10's CI/CD division).

The conversion is the volume's core move: a rule living in a document is applied when someone remembers it, while a rule compiled into the pipeline applies on every change, identically, with evidence attached (CH-G8). Enforcement has failure modes of its own - gates that are slow, noisy, or easy to bypass get routed around, leaving the cost of enforcement without the guarantee - so this section is as much about feedback speed and bypass discipline as about which checks run.

## 9.1 Gate Architecture

The gate sequence in **QA-G16** embodies shift-left as economics: the cheapest checks run first and on the most changes; the most realistic and expensive run last and on the fewest. Each gate answers one question - can this commit build and pass fast scrutiny, does the merged whole still hold its contracts, is the artifact what it claims to be, does the deployment behave, is the release evidence complete - with depth scaled to tier (Vol 0, Section 3.2).

- **QA-G16** The pipeline enforces a standard gate sequence, with depth by tier (Vol 0, Section 3.2):
  1. **Commit gate** (every push, minutes): build, lint/format, static analysis, secret scan, unit tests, affected contract tests.
  2. **Merge gate** (every PR): full unit + integration suites, dependency/SBOM policy (DS-G15, DS-G20), IaC policy checks (IR-G1), coverage delta on changed code, preview-environment smoke (Vol 9, Section 4).
  3. **Artifact gate** (before promotion): image scan, SBOM generation and diff (Vol 2, Section 6.2), provenance attestation (DS-G21), sign verification (IR-G13).
  4. **Deploy gate** (to each environment): integration/E2E subset, performance smoke against budget (QA-G13), progressive-delivery analysis with automated rollback criteria (IR-G17).
  5. **Release gate** (Tier 0-1): release checklist evidence, rollback rehearsal current (OP-C3), error-budget status (OP-G17), UAT sign-off where applicable; where provisioned, the gate's evaluation is triaged by a judgment-model gate (Vol 9, OP-G29) that focuses the human sign-off and never replaces it.
- **QA-G17** Gate policy is explicit per gate: blocking vs advisory, thresholds, and bypass rules (who may bypass, with what record and expiry - Vol 0, Section 3.3); silent advisory-creep (warnings nobody reads) is the anti-pattern that hollows out gates.

**QA-G17** and **QA-G18** govern the two ways this architecture decays: advisory-creep turns a gate into a warning nobody reads - a gate that cannot block is a dashboard, not a gate - and slowness teaches batching and bypass. Duration budgets are therefore enforced as seriously as functional failures, because a slow gate is a gate the organization will eventually route around (QA-A3, QA-A4).

- **QA-G18** Fast feedback is a designed property: commit-gate duration is budgeted (minutes, not hours), achieved by test selection (run affected tests first), parallelization, and caching - a slow pipeline teaches developers to batch commits and bypass gates (the opposite of CH-P10).

## 9.2 Pipeline Quality Itself

The gate architecture is machinery, and machinery has its own quality. This section applies the volume's standards to the pipeline itself: owned and reviewed like production code (Vol 9, OP-G6), with reliability managed as deliberately as any service's, because every downstream quality signal depends on the pipeline's trustworthiness. Evidence discipline (QA-G20) is what separates a gate from a ritual: a green checkmark nobody can inspect certifies nothing.

- **QA-G19** Pipelines are code, reviewed and owned (Vol 9, OP-G6); the pipeline's own reliability is managed: flake rate, duration trend, and infrastructure failures are tracked, and a red pipeline is addressed within the working day (a broken mainline gate stops everyone - treat it as the incident it is).
- **QA-G20** Gate results are evidence bundles, not green checkmarks: each promotion carries machine-readable records of what ran, versions, thresholds, and outcomes (CH-G8; feeds the release certification and the audit trail CH-G2).
- Quality dashboards make the system visible: escape rate, flake rate, gate pass/bypass rates, coverage deltas, suite durations, and DORA flow metrics (OP-G1) reviewed on the cadence of Vol 9, Section 6 - the QA system improves itself by the same loop (Vol 0, Section 3.4).
- **QA-A3 - The gauntlet.** Sequential gates stacked so late and so slow that developers route around them. Remedy: shift everything possible left (QA-P2) and keep the commit gate fast (QA-G18).
- **QA-A4 - Gate inflation.** Adding checks until pipelines take hours and every failure is "probably flaky". Remedy: budgets (QA-G18), quarantine policy (QA-G11), and periodic gate review - remove checks that no longer change decisions.
- **QA-A5 - Evidence-free release.** "It passed" with no artifacts to inspect. Remedy: QA-G20 evidence bundles as the release contract.

## 9.3 Proof-Carrying Gates with Lean

The gates of Sections 9.1-9.2 turn claims into evidence: tests run, scans complete, thresholds hold. For logic-dense, high-consequence changes, evidence can be made stronger than sampling: a proof assistant checks a machine-checked argument against a formal model, and the check is reproducible from source. Lean 4 is the representative instance - a dependently typed programming language and theorem prover whose small kernel rechecks proof terms, whose `#print axioms` audit exposes the assumptions a theorem depends on, and whose toolchain is pinned by `lean-toolchain`. The durable pattern is stated first: three obligations - intent to proposal, proposal to code, code to tests - each discharged as a formal theorem checked by the kernel and reported as gate evidence.

The trust boundary is stated before the mechanism because overclaim is the failure mode (QA-A13). Lean proves a proposition relative to explicit definitions and axioms: it does not decide whether an English sentence was translated faithfully, and it does not by itself prove arbitrary hand-written code in another language. "Definitive" here means kernel acceptance of the stated formal claim - no `sorry`/`admit`, whose `sorryAx` can prove anything, and no undeclared axioms or compiler-trust shortcuts masquerading as proof; "deterministic" means the same commit, proof source, and pinned toolchain yield the same kernel result, bound in evidence (QA-G20). Connecting prose intent to a formal model is an explicit, accountable act: an owner attests that the formalization captures the idea, and a witness shows the model is non-vacuous. Connecting a model to production code requires either compiling/extracting from the proved source or a machine-checked refinement relation; any unmodeled shell is declared as unverified surface, never implied proved. Connecting code to tests requires the test oracle to agree with the proved model and the suite to demonstrate it fails on violations rather than merely executing (QA-G39).

The three obligations in one view:

| Link | Formal claim | Required evidence | Outcome |
| --- | --- | --- | --- |
| Intent -> proposal | The formal intent model is satisfiable and the OpenSpec proposal refines or entails it without contradiction | Lean definitions plus a theorem linking formalized acceptance criteria and domain model to the proposal's requirements and scenarios (QA-G3); non-vacuity witness; accountable owner's formalization attestation; theorem IDs mapped to proposal IDs | `proved` only when the kernel check and attestation match the proposal hash |
| Proposal -> code | The proved Lean core satisfies the proposal spec; in-scope production code is generated from that proved source or tied to it by a refinement theorem | Lean definitions, refinement/equivalence theorem, compiled/extracted artifact hash, interface boundary map; unverified shell listed as `out-of-scope` | `proved` for the declared scope, with any shell explicitly `out-of-scope` |
| Code -> tests | Every in-scope criterion/test is linked to the Lean specification and the oracle matches it; the suite detects violations | Theorem/test traceability matrix (QA-G3), proved oracle agreement, model-generated vectors where used, mutation/fault-injection result (QA-G39) | `proved` when every in-scope criterion has linked theorem and detection evidence |

- **QA-G45** Proof-carrying verification is the three-link chain for proof-required changes: for a change designated proof-required by risk tier and logic density (QA-P3; Vol 0 Section 3.2), the change carries a kernel-checked Lean artifact for each link - intent to proposal (formal model, refinement/entailment theorem, non-vacuity witness, and an accountable owner's formalization attestation because prose equivalence is not decidable), proposal to code (a proved Lean core compiled/extracted as the implementation or tied by machine-checked refinement to the in-scope code), and code to tests (criterion-to-theorem traceability, proved oracle agreement, and mutation/fault-injection evidence that the suite detects violations, QA-G39). The proof is checked under a pinned `lean-toolchain` with no `sorry`/`admit`, no `sorryAx`, and no undeclared axioms or unapproved compiler-trust shortcuts; "definitive" means kernel acceptance of the stated formal claims, "deterministic" means the same commit, proof source, and toolchain yield the same result (CH-G8, CH-P12), and any unverified shell is declared rather than implied proved.
- **QA-G46** Proof outcomes gate the ticket transition: each link reports a machine-readable outcome - `proved`, `failed`, `incomplete`, or `out-of-scope` - bound to commit, proposal version/hash, formal model hash, theorem identifiers, toolchain pin, dependency pins, and axiom audit in the gate evidence bundle (QA-G20, QA-G16). Every in-scope link is `proved` for the ticket to advance to its next step; a `failed` or `incomplete` outcome, or an unapproved `out-of-scope` surface, blocks the transition. Weakening a theorem, adding an axiom, or widening `out-of-scope` to pass requires a recorded exception with owner, compensating controls, and expiry (QA-G17; Vol 0 Section 3.3), and the proof check runs as a pipeline gate rather than a manual assertion (QA-G10 discipline applied to proof artifacts).
- **QA-A13 - Proof theater.** Calling a Lean proof a proof of the idea when it proves only a convenient or vacuous formalization, leaving `sorry`/`admit`/`sorryAx`, undeclared axioms, or compiler-trust shortcuts in the trusted base, equating a verified model with unverified production code, or quietly weakening a theorem or waiving a failed/incomplete outcome to advance the ticket. Remedy: QA-G45's formalization attestation, non-vacuity witness, axiom audit, pinned toolchain, and declared unverified surface; QA-G46's recorded exception with owner, compensating controls, and expiry.

A worked example makes the three links concrete. An overdraft rule changes: intent is "a withdrawal is permitted when the account stays at or above zero after the withdrawal, including the exactly-at-limit case, and rejected otherwise." The intent link formalizes the domain as balances, limits, and amounts in Lean, proves a non-vacuous witness (accounts exist where withdrawal is permitted and rejected), and records the owner's attestation that this model is the idea. The proposal link proves the OpenSpec proposal's added rule entails the intent theorem, including the boundary case, and maps each proposal scenario to a theorem name. The code link puts the pure `canWithdraw` decision in a Lean module, proves its boundary theorem, and either compiles/extracts that module as the authoritative implementation or proves a refinement relation to the TypeScript or Python function; the HTTP and persistence shell is declared `out-of-scope` and remains under contract tests. The test link maps each scenario to a Lean `example`/theorem, proves the property-test oracle equals the Lean spec, and runs a mutation that flips `<=` to `<` - the suite must fail or the test link is not proved. The gate bundles commit, proposal hash, model hash, theorem IDs, toolchain pin, `#print axioms` output, and per-link outcome: all `proved` advances the ticket; a `sorry`, a failed check, or an unapproved shell blocks it.

Risk-based depth governs admission: proof-required is designated by risk tier and logic density (QA-P3; Vol 0 Section 3.2), not universal; the proof gate extends the gate sequence of QA-G16 as a blocking check and never replaces the rest of the portfolio (QA-G2) - runtime, environment, performance, and human acceptance properties still need their own evidence. The proof obligations are production artifacts: reviewed, owned, refactored, and rechecked on every change under QA-G10 discipline.

# 10. Agent Adherence Checklist

- [ ] QA-C1 Changes carry acceptance criteria that trace to automated tests (QA-G3).
- [ ] QA-C2 New/changed boundaries are covered by contract tests in the suite (QA-G2, Vol 1 SE-G20).
- [ ] QA-C3 No production personal data in test data, environments, or AI context; synthetic/masked only (QA-G5, CH-G9).
- [ ] QA-C4 Defect fixes link the verifying regression test before closure (QA-G7, SE-G17).
- [ ] QA-C5 New tests are deterministic and owned; flaky tests quarantined, not ignored (QA-G10, QA-G11).
- [ ] QA-C6 Non-functional budgets (performance, security scans, recovery) verified at the right gate for the change tier (QA-G13, QA-G14, QA-G15).
- [ ] QA-C7 Pipeline changes keep the commit gate inside its duration budget; added checks justified and reviewed (QA-G18, QA-G19).
- [ ] QA-C8 Gate bypasses (if any) carry record, owner, and expiry (QA-G17, Vol 0 Section 3.3).
- [ ] QA-C9 Promotion evidence bundle complete: what ran, versions, thresholds, outcomes (QA-G20).
- [ ] QA-C10 Rollback and restore evidence current for the affected system (QA-G15, OP-G8, DA-G5).
- [ ] QA-C11 Escape-risk review: could this change's failure class evade current gates? If yes, propose a new gate or test (QA-P2, QA-G9).
- [ ] QA-C12 All deviations recorded with rationale and expiry (Vol 0, Section 3.3).
- [ ] QA-C13 Logic-dense changes followed a test-first cycle with refactor pass, or the inapplicability is stated (QA-G21, QA-G23).
- [ ] QA-C14 BDD scenarios (where used) are declarative, in domain language, traced to acceptance criteria, and running (QA-G24, QA-G26, QA-G25).
- [ ] QA-C15 E2E additions justified as critical journeys with deterministic waits and isolated data (QA-G29, QA-G30).
- [ ] QA-C16 Performance changes carry baseline, single-variable evidence, and post-change verification against budget (QA-G36, QA-G38).
- [ ] QA-C17 Performance tests state dataset, environment, and build identity; distributions reported with tails (QA-G34, QA-G35).
- [ ] QA-C18 Proof-required changes carry kernel-checked Lean artifacts for all three links with owner formalization attestation, no `sorry`/undeclared axioms, pinned toolchain, and declared unverified surface (QA-G45).
- [ ] QA-C19 Proof outcomes are machine-readable, bound to commit, proposal, model, theorem IDs, toolchain, and axiom audit, and gate the ticket transition; failed or incomplete outcomes block advancement and any exception carries record, owner, and expiry (QA-G46, QA-G17, Vol 0 Section 3.3).

# 11. Extensibility and Cross-References

- Verification paradigms evolve (AI-judged evaluation suites, chaos-as-gate, synthetic monitoring in pipelines, formal verification for critical invariants); they extend Sections 7-9 as new gate types - the gate architecture (sequence, policy, evidence, feedback speed) is the constant. Method innovations (property-based BDD bindings, AI-assisted test generation) enter through the same evidence discipline (QA-G10, CH-G8): generated tests are reviewed like code, not trusted like oracles (Vol 3, SC-G29).
- **Cross-references:** testing craft and the pyramid - Vol 1, Section 4; code-level regression and flake policy - Vol 1, SE-G17/18; performance budgets and root-cause list - Vol 1, Section 6; pipeline machinery and GitOps flow - Vol 9; security scanning and gate policy - Vol 3, SC-G4; dependency/SBOM gates - Vol 2; progressive delivery and rollback - Vol 4, IR-G17 and Vol 9, OP-G8; UI test layers - Vol 11, Section 8; AI evaluation gates - Vol 7, AI-G32; risk tiers and exceptions - Vol 0.
