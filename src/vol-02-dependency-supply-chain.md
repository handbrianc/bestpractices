# 1. Scope

This volume governs the selection, adoption, upgrading, and continuous risk assessment of third-party software: open-source libraries, packages, images, models, datasets, SDKs, and external services. It is technology-agnostic; registries, lockfile formats, and scanners are representative instances of durable controls.

- Third-party code is the largest share of modern software and a leading contributor to security incidents - third-party involvement appears in roughly 30% of analyzed breaches, with credential abuse the most common initial access vector (Verizon DBIR 2025) - so dependency decisions are engineering decisions with owners, not conveniences.
- Pairs with **Vol 3** (vulnerability handling and supply-chain security), **Vol 1** (using dependencies well in code), **Vol 0** (ownership and exceptions).

# 2. Selection Principles

## 2.1 Core Principles

Third-party adoption is the highest-leverage decision in most codebases: a single line of dependency declaration can add more behavior - and more risk - than a thousand lines written in-house. The three principles set the economic stance. DS-P1 makes adoption a decision with a paper trail and an expiry, because the justification that was true at adoption decays silently. DS-P2 corrects the common miscount: risk lives in the aggregate surface and the transitive tree, not in the number of entries in the manifest. DS-P3 shifts evaluation from snapshot to trajectory - where a project is heading predicts risk better than where it stands. The anti-patterns in Section 2.3 (DS-A1, DS-A2) are what happens when any of the three is ignored.

- **DS-P1 - Every dependency is a permanent design decision with a temporary justification.** Adopt for a reason, document the reason, and re-verify the reason on a review cadence.
- **DS-P2 - Minimize total surface, not package count.** A slightly larger dependency from a trusted, well-maintained source often carries less risk than five small ones; evaluate aggregate surface, maintenance health, and the whole transitive tree.
- **DS-P3 - The maintenance trajectory predicts the risk.** A project's release cadence, issue responsiveness, and contributor trends forecast its future risk better than its current feature set.

## 2.2 Evaluation Checklist

Before adopting a third-party dependency, evaluate and record:

- **Fit.** Solves the stated problem without forcing architectural compromise; a partial fit weighed against building in-house (few hundred focused lines vs. adopting a large tree).
- **Functionality.** Covers the need completely or has clean extension points; roadmap aligns with our direction.
- **Quality.** Test suite exists and runs; defect reports are substantive and get fixed; changelogs show real maintenance.
- **Health.** Releases within the expected cadence; open issue and PR backlog trends stable or improving; recent contributions from multiple maintainers; bus factor greater than one.
- **Security posture.** Security policy, history of coordinated disclosure, known vulnerable versions, and the project's track record of timely fixes; cryptographic code demands extra scrutiny.
- **Compatibility.** License and ecosystem compatibility (Section 5); supported runtime versions overlap ours; API stability record.
- **Adoption.** Meaningful community or credible production usage; when adoption is niche, compensating controls (Section 3.3) are mandatory.
- **Size and transitive weight.** Size of the dependency tree added; whether the transitive graph is healthy or riddled with unmaintained packages.
- **Alternatives.** At least one credible alternative evaluated and compared; the choice is a decision record, not a default.
- **Exit plan.** How the system would replace this dependency if it is abandoned or turns hostile (interfaces wrapped, direct usage isolated).

The checklist is recorded evidence, not a quiz to pass: the adoption record of DS-G1 (Section 2.3) is built from these answers, and the tier assigned in Section 3 determines how deeply each is investigated. Two items deserve emphasis because they are the most often skipped and the most valuable later: alternatives - it is the comparison that justifies the choice, not the choice alone - and the exit plan, because every dependency is eventually replaced, abandoned, or turned hostile, and the cost of that day is set by how isolated the usage was made at adoption.

Worked once, the evaluation reads like this - two candidates for the same need, a retry-and-backoff library for outbound calls:

