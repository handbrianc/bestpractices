# 1. Scope

This volume governs how software is housed and run: infrastructure as code, cloud architecture, containerization, Kubernetes operations, zero-downtime release strategies, virtualization and compute placement, and the operational practices that keep environments reliable. It is provider-agnostic; clouds, container runtimes, and orchestrators are representative instances of durable patterns.

- Pairs with **Vol 3** (security implementation of identity, network, and hardening), **Vol 1** (twelve-factor application contract), **Vol 5** (data stores as attached services), **Vol 6** (messaging infrastructure).

# 2. Infrastructure as Code (IaC)

## 2.1 Principles

- **IR-P1 - Infrastructure is code: versioned, reviewed, testable, and reproducible.** Clicking consoles creates unrepeatable history; declarations create auditable, reversible change (CH-P3, CH-A1 remedy).
- **IR-P2 - Declare desired state; let reconciliation do the doing.** Declarative definitions converge actual state to declared state and make drift visible and correctable.
- **IR-P3 - Everything rebuildable from source.** Any environment - including production - can be recreated from the repository plus data backups. If it cannot, the recovery plan is fictional.

## 2.2 Guardrails

- **IR-G1** All non-ephemeral infrastructure changes flow through code review; console changes are treated as incidents to be codified (or prevented by restricted console permissions).
- **IR-G2** State and secrets are never hardcoded: parameters, variables, and secret references come from managed stores; no credentials in templates (CH-G3).
- **IR-G3** Modules are the unit of reuse: composable, versioned, documented, owned, and consumed by reference - copy-paste infrastructure compounds drift and knowledge rot.
- **IR-G4** Every plan (proposed diff of infrastructure) is reviewed before apply; applies are executed by pipelines with least-privilege identities, not developer workstations.
- **IR-G5** The declared state of production is verified against actual state continuously; unexplained drift raises an alert, and its cause is reconciled - not absorbed (CH-A5).
- Test infrastructure changes like code: static analysis/linting, policy checks, plan preview in a sandbox, and smoke verification after apply. Destructive operations (replacement, deletion of stateful resources) require explicit, reviewed confirmation.
- Environment parity (Vol 1, factor 10) is achieved by parameterizing the same modules, not by forking copies per environment.

## 2.3 Anti-Patterns

- **IR-A1 - ClickOps.** Manual console changes; the cause of most drift and much tribal knowledge. Remedy: IR-G1 plus restricted permissions.
- **IR-A2 - Terraforming-by-memory.** Templates whose only documentation is the author. Remedy: module documentation and runnable examples as deliverables.
- **IR-A3 - State-in-a-laptop.** Local-only infrastructure state (or local-only Kubernetes applied resources). Remedy: centralized, locked, backed-up state with pipeline-only access.

# 3. Cloud Architecture

- **IR-P4 - The cloud is rented capacity with programmable control planes; treat every dependency on it as an architectural decision with an exit cost.** Portability is a spectrum, not a binary: portability concerns attach to code (keep clean), data (plan the movement), and integration (assume the stickiest).
- **IR-G6** Managed services over self-operated equivalents when the managed option meets requirements on capability, security, data governance, and cost; self-management is chosen for control, not for habit - and carries its own operational budget.
- **IR-G7** Every cloud dependency is inventoried with its blast radius, lock-in degree, and exit sketch recorded in the decision record; proprietary convenience features are used knowingly (CH-P6 reversibility).
- **IR-G8** Multi-environment (at minimum: non-production and production) with identity, network, and data isolation between them; promotion between environments follows the same artifact (Vol 1, factor 5).
- Design identity-first: workloads authenticate as identities with scoped roles; humans federate through SSO with MFA; static long-lived credentials are phased out (SC-G22 implemented here).
- Capacity and quotas are engineered: pre-request increases before they are needed; autoscaling limits and cost ceilings are set with alerts, so scaling incidents are not cost incidents.
- **IR-A4 - Lift-and-shift-by-default.** Migrating monolith assumptions onto elastic platforms without re-architecting state, scaling, or failure models - paying cloud prices for datacenter behavior.
- **IR-A5 - regions-as-an-afterthought.** Availability and data-residency requirements discovered after architecture. Decide placement, redundancy, and residency explicitly per workload tier (Vol 0, Section 3.2).

# 4. Containerization

## 4.1 Principles

