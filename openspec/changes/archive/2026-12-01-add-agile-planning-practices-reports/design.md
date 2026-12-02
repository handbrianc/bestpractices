# Design

## Context

The four reports already exist under `src/`, copied byte-for-byte from the maintainer's supplied attachments; this change formalizes their presence in the library's specification. See proposal.md — Why — for motivation. The capability `best-practices-library` currently specifies only the twelve-volume series and its charter governance.

## Goals / Non-Goals

**Goals:**

- Verbatim preservation of the four reports: content byte-identical to the supplied attachments, filenames exactly as supplied.
- Clear separation between companion documents and the chartered volume series, so the charter's statement scheme and additive-evolution rules keep applying only to volumes.

**Non-Goals:**

- No restructuring of report content into volume format, no renumbering, no `{Domain}-{Class}{Number}` identifiers.
- No editing of volumes 0–11 (no back-links injected into the series).
- No normalization of the reports' markdown quirks.

## Decisions

1. **Keep the supplied filenames — deliberate exception to kebab-case.** The maintainer explicitly requested the files "as is"; the two mixed-case filenames are the reports' own titles. Alternative (rename to kebab-case) rejected: it would violate the verbatim constraint and desynchronize the files from their source references.

2. **Single ADDED requirement in the existing `best-practices-library` capability, not a new capability.** The reports extend the library's content shelf, which that spec already governs. Alternative (new `agile-planning-practices` capability) rejected: it would overstate scope for four static documents and fragment the library's spec.

3. **Verbatim fidelity over style conformance.** The reports keep their quirks — `<mark>` tags, `<br>` in table cells, "Page N of M" footers, letter-spaced title lines, duplicated table separators. GFM validity is verified (files render, tables parse), but quirks are preserved, not "fixed". Alternative (cleaning up to house style) rejected: "as is" is an explicit requirement and cleanup would falsify the source.

4. **No front-matter or header injection.** No library header, volume reference, or charter preamble is prepended; each file starts exactly as supplied.

## Risks / Trade-offs

- [Reports contain HTML fragments (`<mark>`, `<br>`) that render differently across markdown processors] → Accepted: the reports target GitHub-flavored markdown, the repo's documented rendering target; the fragments are intentional preservations, not defects.
- [Filename-convention exception could be read as precedent] → Scoped: the delta spec names the four files exactly; future library documents still follow the kebab-case convention in AGENTS.md.
