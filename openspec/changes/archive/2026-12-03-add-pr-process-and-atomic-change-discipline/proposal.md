# Proposal: Add the agentic PR process, Jev/Kev review triage, and atomic-change discipline

## Why

The library states review *requirements* (SE-G27) and gate *internals* (Vol 10), but never the pull-request process itself: how agent-authored changes are managed, how a change's risk is determined, and what walkthrough each change must carry. There is likewise no statement anywhere for the Jev/Kev class of System One judgment models - the cheap typed-decision gates now commonly used to decide when human review is necessary - even though Vol 7's section title ("Jevons-Type Decision Models") invites the confusion with the Jevons *paradox* economics it currently covers. And the factory's unit of flow (DF-P1, batch size one) has no atomicity discipline behind it: nothing requires one change to be one independently specifiable, verifiable, revertible unit in its own worktree under its own proposal, and nothing tracks the order in which specs are applied.

## What Changes

- Add Vol 9 **§3.3 The Pull-Request Process: Agentic Change Management** (next unused OP numbers, verified):
  - **OP-P9** - a pull request is a decision document, not a diff dump.
  - **OP-G25** - every PR carries a structured change walkthrough: intent and linked proposal, decision trail (for agent authors: goal, approach, alternatives, residual uncertainty per AI-G21), verification evidence, declared risk class, rollback path.
  - **OP-G26** - risk is determined at PR-open from a versioned rubric (surfaces touched, blast radius, reversibility, test weakening, system tier); the class drives review routing; rubric mismatches are logged defects, not reviewer blame.
  - **OP-G27** - agents manage the process (proposal-linked branches, walkthrough drafts, stacked-branch sequencing), the gate decides; no agent merges its own change; approval authority follows the delegated-authority matrix (Vol 12 DF-G10) and SE-G27.
  - **OP-G28** - review attention is triaged by a judgment-model gate (Vol 7 §7.4; Jev/Kev as representative instances): fixed question pack over the evidence packet, deterministic policy routing, fail-closed, logged; it escalates - it never waives SE-G27 or overrides red checks.
  - **OP-A9 The attention flatline**; checklist **OP-C13-OP-C15**.
- Add Vol 7 **§7.4 System One Judgment Models (Jev/Kev)** (next unused AI numbers, verified):
  - Disambiguation note: two senses under one section title - the paradox economics (§7.1-7.3) and the judgment-model class named for it (§7.4).
  - **AI-P19** - code enumerates, the judge answers, policy decides (AI-P1 applied to judgment).
  - **AI-G58** - question packs narrow, typed, versioned, batched; evidence packets assembled by code; a change cannot relax its own gate (pack read from the base revision).
  - **AI-G59** - declared confidence bands; the uncertainty band routes to a human; high-stakes questions act only above a stricter threshold; thresholds tuned on labeled outcomes.
  - **AI-G60** - fail closed and bounded: one attempt, timeout routes to human; the judge never approves/merges/deploys/executes and never overrides red checks; the authoring agent's model does not judge its own proposal.
  - **AI-G61** - judgment models are dependencies: pinned, owned, shadow-mode first, gating authority earned on labeled realistic-case evidence.
  - **AI-A20 The confident shrug**; checklist **AI-C15**.
- Add Vol 12 **§2.4 Change Atomicity: Worktrees, One-Proposal Units, and the Apply Order** (next unused DF numbers, verified):
  - **DF-P12** - one change is one atomic unit of work in one worktree under one proposal.
  - **DF-G39** - hypercritical decomposition: a unit is independently specifiable, verifiable, revertible, and reviewable in one sitting; "and then" means not a unit; fragments that cannot stand alone are rejoined.
  - **DF-G40** - per-unit worktree isolation with declared stack relationships; shared working trees are contamination.
  - **DF-G41** - one unit, one OpenSpec-class proposal (DF-G1), one pull request; umbrella proposals are a defect.
  - **DF-G42** - the apply order is a versioned ledger executed precisely: recorded dependencies and position, no silent reordering, hold on unapplied dependencies, re-triage on order violations.
  - **DF-A10 The kitchen-sink change**, **DF-A11 The order guess**; checklist **DF-C13-DF-C15**.
- Vol 0 additive only: §2.1 volume-map entries for Vols 7, 9, 12 name the new subjects; §7.1 loading map routes PR/review-process, judgment-gate, and change-atomicity work; glossary gains "System One judgment model".
- `AGENTS.md` loading map synced with the charter's §7.1 additions.
- Library spec delta: the dark-factory requirement's subject coverage gains change atomicity and the apply-order ledger, with one new pinning scenario.
- Pointers, not restatements: review *requirements* stay SE-G27's, gate *internals* stay Vol 10's, PR *mechanics* are the new OP statements' delta (charter "exactly one statement owns the guidance" rule). No existing statement is renumbered or reworded.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Dark-factory operations volume is chartered and present* - subject coverage adds "change atomicity with worktree isolation, one-proposal units, and a precisely executed apply-order ledger", the lights-out-subjects scenario enumerates it, and a new scenario pins that the atomicity section states the atomic-unit tests, worktree isolation, one-proposal governance, and the apply-order ledger with pointers to canonical statements.

## Impact

- **Files edited:** `src/vol-9-delivery-operations.md` (new §3.3; additive touches to §3 intro, §7 checklist, §8), `src/vol-7-ai-native-engineering.md` (new §7.4; additive touches to §1 scope, §9 checklist, §10), `src/vol-12-dark-factory.md` (new §2.4; additive touches to §1, §9 checklist, §10), `src/vol-0-charter.md` (§2.1, §7.1, glossary), `AGENTS.md` (loading map), `openspec/specs/best-practices-library/spec.md` (delta applied).
- **Not edited:** companion volumes `src/vol-13`...`vol-16` (byte-fidelity constraint); no other statement volume.
- **Compatibility:** additive per charter §3.4 - new identifiers only (`OP-P9`, `OP-G25`-`OP-G28`, `OP-A9`, `OP-C13`-`OP-C15`; `AI-P19`, `AI-G58`-`AI-G61`, `AI-A20`, `AI-C15`; `DF-P12`, `DF-G39`-`DF-G42`, `DF-A10`-`DF-A11`, `DF-C13`-`DF-C15`), no identifier changes meaning, no **BREAKING** changes.
- **Consumers:** agents loading Vols 7/9/12 at task intake (charter §7.1); PR authors, reviewers, and coordinators; factory controllers sequencing changes; future changes citing the walkthrough, triage-gate, atomicity, and apply-order statements.
