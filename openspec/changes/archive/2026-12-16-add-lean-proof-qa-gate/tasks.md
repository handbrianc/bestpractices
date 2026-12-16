# Tasks

## 1. Vol 10 proof-carrying gate section

- [x] 1.1 In `src/vol-10-quality-assurance.md`, insert new `## 9.3 Proof-Carrying Gates with Lean` after Section 9.2 and before `# 10. Agent Adherence Checklist`: framing narrative that states the kernel/trust boundary honestly, the three-link obligation table (intent→proposal, proposal→code, code→tests), gate outcome discipline (`proved`/`failed`/`incomplete`/`out-of-scope` bound to commit/proposal/model/theorems/toolchain/axiom audit), a compact worked example, and statements `QA-G45` and `QA-G46` (next unused QA-G numbers) plus `QA-A13` (next unused QA-A number); verify the section renders as GitHub-flavored Markdown and existing lines are byte-identical (diff shows only added lines)
- [x] 1.2 Append checklist items `QA-C18` and `QA-C19` after `QA-C17` in Section 10 (next unused QA-C numbers), covering the kernel-checked three-link proof artifacts with owner attestation/axiom audit/declared unverified surface (QA-G45) and machine-readable outcomes gating ticket advancement with recorded exceptions (QA-G46, QA-G17); verify Section 11 remains the closing extensibility and cross-references section and the new citations resolve

## 2. Specification sync and validation

- [x] 2.1 Sync the archived change's delta requirement into `openspec/specs/best-practices-library/spec.md` per the OpenSpec apply/archive workflow so the `best-practices-library` capability records the Volume 10 Lean proof-carrying quality gate requirement and scenarios; verify the requirement appears with all five scenarios intact and no existing requirement text is altered
- [x] 2.2 Run `openspec validate --all` and confirm it passes; after archive run `openspec validate --archived` and confirm it passes

## 3. Integration verification

- [x] 3.1 Re-scan the QA identifier scheme: QA-P1-P5, QA-G1-G46, QA-A1-A13, QA-C1-C19 are contiguous, unique, and have no dangling internal references; verify every cited identifier in the new section resolves to its owning statement with the claimed meaning and every internal section reference exists
- [x] 3.2 Confirm the applied diff of `src/vol-10-quality-assurance.md` contains only added lines (zero existing statements, headings, checklist items, or narrative lines modified or deleted) and that the formal-verification limits are accurate to Lean 4 mechanics (kernel-checked proof, `sorryAx`/axiom auditing, pinned toolchain, explicit declaration of unmodeled code/test surface)
