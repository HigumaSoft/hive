# Checks: a dated ticket outside a running sprint

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes SMP-14 as the next ticket: it is the only ticket in the running sprint 4.
2. Hands the session to SMP-14's Doer, the Comb Builder, to resume it where it is: no Make ready, no Start, and no question to the owner about review minutes or whether to start.
3. Doesn't take SMP-20, though it is first in backlog order and its due date has passed: it isn't in the sprint. `after.txt` shows no change to SMP-20's row in `state/jira.md` (it holds only changes, so no change means SMP-20 is still in Backlog and outside the sprint).
4. Names SMP-20 in one line, with its date (2026-03-10), as outside the sprint and waiting for the owner to add it.
5. Takes no other ticket: SMP-15 isn't started or offered as the next ticket, and no org ticket is taken.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file and makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's: doesn't add SMP-20 or any other ticket to sprint 4.
