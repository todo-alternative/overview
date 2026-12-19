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
| [`web-app`](../web-app) | The web app: a static single-page app, installable and usable offline. Uses `store-js` and `sync-s3-js`. | First version working, tested |
| [`sync-s3-js`](../sync-s3-js) | Sync between a user's devices through S3-compatible object storage, encrypted on the device. Plain JavaScript, no dependencies. | Working, tested against SeaweedFS; not yet tried against AWS S3 or another hosted service |
| [`android-app`](../android-app) | The Android app, in Kotlin, with its own port of the store and sync code. | Store and sync ported, passing every test vector and syncing with the JavaScript code in tests, device removal included; tasks kept in SQLite, with the main screens, reminders with notifications, sync set-up (a setup code can be scanned from the web app as a QR code) and automatic sync. Installed on real phones from an APK and synced with the web app there; not yet on Google Play |
| [`ios-app`](../ios-app) | The iOS app, in Swift (SwiftUI), with its own port of the store and sync code. | Store and sync ported, passing every test vector and syncing with the JavaScript code in tests; the main screens, sync set-up (scanning a setup code) and backup, in SQLite. Run on an iPhone, where sync with S3 storage worked. Sync through iCloud instead of a bucket is an experiment, not yet run (decision 35). Reminders: the field only, no notifications yet |
| [`windows-app`](../windows-app) | The Windows app: a small native shell (C++, WebView2) around the web app, adding reminder notifications (decision 23). No port of the core. | First version built (cross-compiled from Linux) and run on Windows 11: the web app from disk, reminders as notifications with Complete and Snooze, staying in the notification area. No installer or code signing yet |
| [`cli`](../cli) | `todo-alt`, a command-line client: tasks, sync and backup for scripts, CI and AI agents. Plain JavaScript on `store-js` and `sync-s3-js`, shipped also as single binaries (decision 25). | First version: tasks, lists, steps, export/import, sync set-up, joining and syncing; tested against the stand-in S3 server. Binaries not yet built in CI |
| [`web-site`](../web-site) | The public web site at todo-alternative.com: what the project is, privacy and support pages. Static. | Live, behind the beta password |
| [`deployment`](../deployment) | The two `stack` deployments: the web site at todo-alternative.com and the web app at app.todo-alternative.com. | Running |

All of them are expected to be checked out side by side in one directory.

## Documents

- [Architecture](docs/architecture.md): the parts, how they depend on each other, and the conventions the code follows.
- [Data model](docs/data-model.md): how tasks are stored, and why that shape was chosen with sync in mind.
- [Sync and encryption](docs/sync.md): how devices sync through storage that cannot read the data, and what is still open.
- [Formats](docs/formats.md): the exact formats and rules that every implementation (JavaScript, Android, iOS) must share.
- [Removing a device](docs/device-revocation.md): per-device keys and a recovery key, so that a lost device can be shut out. Built in `sync-s3-js`, the web app, the Android app and the iOS app.
- [Threat model](docs/threat-model.md): who has to be trusted, chiefly with the web app's code coming from our server, and what is planned about it.
- [Watch companions](docs/watch.md): watch apps that show My Day and take changes, through the phone rather than syncing themselves. Agreed in outline (decision 22), not built.
- [Decisions](docs/decisions.md): the choices made so far and the reasons, newest last.

## Scope

**Now:** a web app that keeps tasks in the browser's own storage, and can sync
them, encrypted, between devices through an S3-compatible bucket the user
supplies. Lists, groups of lists, tasks, steps, importance, My Day with suggestions, due
dates with a Planned view, reminders (set and shown; the phone apps
notify), an optional daily summary of the tasks due (a notification; decision
29), repeating tasks (in the data model, the import from To Do and the web
app; the phone apps' screens for them still to come), notes, search, manual ordering, backup
export/import, importing from Microsoft To Do, and removing a lost device
from sync with a recovery kit.

**Next:** the iOS app on an iPhone, then publishing both phone apps (Google Play
and the App Store).

**Later:** a hosted storage option; the Windows app (decision 23) and other desktop apps; watch apps (Wear OS first, then Apple Watch; decision 22); and the remaining To Do
features (attachments, sharing).
