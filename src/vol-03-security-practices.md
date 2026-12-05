# 1. Scope

This volume governs security as an engineering property across the software lifecycle: secure design and coding, secrets and key management, authentication and authorization, infrastructure security practices, vulnerability handling, incident readiness, and the security of AI-augmented systems. It is stack-agnostic; named vulnerability classes illustrate principles that apply in any language or platform.

- Precedence reminder: safety and security outrank velocity and cost (Vol 0, Section 3.1). Where a security control and a convenience conflict, security wins by default.
- Pairs with **Vol 2** (supply-chain-specific controls), **Vol 4** (infrastructure implementation of network/identity controls), **Vol 7** (AI-specific threats).

# 2. Secure Development Lifecycle

Security defects are cheapest while designs are fluid and ruinously expensive after launch, so this section governs the lifecycle rather than a point-in-time check. It carries the volume's slowest-moving layer: the design principles every control below assumes (Section 2.1), the guardrails that make security a standing part of how change is produced rather than an inspection at the end (Section 2.2), and the legal and regulatory obligations that arrive from outside the team yet carry engineering standing all the same (Section 2.3). The failure trajectory these statements prevent is the familiar one - security deferred to "before launch", then shipped as a checklist nobody measured.

## 2.1 Principles

Four principles carry the volume; every guardrail below is an application of one of them. **SC-P1** sets the economics - controls are designed in while the design can still change. **SC-P2** and **SC-P3** answer the two standing questions of any attack surface: trust nothing by network location, and assume any single control can be bypassed. **SC-P4** is what keeps both affordable - a minimized surface and least-privilege access shrink the number of boundaries that need defending in the first place.

- **SC-P1 - Security is a design property, not a review checkbox.** Threats are considered when the design is fluid; controls are cheapest there and nearly free compared to retrofit.
- **SC-P2 - Zero trust.** No request is trusted by network location. Every call - internal or external, human or machine - is authenticated, authorized, and logged.
- **SC-P3 - Defense in depth.** Single controls fail; layered controls with different failure modes do not fail together. Assume every layer can be bypassed and bound the blast radius of that assumption.
- **SC-P4 - Least privilege and minimal surface.** Expose the smallest API, grant the fewest permissions, keep the shortest-lived credentials, retain the least data (CH-G9, CH-G10).

## 2.2 Lifecycle Guardrails

The guardrails wire the principles into the path change actually takes. **SC-G1** puts a threat model at the moment of design, while entry points and trust boundaries are still decisions; **SC-G2** converts the findings into testable requirements; **SC-G3** places human review where judgment is needed; **SC-G4** automates the rest and blocks merge on failure. The sequence matters: automation cannot reason about a design that was never threat-modeled, and review without testable requirements degrades into taste.

- **SC-G1** Every design for a new externally reachable surface (API, event topic, job, tool, agent) includes a threat model: assets, actors, entry points, trust boundaries, and mitigations. Scale the model to the risk tier (Vol 0, Section 3.2).
- **SC-G2** Security requirements are stated like functional requirements: testable, owned, and verifiable. "Secure" without a test is a wish.
- **SC-G3** Security review is a standing part of definition-of-done for changes touching auth, data, money, external input, or privileged actions; reviewers of such changes state explicitly that they examined the security posture.
- **SC-G4** Security tooling (SAST, secret scanning, dependency scanning, IaC scanning) runs in CI on every change; failures block merge; suppression of a finding requires a documented reason, an owner, and an expiry (Vol 0, Section 3.3).
- **SC-A1 - Security theater.** Controls that exist to pass audits but do not change attacker outcomes (obsolete scanners nobody reads, passwords rotated on paper). Measure control effectiveness, not control existence.

**SC-A1** is the audit of this machinery: controls are judged by whether they change attacker outcomes, not by whether they exist. A threat model that is never revisited and a scanner whose suppressions have no owners are **SC-A1** in miniature - the machinery present, the protection absent.

## 2.3 Legal, Privacy, and Compliance Requirements

Security controls exist inside a legal perimeter that is not ours to redraw: privacy law, export control, accessibility mandates, licensing terms, and sector regulation. These are engineering requirements with the same standing as functional ones (AR-G1 quality attributes with legal force).

