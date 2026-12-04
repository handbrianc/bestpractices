# Tasks

## 1. Numbering re-verification (immediately before writing)

- [x] 1.1 Verified against the corpus at apply time: DS-G max 30, SC-G max 45, EV-G max 31, AI-P max 32, AR-G max 18, QA-G max 43, UI-G max 35, DF-G max 51, AI-G max 101; all nine candidates returned 0 hits (`grep -rF` each). Numbers stand as proposed: DS-G31, SC-G46, EV-G32, AI-P33, AR-G19, QA-G44, UI-G36, DF-G52, AI-G102.

## 2. Insert the nine statements (texts verbatim from proposal.md)

- [x] 2.1 Vol 2 §4.2: DS-G31 + grounding paragraph appended after the "re-run the selection evaluation" bullet, before §5. Diff purely additive.
- [x] 2.2 Vol 3 §3.3: SC-G46 + grounding paragraph appended after the crypto bullet, before §3.4. Diff purely additive.
- [x] 2.3 Vol 6 §5: EV-G32 + grounding paragraph inserted after the governance bullets, before the closing three-guards paragraph; the closing paragraph still reads as the section's synthesis.
- [x] 2.4 Vol 7 §2.1: bridge sentence + AI-P33 appended after the "three principles read as a placement decision" paragraph (byte-identical), before §2.2.
- [x] 2.5 Vol 8 §6: bridge sentence + AR-G19 appended after the selection miniature paragraph, before §7.
- [x] 2.6 Vol 10 §2.2: bridge sentence + QA-G44 appended after the UAT bullet, before §2.3.
- [x] 2.7 Vol 11 §4: UI-G36 appended after UI-G34, before UI-A3.
- [x] 2.8 Vol 12 §7: DF-G52 inserted between DF-G26 and DF-A5 (DF-A5 remains the section closer).
- [x] 2.9 Vol 15 §3.1: AI-G102 appended after AI-G100, before the "One delegation in full" bridge line.

## 3. Adherence checklists (follow each volume's own convention)

- [x] 3.1 Decisions per volume:
  - **Vol 2: DS-C11 added** — the checklist maps §4.2's guardrails one-to-one (DS-C10 ↔ DS-G11/DS-G12), so the new §4.2 statement gets its matching item.
  - **Vol 3: unchanged** — checklist is thematic (10 items volume-wide); §3.3's SC-G9/SC-G10 are not mapped, so the convention is selective.
  - **Vol 6: unchanged** — §5's EV-G30 is not mapped (only EV-G17 via EV-C11, governance via EV-C12); selective.
  - **Vol 7: unchanged** — principles are not checklist items (AI-P1-P3 unmapped); AI-P33 follows the same treatment.
  - **Vol 8: unchanged** — §6's AR-A4/A5/A6 unmapped; selective.
  - **Vol 10: unchanged** — §2.2's QA-G4 unmapped; selective.
  - **Vol 11: unchanged** — §4's UI-G8/UI-G11/UI-G34 unmapped; selective.
  - **Vol 12: unchanged** — §7's DF-G25 unmapped (DF-G24 via DF-C8, DF-G26 via DF-C9); selective.
  - **Vol 15: unchanged** — §3.1's AI-G98-G101 unmapped (AI-G65/66/67 via AI-C18-C20); selective.

## 4. Final validation

- [x] 4.1 `openspec validate --all`: 2 passed, 0 failed.
- [x] 4.2 Identifier integrity: pre-change sweep (statement lines + headings) already showed zero modified/deleted lines repo-wide; post-insertion `git diff --numstat src/` shows additions only; each new identifier appears exactly once as a bold statement header repo-wide.
- [x] 4.3 Cross-reference resolution: all 26 cited identifiers resolve to defining statements in their owning volumes (DS-G1, DS-G11, SC-G1, EV-G12, EV-G7, DA-A1, DA-G5, AI-P2, AI-P5, AI-G93 [Vol 13 — bare cross-volume citation per house pattern], AR-G6, CH-P6, CH-G5, QA-G39, QA-P3, SE-G11, UI-G9, DA-G21, CH-G9, DF-G24, AI-P10, AI-P11, AI-G71, CH-A6, CH-P2, and Vol 2 Section 9 "AI Models, Datasets, and Model Hubs as Dependencies" as cited by AI-P33).
- [x] 4.4 Scope discipline: `git status --porcelain` shows changes only in `src/` volumes 0-15 and `openspec/`; charter (beyond the pre-existing narrative additions) and companions 16-19 untouched by this change.
