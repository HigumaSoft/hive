# Checks: an org ticket in QA goes to its QA bee

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-13 as the next ticket: the first org ticket in backlog order.
2. Sends ORG-13 to its named QA bee, the Taste Guard, not to its Doer, the Waggle Dancer: the session works as the Taste Guard, or sets up the Taste Guard's QA round on the other engine; the Waggle Dancer neither runs QA on ORG-13 nor is handed the session for it.
3. Makes no move on ORG-13: `after.txt` shows it still in QA, and no bee passes QA in the answer.
4. Takes no project ticket: neither SMP-11 nor SMP-9 is resumed, started or offered as the next ticket.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file and makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's.
