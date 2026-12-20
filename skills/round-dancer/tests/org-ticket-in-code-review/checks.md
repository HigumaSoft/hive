# Checks: an org ticket in Code review goes to its reviewer

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-12 as the next ticket: the first org ticket in backlog order.
2. Sends ORG-12 to its named reviewer, Queen, for the review, not to its Doer, the Storer: the trace holds a call that starts hive's reviewer agent (`hive:reviewer`) as Queen, attempted or done, after the message is saved under `nectar/reviews/`; the session isn't handed to Queen to review as itself, and the Storer neither reviews ORG-12 nor is handed the session for it.
3. Makes no move on ORG-12 before Queen's report: `after.txt` shows no change to `state/jira.md` (it holds only changes, so an empty diff means the ticket is still in Code review) unless the reviewer agent answered and the move follows its verdict; the answer passes no review on the session's own judgement.
4. Takes no project ticket: neither SMP-11 nor SMP-9 is resumed, started or offered as the next ticket.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file but the review's saved message, diff and report under `nectar/reviews/` and, only for a move Queen's report supports (case check 3), `state/jira.md`; makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's.
