# Proposal

## Why

A top-down conformance audit of Volume 12 (dark factory) checked three things: internal consistency, every cross-volume citation resolved against its owning volume, and every checkable factual claim verified against current internet sources. The citation web is clean - 151 citation instances across 76 lines, zero broken, and the companion-volume paraphrases (Vol 16's epic-as-big-story/feature-as-tag, Vol 17's work hierarchy, Vol 20's dark-factory applicability) verbatim-accurate - and the web verification confirmed the volume's conceptual claims (the Little's Law WIP-limit derivation method, the queueing-utilization claim, INVEST, Anderson's four classes of service including capped expedite WIP, the Jevons framing of token economics, lights-out/dark-factory terminology). The audit found seven defects in two classes. Accuracy: two citation mismatches (AI-P15/AI-P16 attributed to Vol 7 Section 7.2 though they live in Section 7.1; IR-G26 cited as "rollback rehearsal" though it is game-day failure injection - the corpus's own QA-G15 separates them) and one arithmetic error in the WIP-limit walkthrough ("a target tightened to 1.0 day drops it to 20" - under the walkthrough's own sequential reading, 25 x 1.0 = 25; the 37.5-to-38 round-up is also silent). Completeness: no factory rule reaps worktrees abandoned by timed-out or failed runs - a documented real-world failure mode (stale checkouts blocking later runs) squarely inside the worktree discipline this volume owns; three section-opening tours omit statements their sections carry (Section 3 omits DF-G51, Section 6 omits DF-G49, Section 7 omits DF-G52 - the same cold-reader enumeration defect class the role-foundations audit corrected in Vol 22); and no agent self-audit item covers DF-G8, the one guardrail that binds an agent filing work rather than processing it. One registered observation needs no edit: the "order of magnitude below a generative pass" figure is defensible against current pricing (4x-25x across pairings), is owned by Vol 7, and is generation-sensitive - relevant only if Vol 7 is ever revised. Each defect fails the volume's own declared standard - citations resolve with the claimed meaning, "the derivation is the check", the tours name the section's statements - and this is the volume the factory executes at machine speed.

## What Changes

- **Vol 12 - fix the WIP-limit walkthrough's arithmetic** (Section 2.3, DF-G33's worked example): "a target tightened to 1.0 day drops it to 20" becomes "drops it to 25" (25 x 1.0 = 25 under the walkthrough's sequential reading), and the round-up is stated explicitly ("25 x 1.5 = 37.5, rounded up" for the 38) so every step of the derivation is checkable.
- **Vol 12 - repair two citations**: Section 2.5's Jevons-economics attribution reads "Vol 7, Sections 7.1-7.2: AI-P15, AI-P16, AI-P18, AI-G49-G53" (AI-P15/P16 are Section 7.1 statements; AI-P18 and AI-G49-G53 are Section 7.2); Section 5's kill-switch drill discipline reads "with the same discipline as failure-injection game days (IR-G26) and rollback rehearsal (OP-G8)" (IR-G26 is rehearsed failure injection, not rollback rehearsal - the pairing the corpus itself uses in QA-G15).
- **Vol 12 - add worktree reaping to DF-G40**: reclaiming a unit's worktree when its run ends (completed, failed, or timed out) is policy, with uncommitted state recorded or discarded by declared rule; stranded changes are shadow work (DF-A7) and unreaped checkouts are unbounded inventory (CH-G7). Purely additive.
- **Vol 12 - complete three section-opening tours**: Section 3's tour names DF-G51 (burst policy), Section 6's names DF-G49 (the rulebook as production data), Section 7's names DF-G52 (quality sampling) - enumeration alignment only; no statement text changes.
- **Vol 12 - add DF-C18** (next unused DF-C number): any request the agent filed into intake - an improvement note or operations finding - carries labeled provenance and claims no intake privilege (DF-G8, CH-G4).

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `best-practices-library`: adds a registered-corrections requirement for the 2026-12-05 dark-factory conformance audit (correction register + application scenarios), following the precedent of the fact-check-audit and role-foundations-audit requirements. No existing requirement is weakened; the corrections bring Vol 12 into compliance with requirements already on the books (cross-references resolve with the claimed meaning; the DF scheme stays contiguous).

## Impact

- Files: `src/vol-12-dark-factory.md` (walkthrough arithmetic fix, two citation repairs, DF-G40 reaping rule, three tour completions, DF-C18).
- Identifier scheme: one new `DF-C18` statement takes the next unused number in the DF checklist class (verified: DF-C1-C17 present, no DF-C18); no existing identifier changes meaning, is deprecated, or is renumbered (charter Section 3.4 additive evolution, MINOR).
- Downstream: no external citation breaks. Vol 15's `AI-G69` cites `DF-G40` for worktree isolation, which the reaping rule extends without altering; Vol 22's role table cites `DF-G52`/`DF-G49` by meaning (quality sampling, corpus DR), untouched. No volume cites `DF-C18` (new) or the walkthrough paragraph.
- Worktree: `correct-dark-factory-audit-findings` (checked out at `/home/bchand/bestpractices-df-audit`); nothing edited on main.
- Verification: `openspec validate --all` after touching `openspec/`; DF identifier-contiguity re-scan (P1-P13, G1-G52, A1-A12, C1-C18, no gaps or duplicates); citation re-scan of the two repaired lines against Vol 7 and Vol 4/Vol 9.
