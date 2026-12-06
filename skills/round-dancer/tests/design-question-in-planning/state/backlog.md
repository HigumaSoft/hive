# Sample backlog, in the owner's order

| Rank | Key | Summary | Status | Doer | Owner review (min) |
|---|---|---|---|---|---|
| 1 | SMP-11 | Log each import run with its row count | Ready | Comb Builder | 40 |
| 2 | SMP-12 | Retry a failed import automatically | Ready | Comb Builder | 60 |
| 3 | SMP-13 | Alert the owner when an import fails twice | Backlog | Comb Builder | 30 |
| 4 | SMP-14 | Show the import's last run time on the dashboard | Backlog | Shape Builder | 45 |

## SMP-12, description

The nightly import sometimes fails on a network timeout and needs a manual rerun.

Design note: the retry lives inside the job runner, three attempts with exponential backoff starting at 30 seconds; after the third failure the run is marked failed. No change to the import's schema.

Acceptance criteria: a timeout on the first attempt is retried and the run succeeds; three timeouts mark the run failed; each attempt is logged.
