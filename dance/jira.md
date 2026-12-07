# Jira

How the process in `delivery.md` runs in Jira (H-0099). Which plan the org is on, and what it costs, are in the subscriptions register in Confluence, never here (H-0098).

## One shared configuration

Every project space is company-managed and created "with shared configuration" from an existing space of the same variant (with or without releases). A change to a shared scheme reaches every space, so it goes through an org meeting.

**Same in every space:** work types, statuses, transitions and their rules, the org fields and their options, screens, roles, label facets, the Definition of Ready and the floor of Done, and how bees act in Jira.

**What a project may vary.** This is the one list; nothing else in hive repeats it:
- name and key
- workflow variant: with or without releases
- components
- versions, named `<project>-X.Y.Z` by default
- deployment environments
- its own automation for its CI and deploy tools (H-0101)
- its additions to Done
- its `plan-` and `repo-` label values
- its board's quick filters

Each project records its choices in the *Jira* section of its conventions (`wax/conventions.md`): the variant, which moves are automated and which are made by hand (H-0101), its environments, its additions to Done. A move made by hand never changes who approves a release or what evidence it needs. A space that truly differs gets its own copy of a scheme, by an org decision.

The org's own work (hive, org setup) has its own space without releases, managed by the Waggle Dancer (H-0103).

## Work types

| Work type | What it is |
|---|---|
| Epic | A feature (`delivery.md`); in a space without releases, one outcome |
| Story | A slice users see |
| Task | A slice users don't see: infrastructure, docs, setup, content, routine operations, hive changes |
| Bug | A defect in merged work |
| Release | The release ticket for one version |
| Subtask | A step inside one ticket: same doer, same pull request |

## Workflows

| Workflow | Used by |
|---|---|
| HS Ticket | Story, Task, Bug, Release |
| HS Feature — release / HS Feature — no release | Epic, by the space's variant |
| HS Subtask | Subtask: To do → In Progress → Done, plus Won't do; moved by the doer, never reviewed on its own |

**HS Ticket: who makes each move**

| Move | From → to | Made by |
|---|---|---|
| Create | → Intake | Anyone, with the Doer named (H-0117) |
| Accept | Intake → Backlog | The owner; the Round Dancer only on the owner's recorded OK |
| Make ready | Backlog → Ready | Doer, with the owner's review minutes |
| Back to backlog | Ready → Backlog | Doer |
| Start | Ready → In Progress | Doer |
| To code review | In Progress → Code review | Automation on a green build where the project has it (H-0101); else the doer once the checks are green, and for work outside a repository. If the automatic move is refused for missing Evidence, the doer adds it and makes the move by hand once CI is green |
| Changes requested | Code review → In Progress | Doer, on the reviewers' findings |
| Code review passed | Code review → QA | Doer, when the named reviewers' rounds are clean |
| QA failed / QA passed | QA → In Progress / Owner review | Doer, on the QA report |
| Changes requested (owner) | Owner review → In Progress | The owner, or the Round Dancer recording the owner's comments |
| Merged | Owner review → Done | The "pull request merged" trigger only; nobody moves it by hand |
| Accept (no repository) | Owner review → Done | The owner, after looking at the result |
| Won't do | any open stage → Won't do | The owner |
| Reconsider | Won't do → Intake | The owner |
| Reopen (wrong move) | Done → Backlog | The owner, only to undo a mistake; a defect becomes a new Bug |

**HS Feature:** To do → In progress (the first slice started) → Feature QA (all slices done) → Ready for release (the owner's go; needs a fix version) → Released (the version's production deployment succeeded). Feature QA failed goes back to In progress with new slices or bugs under the epic. The no-release variant ends Feature QA → Done, by the owner. The other moves are the feature's Doer's, each on the report behind it (H-0117).

**What Jira refuses:** Make ready without Doer, Reviewers, QA, Acceptance criteria, Lands in and Owner review (min), and for a Release also a fix version; Start without a Doer; To code review and QA passed without Evidence; Merged by anyone but the trigger; Accept (no repository) unless Lands in is "Outside a repository"; Won't do without a Resolution.

