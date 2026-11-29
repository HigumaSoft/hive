## Conventions

This project's own conventions. hive's rules cover the rest: this section adds to them and never contradicts them.

### Identifiers

| Thing | Format | Example |
|---|---|---|
| Jira project | key `<KEY>` | |
| Jira issue | `<KEY>-<n>` | |
| Decision | `<prefix>-<4 digits>`, one row in the project's decision log at `<path>` | |

### Jira

The choices `dance/jira.md` leaves to the project:

- Workflow variant: with or without releases.
- Moves automated by the project's CI and deploy tools, and moves made by hand (H-0101).
- Deployment environments, if it releases.
- Additions to the org's Definition of Done, when Delivery starts.

### Documents

- Formats: which format each kind of document uses.
- Where each kind of change goes.
- Anything else this project does its own way.
