# 1. Scope

This volume governs security as an engineering property across the software lifecycle: secure design and coding, secrets and key management, authentication and authorization, infrastructure security practices, vulnerability handling, incident readiness, and the security of AI-augmented systems. It is stack-agnostic; named vulnerability classes illustrate principles that apply in any language or platform.

- Precedence reminder: safety and security outrank velocity and cost (Vol 0, Section 3.1). Where a security control and a convenience conflict, security wins by default.
- Pairs with **Vol 2** (supply-chain-specific controls), **Vol 4** (infrastructure implementation of network/identity controls), **Vol 7** (AI-specific threats).

# 2. Secure Development Lifecycle

## 2.1 Principles

- **SC-P1 - Security is a design property, not a review checkbox.** Threats are considered when the design is fluid; controls are cheapest there and nearly free compared to retrofit.
- **SC-P2 - Zero trust.** No request is trusted by network location. Every call - internal or external, human or machine - is authenticated, authorized, and logged.
- **SC-P3 - Defense in depth.** Single controls fail; layered controls with different failure modes do not fail together. Assume every layer can be bypassed and bound the blast radius of that assumption.
- **SC-P4 - Least privilege and minimal surface.** Expose the smallest API, grant the fewest permissions, keep the shortest-lived credentials, retain the least data (CH-G9, CH-G10).

## 2.2 Lifecycle Guardrails

- **SC-G1** Every design for a new externally reachable surface (API, event topic, job, tool, agent) includes a threat model: assets, actors, entry points, trust boundaries, and mitigations. Scale the model to the risk tier (Vol 0, Section 3.2).
- **SC-G2** Security requirements are stated like functional requirements: testable, owned, and verifiable. "Secure" without a test is a wish.
- **SC-G3** Security review is a standing part of definition-of-done for changes touching auth, data, money, external input, or privileged actions; reviewers of such changes state explicitly that they examined the security posture.
- **SC-G4** Security tooling (SAST, secret scanning, dependency scanning, IaC scanning) runs in CI on every change; failures block merge; suppression of a finding requires a documented reason, an owner, and an expiry (Vol 0, Section 3.3).
- **SC-A1 - Security theater.** Controls that exist to pass audits but do not change attacker outcomes (obsolete scanners nobody reads, passwords rotated on paper). Measure control effectiveness, not control existence.

## 2.3 Legal, Privacy, and Compliance Requirements

Security controls exist inside a legal perimeter that is not ours to redraw: privacy law, export control, accessibility mandates, licensing terms, and sector regulation. These are engineering requirements with the same standing as functional ones (AR-G1 quality attributes with legal force).

