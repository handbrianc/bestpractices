# Spec Delta

## ADDED Requirements

### Requirement: Companion planning-practice reports are preserved verbatim

The library SHALL include the four agile-planning best-practices research reports supplied by the maintainer as companion documents in `src/` — `story_mapping_epics_report.md`, `hcd_best_practices_report.md`, `From-Vague-Requirements-to-Well-Defined-Epics.md`, and `From-Epic-to-Enterprise-Ready-Solution_Best-Practices-Report.md` — under their supplied filenames with their content preserved exactly as supplied.

#### Scenario: A companion report is located and read

- **WHEN** a reader opens any of the four companion reports by its supplied filename under `src/`
- **THEN** the file exists and contains the full original report content, including its original headings, tables, page footers, and inline formatting

#### Scenario: Companion reports sit beside, not inside, the volume series

- **WHEN** `src/` is enumerated
- **THEN** the twelve `vol-N-*.md` files of the volume series remain present and unmodified by this addition, and each companion report is distinguishable from a volume by its non-`vol-` filename and its absence of `vol-N-` numbering and `{Domain}-{Class}{Number}` statement identifiers