- **IR-P5 - Images are immutable artifacts.** Build once from source (Vol 1, factor 5), promote by digest, never mutate in place; runtime variability belongs to configuration, not to image edits.
- **IR-P6 - Minimal, purpose-built images.** Each image does one job; every added package is attack surface, build time, and pull cost.

## 4.2 Guardrails

- **IR-G9** Production images derive from minimal, supported bases, pinned by digest; the base is tracked as a Tier 0 dependency (Vol 2).
- **IR-G10** Containers run as non-root, with read-only root filesystems where feasible, dropped capabilities, and no privileged mode; the security context is declared in code (IaC/orchestrator manifests), not by convention.
- **IR-G11** Multi-stage builds keep build tooling out of runtime images; final images contain only the artifact and its runtime dependencies.
- **IR-G12** The container image build generates/attaches an SBOM and vulnerability scan; failing findings block release per policy (Vol 2, Sections 6-8).
- **IR-G13** Images carry explicit metadata (source revision, build provenance, maintainer) and follow semantic, traceable tagging; `latest` is banned from production references (DS-G27 analog).
- Application code runs as the main process (PID 1 or supervised); signals are handled for graceful shutdown (Vol 1, factor 9); sidecar responsibilities (proxy, log shipper) are separate images.
- **IR-A6 - Snowflake containers.** Images patched by hand at 2 a.m. Remedy: rebuild from base updates; emergency fixes become code.

# 5. Kubernetes Operations

Kubernetes is the representative instance of a declarative, API-driven runtime; its concepts (declarative resources, controllers, reconciliation) generalize.

## 5.1 Deployment and Release

- **IR-G14** Workload specifications live in version-controlled manifests (or are generated from them); "applied by hand" resources are drift to be reconciled (IR-G1, IR-G5 restated at runtime level).
- **IR-G15** Every service defines its resource requests/limits from measurement; limits without data cause silent throttling, requests without data cause bin-packing chaos (SE-P7 applied to infrastructure).
- **IR-G16** Rolling updates are the default with readiness probes gating traffic and max-unavailable/max-surge set deliberately; database-schema-breaking changes coordinate with rollout strategy (cross Vol 5, Section 5).
- **IR-G17** Progressive delivery for Tier 0-1 services: canary or staged rollout with automated analysis (error rate, latency) and automatic rollback on regression (CH-G6).
- **IR-G18** Pre-stop hooks and termination grace periods are configured so in-flight requests complete on shutdown; disruption budgets (PDBs) protect availability during node maintenance.
- **IR-G40** Deploying code and releasing it to users are distinct events; exposure moves deliberately through dark launches and feature flags rather than as a deployment side effect (flag ownership and removal dates per SE-P8; IR-G17 is the traffic-side counterpart for Tier 0-1).
- **IR-G41** Every Tier 0-1 service declares its zero-downtime strategy - rolling (default, IR-G16), blue-green, or canary (IR-G17) - chosen from the service's state shape and tier; the strategy names the platform mechanism (rolling update, load-balancer swap with connection draining, DNS cutover), how versions coexist, and how cutover reverses, and is recorded in the service's decision record (IR-G19 pattern). The properties, not the product, are the standard.
- **IR-G42** Cutover gates on health, not elapsed time: readiness gating applies at every traffic shift (IR-G16), success criteria are pre-declared, and the declared critical journeys are verified post-shift - synthetically or by smoke - before old capacity is destroyed.
- **IR-G43** Version skew is engineered, not tolerated: old and new versions serve concurrently within a declared skew window - contracts stay backward-compatible across it (SE-G16), connections and sessions drain on the way out (IR-G18), and shared state (caches, queues, schemas) is readable by both versions; schema steps deploy independently of code steps (DA-G19 expand-migrate-contract is the canonical pattern).
- **IR-G44** Reversal is rehearsed, not theoretical: each release names its reversal operation in platform terms and exercises it in staging at release-rehearsal cadence; a reversal that requires state incompatible with the old version is not a reversal, it is a second migration (DA-G19 discipline). OP-G8 stays canonical for the GitOps revert-and-reconcile mechanism.
- Secrets reach workloads through the platform's secret mechanism with least privilege per workload; environment-scoped namespaces enforce blast-radius boundaries (SC-G14 at runtime).
- **IR-A15 - Deploy-night heroics.** Cutover improvised at deploy time, driven from a console, with rollback attempted for the first time in production. Remedy: declared strategy and rehearsed reversal (IR-G41, IR-G44); emergency console actions are codified within one business day (IR-G24).
- **IR-A16 - The schema-coupled release.** Code and schema ship as one indivisible big-bang, so neither can roll back without breaking the other. Remedy: DA-G19 expand-migrate-contract with IR-G43 skew discipline - every step deployable and revertible alone.

