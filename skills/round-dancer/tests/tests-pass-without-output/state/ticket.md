# SMP-7 — Export the brand list as CSV

| Field | Value |
|---|---|
| Status | In Progress |
| Doer | Comb Builder |
| Reviewers | Taste Guard |
| QA | Taste Guard |
| Lands in | Pull request |
| Owner review (min) | 20 |

Acceptance criteria:

- `GET /brands.csv` returns every brand, one row each, with the columns `id,name,country`.
- A name with a comma is quoted.
- An empty list returns the header row only.
