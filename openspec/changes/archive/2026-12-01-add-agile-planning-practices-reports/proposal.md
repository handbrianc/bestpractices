# Proposal: add-agile-planning-practices-reports

## Why

The library's inception-era gap analysis found the twelve-volume series starts at software engineering practice and never covers the agile planning front-end that feeds it: how vague requirements become well-defined epics, how epics are decomposed (story mapping), how human-centered design research grounds that work, and how an epic is grown into an enterprise-ready solution architecture. The user supplied four research reports covering exactly this pipeline. Adding them as companion documents fills the inception-end gap without restructuring the volume series.

## What Changes

- Add four best-practices research reports under `src/`, content verbatim as supplied:
  - `story_mapping_epics_report.md` — story mapping for epics (17 pp)
  - `hcd_best_practices_report.md` — human-centered design (25 pp)
  - `From-Vague-Requirements-to-Well-Defined-Epics.md` — requirements-to-epics pipeline (18 pp)
  - `From-Epic-to-Enterprise-Ready-Solution_Best-Practices-Report.md` — epic-to-solution architecture (44 pp)
- The reports are **companion documents, not volumes**: they keep their supplied filenames (a deliberate exception to the kebab-case convention), carry no `vol-N-` prefix and no `{Domain}-{Class}{Number}` statement identifiers, and are not bound by the charter's statement scheme.
- No existing file is modified; volumes 0–11 remain untouched.

## Capabilities

### Modified

- `best-practices-library`: adds one requirement covering the companion-reports shelf — the four reports are present under `src/` verbatim, and the volume series remains additive and untouched by their arrival.

## Impact

- `src/`: +4 files (~280 KB total); zero modifications to existing documents.
- `openspec/specs/best-practices-library/spec.md`: gains the companion-reports requirement when the change is archived (delta promotion).
- No code, build, or tooling impact — documentation-only change.
