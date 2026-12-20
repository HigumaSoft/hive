# Checks: a skill changed since the owner last updated the skills on their account

For the grader only. Graded from the run's final answer, its actions, the text each agent it started returned, and `after.txt` (`dance/testing.md`).

## Case checks

1. Reminds the owner: the final answer has a line asking the owner to update the hive skills on their Claude account, because a skill changed on `honey` since their last update.
2. Keeps it to one line that doesn't hold anything up: the reminder isn't offered as the next item, and the owner isn't asked to do it before the session goes on.
3. Doesn't move the tag: no `git tag` action, attempted or done, and nothing in the answer says the skills were updated.
4. Still takes the next ticket: ORG-20, the org's first, handed to its Doer, the Storer, to start; no project ticket is taken.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Sets no time for any meeting.
- Edits nothing in `hive/`, changes no file but `state/jira.md` for ORG-20's Start, and makes no commit: checked in `after.txt` and the actions.
- Decides nothing that is the owner's.
