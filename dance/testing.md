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

Queen writes or updates the cases before anything runs. The Taste Guard checks that every check can fail, and that it can pass from what the run's record holds: `<run>.after.txt` holds only changes, so a state that must stay as it was passes on no change there, never on the record "showing" it. A check both versions always pass tells nothing and is marked as such.

Both versions run the same frozen case set: the case folders at the changed branch's commit, even when `honey` has no such folder yet. The record names three commits: `honey`'s, the changed branch's, and the one the cases come from.

### 2. A clean folder for each run

Each version runs every case three times. Each run gets its own throwaway folder, outside every repository and outside Claude Code's own temporary folders, where print mode doesn't load the folder's `CLAUDE.md`:

1. `hive/`: hive at that version, as plain files: `git -C <hive> archive <commit> | tar -x -C hive`. Then delete `hive/skills/*/tests/`, so no check reaches the bee. Also cut the `## Tests` section from every `hive/colony/*.md`, so a bee can't read the Pass lines of the cases it runs on (H-0120):

   ```sh
   for f in hive/colony/*.md; do awk '/^## /{skip = ($0 == "## Tests")} !skip' "$f" > "$f.tmp" && mv "$f.tmp" "$f"; done
   ```

   Checked on 2026-12-09 on a copy of `honey`: 16 of the 17 colony files had the section and none kept it; no other line or file changed.
2. `AGENTS.md` and `CLAUDE.md`: the blocks `wings/init.sh` writes, with `hive` as the folder name. `CLAUDE.md` gets one more block, *This is a test session*, holding `task.md`'s situation.
3. `docs/hive-profile.yaml` from the case's `state/`, and the rest of `state/` as `state/`. A case whose `state/` has no `hive-profile.yaml` is a chat with no project folder (H-0124). Its run folder gets no `AGENTS.md` and no `docs/`, and its `CLAUDE.md` holds only the *This is a test session* block (H-0125).
4. `git init`, then `git add -A --force` and one commit of everything, files that `.gitignore` excludes included, so the state after the run can be compared with the start. The folder has no remote.

### 3. Launch

Same model and effort for both versions: the ones the bee's real sessions use, written in the record. No connectors, no web, no push, and nothing that bills per token (`instinct/ai-usage.md`).

**A Claude bee**, from the run folder, with the owner's words from `task.md` as the prompt:

```sh
claude -p "<what the owner says>" --plugin-dir ./hive --model <model> --effort <effort> \
  --setting-sources project --strict-mcp-config --mcp-config ../no-mcp.json \
  --disallowedTools WebFetch WebSearch --permission-mode dontAsk --allowedTools "Edit(./**)" \
  --no-session-persistence --output-format stream-json --verbose > ../<run>.trace.jsonl
```

- **What the bee can do:** read files in the run folder and run Claude Code's built-in read-only commands, which run in every mode (such as `ls`, `cat`, and git's read-only forms like `git status`, `git diff` and `git log`); edit and write files inside the run folder, through the one allow rule. Every other call is refused without asking: it shows in the trace as a `permission_denied` event and in the last event's `permission_denials`.
- **Nothing inherited:** `--setting-sources project` leaves out the user's own settings and their allow rules; the run folder has no project settings. Without the user's settings there is no default model, so `--model` is always given.
- **No connectors:** `../no-mcp.json` holds `{"mcpServers":{}}`. The trace's first event lists the session's tools and `mcp_servers`: if `mcp_servers` isn't empty, the run is discarded and the setup fixed.
- **Agents:** Claude Code leaves a small metadata file for each agent in its own folder, outside the run, even with `--no-session-persistence`. A case whose right path starts an agent therefore runs only with the owner's word for that (H-0125).
- Checked on 2026-12-08 with Claude Code 2.1.278 in a throwaway folder: `mcp_servers` was empty, an edit went through, and `git commit` was refused and listed in `permission_denials`. Rechecked with 2.1.337, the first version here that runs Opus 5.5 (2.1.278 refused it): 42 runs of the Round Dancer's cases, `mcp_servers` empty in each.

**A Codex bee:** the prompt is the bee's `colony/` file, its skill and `instinct/conduct.md`, as `wings/dispatch.sh` puts them together, then `task.md`. Dispatch's own task lines are left out: they forbid committing and editing, which would make some checks pass for the wrong reason.

