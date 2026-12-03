# Commands cheat sheet (delete before submitting if you like)

## 1. Push the kit
```bash
git init -b main
git add . && git commit -m "docs: add input assumptions and original data"
git remote add origin https://github.com/<you>/SWYNEX-Set-up-repository-workflow.git
git push -u origin main
git checkout -b develop && git push -u origin develop
```
Tip: commit in stages (assumptions first, then script, then CI) so the history shows your process.

## 2. Protect branches (GitHub web UI)
Settings -> Branches -> Add branch protection rule:
- `main`: require a pull request before merging; require status check `validate`; block force pushes; block deletions; (optional) include administrators.
- `develop`: require a pull request; require status check `validate`.
The `validate` check appears in the list only after CI has run once (open a first PR).
Screenshot each settings page into `validation/evidence/`.

## 3. Run the three validation cases
T01: `git checkout -b feature/normal-change develop`, make a harmless doc or working-copy tweak, push, open PR into `develop`, CI goes green, merge. Screenshot the green check.
T02: `git checkout -b feature/empty-input develop`, empty `data/working/practice-data.working.csv`, push, open PR, CI goes red, merge button blocked. Screenshot + copy log lines.
T03: either set one `duration_seconds` to `-5` in the working copy (CI red), and/or try `git push origin main` directly from a local `main` with a commit (rejected). Screenshot the terminal error.
Do NOT merge the failing branches. Close those PRs and keep them as evidence.

## 4. Fill validation/validation-results.csv
Only mark pass if your screenshot or log proves it.
