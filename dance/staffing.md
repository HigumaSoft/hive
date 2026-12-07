# Staffing

The owner doesn't pick bees. They talk to the Round Dancer or the Forager, and the work item says who works on it.

There are two kinds of work item. Planning happens in **meetings**, with the owner. Implementation and routine happen in **tickets**, which need little conversation. Every open item leaves a meeting as one or the other: another meeting if it needs the owner, a ticket if it doesn't.

- A ticket names its doer, reviewers and QA bee, in its fields (`jira.md`). A meeting page lists its participants.
- Any bee may raise a ticket for a finding outside its own work: it enters Intake and waits for the owner's acceptance. A topic that needs planning gets a meeting page without a time instead (H-0102).
- If a work item has no name yet, its manager picks a bee from `colony/roster.yaml` and writes the name on it. The owner can correct it.
- For an evaluation role, the manager sets the engine by balance between the engines. The Scent Guard and the Taste Guard are the exceptions: the manager first notes the engine of the bee judged or of the doer, then gives it the other one (H-0086).
- A session's bee is set at its start, by "ready" or by the meeting's "Run by", and never changes (H-0075). That bee reads its file in `colony/` and its skill, then works and signs as it. When it needs another bee's view, it asks for it as a separate piece of work (a review, a dispatched ticket, a Symbiont through Queen) and shows the answer as given; it never takes that bee's work over.
- A bee on Codex is dispatched with `wings/dispatch.sh`: a reviewer for a review round, a doer with `do`. A doer on Codex never commits: the manager reads its changes and its report in `nectar/work/`, then commits.
- A doer moves its own ticket in Jira (`jira.md`, H-0117): Make ready with the owner's review minutes, Start, To code review with its Evidence, and the moves after review and QA, each only on the report behind it, never on its own judgement. The Evidence goes in before its last push; if an automatic move is refused anyway, the doer adds what's missing and makes the move by hand once CI is green. It fills the pull-request template (`wax/pull-request.md`). A doer on Codex reports these to the session that dispatched it, which makes the moves.
- A bee that can't do the work asks Queen for a worker.
