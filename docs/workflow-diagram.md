# Workflow diagram

## Branch workflow and protected release path

```mermaid
flowchart LR
    F["feature/*<br/>work happens here"] -->|Pull request| D["develop<br/>integration, light protection"]
    D -->|PR + CI 'validate' must pass| R["release/x.y.z<br/>stabilise"]
    R -->|PR + CI must pass<br/>no direct push, no force push| M["main<br/>PROTECTED release branch"]
    M -->|tag vX.Y.Z| T[["Release tag"]]
    H["hotfix/*"] -->|PR + CI| M
    H -.->|back-merge| D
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
