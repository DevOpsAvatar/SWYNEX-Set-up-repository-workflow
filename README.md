# SWYNEX Task 1: Set up repository workflow

Simulated delivery-pipeline project (SWYNEX DevOps Internship, Curriculum V2). **All data is synthetic**; no credentials or personal data are stored here.

## What this repo demonstrates
A branch workflow (`feature/*` -> `develop` -> `main`) with a **protected release path**: `main` accepts changes only through pull requests that pass a CI data-validation check, and direct pushes are rejected. See [docs/workflow-diagram.md](docs/workflow-diagram.md).

## Repo layout
| Path | Purpose |
|------|---------|
| `data/original/` | Supplied inputs, never edited (`practice-data.csv`, `data-dictionary.csv`, `mock-input.json`) |
| `data/working/` | Working copy used by the pipeline |
| `scripts/validate.py` | Validator (stdlib only, Python 3.8+) |
| `.github/workflows/ci.yml` | CI check required by branch protection |
| `tests/fixtures/` | Synthetic empty / invalid inputs for validation cases |
| `validation/validation-results.csv` | Test log (expected, observed, evidence) |
| `validation/evidence/` | Screenshots and logs |
| `docs/assumptions.md` | Input assumptions and decisions |

## Tools
Git, GitHub (rulesets / branch protection, Actions), Python 3, Mermaid (diagrams).

## Branch model
- `main`: protected release branch. PR only, `validate` check must pass, no force push, no deletion, no bypass.
- `develop`: integration branch. PR only, `validate` check must pass. It is promoted straight to `main` by pull request, then tagged `vX.Y.Z`.
- `feature/*`: day-to-day work, merged into `develop` by PR.
- `hotfix/*` (optional): urgent fixes to `main` by PR, then back-merged to `develop`.
- `release/x.y.z` (optional): a stabilisation branch for larger projects. Not used here, because `develop` acts as the release candidate.

## Reproduce
```bash
git clone <this-repo-url> && cd SWYNEX-Set-up-repository-workflow
python scripts/validate.py data/original/practice-data.csv     # expect PASS, 24 records
python scripts/validate.py data/original/mock-input.json       # expect PASS, 24 records
python scripts/validate.py tests/fixtures/empty.csv            # expect FAIL (exit 1)
python scripts/validate.py tests/fixtures/violation.csv        # expect FAIL (exit 1)
```
Branch protection is configured in GitHub under Settings -> Rules -> Rulesets (`protect-main` and `protect-develop`). Screenshots of both are in `validation/evidence/`.

## Validation summary
Full table with evidence file names: [validation/validation-results.csv](validation/validation-results.csv).

| ID | Case | Expected | Observed | Result |
|----|------|----------|----------|--------|
| T01 | Normal input via feature -> develop PR | CI passes, merge allowed | `validate` passed (marked Required) and PR #1 was merged into `develop` | PASS |
| T02 | Empty working CSV in a PR | CI fails, merge blocked, problem reported | `validate` failed (`FILE EMPTY`); PR #2 could not be merged and was closed unmerged | PASS |
| T03 | Constraint violation: negative `duration_seconds` in a PR, and a direct push to `main` | CI fails; push rejected | `validate` failed on `duration_seconds -5` and the PR was closed unmerged; the direct push to `main` was rejected with `GH013` (changes must be made through a pull request; required check `validate` expected) | PASS |

### Evidence files (`validation/evidence/`)
- Rulesets: `protect-main.png`, `protect-develop.png`
- T01: `t01-pull-request.png`, `t01-required-check.png`, `t01-merged.png`
- T02: `t02-terminal-fail.png`, `t02-ci-failed.png`, `t02-validate.png`, `t02-log.png`
- T03: `t03-terminal-fail.png`, `t03-ci-failed.png`, `t03-log.png`, `t03-PR-closed.png`, `t03-direct-push-rejected.png`

## Decisions
See [docs/assumptions.md](docs/assumptions.md). Key decisions:
- Missing values are reported, never filled in.
- Original inputs are never edited; changes happen in `data/working/`.
- Allowed `stage` / `status` values are inferred from the supplied data.
- Both rulesets have an empty bypass list, so the repository owner cannot skip them.
- A `release/*` branch is optional here; `develop` is promoted straight to `main`.

## Limitations
- Single maintainer: required reviewer approvals cannot be meaningfully enforced, so only PR + CI checks are required (0 approvals).
- Allowed `stage` / `status` values are inferred from 24 sample rows; the dictionary does not define them.
- No business rule between stage and status is enforced (none supplied).
- Failing test PRs were closed without merging, so their branches and PRs remain on GitHub as evidence.
- The pipeline is simulated; nothing is deployed and no real systems are touched.