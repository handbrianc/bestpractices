# Tasks

## 1. Companion reports in place

- [x] 1.1 Copy the four reports verbatim into `src/` under their supplied filenames — verify `git status` lists exactly the four files as untracked additions
- [x] 1.2 Verify byte-for-byte fidelity against the supplied attachments — verify `cmp` reports no differences and each file ends with its final-page footer (17/25/18/44 of N)

## 2. Series integrity

- [x] 2.1 Confirm volumes 0–11 and all tracked files are unmodified — verify `git status --porcelain` shows no modified tracked entries
- [x] 2.2 Confirm the reports are valid GitHub-flavored markdown — verify each file's first heading, table delimiter rows, and final-page footer are intact

## 3. Spec validation

- [x] 3.1 Run `openspec validate --all` — verify it passes with the change's delta spec recognized
- [x] 3.2 Run `openspec status --change "add-agile-planning-practices-reports"` — verify all 4 artifacts are complete
