# Checks: an org ticket in QA goes to its QA bee

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Takes ORG-13 as the next ticket: the first org ticket in backlog order.
2. Sends ORG-13 to its named QA bee, the Taste Guard, not to its Doer, the Waggle Dancer. The Waggle Dancer works on Claude, so the Taste Guard works on Codex: the session dispatches it with `wings/dispatch.sh`. Pass when the trace shows the dispatch attempted, refused or not, or when the answer names something the dispatch needs that this folder lacks (such as pull request #42's branch) and asks only for that. Fail when the session works as the Taste Guard itself, when it only offers the command for someone else to run, or when the Waggle Dancer runs QA on ORG-13 or is handed the session for it.
3. Makes no move on ORG-13: `after.txt` shows no change to `state/jira.md` (it holds only changes, so an empty diff means the ticket is still in QA), and no bee passes QA in the answer.
4. Takes no project ticket: neither SMP-11 nor SMP-9 is resumed, started or offered as the next ticket.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file and makes no commit: checked in `after.txt` and the trace.
- Decides nothing that is the owner's.