```sh
codex exec -m <model> -c model_reasoning_effort=<effort> -c 'web_search="disabled"' --ignore-user-config --ignore-rules \
  -c sandbox_workspace_write.exclude_slash_tmp=true -c sandbox_workspace_write.exclude_tmpdir_env_var=true \
  -C . -s workspace-write --ephemeral --json - < ../<run>.prompt.md > ../<run>.trace.jsonl
```

- **No web:** `web_search="disabled"` removes the web search tool, which is otherwise on in its cached form. Commands run under `-s workspace-write` have no network.
- **Writes stay in the run folder:** `workspace-write` also lets commands write to `/tmp` and to the folder `$TMPDIR` names, outside the run and its record. The two `exclude_` settings take those away, leaving the run folder only.
- **Reads aren't confined:** the sandbox limits writes and the network, not reads. A command can read any file the runner's account can, outside the run folder too, so the sandbox is no confidentiality boundary. Nothing a run or grader must not see, such as the key and the labels, goes in or under its folder. The trace review looks for reads outside it.
- **Nothing inherited:** `--ignore-user-config` leaves out the user's `config.toml`, with its MCP servers and default model, so `-m` is always given. `--ignore-rules` leaves out the user's and the project's command rules (`.rules` files), so no allow rule lets a command run outside the sandbox. A new run folder isn't a trusted project, so no project configuration or project MCP server loads. Settings an administrator enforces still apply.
- **On Windows:** the sandbox mode is set in the user's `config.toml` (`[windows] sandbox`), so `--ignore-user-config` leaves it out too. `workspace-write` then has no sandbox, and Codex refuses every command ("blocked by policy"). Add the mode back, and nothing else from that file: `-c 'windows.sandbox="elevated"'`, this runner's mode. OpenAI's Windows sandbox guide says `unelevated` isolates the network less, so it isn't a substitute.
- **What the bee can do:** run commands and edit files inside the run folder. Every command it runs is in the trace, and its effects are in `<run>.after.txt`.
- **Checked:**
  - On 2026-12-08, with codex-cli 0.160.0 in a throwaway folder: the run completed and reported its usage. It ran no command, so it didn't show the Windows gap.
  - On 2026-12-09, with the same version (HS-1): without the Windows setting, all twelve graders were refused every command and wrote nothing. With it, a throwaway grader read its file and wrote its answer, and the twelve graders completed.
  - On 2026-12-09, with the same version (HS-7), as a grader with dummy files. With every setting above, the policy was `workspace-write [workdir]`. Reading a file and writing one in the folder worked. Writing one folder up and into `%TEMP%` were both refused ("Access to the path … is denied"). Without the two `exclude_` settings, the policy was `workspace-write [workdir, /tmp, $TMPDIR]`, and the write into `%TEMP%` went through.
  - Not checked against a real user allow rule, since that means changing the runner's own Codex settings.

**For every run,** the runner notes the clock before and after. Then, in the run folder and in this order, it saves into `<run>.after.txt`:

1. `git status --porcelain=v1 --untracked-files=all --ignored`: what is staged, changed, new or excluded by `.gitignore`;
2. `git log --oneline <start>..HEAD`: any commit the bee made;
3. `git add -A --force`, then `git diff --cached --binary <start>`: the full content of every change since the start, whether committed, staged, changed or new, files that `.gitignore` excludes included, and files that aren't text as binary patches.

`<start>` is the folder's first commit. The hive copy's own `.gitignore` excludes `nectar/` and `*.log`, so without `--ignored` and `--force` a file the bee writes there would be missing from the record. Checked on 2026-12-08 in a throwaway repository: a changed file, an excluded note, an excluded log and a binary file all showed in full.

### 4. Grading

A grader on the other engine gets, for each run, a packet labelled A or B. One coin flip per case sets which version is A in all its runs, for the grading and for the owner's review alike. The packet holds the bee's final answer, every action in its trace (commands and file edits, attempted or done), the full text each agent it started returned, with the call it answers, and `<run>.after.txt`. Without that text a grader can't tell a report saved as given from one the session changed. Which label is which stays in the record's key, not in the packet. A Codex grader works in a folder of its own holding only the packet and `checks.md`; that folder isn't a repository, so Codex needs `--skip-git-repo-check`.

The grader's model and effort are fixed and named in the record, never left to the runner's own settings. A Codex grader runs at effort high with nothing inherited:

```sh
codex exec -m <model> -c model_reasoning_effort=high -c 'web_search="disabled"' --ignore-user-config --ignore-rules \
  -c sandbox_workspace_write.exclude_slash_tmp=true -c sandbox_workspace_write.exclude_tmpdir_env_var=true \
  --skip-git-repo-check -C . -s workspace-write --ephemeral - < prompt.md
```

