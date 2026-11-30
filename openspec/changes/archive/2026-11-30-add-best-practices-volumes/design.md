# Design

## Context

The repository is documentation-first: no code, no build step, no runtime behavior. `src/` was created as the home for the content and is currently empty. The content is complete and final in form - twelve markdown volumes authored outside this repository - so this change is a check-in with conventions captured, not a drafting effort. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**

- Check in the twelve volumes under `src/` with filenames that sort in reading order and match the established naming convention.
- Capture the series' governance (charter conventions) in the capability spec so future changes - new volumes, new statements, structural edits - are validated against it.

**Non-Goals:**

- Editing, reorganizing, or rewriting the volume contents; they are checked in as delivered.
- Building any rendering/publishing pipeline, navigation index, or site generator.
- Creating specs for the *content* of each volume (statement-level governance); the spec covers the library's structure and conventions.

## Decisions

- **Flat `src/` layout with zero-padded volume-number filenames (`vol-0` … `vol-11`).** Rationale: the author-provided filenames are kept verbatim (they already follow `vol-N-<topic>.md`), lexical sort matches logical order, and no directory hierarchy is needed for twelve files. Alternative considered: per-volume subdirectories - rejected as premature; revisit if the series grows companions (addenda, extensions) per volume.
- **One capability (`best-practices-library`) covering the whole series.** Rationale: the volumes are one governed system - the charter binds them together, so structural requirements (naming, precedence, additive evolution) are library-level, not per-volume. Alternative considered: one capability per volume - rejected; it would multiply spec maintenance for no behavioral distinction and would fracture the charter's cross-cutting rules.
- **Conventions live in the documents; the spec references them rather than restating them.** Rationale: the charter is the source of truth (its own rules say identifiers and classes are governed there); the spec asserts the observable contract (files exist, cross-references resolve, evolution is additive).

## Risks / Trade-offs

- [Volume content may need correction later] → The series' own evolution process (charter section 3.4) and this capability's additive-evolution requirement govern corrections; markdown needs no migration.
- [Filename convention assumed from delivered files] → The convention matches the project's AGENTS.md guidance (kebab-case, one topic per file) and is now pinned by the spec; renaming later would be a spec change.

## Migration Plan

None required. The change is additive file creation; rollback is `git revert` of the check-in commit.
