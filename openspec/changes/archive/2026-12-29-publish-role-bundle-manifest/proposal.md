# Proposal

## Why

Unicron consumes this library as its guardrail source and now selects guardrails deterministically: each agent role loads a shared universal base plus a per-role overlay named by a root `bundles.json` manifest published by the sidecar. The library currently has no such manifest, so Unicron fails closed with the `bestpractices_bundle` failure stage before any role memory is written. The series' own volumes and identifier scheme are therefore unreachable to the factory until the sidecar publishes selection metadata that is valid against its indexed library, bounded by the consumer's caps, and documented as a contract.

## What Changes

- **Root `bundles.json` manifest.** Add a schema-version 1 selection manifest at the repository root, outside `src/`: a `universal` array of exact piece ids and a `roles` object mapping all sixteen Unicron role slugs to arrays of exact piece ids. The universal base carries the charter's precedence ladder, exception process, ten universal guardrails, compliance gates, and universal self-audit checklist; role overlays select the role-relevant sections from the existing volumes within the consumer's caps.
- **Published contract.** Document the manifest contract in `README.md` and `AGENTS.md`: JSON shape (`schema`, `universal`, `roles`), the exact piece-id form derived from indexed `src/` headings, the sixteen role keys, the per-bundle and combined piece/character caps, resolution of duplicates and ancestor selections, fail-closed behavior on invalid manifests, exclusion of root `AGENTS.md` from the library and manifest, and maintenance requirements when source headings change.
- **Spec - register the manifest requirement and scenarios** in `best-practices-library`; no volume content or existing statements change.
- **Verification.** Check every manifest id against the library's heading parsing rules, resolve the manifest with the consumer's caps, and confirm the resulting bundles contain no unknown ids, duplicates, ancestor overlaps, or prose guardrail text.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `best-practices-library`: adds a requirement and scenarios for the root deterministic role bundle manifest, its exact-id vocabulary, role coverage, caps, and exclusion of repository guidance from the manifest.
- Repository documentation (`README.md`, `AGENTS.md`) describes the manifest contract and repository layout alongside the volume series.

## Impact

- Files: `bundles.json` (new, repository root); `README.md` and `AGENTS.md` (manifest contract and layout/convention notes); `openspec/specs/best-practices-library/spec.md` (requirement added by archive/sync).
- Library content: no files under `src/` change; all sixteen roles select only existing exact piece ids and preserve the library's additive-evolution and identifier rules.
- Consumer compatibility: manifest schema 1 and caps match Unicron's strict loader; malformed, unknown-id, oversized, or missing manifests fail closed with `bestpractices_bundle`. Root `AGENTS.md` remains outside the library and manifest.
- Downstream: Unicron's `factory-configuration` sidecar-manifest scenarios become satisfiable without editing Unicron content or Pong; Unicron remains the validation authority for caps and exact id resolution.
- Branch: `publish-role-bundle-manifest` (created from `main`); no content edits on `main`.
- Landing: the change lands on `main` only through a pull request from `publish-role-bundle-manifest`; direct pushes to `main` are prohibited.
- Verification: `openspec validate --all` after updating `openspec/`; `openspec validate --archived` after archive; JSON parse and id/cap validation against the indexed library.
