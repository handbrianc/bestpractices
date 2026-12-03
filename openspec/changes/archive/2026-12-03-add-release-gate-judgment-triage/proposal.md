# Proposal: Add judgment-model (Jev/Kev) determination of release gates

## Why

The library defines the Jev/Kev class of System One judgment models (Vol 7 §7.4) and applies it to review triage (OP-G28) and factory step triage (DF-G46) - but never to the release gate. QA-G16 item 5 defines what the Tier 0-1 release gate checks (release checklist evidence, rollback rehearsal currency, error-budget status, UAT sign-off) without stating who or what evaluates those checks; Vol 9 Section 3 owns the release stage (DF-G1) without a release-gate evaluation statement; and DF-G46's list of qualified judgment-gate steps omits release-gate determination. In a dark factory the release stage runs unattended, so the mechanism that decides which releases clear without waking a human is exactly the Jev/Kev role - typed questions over curated evidence, deterministic policy routing - and it is currently unstated.

The answer the library ratifies: yes, a Jev/Kev gate can *determine* release-gate outcomes - it evaluates the release evidence packet against a versioned question pack and deterministic policy routes the result - but it can never be the deploying authority: AI-G60 (the judge never approves, merges, deploys, or executes) and the delegated-authority matrix (Vol 12, DF-G10) are unchanged.

## What Changes

- Add Vol 9 §3.2 **OP-G29** (next unused OP number, verified by sweep): the release gate's outcome is determined by a judgment-model gate where provisioned - a fixed, versioned question pack over the release evidence packet (QA-G20's bundle; the QA-G16 item-5 checks in typed form), deterministic policy routing (clear Tier 2-3 releases proceed to promotion on the GitOps path where the delegated-authority matrix allows; any uncertain-band answer, red signal, or Tier 0-1 release escalates decision-ready to human approval), fail-closed routing, pack read from the base revision, verdict and usage logged beside the approval. The gate never deploys, never overrides a red check, never waives a release-gate check or a human sign-off; promotion authority stays with the delegated-authority matrix.
- Extend Vol 12 **DF-G46** additively: release-gate determination (Vol 9, Section 3.2) joins the qualified typed-decision list, with the lights-out delta stated - the release stage's judgment gate determines which releases clear unattended and which wake a human; its verdict enters DF-G9's approval queue, its escalation packet arrives decision-ready (DF-G12), and a Tier 0-1 release holds for human approval however confident the gate's answers.
- Add **DF-C17** to Vol 12 §9 and **OP-C16** to Vol 9 §7 agent adherence checklists.
- Vol 10 **QA-G16** item 5 gains an additive pointer to OP-G29 (the gate's evaluation, where provisioned).
- Vol 7 §7.4 intro's application pointers and §10 cross-references extended additively (release-gate determination - Vol 9, Section 3.2); no Vol 7 statement reworded.
- Vol 9 §1 load-for list and §8 extensibility line extended additively; Vol 0 charter §2.1 Volume 9 entry and §7.1 loading route gain "release-gate" keywords (map-only, same precedent as the stage-model-economics change).
- Library spec delta: the dark-factory requirement's judgment-gate language names release-gate determination and pins the lights-out release-gate relationship (applied at archive).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Dark-factory operations volume is chartered and present* - the volume's subject coverage extends judgment-gate triage to include release-gate determination; the lights-out-subjects scenario and the model-economics scenario pin that the factory states the release-gate relationship (verdicts routed through the lights-out approval protocol) while Vol 9 OP-G29 stays canonical for the gate itself.

## Impact

- **Files edited:** `src/vol-9-delivery-operations.md` (new OP-G29 in §3.2; OP-C16; additive §1, §8 touches), `src/vol-12-dark-factory.md` (DF-G46 extension, DF-C17, §10 cross-reference), `src/vol-10-quality-assurance.md` (QA-G16 item 5 pointer), `src/vol-7-ai-native-engineering.md` (§7.4 intro pointer, §10 cross-reference), `src/vol-0-charter.md` (§2.1 Volume 9 entry, §7.1 loading route), `openspec/changes/add-release-gate-judgment-triage/`.
- **Not edited:** companion volumes `src/vol-13`...`vol-16` (byte-fidelity constraint); no other statement volume; no `AGENTS.md` change (its loading map already routes GitOps/pipeline work to Vol 9).
- **Compatibility:** additive per charter §3.4 - new identifiers only (OP-G29, OP-C16, DF-C17), no identifier's meaning changed, no **BREAKING** changes.
- **Consumers:** agents loading Vol 9/Vol 12 at task intake (charter §7.1); factory controllers executing the release stage (DF-G1); release approvers and the delegated-authority matrix owners (DF-G10); future factory changes citing release-gate statements.
