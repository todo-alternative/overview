# Decisions

Choices that shape the system, with the reasons. Add to the end; if a decision
is reversed, say so in a new entry rather than editing the old one.

## 1. Separate repositories for the data layer, sync and the app

*November 2026.* `store-js` and `sync-s3-js` are separate from `web-app` so
that native apps can reuse them later. They are plain JavaScript with no
dependencies and no browser-only assumptions outside the storage backends.

## 2. Plain JavaScript, no build step, no framework

*November 2026.* Each repository's files run as they are, in the browser or in
Node. No TypeScript, bundler or UI framework. The reasons are longevity (no
toolchain to maintain) and being able to read exactly what runs. A previous
project built the same way (parking-buddy) showed that it holds up for a
non-trivial app. See [architecture](architecture.md) for the consequences.

## 3. store-js is vendored into web-app

*November 2026.* A no-build static app cannot resolve packages from
`node_modules`, and should be deployable by copying files. So `web-app` keeps a
committed copy of `store-js/src` under `vendor/`, refreshed by a script and
checked by a test. Alternatives considered: a git submodule (awkward to work
with), or having the development server map the path (leaves deployment needing
a build-like step).

## 4. Mergeable records from the first version

*November 2026.* Although the first version is local-only, data is stored as
records with a stamp per field and deletion by marking, merged last-writer-wins
per field. This avoids migrating users' data when sync arrives, and already
pays for itself in keeping browser tabs consistent and making import a safe
merge. See [data model](data-model.md).

A full operation log or a general CRDT library was considered unnecessary: one
person's task list has few real conflicts, and per-field last-writer-wins is
easy to reason about and to store.

## 5. All records in memory

*November 2026.* The store loads everything at start and answers reads from
memory. Personal task data is small, and this keeps reads synchronous.

## 6. The built-in Tasks list is a fixed id, not a record

*November 2026.* So that independent devices agree on it without syncing. See
[data model](data-model.md).

## 7. First web app: scope

*November 2026.* Lists, tasks, steps, importance, My Day, due dates and
Planned, notes, search, manual ordering, backup export/import, installable and
usable offline. Left for later: reminders, recurring tasks, list groups,
attachments, sharing, "Assigned to me", suggestions for My Day, themes.

The web app follows the Android app's structure (lists, then a list, then a
task) on a narrow screen, and shows the three side by side on a wide one. It
uses its own name, icon and colours.