The statements below are the volume's densest and carry the least narrative: each compresses a compliance program into a single line. The compression hides an anatomy that is also the review structure - every obligation named here has three parts: the obligation itself (what must be true), an owner (who answers for it), and evidence (how compliance is shown without an audit-season scramble). Where the owner or the evidence is missing, what remains is policy paperwork - **SC-A2**'s failure mode - and the statement is quoted rather than implemented. The two clause-heaviest statements, **SC-G34** and **SC-G40**, are walked through below in that structure - statement lines verbatim, the breakdown following each.

- **SC-G34** Legal/privacy requirements are identified, tracked, and evidenced like security requirements: data-protection obligations (GDPR-class regimes as representative: lawful basis, purpose limitation, data-subject rights, breach notification), sector rules where applicable, export/licensing constraints on components and models (Vol 2, DS-G13), and accessibility mandates (Vol 11, UI-G18); each obligation has an owner and evidence of compliance, produced by the pipeline where possible (QA-G16 gates - CH-G8).

  The line is dense because it carries four obligation domains with the owner and evidence clauses riding at the end. Unpacked, clause by clause:

  - *Obligations:* data-protection duties (GDPR-class regimes as representative: lawful basis, purpose limitation, data-subject rights, breach notification); sector rules where applicable; export/licensing constraints on components and models (Vol 2, DS-G13); accessibility mandates (Vol 11, UI-G18).
  - *Owner:* each obligation has an owner - a duty whose owner cannot be named is unowned however well it is documented.
  - *Evidence:* evidence of compliance for each obligation, produced by the pipeline where possible (QA-G16 gates - CH-G8).
