# Tasks

## 1. Document the PR requirement in all three workflow docs

- [x] 1.1 `AGENTS.md` "OpenSpec workflow": the heading line becomes "Every change going forward requires a new branch/worktree, an OpenSpec proposal, and a pull request. No exceptions"; add step 4 (push the change branch and open a PR against `main` - the only route to `main`, branch-protection enforced, PR description links the proposal); verify the numbered list reads 1-4 with steps 1-3 unchanged
- [x] 1.2 `openspec/config.yaml`: add workflow rule 3 to the comment block (PR-only landing, direct pushes prohibited); add a third `rules.proposal` entry stating the same; add `operations.archive` guidance (close out on the branch, then the PR that lands it); verify the YAML parses and the `apply` guidance is unchanged
- [x] 1.3 `README.md` "Working with OpenSpec": state the full cycle (dedicated branch or worktree, the three `opsx` commands, pull request against `main` as the only route); verify the three command bullets are kept

## 2. Verification and close-out

- [x] 2.1 Grep all three files for the PR requirement; run `openspec validate --all`
- [x] 2.2 Archive with `--skip-specs` (doc-only change), run `openspec validate --archived`, commit
- [x] 2.3 Push the branch and open the pull request against `main` (gh); the PR description links the proposal
