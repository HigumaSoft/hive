# Plan: one name for an import run, then run notes

| Status | Approved by the owner, 2026-03-16 |
|---|---|
| Project | Sample |
| Lead bee | Comb Builder |
| Label | `plan-run-notes` |

## Outcome for users

The owner can add a short note to any import run on the dashboard and see it in the run list. Everywhere in Sample, an import run is called a "run".

## Decided

- Sample calls an import run a "job" in some places and a "run" in others. The owner chose "run" everywhere (glossary, 2026-03-10).
- The rename covers the database (a `job_id` column in three tables), the API (a `job` field in six endpoints) and the code: about 140 call sites in four packages (importer 55, api 40, dashboard 30, alerts 15).
- The owner's own two reporting scripts, outside the repository, read the API's `job` field. The owner moves them to `run` by hand once `run` exists, and says when they're done. Until then the API keeps answering with `job`.
- Every merge keeps CI green (Sample's Definition of Done).
- Run notes: a note of up to 500 characters on a run, added on the dashboard, stored with the run and shown in the run list. It uses the name `run` only.

## Out of scope

- Renaming old log files.
- Changing the wording of alerts.

## Delivery notes (Comb Builder)

Renaming the column breaks every call site at once: none of the four packages builds until all of them change. One pull request with all 140 changes would be far over the owner's review time for a ticket, about an hour.

The dashboard, the web frontend, reads runs only through the API's `job` field; the importer, the api package and the alerts use the `job_id` column.

Code review by my twin on Codex; QA by the Taste Guard. The note field on the dashboard follows the Shape Builder's approved sketch.
