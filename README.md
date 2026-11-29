# todo-alternative: overview

todo-alternative is a personal task manager, modelled on Microsoft To Do, whose
data does not depend on anyone's central service. It is being built because
To Do is being retired, and so that the same thing cannot happen to its
replacement.

This repository holds the system-level notes: what the pieces are, how they fit,
and why. Read these before changing how data is stored or how the repositories
depend on each other. Each code repository has its own README for how to run and
test it.

## Repositories

| Repository | What it is | State |
| --- | --- | --- |
| `overview` | These notes | |
| [`store-js`](../store-js) | The data layer: mergeable records, storage backends, and the task/list/step model. Plain JavaScript, no dependencies, runs in browsers and Node. | Working, tested |
| [`web-app`](../web-app) | The web app: a static single-page app, installable and usable offline. Uses `store-js`. | First version working, tested |
| [`sync-s3-js`](../sync-s3-js) | Sync between a user's devices through S3-compatible object storage, with the data encrypted. | Not started |

All four are expected to be checked out side by side in one directory.

## Documents

- [Architecture](docs/architecture.md): the parts, how they depend on each other, and the conventions the code follows.
- [Data model](docs/data-model.md): how tasks are stored, and why that shape was chosen with sync in mind.
- [Sync notes](docs/sync-notes.md): where sync and encryption are headed. Early thinking and open questions, not a design.
- [Decisions](docs/decisions.md): the choices made so far and the reasons, newest last.

## Scope

**Now:** a web app that keeps tasks in the browser's own storage. Lists, tasks,
steps, importance, My Day, due dates with a Planned view, notes, search, manual
ordering, and backup export/import.

**Later:** sync across devices, encryption, key handling and device onboarding;
native mobile and desktop apps; and the remaining To Do features (reminders,
recurring tasks, list groups, attachments, sharing).
