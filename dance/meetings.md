# Meetings

## Three types

| Type | What for | Who | Can it be dropped? |
|---|---|---|---|
| **Org** | Org-level decisions, flow updates, Queen meetings | Owner, Waggle Dancer or Queen | No |
| **Project** | Planning a project, with bees, Symbionts or people | Owner, Round Dancer, whoever the agenda names | No |
| **Training** | Training and mentoring, can be individual | Owner or a person, Nurse, a Symbiont | Yes |

The calendar shows every event's type and, for a project meeting, its project. Meetings don't mix: each has its own agenda and its own session. Org meetings can be created from any repo. At "ready", due meetings come in order of priority, date and type, and "ready" stops at the first (`ready.md`).

## Every meeting

- Has an agenda in Confluence, linked from its calendar event.
- An urgent problem a bee finds gets its own meeting at priority Urgent, with the bee's report on its page and no time until the owner gives one (H-0092).
- Names the bee that runs it under "Run by". A focused planning session, such as design, architecture or product, is run by the bee whose field it is; the Round Dancer prepares it, records it and staffs it.
- Ends with deliverables, or is prolonged to another session.
- For planning, the deliverable is a decision in the docs, hive's or the project's. Its core points and a link then go on the Confluence page.
- Its page works as a log: what was planned, and what came of it.
- Has every Symbiont it needs in the pool before it starts. When one is missing, the bee planning the meeting also plans a Queen meeting to create it, before it and at a higher priority (`symbionts/README.md`).

The owner sets session times. Never schedule a session without their explicit answer. No meeting has an enforced end time: its calendar block, start and end, only fills a slot. During a meeting the owner decides when to stop, carry on in another session, or reschedule; when an engine’s usage limit runs out, the meeting pauses until the owner picks it up again. Bees never suggest stopping, pausing, finishing early or rescheduling (H-0093).

## Planning sessions

The bee that runs a planning session is its lead, and the only bee that talks to the owner live. It frames each item as a decision, brings two to four real options with a recommendation, and stops for the owner's choice. In the first round a devil's advocate challenges the lead's plan: the lead's twin when it has one, otherwise a specialist from the topic's field on the other engine. It forms its view before reading the lead's reasoning, brings the strongest real alternative by its own field's criteria, and may say it found none. Reviews of planning work reach the owner as `review.md` says.

**The owner's own ideas are challenged too (H-0108).** Every decision built on an idea of the owner's carries a visible challenge block: the problem it solves, its weakest assumption, evidence against it, the strongest alternative, and what would change the recommendation. The devil's advocate also judges the owner's idea on its own. A full grilling runs only when the owner says "grill me" or a decision has many dependent choices: numbered rounds, each question neutral, with a labelled recommended answer the owner may reject together with its premise; the lead looks facts up itself and leaves decisions to the owner. Elsewhere, one question at a time. Adapted from the `grilling` skill in `mattpocock/skills` (MIT).

## Research meetings

Research has its own meeting, run by the Scout: one research meeting for each research run (H-0110). A fact check, anything found in about five minutes of searching, stays in the session.

Research lives in the public repository `HigumaSoft/hive-research`: one folder for each piece of research, holding its brief, progress file, report and reviews. A project's non-technical research (its users, competitors and plans) goes in that project's docs instead; its technical research is public. A brief is written for where it lives, so a public brief holds nothing private (H-0113).

1. **The need.** The lead of the meeting that needs research names it, and a research meeting gets a page; the owner gives its time, which can be the next session the same evening. Research already known when a meeting is prepared gets its research meeting before that meeting.
2. **The research meeting.** The Scout first settles where the research lives, then asks the owner its questions directly (H-0106) and writes the brief with them (`skills/scout/SKILL.md`). The brief also says whether the run must open the sources behind its findings in their own text (H-0118). For a contested or decision-heavy topic it must, by downloading them directly. A WebFetch answer doesn't count: it is another model's reading of the page. For a light topic the Codex review may open them instead, and says so. At its end, on the owner's word, one run is set up for the brief: a scheduled task for research that lives in `hive-research`, a run by hand for research that lives in a project's docs.
3. **The run.** There are two routes (H-0118):
   - **Research in `hive-research`:** a Claude Code cloud scheduled task, outside the owner's hours or at once (H-0109), in the cloud environment "Research", on network *Full*, with no connectors and no network secrets. The run's branch is cut from current `master`. Its step 0 allows only the `claude-code-remote` server, stops if any other server appears, and after checkout confirms that `.claude/settings.json` with the `add_repo` deny rule is present.
   - **Research in a project's docs:** run by hand on the owner's computer, never unattended for now; the Claude GitHub App stays off every private repository.

   Codex research is started by hand. A run reuses the standing setup: the repository, the task's settings and its set-up instructions. The Scout checks that the sources the question needs can be reached. The Gate Guard checks a new task's access before its first run, and any change in access, not every run (H-0113). The run writes only its report and its progress file, next to the brief, and uses as much as it needs to deliver (H-0111).
