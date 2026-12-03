# Proposal: Resolve documentation duplication, identifier collisions, and dark-factory gaps

## Why

A full-library audit (Dec 2026) found that the series violates its own charter contract in specific, fixable ways: four identifier collisions give `SE-A1`, `SE-A2`, `DS-A1`, `DS-A2` multiple meanings (breaking the charter's "identifiers are unambiguous" rule), six cross-references cite statements that do not say what the citing volume claims, three volumes state divergent SLA guidance, and Vol 12's dark-factory automation is blocked by near-verbatim shadow duplicates of Vol 0/7 statements, a composition map that omits Vol 1 and Vol 2, and an unresolved work-item-hierarchy conflict between companion Volumes 13/14 that `DF-G5` intake triage needs resolved. Machine-consumable citations are the foundation of the dark-factory vision, so these defects block Vol 12 adoption, not just reader trust.

## What Changes

**P1 — identifier integrity (charter §3.4 additive renumbering; first definition stays canonical):**

- Renumber duplicate anti-patterns in `vol-1`: the second `SE-A1` (line 36, Catch-and-log-and-continue) and third/fourth (`SE-A1` lines 89, 116) and duplicate `SE-A2` (lines 90, 117) take the next free `SE-A` numbers (SE-A10–A14); original `SE-A1` "Clever one-liners" / `SE-A2` "God objects" (lines 19–20) keep their IDs; superseded IDs get deprecation pointers.
- Renumber duplicate anti-patterns in `vol-2`: second `DS-A1`/`DS-A2` (lines 99–100, Shelf-ware/Stale SBOM) become `DS-A7`/`DS-A8`; originals (lines 38–39) keep their IDs.
- Update the one inbound citation affected by renumbering: `vol-7:141` (AI-G42) cites "SE-A2 chatty-interface", which moves to the new ID.

**P1 — cross-reference correctness (six mis-citations):**

- Fix citations that point at the wrong statement: `vol-4:123` and `vol-5:21` (DA-G5) cite SC-G24/IR-G26 for restore/backup semantics that live in unnumbered prose — promote that prose to `SC-G42` (vol-3:90 backup bullet) and `IR-G38` (vol-4:123 restore bullet) and cite the new IDs; `vol-4:155` (IR-C7) cites IR-G18 wrongly; `vol-2:130` (DS-G27) cites CH-G7 "in spirit" — restate or cite correctly; `vol-12:53` (DF-G17) attributes containment-first to SC-G28; `vol-1:228` (SE-G40) self-cites its own volume.

**P1 — SLA drift consolidation:**

- Make `vol-3` (SC-G27) the canonical SLA target table; `vol-2:120` (DS-G25) and `vol-10:60` (QA-G8) slim to pointers with any volume-specific deltas stated explicitly.

**P2 — Vol 12 dark-factory readiness:**

- De-duplicate near-verbatim shadow twins: `DF-G19` (≈AI-G31), `DF-G22` (≈AI-G57), `DF-G25` (≈vol-0 challenge-path statement) become pointers that name only the factory-specific delta (fleet scale, stage-level testing, factory-speed cadence).
- Ratify a canonical work-item taxonomy in Vol 12 §3 that `DF-G5` intake triage resolves against, settling the epic-hierarchy conflict between `vol-13:211-217` and `vol-14:96-110` (statement volume decides; companion texts untouched per charter §2.5).
- Extend Vol 12 §10 composition map to cover every statement volume 0–11 (Vol 1 and Vol 2 are currently absent).

**P2 — agent-facing docs:**

- Update `AGENTS.md`: "twelve-volume" → seventeen-volume series, add the `DF` domain code to the volume mapping, extend the §7.1-style loading map with Vol 12 and the companion routing.
- Fix the library spec's own Purpose line ("twelve-volume" vs "seventeen-volume" inconsistency, spec line 4) and add a current-version marker to charter §3.4.

**P3 — optional hygiene:**

- Mark the top shadow-duplication clusters with canonical pointers instead of restatements: untrusted-input chain (CH-G4/SE-G6/SC-G5/SC-G29), strangler fig (CH-A2/vol-1:193/AR-G15), alert-on-symptoms (vol-4:116/142), test pyramid (vol-1:95/QA-G2), pipeline-as-code (DS-G23/IR-G22/OP-G6), IR-G28 vs vol-4 §9, agent-bounds OP-G23.
- Fix typo `vol-6:71` ("effectively-exonce").
- Companion volumes 13–16: rendering corruption (vol-14:544 figure inside an HTML comment, vol-15:24 "Eleven facts" with 12 bullets, vol-16 page footers ×86 and `<mark>` ×69) is reported to the maintainer for re-supply — **no in-place edits** (byte-fidelity spec constraint); a companion-overlap routing note is added to the statement volumes instead.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`:
  - *Volumes are self-contained and cross-referenced* — add the canonical-routing requirement: near-verbatim duplication across volumes resolves to one canonical statement with pointers, and every cross-reference must mean what the citing volume claims (the six mis-citations become spec-backed violations rather than style issues).
  - *Dark-factory operations volume is chartered and present* — add: intake triage (`DF-G5`) resolves against the canonical work-item taxonomy declared in Vol 12 §3, and the §10 composition map covers all statement volumes 0–11.

## Impact

- **Files edited:** `src/vol-0-charter.md` (§3.4 version marker), `src/vol-1`…`vol-5`, `vol-6` (typo), `vol-7`, `vol-10`, `vol-12`, `openspec/specs/best-practices-library/spec.md` (Purpose line + delta application), `AGENTS.md`.
- **Not edited:** companion volumes `src/vol-13`…`vol-16` (byte-fidelity constraint; re-supply is a maintainer decision outside this change).
- **Compatibility:** additive per charter §3.4 — no existing identifier changes meaning; superseded IDs stay resolvable with deprecation pointers; no **BREAKING** changes.
- **Consumers:** `AGENTS.md` agent protocol, Vol 12 intake automation, and any external citation of `SE-A1/A2`, `DS-A1/A2` (inbound citation found only at `vol-7:141`).
