# Verification

## Manifest resolution

Validated `bundles.json` with Unicron's actual sidecar library parser and bundle loader (`SidecarLibrary::from_documents` over `src/*.md` plus `BundleManifest::load` / `resolve_with_bytes`) using a temporary test harness that was removed after the run. Result: the strict JSON parsed with schema `1` and only `schema`, `universal`, and `roles`; every listed id resolved to an existing indexed piece; no role entry produced omitted (duplicate/subsumed) pieces; all sixteen `Role::ROLES` slugs were present.

| Bundle | Pieces | Role chars | Combined chars (with universal) |
| --- | ---: | ---: | ---: |
| universal | 5 | 7,525 | — |
| planner | 6 | 9,770 | 17,295 |
| ux_researcher | 6 | 9,496 | 17,021 |
| product_designer | 6 | 9,046 | 16,571 |
| gatekeeper | 4 | 9,355 | 16,880 |
| implementer | 5 | 9,746 | 17,271 |
| frontend_engineer | 3 | 9,681 | 17,206 |
| data_engineer | 5 | 9,961 | 17,486 |
| ai_ml_engineer | 4 | 9,343 | 16,868 |
| platform_engineer | 6 | 9,892 | 17,417 |
| security_engineer | 5 | 9,637 | 17,162 |
| technical_writer | 5 | 9,729 | 17,254 |
| verifier | 3 | 8,659 | 16,184 |
| devops_release_engineer | 2 | 9,987 | 17,512 |
| site_reliability_engineer | 4 | 9,296 | 16,821 |
| support_engineer | 5 | 9,677 | 17,202 |
| privacy_compliance_engineer | 6 | 9,600 | 17,125 |

Caps checked: universal 5 ≤ 20 pieces and 7,525 ≤ 8,000 chars; each role ≤ 25 pieces and ≤ 10,000 chars; each combined bundle ≤ 40 pieces and ≤ 18,000 chars; all resolved role bundles ≤ 7 pieces combined. Duplicate and ancestor-subsumption scan reported no overlaps inside any bundle. No file under `src/` changed.

## OpenSpec validation

- Before archive: `openspec validate --all` → 2 passed, 0 failed (`spec/best-practices-library` and `change/publish-role-bundle-manifest`).
- After archive: `openspec validate --archived` → all 24 archived changes passed after tasks were marked complete.