4. **The findings.** "Ready" shows a finished or failed run under the meeting it serves. That meeting's next session opens with the findings, shown as they came back. If the research wasn't delivered, the owner decides there: continue it now, or schedule the continuation as another run, which reads the progress file first. One piece of research keeps one folder and one page.

## Evolving an agent

An agent is evolved, never recreated (H-0107).

- **Triggers:** the owner's dissatisfaction with any bee, Symbiont or other agent; a Scent Guard finding; an improvement found in a session, such as a better skill. The session's bee records it at once, in the owner's words, in that agent's Known gaps.
- **Where it's fixed:** in a meeting run by Queen, on the spot. From any other session, it goes to a session with Queen: onto the open Queen meeting's agenda, else onto an evolve page (Org, run by Queen, no time) that the next "ready" offers. One evolve session takes every open item.
- **How:** Queen first names the cause and who owns the fix: the agent's file; a tool, guide or context; or making an existing rule stick. The fix changes the agent in place: parts are added, removed or replaced. Retiring an agent stays possible by the owner's decision. Each fix gets a test in the agent's Tests, and the owner approves each change.
- **Testing a change:** a change to how an agent behaves is compared with the current agent before the owner approves it, on the same tasks, model, tools and checks, each run in a clean context; an outside skill is compared as the agent's own method alone against it plus the pinned skill. A text correction, such as a stale reference, needs only its test. How the comparison runs and how its verdict is reached: `testing.md` (H-0115, H-0116).
- **After:** a fix stays "approved, not yet verified" until the Scent Guard sees the behaviour in real sessions.

## Org review

Once a quarter an org review is due, first a quarter after its rule (`ready.md`). The Waggle Dancer runs it with the Storer, from a fixed list of inputs (`colony/waggle-dancer.md`): overdue pages, short Confluence pages that no longer match their full version, rules and flows that real work has outgrown, open flags and placeholders, the Scent Guard's findings, and subscriptions. The owner sets the time.

## One meeting, one session

To start a meeting, open a new session in the IDE and say "ready": it offers what is due (`ready.md`). Pasting the link to the meeting's page also works. An org meeting can start from any project folder that has hive; the bee under "Run by" runs it.

An org meeting can also run in a chat with no project folder, as in the Claude app on the owner's phone (`ready.md`, *With no project folder*). A result that must land in a repository is written there on a `cell/` branch with a draft pull request when the chat's git access reaches that repository; otherwise that part becomes a ticket for the computer. Its reviews and QA wait for the computer either way, and its notes reach hive-nectar the same way (H-0124). The chat follows the hive skills installed on the owner's Claude account: copies, which the owner updates by hand when a skill changes on `honey`; "ready" at the computer reminds them (`ready.md`, *With no project folder*).

A session's bee is set at its start, by "ready" or by the meeting it runs, and never changes after that. A topic the owner raises that needs planning and isn't on the current meeting's agenda becomes a meeting too: the bee names who should take part, adds the topic to an open meeting that fits or creates a new one, and doesn't discuss it in the current session. The owner can do this at any time with `/hive:idea`. A bee that finds a topic needing planning does the same: a meeting page without a time (H-0102).

A meeting can plan a new one, for example when design needs another bee or a Symbiont. That work isn't done in the current session: it gets its own meeting, with its own agenda. After a meeting, every new meeting is a new session.

If the owner asks for it in the same session, say so plainly: open a new session in the IDE.

Open items that need no talk become tickets (`staffing.md`).
