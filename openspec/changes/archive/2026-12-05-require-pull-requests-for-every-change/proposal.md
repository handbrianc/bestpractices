# Proposal

## Why

Direct pushes to `main` are currently possible (the previous change landed as a bypassed branch-protection rule), and the documented workflow stops at archive - nothing requires the change to land through review. Branch protection on `main` already demands pull requests ("Changes must be made through a pull request"); the documentation should match the enforcement instead of teaching the bypass. Three docs carry the workflow - `AGENTS.md` (agent-facing), `openspec/config.yaml` (the enforced rules), and `README.md` (human-facing) - and all three stop at branch/worktree + proposal + apply/archive; none mentions the pull request.

## What Changes

- **`AGENTS.md`** - the OpenSpec workflow bullet now reads "a new branch/worktree, an OpenSpec proposal, and a pull request. No exceptions", with a fourth step: push the change branch and open a PR against `main` (the only route to `main`, enforced by branch protection; the PR description links the proposal).
- **`openspec/config.yaml`** - workflow rule 3 added to the comment block ("every change lands on main only through a pull request from its branch or worktree; direct pushes to main are prohibited"), a third `rules.proposal` entry stating the same, and new `operations.archive` guidance (close out on the branch, then the PR that lands it).
- **`README.md`** - "Working with OpenSpec" states the full cycle: a dedicated branch or worktree, the three `opsx` commands, and a pull request against `main` as the only route.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none - repository workflow documentation only; no statement, spec, or identifier content changes)

## Impact

- Files: `AGENTS.md` (one workflow bullet), `openspec/config.yaml` (comment block + proposal rule + archive guidance), `README.md` (one section).
- No spec deltas: the change touches repository workflow documentation, not the best-practices-library capability; archive runs with `--skip-specs`.
- Enforcement: branch protection on `main` already requires PRs; this aligns the documented workflow with it and stops documenting the bypass.
- Landing: this change follows the rule it adds - worktree `require-prs-for-every-change`, proposal created/applied/archived, then a pull request against `main`.
- Verification: `openspec validate --all` after touching `openspec/`; grep that all three files carry the PR requirement; archive with `--skip-specs` then `openspec validate --archived`.
