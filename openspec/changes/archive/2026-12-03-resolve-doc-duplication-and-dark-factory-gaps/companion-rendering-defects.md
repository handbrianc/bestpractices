# Companion Volume Rendering Defects — Maintainer Re-Supply Request

Date: 2026-12-03. Found during the library audit that produced change
`resolve-doc-duplication-and-dark-factory-gaps`.

## Why this is a report, not a fix

The library spec (`openspec/specs/best-practices-library/spec.md`,
"Companion planning-practice reports are preserved verbatim") requires the
four companion volumes to stay byte-identical to their supplied originals.
All defects below live in the supplied originals, so repairing them means
**re-supplying corrected originals** — byte fidelity then anchors to the new
supply. No in-place edits were made or should be made by agents.

## Defect list

| Volume | Location | Defect |
|---|---|---|
| `src/vol-14-story-mapping.md` | line 544 | A figure is wrapped inside an HTML comment, so it does not render |
| `src/vol-15-human-centered-design.md` | line 24 | Heading/lead says "Eleven facts" but the list contains 12 bullets |
| `src/vol-16-epic-to-solution-architecture.md` | throughout | 86 leftover page footers from the source PDF rendering |
| `src/vol-16-epic-to-solution-architecture.md` | throughout | 69 raw `<mark>` HTML tags left in prose |

## Requested action (maintainer decision)

1. Re-supply corrected originals for vol-14, vol-15, and vol-16 (vol-13 is
   clean).
2. Replace the files under `src/` in one commit so the byte-fidelity anchor
   moves once.
3. No statement-identifier work is needed: companions carry no
   `{Domain}-{Class}{Number}` identifiers (charter §2.5).
