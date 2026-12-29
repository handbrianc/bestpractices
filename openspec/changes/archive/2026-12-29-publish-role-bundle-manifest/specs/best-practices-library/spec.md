# Spec Delta

## ADDED Requirements

### Requirement: Root manifests role bundles deterministically

The library repository SHALL publish a deterministic role bundle manifest at its repository root as `bundles.json`, outside `src/`: valid JSON with schema version `1`, a `universal` array of exact piece ids, and a `roles` object mapping role slugs to arrays of exact piece ids, carrying no prose guardrail text and no repository guidance. The manifest SHALL cover all sixteen factory role slugs used by Unicron: `planner`, `ux_researcher`, `product_designer`, `gatekeeper`, `implementer`, `frontend_engineer`, `data_engineer`, `ai_ml_engineer`, `platform_engineer`, `security_engineer`, `technical_writer`, `verifier`, `devops_release_engineer`, `site_reliability_engineer`, `support_engineer`, and `privacy_compliance_engineer`. Every id SHALL be an exact id from the indexed `src/` library, formed from the document key and cleaned heading slug of an existing Markdown heading outside a code fence; unknown ids, malformed JSON, unsupported schema, non-array entries, or a missing manifest SHALL fail closed in the consumer, and the root `AGENTS.md` SHALL remain outside the library and manifest. Resolved bundles SHALL preserve manifest order, deduplicate repeats preserving first occurrence, and let ancestor selections subsume descendants. Resolved counts SHALL respect the consumer caps: universal at most 20 pieces and 8,000 characters; each role at most 25 pieces and 10,000 characters; each combined universal-plus-role bundle at most 40 pieces and 18,000 characters. The manifest bytes and resolved structure SHALL participate in the deterministic library fingerprint so a manifest-only change invalidates stored memory. The manifest contract and maintenance duty SHALL be documented in repository documentation, and manifest changes SHALL be validated against the indexed library and caps before landing.

#### Scenario: Valid manifest resolves universal and role bundles

- **WHEN** `bundles.json` at the repository root names existing exact piece ids in `universal` and in all sixteen `roles` entries with valid schema `1`
- **THEN** the manifest parses, every listed id resolves to an indexed `src/` piece without unknown-id errors, and the universal plus per-role bundles preserve manifest order within all caps

#### Scenario: Unknown or non-library ids are refused

- **WHEN** `bundles.json` lists a malformed piece id, an id from the root `AGENTS.md`, prose text, or an id absent from the indexed `src/` library
- **THEN** validation fails closed with a named bundle error identifying the offending id and no project memory is written from the manifest

#### Scenario: Caps bound resolved bundles

- **WHEN** the universal array, any role array, or their combination is resolved after deduplication and ancestor subsumption
- **THEN** universal pieces are at most 20 and at most 8,000 characters, each role is at most 25 pieces and at most 10,000 characters, and each combined bundle is at most 40 pieces and at most 18,000 characters, with counts measured on verbatim piece text

#### Scenario: Manifest covers every factory role

- **WHEN** the `roles` object is enumerated against Unicron's sixteen role slugs
- **THEN** every role slug is present and maps to an array of exact existing piece ids (possibly empty but recorded), and no role entry is prose, a path, or an unresolved placeholder

#### Scenario: Repository guidance stays outside library and manifest

- **WHEN** the repository root and `src/` are inspected
- **THEN** `bundles.json` lives at the root outside `src/`, root `AGENTS.md` is neither indexed as a piece nor named anywhere in the manifest, and no manifest field carries guardrail prose

#### Scenario: Manifest changes are validated and fingerprinted

- **WHEN** only `bundles.json` changes between consumer runs
- **THEN** the manifest bytes and resolved structure change the deterministic library fingerprint, and the sidecar documents the requirement to revalidate every id and cap before merging the change
