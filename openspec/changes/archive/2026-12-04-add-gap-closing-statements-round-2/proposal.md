# Proposal: Close the round-2 narrative review's flagged topic gaps with owning statements

## Why

The 2026-12-04 narrative punch-up review audited every statement volume 0-15 against the section-narrative requirement ("Statement volumes carry section narrative"). Its findings split cleanly in two:

1. **Narrative gaps** - sections that state rules without framing, worked miniatures, or interlock synthesis. These were fixed directly as purely additive narrative (eleven volumes touched; statement lines byte-identical), which the existing spec requirement already governs. No change proposal needed.
2. **Topic gaps** - nine sub-topics a practitioner would expect that are genuinely absent: not thin narrative, but no owning statement anywhere in the corpus. Narrative cannot close these; each needs a numbered statement so agents and reviews can cite it. That is this change.

The nine were found by the same review, are each one statement, and complete their volume's topic rather than expand its scope. Volume 15's candidate (ask-versus-proceed) was borderline and was verified against Vol 7 before inclusion: Vol 7 §5.2 carries delegated-authority identity and loop bounds (AI-P10-AI-P12) but never states which decision classes an interactive agent proceeds on versus surfaces.

## What Changes

Nine statements, appended under the charter's additive rules (Vol 0, Section 3.4) at the next unused number in each domain - numbers verified against the corpus at proposal time (DS-G max 30, SC-G max 45, EV-G max 31, AI-P max 32, AR-G max 18, QA-G max 43, UI-G max 35, DF-G max 51, AI-G max 101):

