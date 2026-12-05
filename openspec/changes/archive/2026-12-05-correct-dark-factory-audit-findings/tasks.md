# Tasks

## 1. Vol 12 accuracy corrections

- [x] 1.1 In `src/vol-12-dark-factory.md` Section 2.3's worked example (DF-G33 derivation), change "a target tightened to 1.0 day drops it to 20" to "drops it to 25" (25 x 1.0 = 25 under the walkthrough's sequential reading) and make the round-up explicit: "moves the limit to 38 on review (25 x 1.5 = 37.5, rounded up)"; verify the walkthrough reads as one arithmetic thread: 20 x 1.5 = 30, then 25 x 1.5 = 37.5 rounded up to 38, then 25 x 1.0 = 25
- [x] 1.2 In Section 2.5's opening paragraph, change "(Vol 7, Section 7.2: AI-P15, AI-P16, AI-P18, AI-G49-G53)" to "(Vol 7, Sections 7.1-7.2: AI-P15, AI-P16, AI-P18, AI-G49-G53)"; verify AI-P15 (vol-07 line 220) and AI-P16 (line 221) sit under "## 7.1 Principles" (line 218) while AI-P18 (line 242) and AI-G49-G53 (lines 243-247) sit under "## 7.2 Decision Models" (line 225)
- [x] 1.3 In DF-G16 (Section 5), change "with the same discipline as rollback rehearsal (OP-G8, IR-G26)" to "with the same discipline as failure-injection game days (IR-G26) and rollback rehearsal (OP-G8)"; verify IR-G26 (vol-04 line 178: game days, rehearsed failure injection) and OP-G8 (vol-09 line 63: rollback rehearsed) each now label their own discipline, matching the corpus's own pairing in QA-G15 (vol-10 line 175)

## 2. Vol 12 completeness corrections

- [x] 2.1 Extend DF-G40 (Section 2.4) with the reaping rule: "Worktrees are reaped, not accumulated: reclaiming a unit's worktree when its run ends - completed, failed, or timed out - is policy, with any uncommitted state recorded or discarded by declared rule; changes stranded in a stale worktree are shadow work (DF-A7), and unreaped checkouts are unbounded inventory (CH-G7)." Verify it is purely additive (no existing DF-G40 clause altered) and that DF-A7's and CH-G7's usages match their owning statements (CH-G7 applied to inventory has precedent at DF-G2)
- [x] 2.2 Complete Section 3's opening tour: after "DF-G5 triages every arrival automatically", insert "DF-G51 bounds the intake queue under burst load;" - verify the tour now names every statement Section 3 carries (DF-P5, DF-G5, DF-G51, DF-G6, DF-G7, DF-G8, DF-G31, DF-A2) in document order
- [x] 2.3 Complete Section 6's opening tour: change "provider-outage posture applied unchanged (DF-G22), and rehearsed DR (DF-G23)." to "provider-outage posture applied unchanged (DF-G22), rehearsed DR (DF-G23), and the factory's own rulebook carried as production data (DF-G49)." - verify the tour now names every statement Section 6 carries (DF-P8, DF-G20-G23, DF-G49)
- [x] 2.4 Complete Section 7's opening tour: after the DF-G26 clause, insert "DF-G52 audits a risk-sampled slice of shipped output against its evidence bundles." before "DF-A5 names the failure" - verify the tour now names every statement Section 7 carries (DF-P9, DF-G24-G26, DF-G52, DF-A5)
- [x] 2.5 Add `DF-C18` after DF-C17 (Section 9): "- [x] DF-C18 Any request I filed into intake - an improvement note or operations finding - carries labeled provenance and claims no intake privilege (DF-G8, CH-G4)." - verify it is the next unused DF-C number and its wording matches DF-G8's duty (provenance labeled, no intake privilege)

## 3. Integration verification

- [x] 3.1 Re-scan the DF identifier scheme: DF-P1-P13, DF-G1-G52, DF-A1-A12, DF-C1-C18 all present, contiguous, no duplicates, no dangling internal references
- [x] 3.2 Confirm no external citation breaks: vol-15 `AI-G69`'s `DF-G40` citation still holds (isolation, unchanged), vol-22's `DF-G52`/`DF-G49` citations still match the statements' meaning; re-verify the two repaired citations resolve (AI-P15/P16 under Vol 7 Section 7.1; IR-G26 = rehearsed failure injection, OP-G8 = rollback rehearsal)
- [x] 3.3 Run `openspec validate --all` and confirm it passes; confirm the walkthrough paragraph, DF-G40, the three tours, and Section 9 render correctly (heading and bullet structure intact)
