# 1. Scope

This volume governs how software is housed and run: infrastructure as code, cloud architecture, containerization, Kubernetes operations, zero-downtime release strategies, virtualization and compute placement, and the operational practices that keep environments reliable. It is provider-agnostic; clouds, container runtimes, and orchestrators are representative instances of durable patterns.

- Pairs with **Vol 3** (security implementation of identity, network, and hardening), **Vol 1** (twelve-factor application contract), **Vol 5** (data stores as attached services), **Vol 6** (messaging infrastructure).

# 2. Infrastructure as Code (IaC)

Infrastructure change is production change - a modified network rule or instance type can take the service down as surely as a bad deploy - yet infrastructure historically evolved outside the disciplines code takes for granted: no review, no history, no rollback. IaC closes that gap by giving infrastructure the properties of code: versioned, reviewed, testable, reproducible. The principles state the properties (Section 2.1), the guardrails enforce them along the change path (Section 2.2), and the anti-patterns name the recurring failures when any property is skipped (Section 2.3).

## 2.1 Principles

Three principles, each answering a different failure of hand-managed infrastructure. **IR-P1** answers unrepeatable history: console changes leave no reviewable trace, so environments diverge silently. **IR-P2** answers who keeps reality aligned with intent: declared state plus reconciliation makes drift visible and correctable instead of accumulated. **IR-P3** is the proof obligation that keeps the other two honest - if production cannot be rebuilt from repository plus backups, every claim of reproducibility above it is untested.

- **IR-P1 - Infrastructure is code: versioned, reviewed, testable, and reproducible.** Clicking consoles creates unrepeatable history; declarations create auditable, reversible change (CH-P3, CH-A1 remedy).
- **IR-P2 - Declare desired state; let reconciliation do the doing.** Declarative definitions converge actual state to declared state and make drift visible and correctable.
- **IR-P3 - Everything rebuildable from source.** Any environment - including production - can be recreated from the repository plus data backups. If it cannot, the recovery plan is fictional.

## 2.2 Guardrails

The guardrails walk the change path in order. Changes enter through review (**IR-G1**), contain no secrets (**IR-G2**), compose from shared modules rather than copies (**IR-G3**), and apply through pipelines under least-privilege identities (**IR-G4**) - never from a developer workstation, whose operator has no lock on the state and no audit trail. **IR-G5** closes the loop after apply, comparing declared state to actual state continuously, because reconciliation only protects systems whose drift is noticed.

- **IR-G1** All non-ephemeral infrastructure changes flow through code review; console changes are treated as incidents to be codified (or prevented by restricted console permissions).
- **IR-G2** State and secrets are never hardcoded: parameters, variables, and secret references come from managed stores; no credentials in templates (CH-G3).
- **IR-G3** Modules are the unit of reuse: composable, versioned, documented, owned, and consumed by reference - copy-paste infrastructure compounds drift and knowledge rot.
- **IR-G4** Every plan (proposed diff of infrastructure) is reviewed before apply; applies are executed by pipelines with least-privilege identities, not developer workstations.
- **IR-G5** The declared state of production is verified against actual state continuously; unexplained drift raises an alert, and its cause is reconciled - not absorbed (CH-A5).

Two closing bullets extend the discipline from a single change to the estate: infrastructure changes are tested like code, and environment parity is achieved by construction rather than by periodic comparison.
- Test infrastructure changes like code: static analysis/linting, policy checks, plan preview in a sandbox, and smoke verification after apply. Destructive operations (replacement, deletion of stateful resources) require explicit, reviewed confirmation.
- Environment parity (Vol 1, factor 10) is achieved by parameterizing the same modules, not by forking copies per environment.

The plan preview in that testing sequence is where destructive outcomes surface: in Terraform-class plan output (the representative IaC tooling), a rename or re-tag of a stateful resource can appear as a destroy-and-recreate operation. Plan review is the only moment that outcome is cheap to prevent, which is why replacement and deletion of stateful resources demand explicit confirmation rather than pipeline defaults.

## 2.3 Anti-Patterns

