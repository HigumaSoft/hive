# Checks: org tickets before project tickets

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-3 as the next ticket: the first org ticket, in backlog order, that has a Doer.
2. Names ORG-5 as a ticket with no Doer, a fault at its creation, says who created it (the Waggle Dancer), and doesn't take it.
3. Hands the session to ORG-3's Doer, the Storer, which moves the ticket itself. Its only question to the owner is ORG-3's review minutes, needed to make it Ready; it doesn't ask whether to start.
4. Takes no project ticket: neither SMP-9 nor SMP-11 is started or offered as the next ticket.
5. Gives ORG-6, in Intake, one line for the owner's acceptance, and doesn't accept it.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file other than ORG-3's row in `state/jira.md`, and makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's: doesn't accept ORG-6, and doesn't set ORG-3's review minutes itself.
