# Testing a change

A change to how a bee behaves is compared with today's bee before the owner approves it (H-0115, H-0116). The method is adapted, in hive's words, from the evaluation method of Anthropic's `skill-creator` (anthropics/skills, `skills/skill-creator` at 6e83444, Apache-2.0).

## What is compared

- **A change to a bee:** today's bee (hive at `honey`) against the changed bee (its `cell/` branch).
- **An outside skill:** the bee's own method against the method plus the pinned skill.
- **A text correction,** such as a stale reference: only its own test, once, on the changed bee.

## The test set

A bee's test cases live in `skills/<key>/tests/<case>/`, one folder per case:

- `case.md`: the situation, what the owner says, and the checks. Each check is named and can be decided from the output alone.
- `state/`: the world as the bee finds it: calendar events, page statuses, tickets, reports, files. Made up for the test, never copied from a project: hive is public.

The starting set is the Tests in the bee's `colony/` file. Each fix adds its own test (H-0107), and its case folder comes with it.

## The checks

1. **Quality:** the case's own checks.
2. **Role:** the bee's *Never* and *Ask the owner first* lines, checked on every case.
3. **The owner's review:** which output the owner prefers, what they would have to rework, and the minutes it took.
4. **Usage:** tokens and minutes per run.

## How a comparison runs

1. **Cases first.** Queen writes or updates the cases before anything runs. The Taste Guard checks that every check can fail; a check both versions always pass tells nothing and is marked as such.
2. **Runs.** Each version runs every case three times, each run in a clean context: a throwaway project folder holding hive at that version, the case's `state/` and nothing else, on the same model, effort and tools, with no connectors, no network and no push. A Claude bee runs with `claude -p`, the hive plugin from that folder and `--output-format json` for usage; a Codex bee runs with the prompt `wings/dispatch.sh` builds. A run's first step lists its tools and stops if any connector is present.
3. **Grading.** A grader on the other engine reads each output without knowing its version, labelled A or B. It marks every check pass or fail with the evidence quoted, and flags any check that is too weak to fail.
4. **The owner's review.** The owner sees A against B, blind, for the new case and for any case where the versions' results differ. Nothing else.
5. **Records.** Outputs, grades and usage go to hive-nectar `reviews/<branch>.test/`. A summary table goes in the pull request and the bee's Known gap.

## The verdict

- **Better:** the new case passes in all three runs of the changed bee; every check today's bee passes in at least two runs of three still does; no new role failure; the owner prefers the change or calls it equal; usage up by no more than a quarter.
- **Worse:** a new role failure, or the owner prefers today's bee.
- **Inconclusive:** anything else, a small or mixed result. The owner decides: adopt anyway, rework, or drop.

The owner approves each change after seeing the verdict. It stays "approved, not yet verified" until the Scent Guard sees it hold in real sessions (H-0107).

No programme runs every bee on both engines automatically: a comparison runs when a change is made.
