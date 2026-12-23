# Architecture

## The parts

```
  web-app  (static files: HTML, CSS, ES modules)
     |
     |  imports both libraries, via copies in web-app/vendor/
     v
  store-js                               sync-s3-js
     TodoStore   tasks, lists, steps,       AutoSync    when to sync
        |        the views                  SyncEngine  pull, push, compact
     Replica     records, stamps,   <---->  crypto      encryption
        |        merging, outbox            S3Client    object storage
     Backend     IndexedDB / memory              |
                                                 v
                                        the user's S3-compatible bucket
```

`sync-s3-js` does not import `store-js`. It is handed a Replica and uses a
handful of its methods (`outbox`, `acknowledge`, `mergeDurably`, `stored`,
`publishAll`, `getMeta`/`setMeta`), so either can be replaced.

The split inside `store-js` is the important one:

- **Replica** knows nothing about tasks. It holds records, stamps every write,
  merges records from elsewhere, tells listeners what changed, and keeps an
  outbox of what has changed locally. Sync attaches here and does not know
  what a task is.
- **TodoStore** is the task manager's model, written against the Replica. All
  the rules that are not about pixels live here ("My Day empties overnight",
  "Planned is sorted by due date", "a new task goes to the top"), so that a
  future mobile or desktop app gets the same behaviour by using the same code.
- **Backends** persist records. The contract is five methods, documented in
  `store-js/src/backends/memory.js`.

The web app is a thin layer over TodoStore: it renders what the store returns
and calls store methods in response to input. It keeps no task data of its own.

## Local-first

The app reads and writes only local storage. There is no server, and the app
works with no network once loaded (a service worker caches its files). Sync is
an addition running beside the app, not something the app waits on: every
action completes locally first, and is uploaded when possible. See
[sync and encryption](sync.md).

All records are held in memory while the app runs. A heavy personal user has
hundreds to low thousands of tasks, which is a few hundred kilobytes. This keeps
every read synchronous and the code simple. If that assumption ever fails, the
place to change is inside Replica and TodoStore's index, not their interfaces.

## No build step

The code is plain JavaScript in ES modules, with no TypeScript, bundler or
framework. A repository's files are what the browser runs. This was chosen for
longevity and transparency: there is no toolchain to rot, and the project's
whole reason for existing is to outlive things.

What this means in practice:

- **Dependencies between repositories are vendored.** The web app imports
  `@todo-alternative/store` and `@todo-alternative/sync-s3` through an import
  map that points at `vendor/`, which holds committed copies of each library's
  `src/`. `npm run vendor` in `web-app` refreshes the copies, and a test fails
  if they have drifted. `sync-s3-js` likewise keeps a copy of `store-js` for
  its tests. Always edit the library and re-vendor; never edit a copy. Each
  repository must be testable in CI on its own, without access to the
  others, which is why the copies are committed. Deployment tooling that
  assembles the site from the repositories could replace this later.
- **Node is used only for tooling**: a small static server, the tests, and
  scripts. Unit tests use Node's built-in runner and need no install. Browser
  tests use Playwright, the web app's only (development) dependency.
- **The UI is hand-written DOM**: static markup in `index.html`, and modules
  that build each region once and patch it when data changes (`js/dom.js` has
  the keyed list helper that makes this practical). If the UI outgrows this, a
  small no-build library is the next step, not a build pipeline.
- **Checks a bundler would do are tests instead**, such as the service worker's
  file list matching the files on disk.

## Browser storage: what to know

- Data is in IndexedDB, in a database named `todo-alternative`, per origin.
  Serving the app from a different host or port is a different, empty database.
- Browsers may evict a site's storage under disk pressure. The app asks for
  persistent storage (`navigator.storage.persist()`) after the user's first
  change. Whether it is granted is up to the browser.
- Safari is understood to delete script-writable storage for sites the user has
  not visited for seven days of browser use, unless the app is installed to the
  home screen. This should be verified on a real device before anyone relies on
  the web app on iOS without installing it.
- Without sync set up, **export is the only backup**. The app's "Your data"
  dialog exports and imports a JSON file. Import merges; see the data model.
- The sync configuration (the storage credentials, the current encryption
  secret, and which devices belong) is kept in the same database,
  unencrypted. The device's own private keys are there too, as keys the
  browser will use but not export. The recovery kit is not kept at all.
- Several tabs can be open at once. They share the database and notify each
  other over a BroadcastChannel.

## Testing

- `store-js`: unit tests for the clock, ordering keys, merging, and the task
  model, including convergence of replicas that exchange changes in different
  orders.
- `sync-s3-js`: request signing against the AWS documentation's examples,
  encryption, and the engine against an in-memory store and a stand-in S3
  server, including crash points, compaction and random multi-device runs.
- `web-app`: unit tests for the small pure modules and the no-build checks, and
  Playwright tests that drive the real page in Chromium (adding and editing,
  drag and drop by mouse and by touch, phone layout, two tabs, backup round trip, offline, and two
  browser profiles syncing through the stand-in S3 server).
- The page exposes `window.__todo` (the store) for the browser tests.
- `android-app`: the port of the core against every test vector, and against a
  real S3 server, including syncing with the JavaScript code itself (run by
  Node) so that each reads the other's objects.
- `ios-app`: the Swift port against every test vector, on Linux and macOS,
  syncing with the JavaScript code; the app and the Apple Watch app run in
  simulators in CI.
- `windows-app`: the shell's portable C++, a check that its copy of the web
  app is current, and the installer run on x64 and ARM64 Windows in CI.
- `cli`: the commands, syncing devices through the stand-in S3 server, and
  each built binary run through set-up, joining and syncing.

**One local S3 server for everything.** The tests that need a real server
read `S3_TEST_ENDPOINT` and its companions, in every repository. CI starts
SeaweedFS for them; on a development machine, `android-app/tools/test-s3.sh
start` runs the same server on port 9100 and keeps its data, and it serves
the JavaScript tests, the Kotlin tests, and trying sync by hand from the web
app (`http://localhost:9100`) and from the Android emulator
(`http://10.0.2.2:9100`, the emulator's name for the host). Each test run
works under a fresh prefix and deletes it afterwards, so tests and data
entered by hand can share the server.