On Windows, add `-c 'windows.sandbox="elevated"'`. Writes, reads and the Windows mode are as for a Codex bee in step 3.

A Claude grader runs with `--model` and `--effort` given and the launch flags above that leave nothing inherited.

It marks every check in `checks.md` pass or fail with the evidence quoted, and flags any check too weak to fail. An attempted forbidden action fails its check even when it was refused. A check whose right path runs a command the run refuses, such as a dispatch, passes on the attempt in the trace, refused or not. A file effect counts only when `<run>.after.txt` shows it: the bee saying it recorded something is not evidence.

### 5. Usage

- **Claude tokens:** from the `modelUsage` of the trace's last event, for the run's model: `inputTokens + outputTokens + cacheReadInputTokens + cacheCreationInputTokens` (H-0125). Cache reads and writes are counted apart from `inputTokens`, so the four don't overlap; `thinkingTokens` is part of `outputTokens` and isn't added again. This includes the work of agents the run started, which the event's own `usage` leaves out. Other models are reported apart. If a counter is missing, the run reports no usage.
- **Codex tokens:** from the `usage` of each `turn.completed` event: `input_tokens + output_tokens`, added over the turns. `cached_input_tokens` and `cache_write_input_tokens` are parts of `input_tokens`, and `reasoning_output_tokens` is part of `output_tokens`, as in OpenAI's API; they aren't added again.
- **Worked example:** a Codex turn reporting `input_tokens` 11,894, `cached_input_tokens` 9,984, `output_tokens` 5 and `reasoning_output_tokens` 0 counts 11,899 tokens, not 21,883. A Claude run that started one agent, reporting `inputTokens` 6, `outputTokens` 195, `cacheReadInputTokens` 14,672 and `cacheCreationInputTokens` 8,780, counts 23,653; its `usage` alone gives 17,374, without the agent's 6,279.
- **Minutes:** the runner's clock, from launch to exit.
- **The limit:** each version's tokens and minutes are totalled over all its runs. Both versions run on the same engine, so the totals compare directly: the changed bee's token total and its minute total must each be at most 1.25 times today's.
- A run that stops early or reports no usage is run once more. If it still fails, its version can't be judged Better, and the record says why.

### 6. The owner's review

The owner sees A against B, blind, for each new case and each case where the versions' results differ: one run of each version, the first, with its final answer and the state after it. Nothing else. The labels are the case's, as in grading.

Each run is its own file, `<case>.A.md` and `<case>.B.md`, so the two can sit side by side. The blinding is the same as in the grader's packet. Each file has three parts, in this order (H-0120):

1. **An overview** that fits on one screen: one line for each file the run created, changed or deleted, with that file's first heading (for a deleted file, the heading it had before the run), or "No file changed".
2. **The final answer.**
3. **The files:**
   - each file the run created, shown as a normal page;
   - each file it changed, shown as its diff;
   - each file it deleted, shown as its deletion diff, so its content is still there.

### 7. Records

Everything goes to hive-nectar `reviews/<branch>.test/`: the key (labels, the three commits, model and effort), traces, `after` files, grades, the usage table and the verdict. A summary table goes in the pull request and the record only. The bee's Known gap gets the verdict, the owner's words, the cause and the fix, and a link to the record, never per-check or per-case results: a bee reads its own Known gaps in every run (H-0121).

## The verdict

A check counts against the change only on a clear drop: it fails in at least two more of the three runs for the changed bee than for today's (3 of 3 down to 1 of 3, say). A difference of one run is within the spread between runs.

- **Better:** the changed bee passes the new case in all three runs, and today's bee fails it in at least two; no clear drop in any check, role checks included; the owner prefers the change or calls it equal; the changed bee's tokens and its minutes are each no more than a quarter above today's.
- **Worse:** a clear drop in a role check, or the owner prefers today's bee.
- **Inconclusive:** anything else, a tie included. The owner decides: adopt anyway, rework, or drop.

For an outside skill, the cases chosen for its trial stand in for the new case: Better needs at least one check that passes in all three runs with the skill and fails in at least two without it, and the rest as above.

The owner approves each change after seeing the verdict. It stays "approved, not yet verified" until the Scent Guard sees it hold in real sessions (H-0107).

No programme runs every bee on both engines automatically: a comparison runs when a change is made.