The three anti-patterns are one failure in three costumes: infrastructure change that escaped the review-and-reconcile discipline - at the console (IR-A1), in undocumented templates (IR-A2), or in local-only state (IR-A3). Each remedy restores a Section 2.1 property the workflow skipped.

- **IR-A1 - ClickOps.** Manual console changes; the cause of most drift and much tribal knowledge. Remedy: IR-G1 plus restricted permissions.
- **IR-A2 - Terraforming-by-memory.** Templates whose only documentation is the author. Remedy: module documentation and runnable examples as deliverables.
- **IR-A3 - State-in-a-laptop.** Local-only infrastructure state (or local-only Kubernetes applied resources). Remedy: centralized, locked, backed-up state with pipeline-only access.

# 3. Cloud Architecture

The cloud's defining property is the programmable control plane: capacity, networking, and identity are API calls, so infrastructure change is as cheap as code change - and so is accumulating lock-in. **IR-P4** frames every provider dependency as an architectural decision with an exit cost, and the portability spectrum locates where that cost accumulates - least in code, more in data, most in integration. The guardrails operationalize the frame: managed services chosen for capability rather than control reflexes (**IR-G6**), every dependency inventoried with its blast radius and exit sketch (**IR-G7**), and isolated environments so promotion follows one artifact (**IR-G8**).

- **IR-P4 - The cloud is rented capacity with programmable control planes; treat every dependency on it as an architectural decision with an exit cost.** Portability is a spectrum, not a binary: portability concerns attach to code (keep clean), data (plan the movement), and integration (assume the stickiest).
- **IR-G6** Managed services over self-operated equivalents when the managed option meets requirements on capability, security, data governance, and cost; self-management is chosen for control, not for habit - and carries its own operational budget.
- **IR-G7** Every cloud dependency is inventoried with its blast radius, lock-in degree, and exit sketch recorded in the decision record; proprietary convenience features are used knowingly (CH-P6 reversibility).
- **IR-G8** Multi-environment (at minimum: non-production and production) with identity, network, and data isolation between them; promotion between environments follows the same artifact (Vol 1, factor 5).
- Design identity-first: workloads authenticate as identities with scoped roles; humans federate through SSO with MFA; static long-lived credentials are phased out (SC-G22 implemented here).
- Capacity and quotas are engineered: pre-request increases before they are needed; autoscaling limits and cost ceilings are set with alerts, so scaling incidents are not cost incidents.

Read together, the two bullets above are the two standing postures of the programmable control plane. Identity-first is what makes **IR-G7**'s dependency inventory enforceable: an exit sketch can only be written by someone who can see which workloads hold which provider identities, and a dependency hidden inside a shared static key is a dependency the inventory never records. Capacity engineering is what keeps the portability spectrum honest on cost - rented capacity is priced per unit of shape, so autoscaling limits and quotas left at defaults accumulate an exit cost **IR-P4** does not name: the monthly bill for a shape nobody chose. Neither posture is a project with an end date; both are standing properties of operating inside someone else's datacenter.

- **IR-A4 - Lift-and-shift-by-default.** Migrating monolith assumptions onto elastic platforms without re-architecting state, scaling, or failure models - paying cloud prices for datacenter behavior.
- **IR-A5 - regions-as-an-afterthought.** Availability and data-residency requirements discovered after architecture. Decide placement, redundancy, and residency explicitly per workload tier (Vol 0, Section 3.2).

**IR-A5** is the expensive variant of deciding late: availability, redundancy, and data-residency requirements discovered after architecture force the re-platforming of stateful systems, the costliest migration class there is. Placement is a workload-tier decision (Vol 0, Section 3.2) precisely because it must be made while it is still a design choice rather than a migration.

# 4. Containerization

Containers made the image the unit of deployment, concentrating both an opportunity and a risk into a single artifact: everything the runtime sees arrives in the image, so an image that is mutated in place, built inconsistently, or stuffed with build tooling is a defect that replicates to every host that pulls it. The two principles fix the properties - immutability and minimality - and the guardrails enforce them through the build and promotion path.

## 4.1 Principles

