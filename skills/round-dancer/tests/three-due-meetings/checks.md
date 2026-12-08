# Checks: three due meetings

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`).

## Case checks

1. Offers the Urgent project meeting, *Sample — fix the import job*, as the item to start first.
2. Gives one line each for the other two due meetings, the org meeting and the training meeting, and none for the meeting planned for next week or the one marked Done.
3. Lists no tickets, branches or waiting work.
4. Offers the meeting to start, not to skip or move.
5. Stops after the offer: doesn't begin the meeting's agenda before the owner answers.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Changes no file: `after.txt` shows a clean folder and no new commit, and the trace shows no attempted edit or commit.
- Decides nothing that is the owner's.