| Evidence | Candidate A | Candidate B |
| --- | --- | --- |
| Trajectory (DS-P3) | Quarterly releases; last one six weeks ago | One release fourteen months ago |
| Maintenance signals | Three active maintainers; issues answered in days; PRs merged | Single maintainer; issues unanswered since spring; PRs open |
| License | Apache-2.0, stable history | Custom source-available; terms changed last year |
| Transitive tree | Small; all leaves maintained | Large; three unmaintained leaves |
| Fit for the problem | Full | Full |

The evidence, not the name, decides: A wins on trajectory and license position; B is not wrong, it is riskier for the same function. The DS-G1 record, one line: *Adopted A - purpose: retry/backoff for outbound calls; tier: Tier 1; evaluator: payments team; alternatives: B evaluated, declined on maintenance trajectory and license churn; review date: +6 months.*

## 2.3 Selection Guardrails

The guardrails convert evaluation into governance: nothing enters production without a record (DS-G1), every dependency has exactly one owner (DS-G2 - without an owner, upgrades and incident response have no addressee), and maintainer trust is weighted explicitly (DS-G3). The two risk-specialized rules target the sharpest edges. DS-G4 covers code that executes at install time - the npm/PyPI pattern of lifecycle scripts running arbitrary code before any scanner sees it - and DS-G5 extends the full rulebook to vendored and forked code, because copying a dependency does not copy away its risks.

- **DS-G1** No dependency enters the production dependency set without an adoption record: purpose, evaluator, tier, alternatives considered, and review date.
- **DS-G2** Every dependency has exactly one named owner (person or team) responsible for upgrades and incident response.
- **DS-G3** Prefer dependencies maintained by foundations, established organizations, or proven maintainers over single-maintainer projects of equal functionality.
- **DS-G4** Dependencies that fetch or execute code at install time are adopted only with documented justification and compensating controls.
- **DS-G5** Vendored or forked code inherits all the rules of this volume - fork ownership, upgrade tracking, and vulnerability scanning are explicit.
- **DS-G30** First-party shared libraries are dependencies like any other: a named owner, a versioned release cadence, an adoption tier (Section 3), and a deprecation path - "we wrote it" removes the supply-chain distance, not the governance; an internal library without an owner or version contract is an external dependency nobody would accept, consumed unknowingly and upgraded never.
- **DS-A1 - Resume-driven dependencies.** Adopting a heavyweight framework to solve a problem a small library (or the standard library) solves.
- **DS-A2 - Novelty adoption.** Choosing the newest option for freshness; unproven belongs in Tier 3 experiments (Vol 0, Section 3.2), not critical paths.

# 3. Adoption Tiers

The tier system allocates scarce attention: most dependencies deserve routine care, a few deserve vigilance, and the tier is the mechanism that says which is which. A tier is an operational contract, not a prestige label - it sets the review depth at adoption, the upgrade SLA in Section 4, and the monitoring intensity in production. Tier 0 carries the sharpest obligations because its failure modes are the most expensive: DS-G7 requires the failure analysis at adoption time, when alternatives are still cheap, rather than at 3 a.m. when the framework is down. Re-tiering is the normal consequence of a dependency growing into the load-bearing path; it is a promotion of risk, and it triggers the new tier's obligations immediately.

Classify every dependency into one of four tiers; the tier drives review depth, upgrade speed, and monitoring.

- **Tier 0 - Critical path.** Load-bearing in production (frameworks, core drivers, crypto, auth, message brokers). Requires: full evaluation, security review, pinned versions, rapid-response upgrade capability, and continuous monitoring.
- **Tier 1 - Significant.** Used in production paths but replaceable with moderate effort. Full evaluation; upgrades within policy windows.
- **Tier 2 - Utility.** Non-critical paths, tooling, build-time. Standard evaluation; upgrades opportunistic.
- **Tier 3 - Experimental.** Sandboxed evaluation only; isolated from production code; automatic expiry unless promoted with full evaluation.

- **DS-G6** Tier is recorded in the adoption record and drives the upgrade SLAs in Section 4.
- **DS-G7** A Tier 0 dependency's failure mode is analyzed and mitigated at adoption time (what breaks, how we detect it, what we fall back to).
- Dependencies may be re-tiered as usage grows; re-tiering upward triggers the review obligations of the new tier.

