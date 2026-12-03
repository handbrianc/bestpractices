# Proposal: expand-narrative-and-close-topic-gaps

## Why

A maintainer review of the twenty-volume series found the fifteen normative statement volumes (0-15) too terse: most sections open cold straight into dense one-paragraph statements, leaving the connective reasoning, failure trajectories, and trade-off framing present only in fragments - a rule register rather than a full treatment of each subject. The same review surfaced two pre-existing cross-reference defects (cited-but-undefined `AR-G6` in Vol 8; Vol 5's citations to a nonexistent "Section 5.2") and roughly thirty topic gaps where a subject has no owning statement at all.

## What Changes

- **Narrative clarification pass (already applied in the working tree, tracked here):** volumes 1-15 gain section-level narrative - framing paragraphs under headings, connective reasoning between statement groups, and grounding passages (scenarios, consequences-in-operation, trade-off tables, representative-technology notes) - added purely additively: every existing line byte-identical, no statement reworded or moved, no new identifiers, no restatement of guidance owned by another volume. Volumes 0 and 16-19 are deliberately untouched (binding constitution; verbatim-preserved companions).
- **Cross-reference defect fixes:** `AR-G6` is defined (the trade-off-recording guardrail its three citations describe), and Vol 5 §5 gains subsection structure so `DA-G2`/`DA-G11`'s "(Section 5.2)" citations resolve.
- **Gap-closing statements:** ~31 new numbered statements across volumes 1-6 and 8-12 and 14-15, each taking the next unused number in its domain, closing the flagged topic gaps (async cancellation, build/runtime dependency separation, incident communications, platform DR drill, cache-as-truth anti-pattern, request-reply over messaging, model-component fallback, error-budget-driven reliability backlog, suite decommissioning, client-side error observability, blocked-forever work aging, sub-delegation failure semantics, and the rest of the register in design.md).
- No volume is restructured across files; no statement is renumbered, deprecated, or deleted; the charter's conventions are unchanged.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `best-practices-library`: adds a requirement that statement volumes carry section narrative (framing, connective, grounding) additively; extends the cross-referenced requirement so internal section references resolve; adds a requirement that the flagged topic gaps carry owning statements at the next unused domain numbers.

## Impact

- `src/vol-01` through `src/vol-15`: additions only - narrative prose (already in tree, ~28k words) plus the new statements (~31) and Vol 5 §5 subsection headings; zero deletions, zero statement rewording.
- `openspec/specs/best-practices-library/spec.md`: gains the two new requirements and the extended cross-reference scenario when archived.
- No code, build, or tooling impact - documentation-only change; `openspec validate --all` remains green.