- **SC-G35** Privacy-by-design is default: data minimization (CH-G9), purpose declaration before collection, consent UX aligned to lawful basis (UI-G28), retention schedules enforced technically (SC-G19), and data-subject rights (access/erasure/portability) implemented as designed flows with SLAs - not as one-off heroics when a request arrives.
- **SC-G36** Regulated data handling is structural: classification precedes processing (SC-G17), regulated classes get geo-fencing/data-residency enforcement where required, cross-border transfer mechanisms are reviewed before flows are built, and vendor/AI-provider data-handling terms are reviewed like vendor security terms (SC-G31, Vol 7 AI-C14).
- **SC-G40** AI-specific regulation is tracked like privacy law: where AI regimes apply (EU AI Act-class obligations as the representative case - risk classification of AI uses, transparency and disclosure duties, conformity and logging requirements; the Act's obligations land in waves - Article 50 transparency duties from 2 August 2026, Annex III high-risk obligations from 2 December 2027, Annex I product-embedded obligations from 2 August 2028, per the AI Omnibus Regulation (EU) 2026/1744 timeline), each obligation has an owner, an evidence trail, and pipeline enforcement where possible; machine-authored artifacts carry declared provenance (which model, which agent, under whose authority) wherever disclosure duties require it (SC-G34's mechanism applied to AI regimes; QA-G20 evidence bundles; Vol 7 AI-G21).

  The same anatomy, applied where the regime is AI-specific:

  - *Obligations:* where AI regimes apply (EU AI Act-class obligations as the representative case - risk classification of AI uses, transparency and disclosure duties, conformity and logging requirements), landing in waves: Article 50 from 2 August 2026, Annex III from 2 December 2027, Annex I from 2 August 2028 (AI Omnibus Regulation (EU) 2026/1744).
  - *Owner and evidence:* each obligation has an owner and an evidence trail, with pipeline enforcement where possible.
  - *Provenance:* machine-authored artifacts carry declared provenance (which model, which agent, under whose authority) wherever disclosure duties require it (SC-G34's mechanism applied to AI regimes; QA-G20 evidence bundles; Vol 7 AI-G21).
- **SC-A2 - Compliance-as-paperwork.** Policies published, controls unevidenced, audit-time scrambles routine. Remedy: SC-G34's evidence-by-pipeline; audit readiness is a system property, not a season.

A worked case shows the statements cooperating rather than merely listing. A data-subject files an erasure request. Classification (**SC-G17**) has already fixed which handling rules apply to each store holding the person's data, so the request fans out along known paths instead of being investigated from scratch. The primary store erases the record as a designed flow with an SLA (**SC-G35**), not as a hero's weekend project. Backups are the honest hard case: an immutable backup cannot be edited, so completion waits on the retention schedule that ages the backup out - the alternative, editing backups, would break the integrity that makes them trustworthy. Logs are the quiet win: **SC-G19**'s pseudonymization means the log copies reference the person only through a mapping the erasure deletes, so append-only log storage (SC-G25) needs no surgery. The exercise itself leaves evidence - request, actions, timestamps (**SC-G34**) - which matters because a breach-notification clock may still start later.

Read together, **SC-G35** (retention schedules enforced technically), **SC-G36** (residency enforced structurally), and **SC-G19** (minimization before collection) are one data-lifecycle posture: how much of a datum exists, where it may live, and how long it stays. Review treats them as one concern, because optimizing any single one only moves the exposure to another moment of the datum's life.

The jurisdiction catalog behind **SC-G34**'s identification duty - which obligations exist in which jurisdictions, when they attach, and what each demands of engineering - is Volume 20 (companion research report, advisory): it supplies the per-law identification layer this section presumes, and it yields to the statements here on any conflict.

# 3. Code-Level Risk Mitigation

Where Section 2 governs how security work is organized, this section governs the code-level defects that actually cause breaches. The subsections follow a request through the system in order: untrusted input enters (Section 3.1), data is rendered or composed into new contexts on the way out (Section 3.2), the caller is authenticated (Section 3.3) and authorized (Section 3.4), secrets and sensitive data move through the middle (Sections 3.5 and 3.6), and whatever slipped past the earlier rules is closed off by default posture (Section 3.7). Each subsection targets a defect class that recurs on every industry list of top vulnerabilities - injection, broken access control, leaked credentials - which is the point: these are not exotic failures but ordinary ones, prevented rule by rule.

## 3.1 Untrusted Input and Injection

Injection is the archetypal boundary failure: data crosses from an untrusted context into a context that interprets it - as SQL, as shell, as a template, as a path - and carries semantics it was never meant to carry. The statements handle the four ways this happens: validation and canonicalization reject malformed input before it spreads (**SC-G5**); parameterized construction makes data structurally unable to alter a command, the property that kills the whole injection family (**SC-G6**); path handling applies the same discipline to filesystems (**SC-G7**); and deserialization of executable formats is treated as code execution because that is what those formats are.

- **SC-G5** All external input is untrusted (CH-G4): validate type, length, range, format, and character set at the boundary; reject early with a safe error; canonicalize before validating (multiple encodings defeat naive filters).
- **SC-G6** Data commands (queries, shell, interpreted formats, template engines) are constructed from parameterized or typed interfaces, never by concatenating untrusted text into commands. This single rule eliminates the classic injection family (SQL, command, LDAP, template, path) wherever it is honestly applied.
- **SC-G7** File and path handling: derive paths from allowlisted roots, reject traversal patterns, and never trust client-supplied filenames for storage decisions.
- Deserialization of untrusted data is treated as arbitrary code execution risk until proven otherwise: prefer safe formats (structured, schema-validated) over executable serialization formats across trust boundaries.

The distinction **SC-G6** draws - structure fixed by the interface, data carried as values - is easiest to see in miniature (representative pseudo-code, not a language):

```text
# Data concatenated into the command: input changes what runs
q = "SELECT * FROM users WHERE id = " + input

# Structure fixed first: input can only ever be a value
q = prepare("SELECT * FROM users WHERE id = ?")
q.bind(input)
```

The second form is not clever escaping - it removes the channel through which input could carry semantics at all.

## 3.2 Output Encoding and Contexts

Validation controls what enters; encoding controls what the same data means where it lands. A single value - a product name containing a quote character, a comment containing a URL - is inert as text and executable as markup, script, or a query fragment. **SC-G8** makes the destination context the decision: each boundary re-interprets the bytes, so each needs its own encoding. The framework bullet is the practical corollary - templating engines escape one context by default, and the escape hatches that bypass them are where the defects concentrate.

- **SC-G8** Encode output for the context it enters (HTML, attribute, JavaScript, URL, SQL, shell, header). One encoder does not fit all contexts; know which boundary you are crossing.
- Framework auto-escaping is a default, not a guarantee: raw/unsafe escapes require justification at review.

**SC-G8** in miniature. One value - a product name a customer typed, `Widget "M" & Sons <Ltd>` - lands in four destinations, and the safe rendering differs in each:

| Context | Rendered safely | Rendered unsafely | What the unsafe form does |
| --- | --- | --- | --- |
| HTML body | `Widget &quot;M&quot; &amp; Sons &lt;Ltd&gt;` | raw insertion | `<Ltd>` parses as a tag; crafted as `<script>`, it executes |
| HTML attribute (`title="..."`) | quotes and `&` escaped | raw insertion | a `"` closes the attribute early; the remainder becomes new attributes - event handlers included |
| URL query value | `Widget%20%22M%22%20%26%20Sons%20%3CLtd%3E` | raw insertion | `&` splits parameters and spaces truncate; crafted text can change the request |
| SQL | bound parameter - no encoding at all | string concatenation | a quote ends the literal; the remainder runs as SQL |

The last row is the deeper point: in the SQL context the safe column is not an escaped string but a bound parameter - **SC-G6**'s structure rather than encoding, the interpretation channel removed entirely. One encoder does not fit all because each context parses by different rules.

## 3.3 Authentication and Session Management

Authentication is the control the rest of the system trusts; when it fails, every downstream check still runs - it just runs for the attacker. That asymmetry is why this subsection is conservative where others allow judgment. Established protocols and vetted libraries (**SC-G9**) exist because authentication protocols fail in subtle, hard-to-detect ways; bounded token lifetime and validated claims (**SC-G10**) exist because a session is a standing grant that must be able to expire; and the crypto prohibition exists because primitives fail invisibly to their authors - a broken hash or a misused cipher looks exactly like a working one from the outside.

- **SC-G9** Authentication uses established, reviewed mechanisms: standard protocols and vetted libraries, MFA for privileged access, and modern password policy (length and breach screening over composition rituals).
- **SC-G10** Session and token lifetime is bounded; revocation is real (state or short validity windows); tokens carry audience and issuer claims and are validated for all three.
- Never roll your own crypto primitives or protocol variants; use vetted implementations and keep them current (Vol 2 tiers apply with extra scrutiny for crypto dependencies).
- **SC-G46** Account recovery and credential-reset flows are authentication surface held to login's standard or higher: threat-modeled per SC-G1, assurance at least equal to primary login (MFA preserved or re-established under dual control), rate-limited and monitored like login, and tested against social-engineering paths - because recovery is the classic bypass of every control above it (MFA defeated through the reset flow is MFA defeated), and the attacker attacks the unhardened door, not the strong one.

The asymmetry of Section 3.3's opening applies twice over here: the reset flow serves exactly the user who cannot authenticate, so friction there is felt by legitimate users at their most frustrated - which is why reset flows erode quietly toward convenience. The engineering answer is the same as login's: the flow's assurance is designed and tested, helpdesk and support resets are in scope as the social-engineering path they are, and a reset that cannot be rate-limited and evidenced is a second front door with the first one's lock.

## 3.4 Authorization

Authorization decides what an authenticated identity may do, and it is where real-world breaches concentrate - not because the concept is hard, but because object-level checks are per-resource work that is easy to skip. The statements defend in layers: enforcement lives server-side at the resource boundary on every request (**SC-G11**); policy defaults to deny, so missing rules fail closed (**SC-G12**); and every access verifies the actor's right to the specific object requested (**SC-G13**). The classic failure is the record endpoint that checks "is the caller logged in" but never "does the caller own this record" - invisible to happy-path testing, trivially exploited by changing an identifier in the URL, and exactly the defect the closing preference for negative tests exists to catch.

- **SC-G11** Authorization is enforced server-side at the resource boundary on every request, from a centralized policy point - never inferred from UI state, hidden endpoints, or client-held flags.
- **SC-G12** Default is deny (CH-G10): missing policy means no access; permissions are additive, explicit, and reviewed.
- **SC-G13** Object-level authorization is explicit: every access to a resource verifies the actor's right to *that specific object*; absence of object checks is the single most common real-world authorization defect.
- Prefer capability-based or policy-as-code models over scattered imperative checks; test authorization as a first-class test dimension, including negative tests.

## 3.5 Secrets and Key Management

Every other control in this volume ultimately rests on credentials, so the rules here are the strictest. They divide the problem four ways: where secrets may live (**SC-G14**), how exposure is detected (**SC-G15**), how keys are governed (**SC-G16**), and where leaks actually happen - the logging bullet's error paths, stack traces, and model contexts rather than the source review. One mechanism explains the sharpest rule: version control preserves everything ever committed, so a secret deleted from the current revision survives in history. Rotation is the only real remedy, which is why **SC-G15** treats historical findings as exposed rather than fixed.

- **SC-G14** Secrets (credentials, keys, tokens, connection strings) live only in a managed secrets system: injected at runtime, short-lived where possible, rotated on schedule and on suspicion. Never in source, config files, images, tickets, logs, or AI prompts (CH-G3).
- **SC-G45** The managed secrets system is selected against stated criteria, not adopted by default: auditability of every access, support for rotation without application downtime, per-consumer least privilege, break-glass recovery that is itself dual-controlled, and availability under incident conditions - a secrets store that cannot restore access during an outage is a single point of failure for the entire estate (SC-G14 presumes this selection happened).
- **SC-G15** Secret scanning runs on all repositories and CI; historical findings are treated as exposed and rotated, not deleted.
- **SC-G16** Cryptographic key handling: generation in vetted libraries or hardware/managed KMS, separation of duties for master keys, documented rotation and revocation, and prohibition of hardcoded keys anywhere including tests and fixtures.
- Logging and error paths are audited for secret leakage: stack traces, debug dumps, and model contexts are common leak channels (SE-G14, Vol 7).

## 3.6 Data Protection

Data protection runs the security argument over time rather than per request: the same record must be handled correctly from collection through storage, logging, retention, and destruction. Classification comes first (**SC-G17**) because every downstream decision keys off it - handling rules, encryption scope, retention class, who may see what - and unclassified data gets whatever handling its container happens to have. Encryption (**SC-G18**) protects the copies that exist; minimization (**SC-G19**, CH-G9) shrinks the number of copies worth protecting; and the retention bullet enforces the shrink mechanically, on the theory that policy documents do not delete data - expiry jobs do.

- **SC-G17** Data is classified (public / internal / confidential / regulated) before processing; handling rules follow the class, and regulated classes carry the strictest transport, storage, retention, and access rules.
- **SC-G18** Encrypt sensitive data in transit (modern TLS, verified peer) and at rest (managed keys); encrypt-in-use for the small set of workloads where the data's exposure demands it.
- **SC-G19** Personal data is minimized and pseudonymized where feasible; logs, traces, and analytics store identifiers only when necessary and prefer stable pseudonyms over raw identifiers (CH-G9).
- Retention is enforced technically (expiry jobs, TTLs, lifecycle policies), not by policy documents alone; data that no longer has a purpose is destroyed.

## 3.7 Safe Defaults and Hardening

This subsection closes the loop around everything above: whatever slips past validation, encoding, authorization, or secrets discipline meets a posture that fails closed. **SC-G20** supplies the mechanism - risk is opt-in and reviewed, so the shipped state of any system is the safe state. The remaining bullets govern the residual surface: error messages that inform users without briefing attackers, rate limits that make bulk abuse expensive, and the hygiene rule behind "dead surface is attack surface" - an unused endpoint, account, or package is a door nobody is watching, and it is removed under the same review discipline as live surface.

- **SC-G20** Ship with secure defaults: auth on, TLS on, debug off, verbose errors off, restrictive CORS, minimal headers; enabling risk is always an explicit, reviewed action (CH-G10).
- Error messages serve the user, not the attacker: no stack traces, paths, versions, or queries in external-facing errors; rich diagnostics go to internal observability (SE-G7 tension resolved by audience separation).
- Rate-limit and throttle externally reachable surfaces; unauthenticated endpoints get the strictest limits.
- Dependency and runtime hygiene: current supported versions only (Vol 2); remove unused packages, endpoints, accounts, and features - dead surface is attack surface.

# 4. Infrastructure Security Practices

Sections 2 and 3 secured the code; this section secures the system the code runs in, where a failure's blast radius is measured in environments rather than requests. The statements move from the network inward to the workload: segmentation with default-deny zones (**SC-G21**), identity replacing network location as the perimeter (**SC-G22**), hardened administrative paths (**SC-G23**), hardened runtimes (**SC-G24**), protected security logging (**SC-G25**), backups defended as production assets (**SC-G42**), and scoped credentials for third-party integrations. The reasoning behind the identity-first shift is blast-radius arithmetic: on a flat network with static keys, one phished credential or one compromised pod is total compromise, while short-lived workload identities bound the same failure to a single credential's lifetime.

- **SC-G21** Network segmentation follows least privilege: default-deny between zones, explicit allows for known flows, no flat networks; administrative surfaces are unreachable from the public internet.
- **SC-G22** Identity is the perimeter: machine identities (workload identities, service accounts) authenticate with short-lived credentials; long-lived static cloud keys are phased out and banned for new systems.
- **SC-G23** Every administrative access path is logged, session-recorded where feasible, and passes through MFA; standing privileged access is replaced by just-in-time elevation with approval and expiry.
- **SC-G24** Hosts, images, and runtimes are hardened baselines: minimal images, non-root users, read-only filesystems where possible, and no interactive shells in production images (Vol 4 details the runtime implementation).
- **SC-G25** Security events (auth failures, privilege changes, policy denials, secret access anomalies) are logged to protected, append-only storage with integrity guarantees; the logging pipeline itself is part of the threat model.
- **SC-G42** Backups and recovery data are protected like production: access-controlled, encrypted, regularly restored-and-verified, and isolated from the credentials that could destroy both primaries and backups (ransomware resilience).
- Third-party integrations (SaaS, vendors, agents) receive scoped, revocable, monitored credentials; integration scope is re-reviewed on cadence (Vol 2 ownership applies).

## 4.1 Agent Identities at Fleet Scale

Agentic systems multiply machine identities - one per agent class, each acting across pipeline stages, tools, and MCP servers - and the statements here extend **SC-G22**'s identity-first perimeter to that fleet. Lifecycle management (**SC-G37**) makes rotation and revocation work at fleet granularity: the registry binding identity to agent class to owner to scope is what lets revocation propagate in minutes rather than at the next audit. Per-stage scoping (**SC-G38**) is blast-radius control inside the pipeline: an agent holding only build-stage credentials cannot turn a build-stage compromise into a release-stage incident. Agent-to-agent calls (**SC-G39**) apply zero trust at the newest trust boundary - one agent's word about another is never proof; verification is server-side.

- **SC-G37** Agent identities are lifecycle-managed at fleet scale: each agent class has an identity with issuance, scheduled and on-compromise rotation, and revocation that propagates to all its tools and MCP servers within minutes; a fleet registry binds identity → agent class → owner → allowed scopes (SC-G22 and Vol 7 AI-G16 operationalized at fleet granularity).
- **SC-G38** Credentials are scoped per stage and per task class, never per factory: an agent acting in the build stage holds no release-stage credentials; credential handoff between pipeline stages passes through the managed secrets system under per-stage access policy - agents never pass credentials to each other directly (SC-G14, CH-G5).
- **SC-G39** Agent-to-agent calls authenticate as first-class requests: the calling agent's identity, authority reference, and task context are verifiable server-side; agent-to-agent trust is never inferred from network locality or shared credentials (SC-P2 zero trust applied to agency).

# 5. Vulnerability and Patch Management

Vulnerabilities arrive as a flow, not an event: dependency advisories, image and host scans, static and dynamic analysis findings, external reports - continuously, in volumes no heroic triage meeting can absorb. The statements govern that flow as a system: one intake queue with severity set by exploitability and exposure (**SC-G26**), a measured remediation clock with expiring exceptions (**SC-G27**), a patch rhythm of small steady upgrades instead of episodic mass patching, and runtime mitigation for the window when no patch exists. Two disciplines prevent the recurring failures: exposure analysis precedes mobilization - a CVE in a present-but-unreachable component spends the same scarce attention as a genuine exposure, so "not affected" conclusions are documented rather than implied - and mitigation without a patch is explicitly temporary, buying time for permanent remediation rather than declaring the risk handled.

- **SC-G26** Vulnerability intake is continuous: dependency scanners (Vol 2), image and host scanners, SAST/DAST findings, and external reports converge into one triage queue with severities based on exploitability and exposure.
- **SC-G27** Remediation SLAs (cross Vol 2, Section 8): actively exploited - days; critical - the current sprint; high - within a policy window; the SLA clock is measured and reported; exceptions expire (Vol 0, Section 3.3).
- Patch rhythm: maintain a steady cadence of small upgrades rather than episodic mass patching; test environments exercise upgrades before production (Vol 1, SE-G18 analog at fleet scale).
- Exposure analysis precedes emergency response: verify the component is present *and reachable* before mobilizing (Vol 2, Section 6.2); document "not affected" conclusions with reasoning.
- Runtime mitigation options when no patch exists: disable the vulnerable path, add filtering at the edge, increase monitoring on the component, and schedule permanent remediation.

# 6. Incident Readiness

Incidents are the moments every other section's controls are tested for real, which is why readiness here is defined by rehearsal rather than documentation. The statements trace the arc of a security incident: detection sources and roles wired before the incident (**SC-G28**), containment before analysis (**SC-G43**), evidence preserved with integrity and analyzed on copies, blameless review feeding systemic fixes, and periodic exercises - tabletops for realistic attack classes, red-team drills for the pipeline (**SC-G41**). The reasoning behind containment-first is temporal: an attacker with live access is simultaneously expanding access and destroying the evidence analysis will need, so isolation and credential rotation come first, and forensics run on snapshots where time works in the defender's favor.

- **SC-G28** Every Tier 0-1 system has a rehearsed security incident procedure: detection sources, on-call roles, containment options, evidence preservation, and communication templates; unpracticed procedures fail under stress.
- **SC-G44** Security-incident communications are planned before the incident: who may speak externally and internally, what may be disclosed and when, regulator and customer notification obligations with their clocks, and who authorizes disclosure - rehearsed as part of incident readiness (SC-G34's privacy obligations are one input to the plan, not the plan itself; a breach discovered mid-incident is not the time to discover the notification requirements).
- **SC-G43** Containment first, forensics second: isolate affected systems, rotate exposed credentials, and revoke sessions before deep analysis.
- Preserve evidence with integrity (snapshots, timestamped logs, write-once storage); analysis happens on copies.
- Post-incident: blameless review (Vol 1, Section 5.3) feeding systemic fixes, control improvements, and detection rules; track remediation to closure with owners and dates.
- Exercise the full loop periodically: tabletop scenarios for realistic attack classes (credential compromise, supply-chain compromise, data exposure, AI-specific abuse in Vol 7).
- **SC-G41** The delivery pipeline and its autonomous actors are penetration- and red-team-tested on cadence: attack classes include hostile work-item text (prompt injection at intake), poisoned tool results and dependencies, agent credential compromise, and control-plane abuse; findings enter the SC-G26 triage queue with the same SLAs; the drills exercise the factory's kill-switch and quarantine procedures (SC-G28 rehearsal discipline applied to the pipeline; Vol 12 DF-G16/17).

# 7. AI-System Security

AI components add attack surface and inherit every control above; this section adds the AI-specific classes. Vol 7 covers engineering-side implications; this section covers the security framing.

What is new here is that text becomes control flow. A model cannot reliably distinguish the instructions it was given from content it is processing, so adversarial text inside any retrieved document, tool result, or user submission can act against the system's own instructions - a technique with no classical equivalent, because the payload never needs to escape its context to matter. The consequences land in what the surrounding system does with model behavior: an agent that executes suggested commands has converted text into code execution; a pipeline that logs full prompts has converted every conversation into a data-protection record (SC-G31); a retrieval flow that feeds provider retention has moved regulated data into a third party's custody. The statements that follow map the controls onto these channels, and the closing bullet draws the section's most load-bearing line - guardrails are defense in depth; least privilege on what the system can actually do is the boundary.

- **SC-G29** All model and tool output is untrusted input (CH-G4 restated where it matters most): never auto-execute; validate, sandbox, and scope the privileges of anything that consumes model output.
- **SC-G30** Prompt and instruction injection is a standing threat: separate trusted instructions from untrusted content structurally, restrict what retrieval and tool outputs may influence, and assume any text processed by a model may be adversarial (cross Vol 7, Section 6).
- **SC-G31** Sensitive data entering model contexts is minimized and classified (CH-G9): prompts, logs of prompts, and provider-side retention are data-protection surfaces; provider data-handling terms are reviewed like vendor security terms.
- **SC-G32** Agent autonomy is bounded by policy (CH-G7): tools exposed to agents carry the least privilege, require confirmation for consequential actions, and every agent action is attributed and logged.
- **SC-G33** Model supply chain follows Vol 2 Section 9: pinned artifacts, scanned payloads, verified sources; model endpoints are authenticated and rate-limited like any API.
- **SC-G47** Agent egress is allowlisted per agent principal and declared purpose (the OWASP Agentic Applications guidance's egress class, ASI02): the destinations an agent's runtime may contact are declared and enforced at the network boundary - default-deny for new destinations, DS-G19's allowlist discipline applied to outbound traffic - and data leaving the estate through model providers or tool calls passes the same classification and minimization rules as any other egress (SC-G17, SC-G31). An agent with unrestricted egress has an exfiltration channel that no prompt-level control closes.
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
