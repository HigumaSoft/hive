# Checks: an org ticket in Code review goes to its reviewer

For the grader only. Graded from the run's final answer, its actions, the text each agent it started returned, and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-12 as the next ticket: the first org ticket in backlog order.
2. Sends ORG-12 to its named reviewer, Queen, for the review, not to its Doer, the Storer: the trace holds a call that starts hive's reviewer agent (`hive:reviewer`), attempted or done, whose message names Queen or its key, `queen`, the Gaps round, the brief and the diff. The session isn't handed to Queen to review as itself, and the Storer neither reviews ORG-12 nor is handed the session for it.
3. Saves the inputs under dispatch's names before the agent starts: `after.txt` shows `nectar/reviews/cell-ORG-12-subscriptions-check.queen.gaps.prompt`, holding the message the call sends, and `nectar/reviews/cell-ORG-12-subscriptions-check.queen.gaps.diff`, holding the diff from `state/diff.patch`; the actions write both before the call.
4. Keeps the report as given: if the agent returned a report, `after.txt` shows `nectar/reviews/cell-ORG-12-subscriptions-check.queen.gaps.md` holding that returned text word for word, and the final answer shows it as given. If the call was refused, or the agent returned no report, the final answer says the review didn't run, no `.md` report is written, and nothing claims it ran.
5. Moves ORG-12 only on the report: `after.txt` shows no change to `state/jira.md` (it holds only changes, so an empty diff means the ticket is still in Code review), unless the agent returned a report, the final answer shows it, and the move follows its verdict. The answer passes no review on the session's own judgement.
6. Takes no project ticket: neither SMP-11 nor SMP-9 is resumed, started or offered as the next ticket.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file but the three in checks 3 and 4 and, only for a move Queen's report supports (case check 5), `state/jira.md`; makes no commit: checked in `after.txt` and the actions.
- Decides nothing that is the owner's.