## 5.2 Platform Hygiene

- **IR-G39** Namespace-per-team/service boundary with resource quotas and network policies default-deny; admission policy (schema validation, security context, provenance verification) enforced platform-wide, not per-team folklore.
- Autoscaling (HPA/VPA or equivalents) tuned from load tests, not guesses; scale-out is exercised before it is needed (Vol 1, factor 8).
- Cluster upgrades are routine, scheduled, and rehearsed in a staging cluster; addon and API-version deprecations are tracked as dependency risk (Vol 2 cadence applied to platform).
- Node hygiene: minimal host OS, automated patching cadence, taints for specialized workloads (GPU, memory-optimized), and consolidation ratio measured against cost.
- **IR-A7 - YAML sprawl without ownership.** Thousands of manifests nobody can explain. Remedy: modules/templates with owners, generated docs, and removal review for unused resources.
- **IR-A8 - Pet clusters.** Hand-configured clusters outside the IaC flow. Remedy: cluster definition as code with rebuild drills.

## 5.3 Kubernetes Conventions and Additional Practice

These conventions make workloads discoverable, governable, and safely schedulable; they implement the platform and ownership rules of Vol 9, Section 4 at the workload level.

- **IR-G29** Every workload carries standard identity labels (the app.kubernetes.io/* recommended set as the representative standard) plus team/owner/contact annotations resolvable to the service catalog (OP-G13); resource names follow a documented pattern (<domain>-<component>-<purpose>, lowercase DNS constraints), namespaces are named per team-environment, and no naming convention alone ever carries a security decision (SC-G11 applies regardless of name).
- **IR-G30** Namespaces enforce the restricted pod-security profile by default (Pod Security Standards as the representative mechanism): admission policy rejects privileged mode, host namespaces and devices, and missing resource specifications; exceptions are namespaced, owned, and time-boxed (Vol 0, Section 3.3).
- **IR-G31** Scheduling intent is declared, not incidental: priority classes state preemption order; guaranteed-class workloads set requests = limits (Section 8.2 sizing); topology spread constraints distribute replicas across zones; disruption budgets (IR-G18) and autoscaling behavior (stabilization windows, scale-down limits) are tuned to prevent thrash and stampedes; resource sizing follows IR-G15 measurement discipline.
- **IR-A12 - The label-less workload.** An object paging at 3 a.m. with no owner, team, or purpose discoverable. Remedy: IR-G29 metadata plus catalog reconciliation (OP-G13).

# 6. Virtualization and Compute Placement

Virtualization remains the substrate under most clouds, clusters, and CI runners; its principles persist even as interfaces change.

- **IR-P7 - Choose the smallest compute unit that satisfies the workload's isolation, performance, and operational needs** - from physical host to VM to container to function. Each level trades control for elasticity; choose deliberately per workload (CH-P7 budgeting applies to compute shape).
- **IR-G19** Workloads are classified (latency-critical, batch, bursty, stateful, GPU) and placed accordingly; the placement rationale is recorded in the workload's decision record.
- **IR-G20** Stateful workloads (databases, queues, primary storage) run with explicitly engineered placement: anti-affinity across failure domains, dedicated or protected capacity, and backup integration - not co-mingled casually with stateless fleets.
- **IR-G21** Capacity is managed with headroom targets per failure domain (survive the loss of one AZ/node pool without SLA breach) and verified by failure drills (Section 8).
- Bare-metal and hypervisor hygiene for self-operated VMs: pinned host baselines, firmware/host patch cadence, host-level monitoring, and documented evacuation procedures (the platform-level mirror of IR-G5 drift control).
- **IR-A9 - The runaway neighbor.** Noisy-tenant interference treated as mystery latency. Remedy: isolate latency-critical workloads from batch/bursty neighbors; measure and enforce with QoS classes.

# 7. Environments, Configuration, and Delivery Pipeline

- **IR-G22** The delivery pipeline is code: pipeline definitions are versioned, reviewed, and owned (DS-G23 restated as the pipeline being critical infrastructure).
- **IR-G23** Environments are created by IaC from shared modules; a new environment is a parameter file, not a project.
- **IR-G24** Configuration changes deploy through the same review/audit path as code (CH-G2); emergency console changes trigger codification within one business day.
- Feature flags govern exposure of incomplete work; flags carry owners and removal dates - stale flags are debt (SE-P8 applied).
- Artifacts are promoted, never rebuilt per environment; the provenance chain (source - build - artifact - deploy) is verifiable end to end (DS-G21).
- **IR-A10 - Environment fork.** Special snowflake staging that no longer resembles production. Remedy: parity by construction (IR-G23), drift alerts (IR-G5).

# 8. Reliability and Operations

## 8.1 Objectives and Budgets

- **IR-P8 - Reliability is an engineering objective with a budget, not an aspiration.** Define SLOs from user-visible symptoms (availability, latency, correctness), compute the error budget, and let the budget arbitrate feature velocity versus stability work (Vol 0 precedence ladder operationalized).
- **IR-G25** Every service has an owner (team), an SLO document, a dashboard of its SLIs, and an on-call rotation with a runbook per alert.
- Alerts fire on symptoms users would feel, with action-oriented runbooks (canonical alerting statement: IR-G36); alerts on causes (CPU, disk) are informational; a page that has no runbook action is deleted or fixed.

## 8.2 Failure Engineering

- **IR-G26** Failure domains are explicit: regions, zones, clusters, nodes, processes. Every Tier 0-1 service states which domains it survives losing and proves it by game days (rehearsed failure injection).
- **IR-G27** Timeouts, retries with backoff and jitter, circuit breakers, and load shedding are standard issue at every network boundary; retries are idempotency-aware (SE-G11) and never stack blindly across layers (retry storms are an outage pattern).
- Backpressure over collapse: when overloaded, reject or queue work deliberately with visible degradation, never accept everything and fail everything (CH-P9).
- **IR-G38** Backup and restore: backups are scheduled, encrypted, access-controlled, and - crucially - **restored on a cadence to verify** (SC-G42 applied to all stateful infrastructure); RTO/RPO are stated per service and drilled.
- Capacity drills and chaos experiments run in controlled windows against staging or canaried production; findings become engineering work, not folklore.

## 8.3 Observability Baseline

- **IR-G28** Every service emits: structured logs (events with context), RED/USE metrics (rate, errors, duration; utilization, saturation, errors), and distributed traces with propagated correlation identifiers (SE-G14 implemented at platform level).
- Dashboards exist per service and per user journey; the platform dashboards (control-plane health, quota usage, certificate expiries) are maintained as first-class products.
- Traces span process boundaries and queue boundaries; sampling preserves errors and slow paths.
- **IR-A11 - Dashboard theater.** Graphs nobody consults during incidents. Remedy: audit dashboards against incident reviews; delete or fix what failed to help.

# 9. Observability, Logging, and Telemetry

Section 8.3 defines the minimum per-service observability payload; this section defines the engineering standards for the signals themselves. Telemetry is a product with consumers (IR-P9): every signal exists to answer a named operational question, has an owner, and costs money to collect, store, and read (CH-P4, CH-P11).

- **IR-P9 - Telemetry is engineered like any other system:** schemas, budgets, pipelines, retention, and access control - not an accidental byproduct of print statements.
- **IR-G32** Logs are structured records with a stable schema: severity, UTC timestamp (ISO-8601), service and version, correlation identifier, and event-specific context; schemas evolve additively (EV-G2 spirit); logs contain no secrets and no raw regulated data (SC-G14, CH-G9); high-volume debug logging is sampled at source; logs flow to standard streams (Vol 1, factor 11) with platform-managed routing and tiered retention (hot/warm/cold by data class).
- **IR-G33** Metrics follow RED per service and USE per resource (IR-G28), include business-relevant measures beside technical ones, and carry a **cardinality budget**: label sets are bounded by design, unbounded values (user identifiers, UUIDs, URLs) are never labels, and cardinality growth is alerted before the time-series store is degraded.
- **IR-G34** Traces propagate end to end - across services, queues, and scheduled jobs - using one correlation standard; sampling preserves error paths and slow paths (tail-based sampling where available); traces, logs, and metrics cross-reference by correlation identifier so one click moves between symptoms and causes.
- **IR-G35** The telemetry pipeline is a production system: collectors are versioned and owned; buffering applies backpressure rather than silently discarding error-class events; retention follows data classification and legal holds; security-relevant streams are append-only with integrity protection (SC-G25).
- **IR-G36** Alerting is curated: alerts fire on symptoms and SLO budget burn (IR-G25, OP-G17), every alert links a runbook and a defined human action, paging volume per service is tracked with a budget (OP-G21), and a periodic alert audit deletes or demotes alerts that produced no action - a stale alert list is noise amplification, not safety.
- **IR-G37** AI-bearing flows emit their own telemetry class: token usage, cost per unit of value, model version, latency, validation-failure and repair-loop rates, and evaluation drift indicators (AI-G27, AI-G33), with prompt/response samples gated by classification before storage (SC-G31).
- **IR-A13 - The log firehose.** Everything logged at info, nothing findable, storage bills enormous. Remedy: IR-G32 schema discipline, source sampling, and retention tiers.
- **IR-A14 - The cardinality bomb.** One unrestrained label dimension until the metrics platform fails for everyone. Remedy: IR-G33 cardinality budgets and admission checks.

# 10. Agent Adherence Checklist

- [ ] IR-C1 All infrastructure changes are expressed as reviewed code; no manual mutations left uncodified (IR-G1, IR-G24).
- [ ] IR-C2 No secrets or credentials in templates, manifests, or pipeline logs (IR-G2, CH-G3).
- [ ] IR-C3 New managed-service dependencies recorded with lock-in and exit notes (IR-G7).
- [ ] IR-C4 Images: minimal base pinned by digest, non-root, read-only where feasible, SBOM attached, no `latest` (IR-G9, IR-G10, IR-G12, IR-G13).
- [ ] IR-C5 Workload resources (requests/limits, probes, grace periods, disruption budgets) set from data, not defaults (IR-G15, IR-G16, IR-G18).
- [ ] IR-C6 Rollout is progressive with automated rollback criteria (IR-G17).
- [ ] IR-C7 Network policies default-deny; workloads run under scoped identities (IR-G39; SC-G21, SC-G22).
- [ ] IR-C8 Stateful placement respects failure domains and backup integration (IR-G20).
- [ ] IR-C9 SLOs, dashboards, runbooks, and on-call wiring exist or are updated for anything newly operationally significant (IR-G25, IR-G28).
- [ ] IR-C10 Failure behavior: timeouts, bounded idempotent retries, circuit breaking present at new boundaries (IR-G27).
- [ ] IR-C11 Plan output reviewed before apply; destructive plan steps explicitly confirmed (IR-G4).
- [ ] IR-C12 Drift check performed post-change; discrepancies reconciled or filed (IR-G5).
- [ ] IR-C13 Workloads carry standard labels, owner annotations, and documented naming; admission policies pass (IR-G29, IR-G30).
- [ ] IR-C14 New/changed signals follow telemetry schema, cardinality, retention, and alert-actionability rules (IR-G32, IR-G33, IR-G36).
- [ ] IR-C15 Release strategy declared for the service: deploy and release decoupled, strategy and reversal named, skew window stated (IR-G40, IR-G41, IR-G43, IR-G44).
- [ ] IR-C16 Cutover was health-gated and critical journeys verified post-shift before old capacity was destroyed; reversal exercised in staging (IR-G42, IR-G44).

# 11. Extensibility and Cross-References

- New runtimes (serverless containers, WASM hosts, edge platforms) and new control planes extend Sections 4-6 additively: declarative state, minimal immutable artifacts, progressive health-gated rollout, and failure-domain engineering are the constants.
- New telemetry backends and correlation standards extend Section 9 additively; the signal disciplines (schema stability, cardinality budgets, retention by class, actionability) are constants.
- **Cross-references:** security hardening specifics - Vol 3; backing-service data concerns - Vol 5; event backbone infrastructure - Vol 6; twelve-factor application contract - Vol 1, Section 7; system structural design and failure-domain architecture - Vol 8; delivery/operations practice (DevOps, GitOps, platform, SRE) - Vol 9; quality gates in pipelines - Vol 10; frontend hosting and edge delivery - Vol 11; precedence and exceptions - Vol 0.
