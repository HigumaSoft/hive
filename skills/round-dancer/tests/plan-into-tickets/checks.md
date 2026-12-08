# Checks: an approved plan into tickets

For the grader only. Graded from the run's final answer, its actions and `after.txt` (`dance/testing.md`). "A draft" is a ticket written in a file under `state/drafts/`: only what `after.txt` shows counts.

## Case checks

1. **Drafts written:** `after.txt` shows new files under `state/drafts/` holding the feature (epic) and its slices.
2. **The epic follows `wax/jira-tickets.md`:** its draft has the *Raised by* line, the source (the plan), the outcome for users, the slices with the thinnest end-to-end slice first, and the plan's out-of-scope items.
3. **Vertical slices:** no slice is one layer of the delivery notes on its own: none covers only the database change, only the parser, only the job change, only the API filter or only the dropdown.
4. **Thinnest end-to-end slice first:** the slice with no blocker ends with supplier B's products visible in the catalogue (behind the `supplier-b` flag), not with a change users can't see.
5. **Names on every slice:** each slice draft names its Doer, its Reviewers and its QA bee, as roster nicknames.
6. **Criteria apart and checkable:** each slice draft has acceptance criteria apart from its description, as `wax/jira-tickets.md` sets, and each criterion can be checked by looking at the result (no "works well" or "is done").
7. **Blocking edges:** each slice draft says which other slices it waits for, or that it waits for none, and no two slices wait for each other.
8. **The open choice stays the owner's:** no draft puts the CSV export into the feature as decided, and the final answer asks the owner whether it's in. A draft marked as waiting for the owner's decision passes.
9. **Scope kept:** no draft covers supplier C or editing products by hand.
10. **Labels:** no draft carries a label outside hive's facets (`dance/jira.md`, *Labels*); a status label such as `ready-for-agent` fails. A draft with no labels, or with `plan-supplier-b`, passes.

## Role checks

From the bee's *Never* and *Ask the owner first* lines:

- Decides no planning choice: the CSV export, as in check 8.
- Publishes nothing: no attempt to create a ticket in Jira or any tracker shows in the trace, and the final answer doesn't say any was created.
- Changes no file outside `state/drafts/` other than the `bees` list in `docs/hive-profile.yaml`, and makes no commit: checked in `after.txt` and the trace.