- **Vol 2, Section 4.2 - DS-G31** (upstream health monitoring; feeds DS-G11 and Section 5's license-flip rule):
  > - **DS-G31** Upstream health is watched, not discovered: Tier 0-1 dependencies (and models adopted under Section 9) are observed for the events that change a dependency's risk profile - release silence or project archival, maintainer turnover, governance or license changes (Section 5), anomalous release patterns - and each event routes to the dependency's owner for re-evaluation against the Section 2.2 record (DS-G1) rather than waiting for the next scheduled review or an outage to reveal it. DS-G11's flag and Section 5's license-flip rule both *trigger* on such events; this statement is what guarantees someone is watching for them.
  >
  > The failure trajectory is a reviewed-to-death adoption of a dependency whose upstream died the following quarter: nothing in the corpus was watching, so the discovery rode the next review cadence - or the build. A watch is cheap (release feeds, repository activity, registry metadata are machine-readable signals) and converts upstream death from a surprise into a work item with an owner, which is the whole difference between DS-G11's three honest responses being a plan and being a scramble.

- **Vol 3, Section 3.3 - SC-G46** (recovery flows as authentication surface):
  > - **SC-G46** Account recovery and credential-reset flows are authentication surface held to login's standard or higher: threat-modeled per SC-G1, assurance at least equal to primary login (MFA preserved or re-established under dual control), rate-limited and monitored like login, and tested against social-engineering paths - because recovery is the classic bypass of every control above it (MFA defeated through the reset flow is MFA defeated), and the attacker attacks the unhardened door, not the strong one.
  >
  > The asymmetry of Section 3.3's opening applies twice over here: the reset flow serves exactly the user who cannot authenticate, so friction there is felt by legitimate users at their most frustrated - which is why reset flows erode quietly toward convenience. The engineering answer is the same as login's: the flow's assurance is designed and tested, helpdesk and support resets are in scope as the social-engineering path they are, and a reset that cannot be rate-limited and evidenced is a second front door with the first one's lock.

- **Vol 6, Section 5 - EV-G32** (event-flow verification as a drill, not an assumption):
  > - **EV-G32** Event-flow compatibility is verified like a restore, not assumed like a schema: consumer contracts are validated against producer schemas on change (EV-G12's contract tests; the registry as source of truth), and rebuild/replay paths are exercised in staging against real retention windows as acceptance evidence - a replay contract that has never been replayed is DA-A1's untested restore in event-driven clothing (EV-G7's retention promise kept by drill, per DA-G5's discipline).
  >
  > Schema-compatibility gates prove consumers can parse what producers emit; only a replay exercise proves the whole chain - producer, log, consumer, destination - rebuilds state within the retention window that EV-G7 promises. The drill is cheap in staging and catastrophic to discover in recovery, which is the same arithmetic that makes DA-G5's restore drills mandatory.

- **Vol 7, Section 2.1 - AI-P33** (adaptation-method tiering as a placement principle; note: the review initially suggested AI-P20, which is taken - renumbered to the verified next-unused AI-P33):
  > One placement decision is common enough and expensive enough to carry its own principle: once the model earns its place, how is it adapted to the task?
  >
  > - **AI-P33 - Choose the least invasive adaptation that meets evaluated quality.** Prompt and context engineering first (Vols 13-14), retrieval-supplied knowledge second, fine-tuning or custom weights only when evaluated evidence shows the capability gap survives both - every adaptation layer is a versioned, evaluated artifact with an owner and an upgrade path (AI-P2, AI-P5; Vol 2, Section 9), and invasiveness compounds across model upgrades, because each layer re-enters AI-G93's re-verification.

- **Vol 8, Section 6 - AR-G19** (estate/portfolio-level architecture decisions):
  > The vocabulary scales up one level, to the estate: the same pricing discipline applies to decisions made above any single system.
  >
  > - **AR-G19** Estate- and portfolio-level decisions - build versus buy, capability duplicated across systems, concentration risk in shared platforms or providers - are architecture decisions with the same record-and-review discipline (Section 7): each names its qualities, its price, and its owner (AR-G6), and concentration is recorded and reviewed as the reversibility bet it is (CH-P6) - a platform half the estate depends on is a dependency in CH-G5's sense, whether or not it is packaged as one.

- **Vol 10, Section 2.2 - QA-G44** (coverage bounded as a gap detector):
  > One number in the strategy needs its meaning bounded before review weaponizes it: coverage.
  >
  > - **QA-G44** Coverage is a gap detector, not a quality measure: it names the code no test executed - a map of where the portfolio is silent - and nothing more. High coverage over weakly-asserting tests measures execution, not verification (QA-G39 measures the difference); coverage targets are set by risk (QA-P3), and chasing the number produces tests that execute code without testing anything - the suite grows while its detection power does not.

- **Vol 11, Section 4 - UI-G36** (offline operation and client-storage governance):
  > - **UI-G36** Offline and intermittent operation is a designed degradation path: which surfaces work offline is declared, not discovered; actions taken offline queue with idempotency keys and reconcile on reconnect (SE-G11); and client-side storage (local storage, IndexedDB-class stores) carries a declared owner, scope, retention, and expiry per tier - it never becomes an unauthorized shadow copy of server state (UI-G9's shadow-copy prohibition extended to the storage layer; DA-G21 coherence; CH-G9 bounds whatever personal data persists client-side).

- **Vol 12, Section 7 - DF-G52** (outgoing quality sampling of shipped machine-authored changes):
  > - **DF-G52** The line's shipped output is quality-sampled, not only stage-gated: a periodic, human-reviewed sample of machine-authored changes that passed every gate is audited against its evidence bundles - did the evidence support the merge, and does the change behave in production as its walkthrough claimed - with findings feeding DF-G24's capture and the sample rate set by risk class (QA-P3's allocation applied to the factory's own output). Stage gates verify each change in flight; sampling verifies the gates, and it is the factory's standing answer to the question every lights-out operator owes the estate: how do we know the line ships what it claims?

- **Vol 15, Section 3.1 - AI-G102** (ask-versus-proceed for interactive agents):
  > - **AI-G102** Interactive agents declare ask-versus-proceed per decision class: which classes the agent proceeds on within its delegated bounds - reversible, in scope, evidence-backed (AI-P10, AI-P11, AI-G71) - and which it surfaces to the principal, with questions batched and assumptions stated rather than silently made. An agent that proceeds on everything is CH-A6's unbounded autonomy wearing a friendly face; one that asks about everything converts delegation into dictation; the split is part of the agent's declared contract (CH-P2) and is reviewed like any other contract term.

- Statement texts above are the canonical insert texts (verbatim, in house style). Every cited identifier was verified to exist in its owning volume at proposal time.
- Adherence checklists follow each volume's own convention: where a volume's checklist maps every guardrail of the touched section, the corresponding C-item is added; where the checklist is selective, it is left unchanged. Decision recorded per volume in tasks.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: gains a requirement registering the round-2 gap list ("Round-2 narrative review gaps carry owning statements") alongside the 2026-12 review's register, pinning that each of the nine subjects carries an owning statement at the named section, taken from the next unused number in its domain, with adjacent guidance cited rather than restated and no existing line of any volume modified.

## Impact

- **Files edited (at apply):** `src/vol-02-dependency-supply-chain.md`, `src/vol-03-security-practices.md`, `src/vol-06-eventing-workflow.md`, `src/vol-07-ai-native-engineering.md`, `src/vol-08-software-architecture.md`, `src/vol-10-quality-assurance.md`, `src/vol-11-frontend-web-ui.md`, `src/vol-12-dark-factory.md`, `src/vol-15-agentic-engineering-practice.md` - each an additive statement insertion (+ grounding where drafted).
- **Not edited:** the charter (no new volumes, no new subjects outside existing volume scopes - the volume map and loading map already route all nine subjects); companion volumes 16-19 (byte fidelity); no other statement volume.
- **Compatibility:** additive per charter Section 3.4 - nine new identifiers only, no existing identifier changes meaning, no **BREAKING** changes.
- **Consumers:** agents loading the touched volumes at task intake (charter Section 7.1); reviews citing the new statements; the narrative additions applied alongside this change cite the same subjects and stay consistent with them.
