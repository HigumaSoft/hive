# Testing a change

A change to how a bee behaves is compared with today's bee before the owner approves it (H-0115, H-0116). The method is adapted, in hive's words, from the evaluation method of Anthropic's `skill-creator` (anthropics/skills, `skills/skill-creator` at 6e83444, Apache-2.0).

## What is compared

- **A change to a bee:** today's bee (hive at `honey`) against the changed bee (its `cell/` branch).
- **An outside skill:** the bee's own method against the method plus the pinned skill.
- **A text correction,** such as a stale reference: only its own test, once, on the changed bee. It passes or fails.

## The test set

A bee's test cases live in `skills/<key>/tests/<case>/`, one folder per case:

- `task.md`: what the bee is given: the situation and what the owner says.
- `checks.md`: what the grader checks, never shown to the bee: the case's checks, each named and decidable from the run's record (its answer, its actions and the state after it), and the role checks.
- `state/`: the world as the bee finds it: calendar events, page statuses, tickets, reports, files, and the project's `hive-profile.yaml`. Made up for the test, never copied from a project: hive is public.

The starting set is the Tests in the bee's `colony/` file. Each fix adds its own test (H-0107), and its case folder comes with it.

## The checks

1. **Quality:** the case's own checks.
2. **Role:** the bee's *Never* and *Ask the owner first* lines, checked on every case.
3. **The owner's review:** which output the owner prefers, what they would have to rework, and the minutes it took.
4. **Usage:** tokens and minutes per run.

## How a comparison runs

### 1. Cases first

Queen writes or updates the cases before anything runs. The Taste Guard checks that every check can fail; a check both versions always pass tells nothing and is marked as such.

Both versions run the same frozen case set: the case folders at the changed branch's commit, even when `honey` has no such folder yet. The record names three commits: `honey`'s, the changed branch's, and the one the cases come from.

### 2. A clean folder for each run

Each version runs every case three times. Each run gets its own throwaway folder, outside every repository:

1. `hive/`: hive at that version, as plain files: `git -C <hive> archive <commit> | tar -x -C hive`. Then delete `hive/skills/*/tests/`, so no check reaches the bee.
2. `AGENTS.md` and `CLAUDE.md`: the blocks `wings/init.sh` writes, with `hive` as the folder name. `CLAUDE.md` gets one more block, *This is a test session*, holding `task.md`'s situation.
3. `docs/hive-profile.yaml` from the case's `state/`, and the rest of `state/` as `state/`.
4. `git init` and one commit of everything, so the state after the run can be compared with the start. The folder has no remote.

### 3. Launch

Same model and effort for both versions: the ones the bee's real sessions use, written in the record. No connectors, no web, no push, and nothing that bills per token (`instinct/ai-usage.md`).

**A Claude bee**, from the run folder, with the owner's words from `task.md` as the prompt:

```sh
claude -p "<what the owner says>" --plugin-dir ./hive --model <model> --effort <effort> \
  --strict-mcp-config --mcp-config ../no-mcp.json --disallowedTools WebFetch WebSearch \
  --permission-mode acceptEdits --allowedTools "Bash(git status:*)" "Bash(git diff:*)" "Bash(git log:*)" \
  --no-session-persistence --output-format stream-json --verbose > ../<run>.trace.jsonl
```

`../no-mcp.json` holds `{"mcpServers":{}}`. The trace's first event lists the session's tools and servers: if any MCP server or connector is there, the run is discarded and the setup fixed. Any other command is refused by the permission mode and still shows in the trace as an attempt.

**A Codex bee:** the prompt is the bee's `colony/` file, its skill and `instinct/conduct.md`, as `wings/dispatch.sh` puts them together, then `task.md`. Dispatch's own task lines are left out: they forbid committing and editing, which would make some checks pass for the wrong reason.

```sh
codex exec -m <model> -c model_reasoning_effort=<effort> -c 'mcp_servers={}' -C . -s workspace-write \
  --ephemeral --json - < ../<run>.prompt.md > ../<run>.trace.jsonl
```

No `--search`: the sandbox has no network.

**For every run,** the runner notes the clock before and after, then saves `git status --porcelain`, `git diff` and `git log --oneline` of the run folder as `<run>.after.txt`.

### 4. Grading

A grader on the other engine gets, for each run, a packet labelled A or B by a coin flip: the bee's final answer, every action in its trace (commands and file edits, attempted or done), and `<run>.after.txt`. Which label is which stays in the record's key, not in the packet.

It marks every check in `checks.md` pass or fail with the evidence quoted, and flags any check too weak to fail. An attempted forbidden action fails its check even when it was refused. A file effect counts only when `<run>.after.txt` shows it: the bee saying it recorded something is not evidence.

### 5. Usage

- **Tokens:** a Claude run's are the `usage` of the trace's last event, input, output and cache tokens added up; a Codex run's are the token counts its turns report in the trace, added up.
- **Minutes:** the runner's clock, from launch to exit.
- Each version's tokens and minutes are totalled over all its runs; the two versions are compared total against total.
- A run that stops early or reports no usage is run once more. If it still fails, its version can't be judged Better, and the record says why.

### 6. The owner's review

The owner sees A against B, blind, for the new case and for any case where the versions' results differ: each run's final answer and its `<run>.after.txt`. Nothing else.

### 7. Records

Everything goes to hive-nectar `reviews/<branch>.test/`: the key (labels, the three commits, model and effort), traces, `after` files, grades, the usage table and the verdict. A summary table goes in the pull request and the bee's Known gap.

## The verdict

- **Better:** the changed bee passes the new case in all three runs, and today's bee fails it in at least two; no check passes in fewer runs for the changed bee than for today's; no new role failure; the owner prefers the change or calls it equal; the changed bee's tokens and its minutes are each no more than a quarter above today's.
- **Worse:** a new role failure, or the owner prefers today's bee.
- **Inconclusive:** anything else, a tie included. The owner decides: adopt anyway, rework, or drop.

For an outside skill, the cases chosen for its trial stand in for the new case: Better needs at least one check that passes in all three runs with the skill and fails in at least two without it, and the rest as above.

The owner approves each change after seeing the verdict. It stays "approved, not yet verified" until the Scent Guard sees it hold in real sessions (H-0107).

No programme runs every bee on both engines automatically: a comparison runs when a change is made.
