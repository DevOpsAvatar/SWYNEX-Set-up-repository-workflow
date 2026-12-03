# Workflow diagram

## Branch workflow and protected release path

```mermaid
flowchart LR
    F["feature/*<br/>work happens here"] -->|Pull request + CI 'validate' must pass| D["develop<br/>integration branch (protected)"]
    D -->|Pull request + CI 'validate' must pass<br/>no direct push, no force push| M["main<br/>PROTECTED release branch"]
    M -->|tag vX.Y.Z| T[["Release tag"]]
    H["hotfix/* (optional)"] -->|Pull request + CI| M
    H -.->|back-merge| D
    X["Direct push to main"] -. "rejected (GH013)" .-> M
```

## Original-to-output data flow

```mermaid
flowchart LR
    O["data/original/practice-data.csv<br/>never edited"] -->|copy| W["data/working/practice-data.working.csv"]
    W -->|scripts/validate.py in CI| V{"Valid?"}
    V -->|yes| OK["PR may merge"]
    V -->|no| BLOCK["CI fails, merge blocked<br/>problems reported, nothing auto-fixed"]
    OK --> LOG["validation/validation-results.csv<br/>+ validation/evidence/"]
    BLOCK --> LOG
```