- **SC-G34** Legal/privacy requirements are identified, tracked, and evidenced like security requirements: data-protection obligations (GDPR-class regimes as representative: lawful basis, purpose limitation, data-subject rights, breach notification), sector rules where applicable, export/licensing constraints on components and models (Vol 2, DS-G13), and accessibility mandates (Vol 11, UI-G18); each obligation has an owner and evidence of compliance, produced by the pipeline where possible (QA-G16 gates - CH-G8).
- **SC-G35** Privacy-by-design is default: data minimization (CH-G9), purpose declaration before collection, consent UX aligned to lawful basis (UI-G28), retention schedules enforced technically (SC-G19), and data-subject rights (access/erasure/portability) implemented as designed flows with SLAs - not as one-off heroics when a request arrives.
- **SC-G36** Regulated data handling is structural: classification precedes processing (SC-G17), regulated classes get geo-fencing/data-residency enforcement where required, cross-border transfer mechanisms are reviewed before flows are built, and vendor/AI-provider data-handling terms are reviewed like vendor security terms (SC-G31, Vol 7 AI-C14).
- **SC-G40** AI-specific regulation is tracked like privacy law: where AI regimes apply (EU AI Act-class obligations as the representative case - risk classification of AI uses, transparency and disclosure duties, conformity and logging requirements), each obligation has an owner, an evidence trail, and pipeline enforcement where possible; machine-authored artifacts carry declared provenance (which model, which agent, under whose authority) wherever disclosure duties require it (SC-G34's mechanism applied to AI regimes; QA-G20 evidence bundles; Vol 7 AI-G21).
- **SC-A2 - Compliance-as-paperwork.** Policies published, controls unevidenced, audit-time scrambles routine. Remedy: SC-G34's evidence-by-pipeline; audit readiness is a system property, not a season.

# 3. Code-Level Risk Mitigation

## 3.1 Untrusted Input and Injection

- **SC-G5** All external input is untrusted (CH-G4): validate type, length, range, format, and character set at the boundary; reject early with a safe error; canonicalize before validating (multiple encodings defeat naive filters).
- **SC-G6** Data commands (queries, shell, interpreted formats, template engines) are constructed from parameterized or typed interfaces, never by concatenating untrusted text into commands. This single rule eliminates the classic injection family (SQL, command, LDAP, template, path) wherever it is honestly applied.
- **SC-G7** File and path handling: derive paths from allowlisted roots, reject traversal patterns, and never trust client-supplied filenames for storage decisions.
- Deserialization of untrusted data is treated as arbitrary code execution risk until proven otherwise: prefer safe formats (structured, schema-validated) over executable serialization formats across trust boundaries.

## 3.2 Output Encoding and Contexts

- **SC-G8** Encode output for the context it enters (HTML, attribute, JavaScript, URL, SQL, shell, header). One encoder does not fit all contexts; know which boundary you are crossing.
- Framework auto-escaping is a default, not a guarantee: raw/unsafe escapes require justification at review.

## 3.3 Authentication and Session Management

- **SC-G9** Authentication uses established, reviewed mechanisms: standard protocols and vetted libraries, MFA for privileged access, and modern password policy (length and breach screening over composition rituals).
- **SC-G10** Session and token lifetime is bounded; revocation is real (state or short validity windows); tokens carry audience and issuer claims and are validated for all three.
- Never roll your own crypto primitives or protocol variants; use vetted implementations and keep them current (Vol 2 tiers apply with extra scrutiny for crypto dependencies).

## 3.4 Authorization

- **SC-G11** Authorization is enforced server-side at the resource boundary on every request, from a centralized policy point - never inferred from UI state, hidden endpoints, or client-held flags.
- **SC-G12** Default is deny (CH-G10): missing policy means no access; permissions are additive, explicit, and reviewed.
- **SC-G13** Object-level authorization is explicit: every access to a resource verifies the actor's right to *that specific object*; absence of object checks is the single most common real-world authorization defect.
- Prefer capability-based or policy-as-code models over scattered imperative checks; test authorization as a first-class test dimension, including negative tests.

## 3.5 Secrets and Key Management

- **SC-G14** Secrets (credentials, keys, tokens, connection strings) live only in a managed secrets system: injected at runtime, short-lived where possible, rotated on schedule and on suspicion. Never in source, config files, images, tickets, logs, or AI prompts (CH-G3).
- **SC-G15** Secret scanning runs on all repositories and CI; historical findings are treated as exposed and rotated, not deleted.
- **SC-G16** Cryptographic key handling: generation in vetted libraries or hardware/managed KMS, separation of duties for master keys, documented rotation and revocation, and prohibition of hardcoded keys anywhere including tests and fixtures.
- Logging and error paths are audited for secret leakage: stack traces, debug dumps, and model contexts are common leak channels (SE-G14, Vol 7).

## 3.6 Data Protection

- **SC-G17** Data is classified (public / internal / confidential / regulated) before processing; handling rules follow the class, and regulated classes carry the strictest transport, storage, retention, and access rules.
- **SC-G18** Encrypt sensitive data in transit (modern TLS, verified peer) and at rest (managed keys); encrypt-in-use for the small set of workloads where the data's exposure demands it.
- **SC-G19** Personal data is minimized and pseudonymized where feasible; logs, traces, and analytics store identifiers only when necessary and prefer stable pseudonyms over raw identifiers (CH-G9).
- Retention is enforced technically (expiry jobs, TTLs, lifecycle policies), not by policy documents alone; data that no longer has a purpose is destroyed.

## 3.7 Safe Defaults and Hardening

- **SC-G20** Ship with secure defaults: auth on, TLS on, debug off, verbose errors off, restrictive CORS, minimal headers; enabling risk is always an explicit, reviewed action (CH-G10).
- Error messages serve the user, not the attacker: no stack traces, paths, versions, or queries in external-facing errors; rich diagnostics go to internal observability (SE-G7 tension resolved by audience separation).
- Rate-limit and throttle externally reachable surfaces; unauthenticated endpoints get the strictest limits.
- Dependency and runtime hygiene: current supported versions only (Vol 2); remove unused packages, endpoints, accounts, and features - dead surface is attack surface.

# 4. Infrastructure Security Practices

- **SC-G21** Network segmentation follows least privilege: default-deny between zones, explicit allows for known flows, no flat networks; administrative surfaces are unreachable from the public internet.
- **SC-G22** Identity is the perimeter: machine identities (workload identities, service accounts) authenticate with short-lived credentials; long-lived static cloud keys are phased out and banned for new systems.
- **SC-G23** Every administrative access path is logged, session-recorded where feasible, and passes through MFA; standing privileged access is replaced by just-in-time elevation with approval and expiry.
- **SC-G24** Hosts, images, and runtimes are hardened baselines: minimal images, non-root users, read-only filesystems where possible, and no interactive shells in production images (Vol 4 details the runtime implementation).
- **SC-G25** Security events (auth failures, privilege changes, policy denials, secret access anomalies) are logged to protected, append-only storage with integrity guarantees; the logging pipeline itself is part of the threat model.
- **SC-G42** Backups and recovery data are protected like production: access-controlled, encrypted, regularly restored-and-verified, and isolated from the credentials that could destroy both primaries and backups (ransomware resilience).
- Third-party integrations (SaaS, vendors, agents) receive scoped, revocable, monitored credentials; integration scope is re-reviewed on cadence (Vol 2 ownership applies).

## 4.1 Agent Identities at Fleet Scale

- **SC-G37** Agent identities are lifecycle-managed at fleet scale: each agent class has an identity with issuance, scheduled and on-compromise rotation, and revocation that propagates to all its tools and MCP servers within minutes; a fleet registry binds identity → agent class → owner → allowed scopes (SC-G22 and Vol 7 AI-G16 operationalized at fleet granularity).
- **SC-G38** Credentials are scoped per stage and per task class, never per factory: an agent acting in the build stage holds no release-stage credentials; credential handoff between pipeline stages passes through the managed secrets system under per-stage access policy - agents never pass credentials to each other directly (SC-G14, CH-G5).
- **SC-G39** Agent-to-agent calls authenticate as first-class requests: the calling agent's identity, authority reference, and task context are verifiable server-side; agent-to-agent trust is never inferred from network locality or shared credentials (SC-P2 zero trust applied to agency).

# 5. Vulnerability and Patch Management

- **SC-G26** Vulnerability intake is continuous: dependency scanners (Vol 2), image and host scanners, SAST/DAST findings, and external reports converge into one triage queue with severities based on exploitability and exposure.
- **SC-G27** Remediation SLAs (cross Vol 2, Section 8): actively exploited - days; critical - the current sprint; high - within a policy window; the SLA clock is measured and reported; exceptions expire (Vol 0, Section 3.3).
- Patch rhythm: maintain a steady cadence of small upgrades rather than episodic mass patching; test environments exercise upgrades before production (Vol 1, SE-G18 analog at fleet scale).
- Exposure analysis precedes emergency response: verify the component is present *and reachable* before mobilizing (Vol 2, Section 6.2); document "not affected" conclusions with reasoning.
- Runtime mitigation options when no patch exists: disable the vulnerable path, add filtering at the edge, increase monitoring on the component, and schedule permanent remediation.

# 6. Incident Readiness

- **SC-G28** Every Tier 0-1 system has a rehearsed security incident procedure: detection sources, on-call roles, containment options, evidence preservation, and communication templates; unpracticed procedures fail under stress.
- **SC-G43** Containment first, forensics second: isolate affected systems, rotate exposed credentials, and revoke sessions before deep analysis.
- Preserve evidence with integrity (snapshots, timestamped logs, write-once storage); analysis happens on copies.
- Post-incident: blameless review (Vol 1, Section 5.3) feeding systemic fixes, control improvements, and detection rules; track remediation to closure with owners and dates.
- Exercise the full loop periodically: tabletop scenarios for realistic attack classes (credential compromise, supply-chain compromise, data exposure, AI-specific abuse in Vol 7).
- **SC-G41** The delivery pipeline and its autonomous actors are penetration- and red-team-tested on cadence: attack classes include hostile work-item text (prompt injection at intake), poisoned tool results and dependencies, agent credential compromise, and control-plane abuse; findings enter the SC-G26 triage queue with the same SLAs; the drills exercise the factory's kill-switch and quarantine procedures (SC-G28 rehearsal discipline applied to the pipeline; Vol 12 DF-G16/17).

# 7. AI-System Security

AI components add attack surface and inherit every control above; this section adds the AI-specific classes. Vol 7 covers engineering-side implications; this section covers the security framing.

- **SC-G29** All model and tool output is untrusted input (CH-G4 restated where it matters most): never auto-execute; validate, sandbox, and scope the privileges of anything that consumes model output.
- **SC-G30** Prompt and instruction injection is a standing threat: separate trusted instructions from untrusted content structurally, restrict what retrieval and tool outputs may influence, and assume any text processed by a model may be adversarial (cross Vol 7, Section 6).
- **SC-G31** Sensitive data entering model contexts is minimized and classified (CH-G9): prompts, logs of prompts, and provider-side retention are data-protection surfaces; provider data-handling terms are reviewed like vendor security terms.
- **SC-G32** Agent autonomy is bounded by policy (CH-G7): tools exposed to agents carry the least privilege, require confirmation for consequential actions, and every agent action is attributed and logged.
- **SC-G33** Model supply chain follows Vol 2 Section 9: pinned artifacts, scanned payloads, verified sources; model endpoints are authenticated and rate-limited like any API.
- Guardrails (content filters, policy checks) are defense in depth, not the security boundary; the boundary is the enforcement of least privilege on the actions the system can actually take.

# 8. Agent Adherence Checklist

- [ ] SC-C1 The change's threat model notes are updated: new entry points, assets, or trust boundaries recorded (SC-G1).
- [ ] SC-C2 All new inputs validated at the boundary; no string-built commands or queries (SC-G5, SC-G6).
- [ ] SC-C3 Output encoded for its context; no raw/unsafe escapes without justification (SC-G8).
- [ ] SC-C4 Authorization enforced server-side per request, including object-level checks (SC-G11, SC-G13).
- [ ] SC-C5 No secrets in code, config, fixtures, logs, or prompts; new secrets routed through the secrets system (SC-G14).
- [ ] SC-C6 Sensitive data classified; logs and traces free of regulated identifiers (SC-G17, SC-G19).
- [ ] SC-C7 Secure defaults preserved; any loosening explicitly reviewed (SC-G20).
- [ ] SC-C8 Security scans pass; suppressions carry reason, owner, expiry (SC-G4).
- [ ] SC-C9 Model/tool outputs treated as untrusted; agent tools scoped to least privilege with confirmation for consequential actions (SC-G29, SC-G32).
- [ ] SC-C10 Vulnerability findings from this change triaged with SLA evidence or documented "not affected" reasoning (SC-G26, SC-G27).

# 9. Extensibility and Cross-References

- New computational paradigms (new model classes, new runtimes, new identity systems) change the *instances* of these controls, not the principles: untrusted input, least privilege, defense in depth, and auditability are constants.
- **Cross-references:** dependency vulnerability mechanics - Vol 2; network/identity implementation details - Vol 4; data protection mechanics - Vol 5; event-integrity and replay abuse - Vol 6; agent design and MCP security - Vol 7; trust boundaries as structural decisions - Vol 8; pipeline security and GitOps controls - Vol 9; security gates in CI/CD - Vol 10; browser attack surface - Vol 11, Section 7; factory pipeline controls, lights-out protocol, and red-team targets - Vol 12.
