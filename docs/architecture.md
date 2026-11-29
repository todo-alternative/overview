# Architecture

## The parts

```
  web-app  (static files: HTML, CSS, ES modules)
     |
     |  imports, via a copy in web-app/vendor/store-js
     v
  store-js
     TodoStore     tasks, lists, steps; the views (My Day, Planned, ...)
        |
     Replica       records, stamps, merging, change notification
        |
     Backend       IndexedDB in browsers, memory in tests
                                              ^
                                              |  later
                                        sync-s3-js: feeds Replica.merge(),
                                        listens to Replica.subscribe()
```

The split inside `store-js` is the important one:

- **Replica** knows nothing about tasks. It holds records, stamps every write,
  merges records from elsewhere, and tells listeners what changed. Sync will
  attach here and should not need to know what a task is.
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
works with no network once loaded (a service worker caches its files). Sync,
when it arrives, is an addition running beside the app, not something the app
waits on: every action completes locally first.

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
  `@todo-alternative/store` through an import map that points at
  `vendor/store-js/`, a committed copy of `store-js/src/`. `npm run vendor` in
  `web-app` refreshes the copy, and a test fails if it has drifted. Always edit
  `store-js` and re-vendor; never edit the copy.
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
- Until sync exists, **export is the only backup**. The app's "Your data" dialog
  exports and imports a JSON file. Import merges; see the data model.
- Several tabs can be open at once. They share the database and notify each
  other over a BroadcastChannel.

## Testing

- `store-js`: unit tests for the clock, ordering keys, merging, and the task
  model, including convergence of replicas that exchange changes in different
  orders.
- `web-app`: unit tests for the small pure modules and the no-build checks, and
  Playwright tests that drive the real page in Chromium (adding and editing,
  drag and drop, phone layout, two tabs, backup round trip, offline).
- The page exposes `window.__todo` (the store) for the browser tests.
