Synthetic fixtures for validation only (no real data).
- empty.csv: zero-byte file -> expected FAIL (missing/empty input)
- violation.csv: RUN-9002 has negative duration_seconds -> expected FAIL (constraint violation)
Note: CI validates only data/ files, so these fixtures never break the pipeline.