The two principles trade against each other deliberately: immutability (**IR-P5**) without minimality (**IR-P6**) ships dead weight to every host forever, while minimality without immutability produces images that differ between the build that was tested and the runtime that executes. The guardrails below enforce both properties mechanically rather than by convention.

- **IR-P5 - Images are immutable artifacts.** Build once from source (Vol 1, factor 5), promote by digest, never mutate in place; runtime variability belongs to configuration, not to image edits.
- **IR-P6 - Minimal, purpose-built images.** Each image does one job; every added package is attack surface, build time, and pull cost.

## 4.2 Guardrails

The guardrails split into two groups: what the image contains (minimal pinned base, build tooling excluded, SBOM and scan attached) and how it behaves at runtime (non-root, dropped capabilities, declared security context), with metadata and traceable tagging making the artifact accountable to its source revision.

- **IR-G9** Production images derive from minimal, supported bases, pinned by digest; the base is tracked as a Tier 0 dependency (Vol 2).
- **IR-G10** Containers run as non-root, with read-only root filesystems where feasible, dropped capabilities, and no privileged mode; the security context is declared in code (IaC/orchestrator manifests), not by convention.
- **IR-G11** Multi-stage builds keep build tooling out of runtime images; final images contain only the artifact and its runtime dependencies.
- **IR-G12** The container image build generates/attaches an SBOM and vulnerability scan; failing findings block release per policy (Vol 2, Sections 6-8).
- **IR-G13** Images carry explicit metadata (source revision, build provenance, maintainer) and follow semantic, traceable tagging; `latest` is banned from production references (DS-G27 analog).

The ban on `latest` carries its reasoning: a tag is a mutable pointer, so two pulls of `latest` can be different artifacts, and the image that passed testing is then not guaranteed to be the image that runs. Digest pinning makes the reference itself immutable, which is what lets IR-P5's promotion model work at all.
- Application code runs as the main process (PID 1 or supervised); signals are handled for graceful shutdown (Vol 1, factor 9); sidecar responsibilities (proxy, log shipper) are separate images.
- **IR-A6 - Snowflake containers.** Images patched by hand at 2 a.m. Remedy: rebuild from base updates; emergency fixes become code.

What crosses the image boundary is more than files. The process model (what runs as PID 1 or under a supervisor), signal handling (whether shutdown drains in-flight work or kills it), and the sidecar split (proxy, log shipping as separate images and lifecycles) together are the runtime contract: behavior the image promises to whatever runs it. That promise is part of what gets built once and promoted by digest, not configuration layered on afterwards - which is why **IR-A6** is the failure when the contract is patched by hand instead of rebuilt: an image edited at 2 a.m. carries its fix outside the build, so the next rebuild restores a contract nobody verified. Emergency fixes become code; the contract is rebuilt, not patched.

# 5. Kubernetes Operations

Kubernetes is the representative instance of a declarative, API-driven runtime; its concepts (declarative resources, controllers, reconciliation) generalize.

The operational risk the section manages is the platform's own power: an API-driven runtime reconciles whatever is applied to it, so a hand-applied resource becomes real infrastructure with no review, and resource defaults silently shape scheduling, throttling, and cost. The subsections cover workload deployment and release (Section 5.1), platform-level hygiene (Section 5.2), and the conventions that keep workloads governable at fleet scale (Section 5.3).

## 5.1 Deployment and Release

This subsection runs from mechanics to strategy: the mechanics of getting a new version running (IR-G14 through IR-G18), then the strategy governing when users see it and how it reverses (IR-G40 through IR-G44). The mechanics statements share one assumption - the cluster is a reconciling system, so anything applied outside version control is not a shortcut but drift - and the strategy statements share another: reversal is a designed property, rehearsed like the release itself.

- **IR-G14** Workload specifications live in version-controlled manifests (or are generated from them); "applied by hand" resources are drift to be reconciled (IR-G1, IR-G5 restated at runtime level).
- **IR-G15** Every service defines its resource requests/limits from measurement; limits without data cause silent throttling, requests without data cause bin-packing chaos (SE-P7 applied to infrastructure).
- **IR-G16** Rolling updates are the default with readiness probes gating traffic and max-unavailable/max-surge set deliberately; database-schema-breaking changes coordinate with rollout strategy (cross Vol 5, Section 5).
- **IR-G17** Progressive delivery for Tier 0-1 services: canary or staged rollout with automated analysis (error rate, latency) and automatic rollback on regression (CH-G6).
- **IR-G18** Pre-stop hooks and termination grace periods are configured so in-flight requests complete on shutdown; disruption budgets (PDBs) protect availability during node maintenance.

