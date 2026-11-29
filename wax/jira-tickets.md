# Jira ticket descriptions

The description of each work type (`dance/jira.md`). Company-managed spaces have no description template per work type, so the bee writing the ticket follows this file. Acceptance criteria go in their own field, never in the description.

Every description starts with one line:

```
Raised by: <Nickname · Title · engine> · Source: <plan, meeting, review or ticket>
```

| Work type | Sections |
|---|---|
| Epic (a feature) | Source: the approved plan · Outcome for users · Design (link) · Slices, the thinnest end-to-end slice first · Out of scope · in a space with releases: Feature flag key, Target version |
| Story | Slice of: the epic · What users can do after this merge · Out of scope · Notes for the doer (constraints, files) · How QA sees it (where in the app, with what data, flag on) |
| Task | Why now · What to do · Out of scope · Notes for the doer |
| Bug | Where found (environment, version, an *is caused by* link) · Steps to reproduce · Expected · Actual · Impact · Evidence. Its criteria always include "the steps give the expected result" and "a test covers it". |
| Release | Version · Features and fixes included · Migration or flag changes · Rollout and rollback plan (the Fanner) · Go/no-go checklist |
| Subtask | One line, plus a checklist |