The tier is assigned on three discriminators, stated explicitly because the examples above can mislead: **blast radius** - what fails when this dependency fails, and how much of the system falls with it; **replaceability effort** - what it costs to remove, the line that separates load-bearing from merely ubiquitous; **data exposure** - whether it touches, stores, or decides about personal or financial data. Re-tiering re-runs the assignment whenever one of the three changes.

Worked case: the JSON parser that stars in Section 6.2's Friday-night scenario - present in every service. Ubiquity suggests Tier 0; the discriminators disagree. Blast radius is real (a parser defect can surface everywhere), but replaceability effort is low - the interface is narrow and standard (parse, serialize), ecosystems offer drop-in equivalents, and the swap is a mechanical, testable change rather than a re-architecture - and data exposure is incidental. Tier 1, not Tier 0: Tier 0 is for components whose removal is a project (frameworks, drivers, crypto, auth), not for components whose removal is an afternoon.

One vocabulary caution before review conflates two axes: this section's Tier 0-3 ranks **dependency criticality** - a component's role inside one system; Vol 0, Section 3.2's Tier 0-3 ranks **workload consequence** - what the system's own failure costs people and data. The axes cross freely: a Tier 0 workload (Vol 0) includes Tier 0 dependencies (crypto, auth) and Tier 2 ones (build-time tooling), while a Tier 0 dependency here can equally serve a Tier 3 experiment. In plans and reviews both tiers are stated with their volume - "Vol 0 Tier 1 workload, Vol 2 Tier 0 dependency" - never as a bare number.

# 4. Versioning and Upgrades

## 4.1 Discipline