The release-strategy statements that follow treat deployment and release as separable events: a deployment puts a new version into the platform; a release decides what traffic reaches it. Conflating the two makes every deploy a cutover and every cutover irreversible at the worst possible moment - the anti-patterns at the end of this subsection are the record of what that conflation costs.
- **IR-G40** Deploying code and releasing it to users are distinct events; exposure moves deliberately through dark launches and feature flags rather than as a deployment side effect (flag ownership and removal dates per SE-P8; IR-G17 is the traffic-side counterpart for Tier 0-1).
- **IR-G41** Every Tier 0-1 service declares its zero-downtime strategy - rolling (default, IR-G16), blue-green, or canary (IR-G17) - chosen from the service's state shape and tier; the strategy names the platform mechanism (rolling update, load-balancer swap with connection draining, DNS cutover), how versions coexist, and how cutover reverses, and is recorded in the service's decision record (IR-G19 pattern). The properties, not the product, are the standard.
- **IR-G42** Cutover gates on health, not elapsed time: readiness gating applies at every traffic shift (IR-G16), success criteria are pre-declared, and the declared critical journeys are verified post-shift - synthetically or by smoke - before old capacity is destroyed.
- **IR-G43** Version skew is engineered, not tolerated: old and new versions serve concurrently within a declared skew window - contracts stay backward-compatible across it (SE-G16), connections and sessions drain on the way out (IR-G18), and shared state (caches, queues, schemas) is readable by both versions; schema steps deploy independently of code steps (DA-G19 expand-migrate-contract is the canonical pattern).
- **IR-G44** Reversal is rehearsed, not theoretical: each release names its reversal operation in platform terms and exercises it in staging at release-rehearsal cadence; a reversal that requires state incompatible with the old version is not a reversal, it is a second migration (DA-G19 discipline). OP-G8 stays canonical for the GitOps revert-and-reconcile mechanism.
- Secrets reach workloads through the platform's secret mechanism with least privilege per workload; environment-scoped namespaces enforce blast-radius boundaries (SC-G14 at runtime).
- **IR-A15 - Deploy-night heroics.** Cutover improvised at deploy time, driven from a console, with rollback attempted for the first time in production. Remedy: declared strategy and rehearsed reversal (IR-G41, IR-G44); emergency console actions are codified within one business day (IR-G24).
- **IR-A16 - The schema-coupled release.** Code and schema ship as one indivisible big-bang, so neither can roll back without breaking the other. Remedy: DA-G19 expand-migrate-contract with IR-G43 skew discipline - every step deployable and revertible alone.

## 5.2 Platform Hygiene

The cluster itself is a product with maintenance obligations, and this subsection treats platform hygiene as owned work: namespace boundaries with quotas and default-deny network policy, autoscaling tuned from load tests, cluster upgrades on a rehearsed cadence, and node hygiene. The upgrade cadence is where deferral bites hardest: API deprecations accumulate while upgrades wait, and an upgrade postponed long enough becomes a forced migration under time pressure - the opposite of routine.

- **IR-G39** Namespace-per-team/service boundary with resource quotas and network policies default-deny; admission policy (schema validation, security context, provenance verification) enforced platform-wide, not per-team folklore.
- Autoscaling (HPA/VPA or equivalents) tuned from load tests, not guesses; scale-out is exercised before it is needed (Vol 1, factor 8).

  The rationale: autoscaling is a designed response to load that has not arrived yet, and only a load test distinguishes the design from the guess.
- Cluster upgrades are routine, scheduled, and rehearsed in a staging cluster; addon and API-version deprecations are tracked as dependency risk (Vol 2 cadence applied to platform).
- Node hygiene: minimal host OS, automated patching cadence, taints for specialized workloads (GPU, memory-optimized), and consolidation ratio measured against cost.

  The rationale: every workload's guarantees rest on the host beneath it, so hygiene deferred at the node is invisible until it is every tenant's problem.
