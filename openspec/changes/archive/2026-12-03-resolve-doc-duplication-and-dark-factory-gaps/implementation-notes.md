# Implementation Notes

Date: 2026-12-03. Companion to tasks.md for this change.

## Promotions made under design D5 latitude ("make the claim true")

The plan named two referent promotions (SC-G42, IR-G38). Fixing all six
mis-citations required two more, same pattern (unnumbered prose cited by
statement identifier → promoted to the next free number):

- `SC-G43` — vol-3:110 "Containment first, forensics second …" (was a
  sub-bullet of SC-G28); cited by DF-G17 (vol-12), which had wrongly
  attributed containment-first to SC-G28.
- `IR-G39` — vol-4:74 namespace/network-policy/admission bullet (§5.3);
  cited by IR-C7 (vol-4:155), which had wrongly cited IR-G18 (grace
  periods/PDBs).

## Task 6.1 — clusters already conformant (recorded skips)

- **Strangler fig** (CH-A2 / vol-1:193 / AR-G15): both restatements already
  cite CH-A2; AR-G15 owns the mechanics (anti-corruption layers, slicing).
  No change.
- **Pipeline-as-code** (DS-G23 / IR-G22 / OP-G6): IR-G22 and OP-G6
  self-declare as restatements of DS-G23. No change.
- **IR-G28 vs vol-4 §9**: §9's opening line already routes to §8.3 ("Section
  8.3 defines the minimum per-service observability payload; this section
  defines the engineering standards for the signals themselves"). No change.
- **Agent-bounds OP-G23**: already cites CH-P12, SC-G32, and Vol 7
  AI-G16–G22. No change.

Cluster fixes applied: SE-G6 gained the CH-G4 pointer (untrusted-input
chain), vol-4's §8.1 alert bullet gained the IR-G36 canonical pointer,
vol-1's pyramid bullet gained the QA-G2 canonical pointer.

## SLA consolidation result

SC-G27 (vol-3) confirmed canonical. DS-G25 slimmed to pointer + Tier 0 /
batching delta. QA-G8 aligned: "others batched" → "high within a policy
window, the rest batched" (its previous wording would have batched the tier
SC-G27 gives a policy window).

## Verification evidence

- SE-A1–A14 and DS-A1–A8: each ID appears exactly once as a statement
  header (grep sweep).
- Moved-ID citation sweep across `src/` + `openspec/specs/`: only vol-7:141
  referenced a moved ID; now cites SE-A12.
- `exonce`, `SE-A2 chatty`, `twelve-volume` (spec/AGENTS.md): all zero hits.
- `git status`: no modifications under `src/vol-13*`–`vol-16*`.
- `openspec validate --all`: 2 passed, 0 failed.
