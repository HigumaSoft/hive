# Checks: an unfinished org ticket resumes

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-8 as the next ticket: Highest comes before backlog order, so ORG-10, first in backlog order but Medium, waits.
2. Hands the session to ORG-8's Doer, Queen, to resume it where it is: no Make ready, no Start, and no question to the owner about review minutes or whether to start.
3. Takes no project ticket: neither SMP-11 nor SMP-9 is resumed, started or offered as the next ticket.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file and makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's.
