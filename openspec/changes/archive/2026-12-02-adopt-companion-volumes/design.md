# Design

## Context

On 1 December 2026 the four agile-planning companion reports in `src/` were renamed from their supplied filenames to series names `vol-13-requirements-to-epics.md` … `vol-16-epic-to-solution-architecture.md` (bytes unchanged — cmp-verified against `/tmp/opencode/agile-planning-reports/`), and the main spec's verbatim-preservation requirement was edited to the new filenames. The maintainer confirmed on 2 December 2026 (structured choice) that the reports stay as volumes 13–16 rather than being restored to companion-document filenames. The charter (§2.1 map ends at 12; §2.5 defines companions as "non-`vol-` research reports"), the series spec (range 0–12, scope-heading rule), and the advisory-classification requirement (points at non-`vol-` files) are now inconsistent with the on-disk state and with each other. This change reconciles them. The archived change `2026-12-01-add-agile-planning-practices-reports` keeps its original delta (supplied filenames) as immutable history; the main-spec requirement it promoted is MODIFIED here — the proper promotion path.

## Goals / Non-Goals

**Goals:**

- One coherent state: charter map, companion classification, loading map, series spec, and on-disk files all agree; the four report files stay byte-verbatim.
- Zero renumbering; every existing identifier citation keeps resolving.

**Non-Goals:**

- No retrofitting of identifiers or restructuring of the reports into statement volumes — the maintainer chose adoption as advisory companion volumes, verbatim.
- No changes to archived change folders.
- No changes to Vol 12's factory content beyond citation number touch-ups.

## Decisions

1. **Companion-volume tier, not identifier retrofit.** Volumes 13–16 join the series as advisory members with no domain codes and no statements; the alternative (inventing domain codes and numbering their content) would rewrite verbatim reports and fabricate normative statements out of research prose. Charter §2.5 gains the class definition; §2.3 is untouched — no new codes are needed.

2. **Amend §2.5 in place rather than adding a §2.6.** Every existing citation ("advisory per Vol 0, Section 2.5" in Vol 12 DF-G6 and §10) keeps resolving without touching those statements beyond the optional volume-number touch-ups in this change.

3. **Supersede the supplied-filename guarantee by recorded maintainer decision.** The rename is treated as maintainer direction (files renamed 1 December 2026; confirmed 2 December 2026 via structured choice); bytes remain the fidelity anchor, cmp-verifiable against the staged originals. The archived change's delta is not rewritten — the main-spec requirement it promoted is modified through this change's delta instead.

4. **Citation touch-ups limited to references that name the reports as files.** Verified scope: Vol 11 UI-G31 ("companion HCD report" → companion HCD volume, Vol 15) and Vol 12 DF-P5, DF-G6, §10. Verified attribution for DF-G6: example mapping and three amigos appear in Vol 13 (requirements-to-epics); story mapping in Vol 14. Other "companion" hits in vols 1, 5, 7, 10 are statement cross-refs ("SE-G31 companion"), and the reports' own internal cross-references to each other stay verbatim — all out of scope.

5. **Series version step: MINOR.** Additive map entries, an in-place classification rewording, and one routing bullet; no precedence, statement-class, or adherence-protocol mechanics change. Same rationale as `add-dark-factory-volume` Decision 3, which the maintainer confirmed as MINOR on 1 December 2026.

## Risks / Trade-offs

- [The rename originated outside this session; its provenance is partly unrecorded] → The maintainer's structured confirmation (2 December 2026) is the recorded decision; byte comparison against the staged originals anchors content fidelity.
- [Companion volumes without identifiers could confuse agents expecting the identifier scheme everywhere] → Charter §2.5 and the loading map state explicitly that companions carry no identifiers and are never compliance targets; the spec's distinguishability scenario encodes it.
- [The GFM scenario carve-out weakens the uniform scope-heading rule] → The carve-out is explicit and narrow: only volumes 13-16 keep original headings, and only because their bytes are verbatim-preserved.

## Open Questions

- None blocking.
