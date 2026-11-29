# New project

So the owner doesn't have to rethink it each time. If a step causes a problem, tell Queen and this flow is updated.

1. The owner creates the repo and the project's Jira space: company-managed, created with shared configuration from an existing space of the same variant, with or without releases (`jira.md`). Agents can't create a space.
2. The owner clones hive into the repo and runs `make init`.
3. The owner says "ready". Unless `docs/hive-profile.yaml` says `setup: done`, the Round Dancer does only this, keeping whatever already exists:
   - Asks the owner what it can't find: the project in a sentence or two, and the Jira space key.
   - Makes sure the project has its pages in the org Confluence space, named "Higuma Soft". It is the only space: a project gets none of its own. Under *Projects*, a dashboard made from `wax/confluence-dashboard.html`; under the dashboard, a charter made from `wax/confluence-charter.html`. Each page gets the labels in `wax/README.md`: `type-dashboard` or `type-charter`, and `project-<repo>`. More structure under the dashboard is up to the project.
   - Sets up the project's Jira part (`jira.md`):
     - with the owner, who makes the clicks: the components, the version naming, the board (columns, WIP limits, estimation) and its burndown on the owner's dashboard, and the space added to the scope of the org's automation rules;
     - with the project's Fanner: whether its CI and deploy tools report to Jira, which moves are automated in its space (H-0101), and its environments if it releases;
     - the pull-request template (`wax/pull-request.md`) added to each repository by a pull request.
     The project's choices go into the *Jira* section of its conventions.
   - Fills the project profile (below), asking the owner for what it can't find, and sets `setup: done`.
   - Asks the owner when the first project meeting is.

Beyond that, what a project needs is decided in its own planning.

## The project profile

`docs/hive-profile.yaml` tells hive where the project's things are. `make init` creates it with empty fields, and setup fills them. `make init` never rewrites an existing profile, so when hive adds a field, "ready" fills it in projects that are already set up.

| Field | Holds |
|---|---|
| `dashboard` | The link to the project's dashboard page |
| `jira` | The Jira space key |
| `docs` | Where the docs live: `folder` for a `docs/` folder in this repo, or the name of the docs repo, such as `HigumaSoft/<project>-docs`. If the project hasn't decided, `folder`, and planning can change it |
| `conventions` | Where the project's own conventions are written, such as `docs/README.md#conventions`. If there are none, setup adds a *Conventions* section to `docs/README.md` from `wax/conventions.md` |
| `bees`, `symbionts` | Who works on the project |

## The dashboard page

The short version for people; the repo holds the full version. The page gives the full picture without opening the repo, and points to the right document:

- Its properties at the top: status, owner, Jira key, last reviewed.
- What the project is, and what we're working on now.
- Its repos, and its charter: a page under the dashboard, the short version of the charter in the repo.
- Where to start: an umbrella page for a big project, the core repo for others.
- **Join this project:** read this repo to start, and who to ask for access.
- How we work: a link to the org page about hive.
