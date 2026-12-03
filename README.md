# SWYNEX Task 1: Set up repository workflow

Simulated delivery-pipeline project (SWYNEX DevOps Internship, Curriculum V2). **All data is synthetic**; no credentials or personal data are stored here.

## What this repo demonstrates
A branch workflow (`feature/*` -> `develop` -> `release/*` -> `main`) with a **protected release path**: `main` accepts changes only through pull requests that pass a CI data-validation check. See [docs/workflow-diagram.md](docs/workflow-diagram.md).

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
Git, GitHub (branch protection, Actions), Python 3, Mermaid (diagrams).

## Branch model
- `main`: protected release branch. PR only, CI must pass, no force push, no deletion.
- `develop`: integration branch. PR + CI.
- `feature/*`: day-to-day work, merged into `develop` by PR.
- `release/x.y.z`: stabilisation; merged to `main` by PR, then tagged `vX.Y.Z`.
- `hotfix/*`: urgent fixes to `main` by PR, then back-merged to `develop`.

## Reproduce
```bash
git clone <this-repo-url> && cd SWYNEX-Set-up-repository-workflow
python scripts/validate.py data/original/practice-data.csv     # expect PASS, 24 records
python scripts/validate.py data/original/mock-input.json       # expect PASS, 24 records
python scripts/validate.py tests/fixtures/empty.csv            # expect FAIL (exit 1)
python scripts/validate.py tests/fixtures/violation.csv        # expect FAIL (exit 1)
```
Branch protection settings are applied in GitHub: Settings -> Branches (or Rules -> Rulesets). Screenshots are in `validation/evidence/`.

## Validation summary
Full table with evidence links: [validation/validation-results.csv](validation/validation-results.csv).

| ID | Case | Expected | Observed | Result |
|----|------|----------|----------|--------|
| T01 | Normal input via feature -> develop PR | CI passes, merge allowed | _fill in from your run_ | _pass/fail_ |
| T02 | Empty / missing input in a PR | CI fails, merge blocked, problem reported | _fill in_ | _pass/fail_ |
| T03 | Constraint violation (negative duration, or direct push to `main`) | CI fails / push rejected | _fill in_ | _pass/fail_ |

## Decisions
See [docs/assumptions.md](docs/assumptions.md). Key decisions: missing values are reported, never filled; originals are never edited; allowed stage/status values inferred from the supplied data.

## Limitations
- Single maintainer: required reviewer approvals cannot be meaningfully enforced, so only PR + CI checks are required.
- Allowed `stage`/`status` values are inferred from 24 sample rows; the dictionary does not define them.
- No business rule between stage and status is enforced (none supplied).
- The pipeline is simulated; nothing is deployed and no real systems are touched.