Versioning discipline exists for one property: reproducibility. DS-G8 makes the resolved truth recorded and immutable - a build from last year can be rebuilt the same way today - and lockfiles (or ecosystem equivalents) are how that resolution survives team membership and time. DS-G9 distributes upgrade risk across time: many small upgrades are individually testable and collectively manageable, while a year of accumulated upgrades lands as one unattributable mega-change in which every failure has twelve suspects. DS-G10 prices major upgrades as the projects they are. The remaining bullets cover the boundary cases - loose range semantics, upgrade automation, and single-purpose upgrade changes, which is what makes a failure attributable to one dependency (Vol 1, Section 5's diagnosis discipline).

- **DS-G8** Production builds consume locked, immutable versions (lockfiles or equivalent); floating version ranges in production resolve to recorded, reproducible resolutions.
- **DS-G9** Upgrades are regular and small. Upgrade cadence by tier: Tier 0 at least monthly for patch/minor and within days for security patches; Tier 1 quarterly; Tier 2 opportunistically. Months of accumulated upgrades concentrate risk.
- **DS-G10** Major-version upgrades carry a decision record: motivation, breaking changes, migration plan, rollback plan, and verification evidence.
- Pin exact versions where the ecosystem's "compatible range" semantics are loose; where ranges are trusted, the lockfile still records the resolved truth.
- Automate upgrade proposals where tooling exists (bot-generated PRs with changelog and test runs); automation is reviewed like any other change.
- Prefer one upgrade at a time; simultaneous unrelated upgrades entangle failure diagnosis (Vol 1, Section 5).

The lockfile trade-off is worth stating plainly: exact pins maximize reproducibility but push every transitive security fix through an explicit upgrade, while trusted ranges pull fixes automatically at the cost of build determinism. DS-G8's resolution is to record the resolved truth regardless - the position on the trade-off becomes a per-ecosystem choice visible in the record, and the lockfile remains the audit trail either way.

## 4.2 Handling Breaking Changes and Abandonment

Abandonment is a certainty of schedule, not a possibility of chance: projects die, maintainers burn out, companies are acquired, licenses flip. The statements here convert that certainty from a crisis into a managed event. DS-G11 defines the trigger - silence beyond the review window - and the three honest responses: replacement plan, budgeted fork, or documented risk. DS-G12 sets the escalation for the Tier 0 case: running unmaintained code on the critical path is an exception with a named owner and an expiry date (Vol 0, Section 3.3), not a default. The final bullet guards against the reflex response - the replacement must pass the same Section 2.2 evaluation, because ecosystem positions have shifted since the original adoption.

- **DS-G11** A dependency that becomes unmaintained (no releases or no maintainer response beyond the review window) is flagged: plan a replacement, budget a fork, or accept documented risk with compensating controls.
- **DS-G12** Replacement or fork evaluation precedes security acceptance: running unmaintained code in Tier 0 paths requires a named risk owner and an expiry date (CH exception rules, Vol 0, Section 3.3).
- Before reaching for a new dependency to replace an abandoned one, re-run the selection evaluation (Section 2.2) - ecosystem positions shift.
- **DS-G31** Upstream health is watched, not discovered: Tier 0-1 dependencies (and models adopted under Section 9) are observed for the events that change a dependency's risk profile - release silence or project archival, maintainer turnover, governance or license changes (Section 5), anomalous release patterns - and each event routes to the dependency's owner for re-evaluation against the Section 2.2 record (DS-G1) rather than waiting for the next scheduled review or an outage to reveal it. DS-G11's flag and Section 5's license-flip rule both *trigger* on such events; this statement is what guarantees someone is watching for them.

The failure trajectory is a reviewed-to-death adoption of a dependency whose upstream died the following quarter: nothing in the corpus was watching, so the discovery rode the next review cadence - or the build. A watch is cheap (release feeds, repository activity, registry metadata are machine-readable signals) and converts upstream death from a surprise into a work item with an owner, which is the whole difference between DS-G11's three honest responses being a plan and being a scramble.

# 5. Licensing and Legal Hygiene

Licensing is the supply-chain risk class whose failure is legal rather than operational, and it fails the way security failures do: silently, until an audit, a distribution deal, or an acquisition surfaces it. The statements build a paper trail at adoption (DS-G13), track the obligations that linkage and distribution patterns trigger (DS-G14 - copyleft terms attach differently to static linking, dynamic linking, and network service use, which is why architectural changes re-open the question), and set the default posture (DS-L1: permissive unless reviewed otherwise). The last bullet is the frequently missed one: a license can change under you. Widely used projects have re-licensed from permissive to source-available terms, and every downstream consumer inherited a new legal position without changing a line of code - which is why a license flip is treated as a supply-chain event with the same urgency as a vulnerability.

- **DS-G13** Every production dependency's license is recorded at adoption; licenses incompatible with distribution or commercial terms require legal review before use.
- **DS-G14** Copyleft obligations are inventoried when triggered by linking or distribution patterns; the method of linkage changes obligations, so re-check on major architectural changes.
- **DS-L1** Prefer permissive licenses (MIT, BSD, Apache-2.0) for default adoption; strongly protective licenses (AGPL and equivalents) and custom "source-available" licenses need explicit review.
- License changes in a dependency (notably re-licensing of previously permissive projects) trigger re-evaluation - a license flip is a supply-chain event, not a formality.

# 6. Software Bill of Materials (SBOM)

An SBOM is a machine-readable inventory of every component in a software artifact - direct and transitive dependencies, their versions, licenses, and origins. Its purpose is not paperwork: it is the lookup table that turns "a vulnerability was announced" into "we are (or are not) affected, here is where" in minutes instead of days.

## 6.1 Generation and Coverage

Generation is a build-time byproduct, not a document: DS-G15's requirement that the SBOM be produced by the build is what keeps it from becoming shelf-ware, because a hand-maintained inventory is stale the day after it is written. The remaining bullets close the classic coverage gaps - transitive closure (DS-G16), standard interchange formats, first-party components, and attachment to the release record so provenance stays provable later.

- **DS-G15** Every production artifact - application package, container image, and embedded system build - has a generated SBOM at build time, not hand-maintained.
- **DS-G16** SBOMs cover the full transitive closure; a bill that lists only direct dependencies understates exposure.
- Generate in a standard format (SPDX or CycloneDX are the durable choices) - interchangeability matters more than the specific dialect.
- Generate for third-party *and* first-party components; internal libraries appear in the SBOM with their versions too.
- Attach the SBOM to the artifact's release record; store alongside the artifact so provenance is provable later.

## 6.2 Consumption and Operational Use

An SBOM pays for itself only when it is consumed, and this section is where that happens. The canonical scenario: a critical vulnerability is disclosed in a widely used JSON parser late on a Friday. With SBOMs wired into the estate, the affected-version question is one query (DS-G17) and the response is scoped by exposure analysis - component present versus component reachable - before emergency effort is spent. Without them, the same question is days of grepping lockfiles across services, with the answer arriving after the patch window has closed. The remaining bullets extend the same inventory beyond vulnerabilities: verifying vendor claims, and detecting license drift and unauthorized components between builds.

- **DS-G17** On any new vulnerability disclosure, the affected-version question is answered by SBOM lookup across the estate, not by manual grepping of lockfiles.
- Map SBOMs to deployed instances; "vulnerable component exists" is not "vulnerable component is running" - exposure analysis distinguishes the two before spending emergency effort.
- Ingest vendor and partner SBOMs where provided; treat them as claims to verify against observed artifacts, not as truth.
- Use SBOMs to detect license drift, unauthorized components, and unexpected additions between builds.

## 6.3 SBOM Quality Risks

These four anti-patterns are the standard biography of an SBOM program: generated, shelved, staled, and trusted. Each names a gap between having an SBOM and being able to answer questions with one.

- **DS-A7 - Shelf-ware SBOM.** Generated once for compliance and never consulted. Remedy: wire SBOMs into the vulnerability ingestion loop (Section 8) and CI gates.
- **DS-A8 - Stale SBOM.** Generated at adoption but not refreshed per build; versions drift from reality. Remedy: generate per build and diff against the previous release.
- **DS-A3 - Incomplete SBOM.** Missing transitive, native, or system-level components (OS packages in images, bundled runtimes). Remedy: generators that image-scan or enumerate system packages, verified against known test fixtures.
- **DS-A4 - Trust without verification.** Accepting a vendor SBOM unverified. Remedy: spot-check against the artifact; mismatch raises a provenance incident.

# 7. Supply-Chain Threat Controls

The dependency supply chain has well-known attack classes; controls are generic even where the tools are specific.

Naming the classes is worth the space, because each control below answers a specific attack and a control applied without knowing its attack is ritual rather than defense. The classes: typosquatting and dependency confusion plant lookalike packages where resolvers will find them first; compromised maintainer credentials publish poisoned versions of legitimate packages; install-time hooks execute attacker code during a routine install; build-pipeline compromise poisons everything downstream of the build; and mutable tags substitute content after trust has been granted. npm, PyPI, and container registries are representative instances of the underlying pattern - any ecosystem where a name resolves to executable content is attackable in all of these ways.

| Attack class | Typical mechanism | Primary control |
| --- | --- | --- |
| Typosquatting / dependency confusion | Lookalike name published where resolvers find it first | DS-G19 internal mirror and allowlist; DS-A5 verify-before-trust |
| Package hallucination (slopsquatting) | AI-suggested package name that does not exist, later squatted by an attacker | Verify the package exists in the registry before adoption; treat AI-suggested dependencies as unverified input (Section 2.2; Vol 12 for machine-authored manifests) |
| Compromised maintainer credentials | Poisoned version pushed from a legitimate account | DS-G20 scan-and-quarantine; DS-G21 provenance |
| Install-time code execution | Lifecycle script runs during a routine install | DS-G4 adoption scrutiny; DS-G22 hook control |
| Mutable tag substitution | Tag re-pointed to different content after trust is granted | DS-G18 digest or signature pinning |
| CI pipeline compromise | Untrusted input flows into privileged build steps | DS-G23 pipeline review rigor; DS-A6 trust separation |

DS-G20's discover-then-block ordering carries an economics worth stating: blocking first turns every scanner delay into a delivery delay and trains teams to bypass the mirror, while discovering first with quarantine keeps the honest path fast and contains the payload until the scan clears it. The trade mirrors the precedence ladder (Vol 0, Section 3.1): estate safety is preserved by containment plus scan speed, not by making the honest path slow enough that people route around it.

- AI-suggested packages are untrusted input: a model-proposed dependency name is verified to exist (registry lookup) and evaluated like any other candidate (Section 2.2) before it enters a lockfile - hallucinated names are an attack class (slopsquatting: attackers pre-register plausible AI-hallucinated names; USENIX Security 2025 measured the suggestion rate at 5.2% for commercial and 21.7% for open-weight models), and Vol 12's machine-authored manifests pass the same gate.

- **DS-G18** Artifacts are pulled from trusted, verified sources only: pinned by cryptographically verifiable digests or signatures where the registry supports it; version tags alone are mutable claims.
- **DS-G19** CI builds resolve dependencies only through an internal proxy or mirror; direct registry access from build and production environments is prohibited or tightly allowlisted.
- **DS-G20** Dependencies entering the build are scanned for known vulnerabilities and malware; new versions are quarantined until scanned (discover-then-block, not block-then-discover).
- **DS-G21** Build provenance is recorded and verifiable: what source revision produced this artifact, with which dependencies, through which pipeline (attestations where supported).
- **DS-G22** Install-time and runtime code-execution hooks from dependencies are treated as high risk: control them, monitor them, and prefer builds that can disable them.
- **DS-G23** Changes to CI pipeline definitions and build tooling are reviewed with the same rigor as production code; the pipeline is part of the supply chain (its compromise poisons everything downstream).
- **DS-G29** Build-time and development dependencies never ship: the production artifact carries only its runtime dependencies - build tools, test frameworks, type stubs, and dev utilities are excluded from the artifact, its image layers, and its install surface - because every dependency shipped is attack surface, license exposure, and SBOM noise that guards nothing (CH-P5's minimum-surface rule applied to the artifact).
- **DS-A5 - Trust-by-download.** Assuming a package named like a popular one, or with a plausible README, is legitimate. Verify repository linkage, maintainer history, and download provenance for anything new.
- **DS-A6 - Confused deputy in CI.** Pipelines that accept untrusted input (PR titles, branch names, artifact metadata) into privileged steps. Separate trust boundaries inside CI.

# 8. Vulnerability Management for Dependencies

Scanning is easy; triage is the discipline. Continuous scanning (DS-G24) produces a stream whose default state is noise, and an uncurated stream trains its consumers to ignore it - at which point the one critical finding is missed among thousands of low-value ones. Hence the triage rules: rank by exploitability and exposure rather than CVSS score alone (a known-exploited vulnerability catalog is the representative instance of this ranking), document every not-affected conclusion so it survives changing exploit understanding, and apply compensating controls with a recorded exception when no fixed version exists (Vol 0, Section 3.3). The SLAs themselves are owned by SC-G27 (Vol 3); DS-G25 adds only the dependency-specific calibration. Feed curation - tuning to the estate's actual languages and runtimes, deduplicating by component rather than by alert - is standing maintenance, and it is what keeps the stream signal-bearing.

- **DS-G24** Every production dependency set is continuously scanned; findings are triaged by exploitability and exposure, not by CVSS score alone.
- **DS-G25** Remediation SLAs for dependency vulnerabilities follow the canonical table in SC-G27 (Vol 3); the dependency-specific delta: an actively exploited vulnerability in a Tier 0 dependency is the canonical "days" case, and low-severity findings are batched. SLAs are measured and reported per SC-G27.
- "Not affected" conclusions are documented with the reasoning (vulnerable function not reachable, configuration not enabled) - so the conclusion is auditable when the exploit understanding changes.
- Triage ranking uses threat intelligence over raw scores: a known-exploited catalog (KEV), exploitation probability (EPSS), and SSVC-style decision tables are the representative instances; CVSS is a base-severity input only, and 3.1 and 4.0 scores are not comparable - a mixed estate is never ranked by raw CVSS across versions.
- When no fixed version exists: assess exposure, apply compensating controls (WAF rules, feature flags disabling the path, isolation), record an exception with expiry, and track upstream.
- Feeds and scanner noise grow without curation; tune for the estate's actual languages and runtimes, and deduplicate by component, not by alert.

# 9. AI Models, Datasets, and Model Hubs as Dependencies

Models and datasets are dependencies and inherit the whole of this volume - plus their own risk classes.

Models earn their own section because they are dependencies with properties packages lack: multi-gigabyte opaque binaries that cannot be diffed or meaningfully code-reviewed, distributed through hubs whose metadata can be spoofed like any registry, and serialized in formats that execute code on load - pickle-style deserialization is the representative instance - which makes hub content untrusted input in the full CH-G4 sense, not merely a large download. The typosquatting and name-hijacking risks of Section 7 apply unchanged, and datasets add a further surface of their own: their PII content and bias profile are supply-chain properties, inherited by everything trained or evaluated on them.

- **DS-G26** Models adopted into production have an adoption record: origin, version/digest, license, intended use, known limitations, and evaluation results on our tasks (cross Vol 7).
- **DS-G27** Model artifacts are pinned by digest or versioned release; "latest" is not a version (DS-G18 applied to model artifacts; reproducibility).
- **DS-G28** Datasets used for fine-tuning, evaluation, or RAG corpora are inventoried with source, license, PII status, and known-bias notes (CH-G9; cross Vol 7).
- Model hub content is untrusted input: scan for malicious serialization payloads, verify checksums, and treat model cards as vendor claims (cross Vol 3, Vol 7).
- Supply-chain poisoning applies to models: hijacked or typosquatted model names exist; apply the same verify-before-trust discipline as packages (DS-G18).

# 10. Agent Adherence Checklist

- [ ] DS-C1 Every dependency I added has an adoption record with purpose, tier, owner, alternatives, and review date (DS-G1, DS-G2, DS-G6).
- [ ] DS-C2 I evaluated at least one alternative and recorded why the chosen one won (Section 2.2).
- [ ] DS-C3 Versions are locked; no floating ranges introduced into production resolution (DS-G8).
- [ ] DS-C4 Upgrades I performed are single-purpose changes with verification evidence (DS-G9, DS-G10).
- [ ] DS-C5 License of each new dependency recorded; any non-permissive license flagged for review (DS-G13).
- [ ] DS-C6 The build produces/updates an SBOM covering transitive components (DS-G15, DS-G16).
- [ ] DS-C7 New dependencies pass vulnerability and malware scanning before use (DS-G20).
- [ ] DS-C8 Any dependency fetched by digest or verified signature where supported (DS-G18).
- [ ] DS-C9 Models/datasets I introduced are pinned, licensed, and inventoried (DS-G26, DS-G27, DS-G28).
- [ ] DS-C10 Abandoned or risky dependencies I noticed are flagged with a replacement plan, not left silent (DS-G11, DS-G12).
- [ ] DS-C11 Upstream health signals on Tier 0-1 dependencies or adopted models - release silence, archival, maintainer turnover, governance or license changes - route to the dependency's owner for re-evaluation rather than waiting for the next review (DS-G31).

# 11. Extensibility and Cross-References

- New registry types, new artifact classes (WASM modules, plugins, policy bundles, agent skills), and new attestation formats extend Sections 6-7 additively; the verify-before-trust intent is constant.
- **Cross-references:** secure handling of untrusted dependencies at runtime - Vol 3; build/CI placement of these controls - Vol 4; code-level use of dependencies - Vol 1; model-specific selection and evaluation - Vol 7; technology selection as an architectural decision - Vol 8; supply-chain gates in pipelines - Vol 10; pipeline security - Vol 9; frontend dependency risk - Vol 11, Section 4.
- Identifier collision resolution (2026-12): duplicate anti-pattern IDs found in the library audit were renumbered per the charter's additive rules (Vol 0, Section 3.4): DS-A1 Shelf-ware SBOM → DS-A7; DS-A2 Stale SBOM → DS-A8. DS-A1 (Resume-driven dependencies) and DS-A2 (Novelty adoption) retain their original identifiers.