- **IR-A7 - YAML sprawl without ownership.** Thousands of manifests nobody can explain. Remedy: modules/templates with owners, generated docs, and removal review for unused resources.
- **IR-A8 - Pet clusters.** Hand-configured clusters outside the IaC flow. Remedy: cluster definition as code with rebuild drills.

## 5.3 Kubernetes Conventions and Additional Practice

These conventions make workloads discoverable, governable, and safely schedulable; they implement the platform and ownership rules of Vol 9, Section 4 at the workload level.

- **IR-G29** Every workload carries standard identity labels (the app.kubernetes.io/* recommended set as the representative standard) plus team/owner/contact annotations resolvable to the service catalog (OP-G13); resource names follow a documented pattern (<domain>-<component>-<purpose>, lowercase DNS constraints), namespaces are named per team-environment, and no naming convention alone ever carries a security decision (SC-G11 applies regardless of name).
- **IR-G30** Namespaces enforce the restricted pod-security profile by default (Pod Security Standards as the representative mechanism): admission policy rejects privileged mode, host namespaces and devices - resource requests and limits are not covered by PSS and are enforced separately, by LimitRange or validating admission policy (IR-G15); exceptions are namespaced, owned, and time-boxed (Vol 0, Section 3.3).
- **IR-G31** Scheduling intent is declared, not incidental: priority classes state preemption order; guaranteed-class workloads set requests = limits (Section 8.2 sizing); topology spread constraints distribute replicas across zones; disruption budgets (IR-G18) and autoscaling behavior (stabilization windows, scale-down limits) are tuned to prevent thrash and stampedes; resource sizing follows IR-G15 measurement discipline.
- **IR-A12 - The label-less workload.** An object paging at 3 a.m. with no owner, team, or purpose discoverable. Remedy: IR-G29 metadata plus catalog reconciliation (OP-G13).

# 6. Virtualization and Compute Placement

Virtualization remains the substrate under most clouds, clusters, and CI runners; its principles persist even as interfaces change.

The statements govern four decisions that are easy to make by default and expensive to make wrongly: compute shape (host to VM to container to function), the placement classification that decides where a workload lands, the headroom each failure domain carries, and the hygiene of the hosts underneath. Misplacement fails quietly - it surfaces as unexplained tail latency when a latency-critical workload shares a host with a batch neighbor, or as stranded cost when capacity was bought for a shape the workload outgrew. Both are discovered after they are expensive to fix, which is why **IR-G19** records the placement rationale while the decision can still be revisited cheaply.

- **IR-P7 - Choose the smallest compute unit that satisfies the workload's isolation, performance, and operational needs** - from physical host to VM to container to function. Each level trades control for elasticity; choose deliberately per workload (CH-P7 budgeting applies to compute shape).
- **IR-G19** Workloads are classified (latency-critical, batch, bursty, stateful, GPU) and placed accordingly; the placement rationale is recorded in the workload's decision record.
- **IR-G20** Stateful workloads (databases, queues, primary storage) run with explicitly engineered placement: anti-affinity across failure domains, dedicated or protected capacity, and backup integration - not co-mingled casually with stateless fleets.
- **IR-G21** Capacity is managed with headroom targets per failure domain (survive the loss of one AZ/node pool without SLA breach) and verified by failure drills (Section 8).
- Bare-metal and hypervisor hygiene for self-operated VMs: pinned host baselines, firmware/host patch cadence, host-level monitoring, and documented evacuation procedures (the platform-level mirror of IR-G5 drift control).
- **IR-A9 - The runaway neighbor.** Noisy-tenant interference treated as mystery latency. Remedy: isolate latency-critical workloads from batch/bursty neighbors; measure and enforce with QoS classes.

**IR-A9** is worth grounding because its symptom is deceptive: noisy-neighbor interference in shared virtualization presents as unexplained tail latency - the service's code is unchanged, its resource allocations unchanged, yet p99 degrades when a batch workload lands on the same host. Placement classification and QoS enforcement exist precisely because that interference cannot be debugged from inside the affected workload; the fix is architectural, not a tuning exercise.

# 7. Environments, Configuration, and Delivery Pipeline

This section connects the infrastructure estate to the delivery machinery: the pipeline is critical infrastructure in its own right (**IR-G22**), environments are created from shared modules so a new environment is a parameter file rather than a project (**IR-G23**), and configuration travels the same reviewed, audited path as code (**IR-G24**, CH-G2). The artifact rule is the linchpin: artifacts are promoted, never rebuilt per environment, because a rebuilt artifact is a different artifact - what passed testing in staging is then not what deploys to production. The verifiable provenance chain from source revision to running deploy is what lets incident triage end at a specific change rather than at a guess.

- **IR-G22** The delivery pipeline is code: pipeline definitions are versioned, reviewed, and owned (DS-G23 restated as the pipeline being critical infrastructure).
- **IR-G23** Environments are created by IaC from shared modules; a new environment is a parameter file, not a project.
- **IR-G24** Configuration changes deploy through the same review/audit path as code (CH-G2); emergency console changes trigger codification within one business day.
- Feature flags govern exposure of incomplete work; flags carry owners and removal dates - stale flags are debt (SE-P8 applied).
- Artifacts are promoted, never rebuilt per environment; the provenance chain (source - build - artifact - deploy) is verifiable end to end (DS-G21).
- **IR-A10 - Environment fork.** Special snowflake staging that no longer resembles production. Remedy: parity by construction (IR-G23), drift alerts (IR-G5).

# 8. Reliability and Operations

## 8.1 Objectives and Budgets

Reliability arguments without budgets are taste disputes; with them, they are arithmetic. **IR-P8** supplies the mechanism: SLOs defined from user-visible symptoms, an error budget computed from the SLO, and the budget as the standing arbiter between shipping features and investing in stability. **IR-G25** provides the ownership scaffolding - an owning team, an SLO document, an SLI dashboard, on-call with a runbook per alert - without which the budget is a number nobody is accountable to.

- **IR-P8 - Reliability is an engineering objective with a budget, not an aspiration.** Define SLOs from user-visible symptoms (availability, latency, correctness), compute the error budget, and let the budget arbitrate feature velocity versus stability work (Vol 0 precedence ladder operationalized).
- **IR-G25** Every service has an owner (team), an SLO document, a dashboard of its SLIs, and an on-call rotation with a runbook per alert.
- Alerts fire on symptoms users would feel, with action-oriented runbooks (canonical alerting statement: IR-G36); alerts on causes (CPU, disk) are informational; a page that has no runbook action is deleted or fixed.

## 8.2 Failure Engineering

Failure engineering treats failure as an input to design, not an exception to it. The statements cover the stack from the top down: declare which failure domains a service survives losing and prove it by game days (**IR-G26**); standardize fault isolation at every network boundary (**IR-G27**); keep backups that are actually restorable (**IR-G38**); and rehearse both capacity and chaos in controlled windows so findings become engineering work rather than folklore.

- **IR-G26** Failure domains are explicit: regions, zones, clusters, nodes, processes. Every Tier 0-1 service states which domains it survives losing and proves it by game days (rehearsed failure injection).
- **IR-G27** Timeouts, retries with backoff and jitter, circuit breakers, and load shedding are standard issue at every network boundary; retries are idempotency-aware (SE-G11) and never stack blindly across layers (retry storms are an outage pattern).

The retry discipline is where naive defaults do the most damage: a retrying client multiplies load exactly when the system is least able to bear it, and retries stacked across layers - client retries service, service retries database, each with its own timeout - turn one slow query into a retry storm. Backoff and jitter pace the load, idempotency awareness (SE-G11) makes retrying safe, and load shedding is the admission that under real overload the correct behavior is to decline work visibly rather than fail everything silently.
- Backpressure over collapse: when overloaded, reject or queue work deliberately with visible degradation, never accept everything and fail everything (CH-P9).
- **IR-G38** Backup and restore: backups are scheduled, encrypted, access-controlled, kept with at least one copy immutable or offline (the 3-2-1-1-0 pattern - three copies, two media, one off-site, one immutable or offline, zero restore-verification errors) so ransomware or a compromised administrator cannot reach every copy, and - crucially - **restored on a cadence to verify** (SC-G42 applied to all stateful infrastructure); RTO/RPO are stated per service and drilled.
- **IR-G45** Disaster recovery is rehearsed at platform scope, not only per backup: on cadence, an environment is rebuilt from its IaC and backups - region loss, account compromise, and control-plane outage are the drill scenarios - and measured RTO/RPO are compared against the declared targets (IR-G38 covers backup/restore cadence; this covers the rebuild path the backups exist to serve).
- Capacity drills and chaos experiments run in controlled windows against staging or canaried production; findings become engineering work, not folklore.

## 8.3 Observability Baseline

Section 9 engineers the signals themselves; this subsection fixes the baseline payload every service must emit, so that any on-call engineer can read any service the same way: structured logs with context, RED metrics for the service, USE metrics for its resources, and distributed traces carrying correlation identifiers across every boundary the request crosses. The uniformity is the point - mid-incident is the wrong time to learn a team's custom logging format.

- **IR-G28** Every service emits: structured logs (events with context), RED/USE metrics (rate, errors, duration; utilization, saturation, errors), and distributed traces with propagated correlation identifiers (SE-G14 implemented at platform level).
- Dashboards exist per service and per user journey; the platform dashboards (control-plane health, quota usage, certificate expiries) are maintained as first-class products.
- Traces span process boundaries and queue boundaries; sampling preserves errors and slow paths.
- **IR-A11 - Dashboard theater.** Graphs nobody consults during incidents. Remedy: audit dashboards against incident reviews; delete or fix what failed to help.

# 9. Observability, Logging, and Telemetry

Section 8.3 defines the minimum per-service observability payload; this section defines the engineering standards for the signals themselves. Telemetry is a product with consumers (IR-P9): every signal exists to answer a named operational question, has an owner, and costs money to collect, store, and read (CH-P4, CH-P11).

- **IR-P9 - Telemetry is engineered like any other system:** schemas, budgets, pipelines, retention, and access control - not an accidental byproduct of print statements.

The three signal families divide the diagnostic labor because each is blind in a different way. Metrics say that something is wrong and by how much, but not why; logs say what happened at a point in time, but drown the reader in volume unless structured; traces say where time went across boundaries, but sample away exactly the paths that matter most unless sampling is designed (IR-G34). **IR-G32** through **IR-G34** therefore arrive as a set - schema discipline for logs, cardinality budgets for metrics, propagation and sampling discipline for traces. The cardinality rule deserves its mechanism spelled out, because its failure is silent until shared infrastructure degrades: every unique label value creates a new time series, so one unbounded label - a user identifier, say - multiplies the store by the active-user count and slows every tenant's queries (**IR-A14**).
- **IR-G32** Logs are structured records with a stable schema: severity, UTC timestamp (ISO-8601), service and version, correlation identifier, and event-specific context; schemas evolve additively (EV-G2 spirit); logs contain no secrets and no raw regulated data (SC-G14, CH-G9); high-volume debug logging is sampled at source; logs flow to standard streams (Vol 1, factor 11) with platform-managed routing and tiered retention (hot/warm/cold by data class).
- **IR-G33** Metrics follow RED per service and USE per resource (IR-G28), include business-relevant measures beside technical ones, and carry a **cardinality budget**: label sets are bounded by design, unbounded values (user identifiers, UUIDs, URLs) are never labels, and cardinality growth is alerted before the time-series store is degraded.
- **IR-G34** Traces propagate end to end - across services, queues, and scheduled jobs - using one correlation standard; sampling preserves error paths and slow paths (tail-based sampling where available); traces, logs, and metrics cross-reference by correlation identifier so one click moves between symptoms and causes.

From **IR-G35** onward the subject shifts from the signals to the system that moves them. Telemetry has its own production failure modes - collectors that drop error-class events under load, retention that ignores classification, security streams that can be rewritten - so the pipeline is held to the same standards as the workloads it observes.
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
