# Design: Reorganize the volume series

## Context

Twenty volumes acquired over time carry acquisition-order numbers: core statement volumes 0-11, the dark factory appended as 12, the four companion research reports adopted as 13-16, and Vol 7's practice deep-dives appended as 17-19 in reverse order of the Vol 7 sections they deepen. Three volume classes interleave on one number line, the deep-dives sit far from their parent volume, and lexicographic listing scrambles the order (0, 1, 10, 11, ..., 19, 2, ...). The maintainer approved a one-time override of the volume-numbering stability convention.

## Goals / Non-Goals

- Goals: a number line that reads in class order (charter → core → factory → practice deep-dives → companions); deep-dive numbers that ascend with the Vol 7 section each deepens; filenames that sort correctly in every tool; zero churn to statement identifiers.
- Non-Goals: no statement content changes; no companion content changes (byte fidelity); no domain-code changes; no directory restructuring (flat `src/` stays).

## Decisions

### D1. Renumber map (old → new)

| Old | New | Volume |
|-----|-----|--------|
| 0-12 | 0-12 (unchanged) | charter, core statement volumes, dark factory |
| 19 | 13 | prompt engineering practice (Vol 7 §3) |
| 18 | 14 | context engineering practice (Vol 7 §4) |
| 17 | 15 | agentic engineering practice (Vol 7 §5) |
| 13 | 16 | requirements to epics (companion) |
| 14 | 17 | story mapping (companion) |
| 15 | 18 | human-centered design (companion) |
| 16 | 19 | epic to solution architecture (companion) |

Rationale: the deep-dive block (13-15) follows the factory (12) so the AI-native operational material (7, 12, 13-15) sits together; the last digit of 13/14/15 matches the Vol 7 section deepened (mnemonic); the companions close the series as the advisory appendix (16-19). Volume 12 keeps its number: it is the most heavily cross-referenced late volume, so keeping it fixed minimizes reference churn.

### D2. Zero-padded filenames

`vol-NN-<topic>.md` with NN = 00-19. The spec's naming requirement is modified accordingly. Rationale: fixes lexicographic sort in every tool with no content impact.

### D3. Reference rewrite is a permutation - applied in two phases

The map is a permutation with collisions (13→16 while 16→19; 17→15 while 15→18). Naive sequential substitution corrupts. Mechanics: (1) `git mv` through temp names for the 13-19 rename cycle; (2) prose references rewritten via placeholder tokens (`Vol 13` → `Vol ⟦T13⟧` → `Vol 16`, and so on for 13-19), with compound ranges handled first (`13-16`→`16-19`, `0-12 and 17-19`→`0-15`, `Volumes 13 and 14`→`Volumes 16 and 17`); (3) manual reorder of listing sequences to ascending where the permutation alone would leave them descending (Vol 7 §1/§10, Vol 12 §1/§10, charter §7.1).

### D4. What does NOT change

Statement identifiers (`AI-G76` and friends) - domain codes do not move, so the charter's identifier-stability rules hold untouched. Companion volume contents - byte fidelity per the verbatim-preservation requirement. Volume numbers 0-12 and their prose references.

## Risks / Trade-offs

- External notes citing "Vol 17-19" or "Volumes 13-16" go stale → mitigated by the decision note in charter §2.1 recording the old→new map.
- The spec scenario "companions appear in series order after Volume 12" is rewritten to "after Volume 15" in the delta.
- Archive tooling applies the delta wholesale per requirement; the one stale filename outside the obviously affected requirements (the `vol-2-...` example in *Volumes are self-contained and cross-referenced*) is included as a modified requirement so the delta fully owns the spec transition.

## Migration Plan

1. Write change artifacts (proposal, design, delta, tasks).
2. Rename files (`git mv`, two-phase), apply the reference permutation plus manual sequence fixes, rewrite charter §2.1/§2.5/§7.1/§8, update `AGENTS.md` and `README.md`.
3. Validate: `openspec validate --all`; reference sweep against the renumber map; companion byte-fidelity via git rename detection; listing-order check.
4. Archive (`openspec archive`), confirm the main spec updated, run `openspec validate --archived`.
