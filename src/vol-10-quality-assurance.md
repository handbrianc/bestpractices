# 1. Scope

This volume governs quality assurance as an engineering system: the QA approach (strategy, test design, test data, defect management), development-integrated testing methods (TDD, BDD), test automation at scale, end-to-end testing, performance testing and tuning, non-functional verification, and - critically - how quality gates are wired into DevOps CI/CD pipelines so that quality is enforced continuously by the delivery machine rather than inspected in at the end.

- Division of labor: **Vol 1** defines the testing craft of individual changes (the pyramid, deterministic tests, regression discipline); **this volume** defines the *system* of quality - strategy, methods, gates, metrics, and the pipeline contract. **Vol 9** provides the delivery machinery these gates run inside.
- Load this volume for: test strategy or plan work, TDD/BDD method adoption, test automation design, E2E suite design, performance test and tuning work, defect process design, and CI/CD quality-gate configuration.
- Technology-agnostic: CI engines, test frameworks, BDD tools, and load generators are representative instances; the gate architecture and method discipline are the durable content.

# 2. The QA Approach

## 2.1 Principles

- **QA-P1 - Quality is built in, not inspected in.** Testing verifies quality was engineered; it cannot retrofit it. Prevention (design review, static analysis, pair review) outranks detection; detection outranks escaped defects (Deming's principle operationalized for software).
- **QA-P2 - Shift left, verify continuously.** Quality activities move as early as possible (requirements testability, design review, developer-run tests) and repeat at every stage; "QA at the end" is a schedule risk, not a phase (CH-P10).
- **QA-P3 - Risk-based depth.** Test effort is allocated by consequence and probability of failure (Vol 0, Section 3.2 tiers applied to test design): critical paths get exhaustive treatment, edge features get sampling, experiments get smoke coverage.
- **QA-P4 - Whole-team quality.** Quality is every role's accountability - engineers, product, and QA specialists together; specialists set strategy, coach, and guard the gates rather than act as a downstream bottleneck (OP-P2 for quality).

## 2.2 The Test Strategy

- **QA-G1** Every system has a written, versioned test strategy: its quality risks, the test types employed (including the methods of Section 3), coverage targets by risk, environments and data approach, gate policy (Section 9), and owners. A strategy living in someone's head is not a strategy (CH-A4).
- **QA-G2** The test portfolio is deliberately balanced across types, roughly in the classic pyramid shape with risk-based adjustments: unit (majority, fast, developer-owned - Vol 1 Section 4), contract tests at every true boundary (Vol 1, SE-G20; Vol 6, EV-G12), integration for service assemblies, end-to-end for the few critical user journeys (Section 6), and specialized suites (performance, security, accessibility, recovery) proportionate to the driving quality attributes (AR-G1).
- **QA-G3** Acceptance criteria are defined before implementation, are testable as written, and trace to tests; criterion without a verifying test is a wish, test without a criterion is wandering (CH-G8 at the requirement level).
- **QA-G4** Exploratory testing is a scheduled, chartered activity for Tier 0-1 systems - time-boxed investigations with documented charters and findings - because scripted suites only verify what is already specified.
- User acceptance testing (UAT) runs against production-like data and environments (Vol 9, OP-G2), with entry/exit criteria; UAT sign-off is evidence, not ceremony.

## 2.3 Test Data and Environments

- **QA-G5** Test data is synthetic or irreversibly masked; production personal data never enters test environments, lower environments, or AI context (CH-G9, SC-G17 - this is a hard line, not a preference).
- **QA-G6** Test data management is engineered: generators and factories are versioned code (Vol 1, Section 4), datasets cover boundary and negative classes, and data setup is fast enough that tests stay hermetic.
- Environments for testing are provisioned by the same IaC and GitOps flows as production (Vol 4, Vol 9); an environment that cannot be recreated is not a test environment, it is a liability (IR-P3).

# 3. Development-Integrated Testing Methods

## 3.1 Test-Driven Development (TDD)

TDD is a design method that happens to produce tests: write the failing test that expresses the next small behavior, make it pass with the simplest sufficient implementation, then refactor under the test's protection (red - green - refactor).

- **QA-P5 - Test-first is a design activity.** The value of TDD is the design pressure: tests written first force units to be small, decoupled, and consumed through their interface before they exist (SE-P4 enforced by construction). Tests written after the fact verify, but cannot retroactively provide that design pressure.
- **QA-G21** TDD is the default method for logic-dense, rule-bearing code (calculations, state machines, parsers, validation, policy): the test list is built from acceptance criteria (QA-G3), one behavior at a time, and each cycle ends with a refactor pass before the next test is added.
- **QA-G22** TDD discipline: observe the cycle's order (red first - a test that cannot fail is not a test), assert one behavior per test, keep the steps minutes-sized, and let the growth of tests drive extraction of design seams rather than pre-planned architecture (SE-G1, SE-G4 in feedback loop form).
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

- **QA-G7** Every defect has a lifecycle with recorded state (new, triaged, in-progress, verified, closed) and every closed defect links its verifying test (SE-G17).
- **QA-G8** Severity measures user impact; priority measures fix urgency; both are assigned in triage by named owners with SLAs by severity tier (SC-G27 pattern applied to defects: actively-exploitable/sev-1 within days, sev-2 within the sprint, high within a policy window, the rest batched).
- **QA-G9** Defect escape analysis runs on cadence: where did defects originate, where should they have been caught, and which gate/phase upgrade prevents the class - individual findings feed systemic prevention (Vol 1, Section 5.3 blameless discipline).
- **QA-A1 - The defect graveyard.** A backlog of stale tickets nobody triages, decaying into noise. Remedy: triage cadence with owners and SLAs (QA-G8); anything older than policy is re-triaged or closed with rationale.
- **QA-A2 - Test-the-ticket QA.** Verifiers manually re-checking what an automated test already proves. Reserve human verification for judgment (exploratory, UAT, acceptance) - automation covers the repeatable (CH-P3).

# 5. Test Automation at Scale

- **QA-G10** Automated tests are production code by every standard of Vol 1: reviewed, versioned, owned, refactored, and covered by the same hygiene (a test suite is a system; rotting suites get decommissioned like services).
- **QA-G11** Flake is engineered down with a quarantine-and-fix policy: newly flaky tests are quarantined automatically within a day (SE-G18), quarantined counts are a tracked metric with a budget, and chronic flakers are deleted or rewritten - a suite with unmanaged flake trains humans to ignore red (the most corrosive failure mode in CI).
- **QA-G12** Automation selection is deliberate: automate what is repeatable, high-frequency, and objective (regression, contracts, non-functional thresholds); keep humans on what needs judgment (exploratory, usability, acceptance); never automate what cannot be maintained (an unmaintainable test is negative value).
- Suites are layered for speed: fast suites gate every commit; heavier suites gate merges or nightly runs; the slowest suites (full E2E, performance) gate releases - gate depth matched to suite cost (Section 9).
- Test parallelization, sharding, and result caching are standard infrastructure; suite duration is a tracked budget like build time (Vol 9, OP-G1).
- **QA-G39** Test strength is verified, not assumed: mutation testing (or equivalent fault injection) periodically measures whether suites actually detect defects, with mutation scores tracked for critical modules; a suite that kills few mutants is documentation, not defense.
- **QA-G40** Machine-authored tests are verified like generated code (Vol 7, SC-G29): they enter the suite only after review of what they assert, demonstration that they fail on injected defects (mutation or fault-injection evidence), and ownership assignment - generated tests are reviewed like code, not trusted like oracles (QA-G10 and CH-G8 applied to generation; the factory's verify stage depends on this, Vol 12 DF-G1).

# 6. End-to-End Testing Practice

E2E tests exercise complete user journeys through the assembled system. They are the most realistic and the most expensive, brittle-prone tests in the portfolio; the discipline is keeping them few, critical, and trustworthy (QA-G2 pyramid placement).

- **QA-G29** E2E suites cover only the critical user journeys (the archetypal scenarios of Vol 8, AR-P8): the flows whose failure means business harm. Every E2E test must justify itself against the alternative of faster layers; duplication of lower-layer coverage is removed on review.
- **QA-G30** Determinism is engineered, not hoped for: waits driven by state signals (element presence, response completion, data visibility), never fixed sleeps; fixtures seed known state per run; tests run in isolation with unique data and clean teardown (QA-G6 hermetic discipline at E2E scale).
- **QA-G31** E2E failures are triaged with ownership: on failure, the first question is "product defect or test defect?" - triage is time-boxed, environment vs code causes are distinguished by evidence (the same hypothesis discipline as Vol 1, Section 5.1), and flaky E2E tests are quarantined with the same policy as unit flake (QA-G11).
- **QA-G32** The browser/device/platform matrix is chosen from real user analytics and support data, reviewed on cadence; coverage of the top-used configurations is verified for Tier 0-1 journeys (UI-G29 companion).
- **QA-A10 - The E2E iceball.** A thousand E2E tests as the primary regression defense: hours of runtime, chronic flake, failures ignored by habit. Remedy: QA-G29 justification purge; push coverage down the pyramid; keep only critical journeys (QA-G2).

# 7. Performance Testing and Tuning

Performance work follows the budget-first doctrine of Vol 1, Section 6 and Vol 4, Section 8: targets exist before testing, and tuning follows measurement. This section defines the verification loop that proves the budgets hold.

## 7.1 Testing

- **QA-G33** Test types are matched to the quality scenarios they verify (AR-G1): **load** tests expected peak, **stress** tests beyond-peak failure behavior and recovery, **soak** tests duration-dependent defects (leaks, queues, caches), **spike** tests elasticity and cold-start response; each names the budget it guards (SE-G24 enforced by machinery).
- **QA-G34** Tests run against production-shaped conditions: production-like data volumes and distributions (synthetic or masked - QA-G5), realistic traffic models derived from actual access patterns (including the hot paths and the tail), and environment topology representative of production (Vol 9, OP-G2); a test of 10k rows validating a system serving 10B is fiction.
- **QA-G35** Every performance test produces comparable evidence: environment and build identity, dataset identity, the measured distributions (median and tail percentiles - means hide the experience), and the budget deltas (CH-G8; results without build/dataset context are unrepeatable noise).

## 7.2 Tuning

- **QA-G36** Tuning follows the measurement loop: establish baseline, profile to find the actual bottleneck (Vol 1, Section 6.2 root-cause list first), change **one** variable, re-measure against baseline, keep or revert with evidence (SE-G23); parallel unmeasured changes make future tuning impossible.
- **QA-G37** Levers are applied in the ordered sequence of Vol 1, Section 6.4 (reduce waste, concurrency, cache, scale out, partition, escalate architecture) - each level exhausted before the next is adopted; workload-specific levers (query plans, index design - DA-C4; cache stampede protection - SE-G25; connection pooling - DA-G3) follow their volume's guidance.
- **QA-G38** Tuning outcomes are verified at scale and fed back: post-change load tests confirm the budget improvement (QA-G33), capacity/headroom targets are updated (IR-G21, OP-G22), and the change is documented in the decision record with before/after evidence (AR-G13).
- **QA-A11 - Tuning theater.** Optimizations driven by intuition (premature caching, speculative queues) without baseline or re-measure, frequently degrading tail latency while improving a dashboard number. Remedy: QA-G36 loop with distribution evidence.
- **QA-A12 - The happy-path benchmark.** Load tests that exercise only the average user and average data, missing the locks, skews, and edge distributions that cause real incidents. Remedy: QA-G34 realism requirements.

# 8. Non-Functional Verification

- **QA-G13** Performance verification matches the quality budgets of Vol 1, Section 6 and Vol 4, Section 8, executed per the practice of Section 7; regressions beyond budget fail the gate (SE-G24 enforced by machinery, not memory).
- **QA-G14** Security verification is a gate, not a review-note: SAST, dependency scanning, secret scanning, IaC scanning, and DAST run in-pipeline with tiered blocking policy (SC-G4); AI-bearing flows additionally gate on evaluation suites (AI-G32) and injection-resistance tests (SC-G30).
- **QA-G15** Recovery verification is exercised in-pipeline where feasible and in drills always: restore drills (DA-G5), failover tests (IR-G26), and rollback rehearsal (OP-G8) carry evidence like any other gate (CH-G8).
- Accessibility conformance is part of the definition of done for user-facing change, verified by automated checks plus targeted manual review (Vol 11, Section 6).

# 9. Quality Gates in CI/CD

The pipeline is the *enforcement point* of this whole volume: every statement above becomes real by being a gate in the delivery flow (Vol 9 machinery; OP-G10's CI/CD division).

## 9.1 Gate Architecture

- **QA-G16** The pipeline enforces a standard gate sequence, with depth by tier (Vol 0, Section 3.2):
  1. **Commit gate** (every push, minutes): build, lint/format, static analysis, secret scan, unit tests, affected contract tests.
  2. **Merge gate** (every PR): full unit + integration suites, dependency/SBOM policy (DS-G15, DS-G20), IaC policy checks (IR-G1), coverage delta on changed code, preview-environment smoke (Vol 9, Section 4).
  3. **Artifact gate** (before promotion): image scan, SBOM generation and diff (Vol 2, Section 6.2), provenance attestation (DS-G21), sign verification (IR-G13).
  4. **Deploy gate** (to each environment): integration/E2E subset, performance smoke against budget (QA-G13), progressive-delivery analysis with automated rollback criteria (IR-G17).
  5. **Release gate** (Tier 0-1): release checklist evidence, rollback rehearsal current (OP-C3), error-budget status (OP-G17), UAT sign-off where applicable; where provisioned, the gate's evaluation is triaged by a judgment-model gate (Vol 9, OP-G29) that focuses the human sign-off and never replaces it.
- **QA-G17** Gate policy is explicit per gate: blocking vs advisory, thresholds, and bypass rules (who may bypass, with what record and expiry - Vol 0, Section 3.3); silent advisory-creep (warnings nobody reads) is the anti-pattern that hollows out gates.
- **QA-G18** Fast feedback is a designed property: commit-gate duration is budgeted (minutes, not hours), achieved by test selection (run affected tests first), parallelization, and caching - a slow pipeline teaches developers to batch commits and bypass gates (the opposite of CH-P10).

## 9.2 Pipeline Quality Itself

- **QA-G19** Pipelines are code, reviewed and owned (Vol 9, OP-G6); the pipeline's own reliability is managed: flake rate, duration trend, and infrastructure failures are tracked, and a red pipeline is addressed within the working day (a broken mainline gate stops everyone - treat it as the incident it is).
- **QA-G20** Gate results are evidence bundles, not green checkmarks: each promotion carries machine-readable records of what ran, versions, thresholds, and outcomes (CH-G8; feeds the release certification and the audit trail CH-G2).
- Quality dashboards make the system visible: escape rate, flake rate, gate pass/bypass rates, coverage deltas, suite durations, and DORA flow metrics (OP-G1) reviewed on the cadence of Vol 9, Section 6 - the QA system improves itself by the same loop (Vol 0, Section 3.4).
- **QA-A3 - The gauntlet.** Sequential gates stacked so late and so slow that developers route around them. Remedy: shift everything possible left (QA-P2) and keep the commit gate fast (QA-G18).
- **QA-A4 - Gate inflation.** Adding checks until pipelines take hours and every failure is "probably flaky". Remedy: budgets (QA-G18), quarantine policy (QA-G11), and periodic gate review - remove checks that no longer change decisions.
- **QA-A5 - Evidence-free release.** "It passed" with no artifacts to inspect. Remedy: QA-G20 evidence bundles as the release contract.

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

# 11. Extensibility and Cross-References

- Verification paradigms evolve (AI-judged evaluation suites, chaos-as-gate, synthetic monitoring in pipelines, formal verification for critical invariants); they extend Sections 7-9 as new gate types - the gate architecture (sequence, policy, evidence, feedback speed) is the constant. Method innovations (property-based BDD bindings, AI-assisted test generation) enter through the same evidence discipline (QA-G10, CH-G8): generated tests are reviewed like code, not trusted like oracles (Vol 7, SC-G29).
- **Cross-references:** testing craft and the pyramid - Vol 1, Section 4; code-level regression and flake policy - Vol 1, SE-G17/18; performance budgets and root-cause list - Vol 1, Section 6; pipeline machinery and GitOps flow - Vol 9; security scanning and gate policy - Vol 3, SC-G4; dependency/SBOM gates - Vol 2; progressive delivery and rollback - Vol 4, IR-G17 and Vol 9, OP-G8; UI test layers - Vol 11, Section 8; AI evaluation gates - Vol 7, AI-G32; risk tiers and exceptions - Vol 0.
