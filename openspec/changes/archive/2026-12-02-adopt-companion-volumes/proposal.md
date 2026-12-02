# Proposal: adopt-companion-volumes

## Why

The maintainer reclassified the four agile-planning research reports as members of the volume series. On 1 December 2026 the files in `src/` were renamed from their supplied filenames to `vol-13-requirements-to-epics.md`, `vol-14-story-mapping.md`, `vol-15-human-centered-design.md`, and `vol-16-epic-to-solution-architecture.md` (bytes unchanged — verified against the staged originals), and the maintainer confirmed on 2 December 2026 that the reports stay as volumes 13–16. The documents are now inconsistent with that state: the charter's volume map (§2.1) ends at Volume 12, §2.5 defines companions as "non-`vol-` research reports" (a class that no longer exists on disk), the series spec still ranges 0–12, and the advisory-classification requirement still points at non-`vol-` files. This change makes charter, spec, and files coherent with the maintainer's decision.

## What Changes

- **Charter (Vol 0), additive:** Volumes 13–16 enter the volume map (§2.1), each marked companion with a one-line topic summary; §2.5 is rewritten in place to define **companion volumes** — advisory members of the series: no identifiers, no SHALL claims, verbatim preservation, statement-volume guardrails govern on conflict; the agent loading map (§7.1) gains a routing bullet sending requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to the companion volumes as advisory context.
- **Companion citations gain volume numbers** where statement volumes name the reports as files: Vol 11 UI-G31 and Vol 12 DF-P5, DF-G6 (with verified method attribution: story mapping - Vol 14; example mapping and three amigos - Vol 13), and Vol 12 §10.
- **The four companion files are not modified.** Their bytes stay verbatim (cmp-verifiable against the staged originals in `/tmp/opencode/agile-planning-reports/`); the series naming supersedes the originally recorded supplied-filename guarantee by maintainer decision, recorded in design.md.
- All edits follow the charter's additive-evolution rules; no statement is renumbered, deleted, or precedence-altered; no new domain codes are created.

## Capabilities

### Modified

- `best-practices-library`: the series extends from thirteen to seventeen volumes (0–16), with volumes 13–16 as charter-designated companion volumes; the companion classification moves from "non-`vol-` research reports" to companion volumes; the verbatim-preservation requirement's filename guarantee is superseded by the series naming, with byte fidelity as the preservation anchor.

## Impact

- `src/`: charter §2.1/§2.5/§7.1 amendments plus four one-line citation touch-ups in vols 11 and 12. The four companion files: untouched.
- `openspec/specs/best-practices-library/spec.md`: at archive — 3 requirements modified (series range 0–16 with the companion tier; verbatim preservation under series names; advisory classification redefined to companion volumes), 1 requirement added (charter maps and routes the companion volumes).
- No changes to archived change folders; the archived agile-planning change keeps its original delta as immutable history.
- Documentation-only; no code or tooling impact.
- Series version step: MINOR per charter §3.4 — same rationale as `add-dark-factory-volume` Decision 3, confirmed by the maintainer (see design.md, Decision 5).
