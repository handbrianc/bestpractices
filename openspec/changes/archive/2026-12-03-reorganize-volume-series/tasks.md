# Tasks

## 1. File reorganization

- [x] 1.1 Rename all twenty volume files to zero-padded two-digit numbers (`vol-00-...` through `vol-19-...`), applying the renumber map: deep-dives 17-19 → 13-15 (prompt 13, context 14, agentic 15), companions 13-16 → 16-19; `git mv` with two-phase temp names for the 13-19 permutation cycle.

## 2. Cross-reference updates

- [x] 2.1 Apply the volume-number permutation (Vol 13→16, 14→17, 15→18, 16→19, 17→15, 18→14, 19→13) and range rewrites (`13-16`→`16-19`, `0-12 and 17-19`→`0-15`, `Volumes 13 and 14`→`Volumes 16 and 17`, bare `0-12`→`0-15` where it means all statement volumes) across the volumes, `AGENTS.md`, and `README.md`, using placeholder tokens to avoid permutation collisions.
- [x] 2.2 Manually reorder practice-volume listing sequences to ascending (13, 14, 15) in Vol 7 §1 and §10, Vol 12 §1 and §10, and charter §7.1, where the permutation alone would leave them descending.

## 3. Charter (Vol 0)

- [x] 3.1 §2.1: rewrite the volume map in the new order with group annotations and the 2026-12 reorganization decision note (old→new map recorded); §2.5: companion volumes 16-19 and statement-volume guardrails 0-15; §7.1: loading map routes to Vols 13-15 and Vols 16-19; §8: glossary volume references updated.

## 4. Library wiring

- [x] 4.1 `AGENTS.md`: series description (zero-padded names, grouped order), loading-map numbers, and the volume-naming convention updated to record the reorganization with forward stability.
- [x] 4.2 `README.md`: add the volume-series reading index grouped by class.

## 5. Spec delta

- [x] 5.1 Write `specs/best-practices-library/spec.md` delta: MODIFIED *Volume series present under src*; *Volumes are self-contained and cross-referenced*; *Companion planning-practice reports are preserved verbatim*; *Companion documents are advisory*; *Charter maps and routes the companion volumes*; *AI practice deep-dive volumes are chartered and present*.

## 6. Verification

- [x] 6.1 `openspec validate --all` passes.
- [x] 6.2 Reference sweep: every Vol/volume 13-19 reference maps to the intended volume per the renumber map; no stale references remain.
- [x] 6.3 Companion byte-fidelity: git shows pure renames (no content diff) for the four companion files.
- [x] 6.4 `src/` listing sorts in true volume order 00-19.
- [x] 6.5 Archive the change (`openspec archive`) and run `openspec validate --archived`; confirm the main spec updated and companions untouched.
