# Tasks

## 1. Check in the volume series

- [x] 1.1 Write the twelve volume documents into `src/` as `vol-N-<topic>.md` and verify all twelve exist (`ls src/vol-*.md | wc -l` returns 12)
- [x] 1.2 Verify each file is valid markdown opening with its top-level scope heading (`head -1 src/vol-*.md` shows twelve `# 1.` scope headings)
- [x] 1.3 Remove the `src/.gitkeep` placeholder once real content is present

## 2. Verify the library contract

- [x] 2.1 Verify cross-volume references resolve: spot-check cited identifiers exist in their owning volumes (e.g. `SC-G4` in vol-3, `DS-G3` in vol-2, `IR-G27` in vol-4)
- [x] 2.2 Confirm the charter's conventions govern the series: statement classes and domain codes declared in vol-0; agent adherence checklists present in volumes 1-11

## 3. Capture the work in OpenSpec and project guidance

- [x] 3.1 Record the proposal, capability spec delta, and design in `openspec/changes/add-best-practices-volumes/`
- [x] 3.2 Run `openspec validate --all` and confirm zero errors
- [x] 3.3 Archive the change so the delta merges into `openspec/specs/best-practices-library/`
- [x] 3.4 Refresh `AGENTS.md` to describe `src/` as the volume series, its naming convention, and how agents load volumes per task type
