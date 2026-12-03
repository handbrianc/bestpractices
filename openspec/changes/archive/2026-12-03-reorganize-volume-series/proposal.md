# Proposal: Reorganize the volume series (renumber, regroup, zero-pad)

## Why

The volume numbers reflect acquisition order, not the series' shape, and the result reads as clutter: the number line interleaves three different kinds of volumes (normative statement volumes, the advisory companion research reports, and the normative practice deep-dives of Vol 7); the deep-dives of Vol 7 sit ten volumes away from their parent and are numbered in reverse order of the sections they deepen (17→§5, 18→§4, 19→§3); and lexicographic listing sorts the files as 0, 1, 10, 11, ..., 19, 2, 3, ... in every directory view. The maintainer has decided to override the volume-numbering stability convention for this one-time reorganization (maintainer decision, 2026-12). Statement identifiers (`{Domain}-{Class}{Number}`) are NOT affected - domain codes do not move - so only volume numbers, filenames, and prose volume references change.

## What Changes

- Renumber the volumes so the number line is class-contiguous:
  - Charter 0 (unchanged), core statement volumes 1-11 (unchanged), dark factory 12 (unchanged).
  - Practice deep-dives move from 17-19 to 13-15, ordered to ascend with the Vol 7 section each deepens: prompt engineering practice 13 (Vol 7 §3), context engineering practice 14 (§4), agentic engineering practice 15 (§5).
  - Companion advisory reports move from 13-16 to 16-19 (internal order preserved: requirements-to-epics 16, story-mapping 17, human-centered-design 18, epic-to-solution-architecture 19).
- Zero-pad all filenames to two digits (`vol-00-...` through `vol-19-...`) so directory listings sort in true volume order.
- Update every affected prose volume reference (Vols 13-19) and filename reference across the volumes, `AGENTS.md`, and the spec; reorder practice-volume listing sequences to ascending (13, 14, 15) where the permutation alone would leave them descending.
- Charter (Vol 0): §2.1 volume map rewritten in the new order with group annotations and a decision note recording the old→new map; §2.5 companion class now Volumes 16-19 and statement-volume guardrails 0-15; §7.1 loading map routes to Vols 13-15 and 16-19; §8 glossary volume references updated. No statement added, removed, or renumbered.
- `AGENTS.md`: series description and loading map updated; the "never renumbered" convention now records the 2026-12 reorganization and forward stability (new volumes append to their class group).
- `README.md`: add a grouped reading index for the series.
- Library spec: six requirements modified (naming pattern zero-padded; normative/companion split now 0-15 / 16-19; practice volumes pinned at 13-15; companion files pinned at 16-19).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Volume series present under src* - naming pattern `vol-NN-<topic>.md` (zero-padded); volumes 0-15 normative and 16-19 companion; the number line groups volumes by class in order.
- `best-practices-library`: *Volumes are self-contained and cross-referenced* - example filename zero-padded.
- `best-practices-library`: *Companion planning-practice reports are preserved verbatim* - companion files renamed to `vol-16`...`vol-19`; byte fidelity unchanged.
- `best-practices-library`: *Companion documents are advisory* - companion numbers 16-19; statement-volume guardrails 0-15.
- `best-practices-library`: *Charter maps and routes the companion volumes* - map lists 16-19 in series order after Volume 15.
- `best-practices-library`: *AI practice deep-dive volumes are chartered and present* - practice files renamed to `vol-13` (prompt, Vol 7 §3), `vol-14` (context, §4), `vol-15` (agentic, §5).

## Impact

- **Files renamed:** all twenty `src/vol-*.md` (renames only; companion contents stay byte-identical).
- **Files edited:** `src/vol-00-charter.md` (§2.1, §2.5, §7.1, §8), `src/vol-07-ai-native-engineering.md` (scope/cross-reference pointers only), `src/vol-11-frontend-web-ui.md` (one companion reference), `src/vol-12-dark-factory.md` (scope, intake, composition-map references), the three practice volumes (cross-references to siblings and Vol 7), `AGENTS.md`, `README.md`, `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** companion volumes' contents (byte-fidelity constraint holds; only their filenames change).
- **Compatibility:** statement identifiers are untouched (domain codes do not move), so decision records, agent logs, and statement citations remain valid. Volume-number citations to Vols 13-19 in external notes need the renumber map, recorded in the charter §2.1 decision note. No **BREAKING** change to the identifier scheme; the volume-numbering stability convention is consciously overridden for this one-time reorganization by maintainer decision, and volume numbers are stable from this reorganization forward.
- **Consumers:** agents loading volumes at task intake (charter §7.1) - loading-map numbers change; README readers get a grouped index; directory listings sort correctly everywhere.