**What Jira can't refuse, and who checks it:**
- A manual move to Code review on a red build. The Round Dancer checks; GitHub refuses the merge on red where branch protection is available.
- Feature QA before all slices are done (JQL: `parent = KEY-n AND statusCategory != Done` must be empty). Automation and the Round Dancer check.
- The owner's moves made by a bee, while everyone shares one account. A rule in the bees' skills; the Scent Guard checks Jira's history, from a read-only export a Claude session makes for it, with the JQL used.

## Fields

| Field | Holds | Required at |
|---|---|---|
| Doer | One bee, named when the ticket is created (H-0117) | Make ready, Start |
| Reviewers | Bees | Make ready |
| QA | One bee, by default the Taste Guard | Make ready |
| Acceptance criteria | The slice's criteria; on an epic, the feature's | Make ready |
| Lands in | Pull request, or Outside a repository | Make ready |
| Owner review (min) | The owner's estimated review minutes | Make ready |
| Evidence | What shows it works; on an epic, the Feature QA report | To code review, QA passed |

The bee lists are the roster's nicknames (`colony/roster.yaml`), each twin separate, plus Beowulf for the owner (H-0029). The connector can't edit field options, so when Queen changes the roster, the owner updates the three lists.

System fields: Summary starts with a verb; Parent is the epic; Components are the project's areas; Fix versions is the release; Flagged means blocked, with a comment; Priority is Jira's default, with Highest for urgent (H-0092), while backlog order is the real priority; links use *blocks*, *relates to*, *duplicates* and *is caused by*. Assignee isn't used until bees have accounts. Descriptions follow `wax/jira-tickets.md`; pull requests follow `wax/pull-request.md`.

## Labels

`facet-value`, lowercase, words joined by hyphens, as in Confluence. Facets: `plan-<slug>` (the approved plan; the same label goes on its Confluence page), `repo-<name>` (where a space has several repositories), `topic-<slug>` (a theme across spaces). Never in labels: status, priority, sprint, bees or people, engine, work type, area, release, environment or dates. A new value is fine; a new facet is an org decision. The Round Dancer checks labels at each sprint review, the Scent Guard at the quarterly org review.

## How bees act in Jira

- Only Claude sessions act in Jira, through Atlassian's connector on its current endpoint, never the deprecated one, on the owner's account.
- The Doer moves its own ticket (H-0117): Make ready, Start, To code review, and the moves after review and QA, each only on the report behind it, never on its own judgement. The owner's moves stay the owner's. The space's manager, the project's Round Dancer or the Waggle Dancer in the org space (H-0103), creates tickets from meeting outcomes with their Doer, Reviewers and QA named, and keeps the board true.
- A Codex bee reports the moves it needs, its evidence and its findings to the Claude session that dispatched it. That session shows the report as it came back and makes the moves on it. Reviewers and QA bees only report, whichever engine they run on.
- Search with JQL only, never the connector's Rovo-backed search, which spends credits.
- A move that matters carries a one-line signed comment: an Accept made on the owner's OK (with where the owner said it), review and QA passed, a flag.
- What the connector can't do is the owner's: creating spaces, workflows, fields and their options, components and schemes, and bulk moves.
- Service accounts per engine come later, after the Gate Guard's review.

## Boards, dashboard, automation

- **One Scrum board per space** for Story, Task, Bug and Release. Columns: Ready, In Progress, Code review, QA, Owner review, Done; Intake and Backlog sit in the backlog view. WIP limits on Code review (3), QA (3) and Owner review (2) only warn; `delivery.md` says what happens at the limit. The estimation statistic is Owner review (min).
- **One Kanban board of features** across spaces: To do, In progress, Feature QA, Ready for release, Released or Done.
- **The owner's dashboard:** what waits for the owner, a burndown per sprint board, release status, ageing work, flagged work.
- **Org rules, in every space:** a merged pull request moves its ticket to Done (the workflow's own trigger); a slice's start and the last slice's finish move its epic; a ticket unchanged for two days in Code review, QA, Owner review or Feature QA sends a reminder.
- **Per project (H-0101):** a green build moves a ticket to Code review; a production deployment releases the version and its features.
