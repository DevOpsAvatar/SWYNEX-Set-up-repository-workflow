# Input assumptions (written BEFORE any changes)

All data is **synthetic** practice data supplied by SWYNEX (`practice-data.csv`, 24 records, 5 fields).
`mock-input.json` holds the same 24 records in JSON and is used as a second input format.

| ID | Assumption / decision |
|----|-----------------------|
| A1 | Fields: `run_id`, `stage`, `status`, `duration_seconds`, `version`. All 5 are required on every row. |
| A2 | `run_id` is a text identifier of the form `RUN-NNNN`, must be unique, and is preserved as text. |
| A3 | Allowed values are taken from the supplied data (the dictionary does not list them): stage = received / processing / shipped / complete; status = open / pending / closed. |
| A4 | `version` has the form `Version N` (observed: Version 1-5). |
| A5 | `duration_seconds` is a non-negative whole number of **seconds** (observed range 6-94). |
| A6 | Missing values are **reported as errors**, never filled in or guessed. |
| A7 | `data/original/` is never edited; all changes happen in `data/working/`. |

## Observations (documented, not "fixed")
- Stage and status vary independently: e.g. RUN-0007, RUN-0015 and RUN-0019 are `complete` but `open`. No rule linking them is supplied, so none is enforced.
- The dictionary calls values "fictional practice value", so A3 is an inference and is listed as a limitation.

_Reviewed: workflow setup started._
