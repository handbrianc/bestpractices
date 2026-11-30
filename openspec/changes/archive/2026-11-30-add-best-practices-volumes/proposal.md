# Proposal

## Why

The repository's purpose is a compilation of IT best practices, and `src/` is still empty. The initial body of content - a twelve-volume engineering-principles series - is ready and needs to be checked in so the library exists, its conventions are stable, and future additions (and agent workflows) build on a governed foundation rather than ad-hoc files.

## What Changes

- Add the twelve-volume series to `src/` as markdown files named `vol-N-<topic>.md`:
  - `vol-0-charter.md` - charter and cross-cutting principles (governing document)
  - `vol-1-software-engineering-foundations.md`
  - `vol-2-dependency-supply-chain.md`
  - `vol-3-security-practices.md`
  - `vol-4-infrastructure-runtime.md`
  - `vol-5-data-systems.md`
  - `vol-6-eventing-workflow.md`
  - `vol-7-ai-native-engineering.md`
  - `vol-8-software-architecture.md`
  - `vol-9-delivery-operations.md`
  - `vol-10-quality-assurance.md`
  - `vol-11-frontend-web-ui.md`
- Establish the series conventions with the library: statement classes (Principle/Guardrail/Guideline/Anti-pattern/Checklist), the `{Domain}-{Class}{Number}` identifier scheme, the precedence ladder, risk-based tailoring, and the agent adherence protocol defined in `vol-0-charter.md`.
- Remove the `src/.gitkeep` placeholder (no longer needed once real content lands).

## Capabilities

### New Capabilities

- `best-practices-library`: The repository's core content capability - the volume series that `src/` contains, its file/naming conventions, its internal governance (identifiers, statement classes, precedence), and how documents are added or evolved.

### Modified Capabilities

- None. This is the first change; `openspec/specs/` is empty.

## Impact

- `src/` gains twelve documents (~1,900 lines of markdown); `src/.gitkeep` is removed.
- `AGENTS.md` guidance is refreshed to point at the volume series and its conventions.
- No code, dependencies, or build tooling are affected; the repository is documentation-first.
