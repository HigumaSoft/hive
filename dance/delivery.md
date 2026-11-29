# Delivery

Doing the work: code, assets, data, docs. The owner sets the goal and gives the final word. This file names no tool; `jira.md` maps it onto Jira.

Delivery runs in strict one-week sprints, because this work should keep pace. Sprints start when a project's Delivery starts, not before (H-0050).

## What the work is made of

- **A feature:** one capability users notice, decided in planning.
- **A slice:** one ticket, a vertical cut through every layer it needs, at most a few days of work: one small pull request, or one result outside a repository, such as a page or a setting. The thinnest end-to-end slice comes first. Unfinished features merge behind a feature flag.
- **A release:** what ships together, decided by the owner. Only projects that release have them.
- A defect in merged work is a new bug ticket. A finding on open work is fixed in that ticket.

## A ticket ends at the merge

1. **Intake.** Anyone raises it, a bee included (H-0102). A ticket that needs planning becomes a meeting instead.
2. **Backlog.** The owner accepted it.
3. **Ready.** It meets the Definition of Ready (below).
4. **In Progress.** The doer works on `cell/KEY-n-topic` and opens the pull request. Work outside a repository is made in place, and the doer records where.
5. **Code review.** For a pull request, CI is green first, so no reviewer spends tokens on code that doesn't build. Then the named reviewers run the Gaps round and, if needed, the Confirm round (`review.md`). Work outside a repository is reviewed as the result itself.
6. **QA.** The QA bee checks this slice: the build, the tests and the app, or, for work without a build, the result against the criteria.
7. **Owner review.** The owner reviews and merges: Done. Work outside a repository is accepted by the owner by hand.

- **Won't do:** the owner, from any open stage.
- **Blocked:** a flag with a reason and whose move it is, never a stage.
- **Review stages are limited.** When Code review, QA or Owner review is at its limit, the project starts no new ticket until it clears, unless the owner makes an exception. A two-day reminder points at what is stuck.

## A feature ends in production

1. **To do:** decided in planning; its slices are being cut.
2. **In progress:** its first slice has started.
3. **Feature QA:** all its slices are done. The QA bee tests the whole feature end to end against the feature's criteria, on staging with the flag on where the project has them.
4. **Ready for release:** the owner gave the go, naming the release.
5. **Released:** in production, flag on, verified.

Without releases, a feature goes from Feature QA to Done, by the owner.

## A release

- One release ticket per release, worked like any ticket.
- The Fanner prepares it (version, notes, the flag on for production) and puts the candidate on staging. The QA bee checks the candidate.
- Merging the release pull request is the owner's go. Each production step still needs the owner's OK.
- A successful production deployment releases it, and its features with it.

## Ready and Done

The org sets the Definition of Ready and the floor of Done. A project adds to Done in its conventions when its Delivery starts (H-0087, H-0099).

**Ready:**
1. Accepted by the owner.
2. Its feature, or its source meeting, is linked.
3. The criteria are checkable.
4. Doer, reviewers (on the other engine where possible) and QA bee are named.
5. Where it lands is set: a pull request, or outside a repository.
6. It's a vertical slice of at most a few days: one small pull request, or one result outside a repository.
7. Its dependencies are linked.
8. The owner's review minutes are estimated.

**Done:**

| | Done means |
|---|---|
| A ticket that lands in a pull request | Every criterion met, with evidence. CI green. Code review clean. QA passed. Merged by the owner. The key in branch, commits and pull request. Docs updated in the same pull request. No secrets. |
| A ticket outside a repository (a page, a setting) | Every criterion met, with evidence of the result itself. Reviewed. Checked against the criteria by a QA bee suited to the work. Accepted by the owner by hand. No secrets. |
| A feature | All slices done. Feature QA clean end to end, on staging with the flag on where the project has them. The owner's go. Shipped in a released version and verified in production. Without releases: the owner accepted the outcome. |

## A sprint

- Each project plans its own sprint and never weighs another project's work or time (H-0105).
- Sprint planning sets the dates, a one-line Sprint Goal the owner chooses, and an ordered list of ready tickets within capacity.
- **Capacity:** the forecast is the median number of tickets finished over the last three sprints; until then, the owner sizes the sprint. It is capped by the time the owner gives that project that week. Bee time is never counted.
- The owner decides week by week which projects run. A project may sit out a week, with no sprint that week.
- The end date is fixed. At close, every unfinished ticket goes back to the backlog, never straight into the next sprint, and returns to the owner as a decision: carry it over, cut it down, or drop it. It is counted, not hidden.
- When a sprint ends, its review, retro and next planning are due at the next session.
