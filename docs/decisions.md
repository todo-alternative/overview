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

## 8. One shared secret protects a user's data

*November 2026.* Every device holds the same 32-byte secret, carried between
devices by the user as part of a setup code. The primary goal is that a breach
of the storage exposes nothing, and this achieves it with very little
machinery. The accepted cost is that one lost device cannot be revoked on its
own. See [sync and encryption](sync.md).

## 9. Sync is per-device append-only objects, with compaction

*November 2026.* Each device writes encrypted batches of changed records under
its own prefix; others list and merge them. Because records merge in any order,
the storage needs no locking, conditional writes or server-side logic. A device
occasionally replaces the history with one full copy. Deleted records are kept
for good. See [sync and encryption](sync.md).

The S3 client is written directly against the HTTP API (about 150 lines)
rather than using an SDK, in keeping with decision 2.

## 10. The web app syncs exactly as a native app would

*November 2026.* There is one sync mechanism, and the browser is a full
participant: it talks to the bucket directly, holds the credentials and the
secret, and is one device among the others. The cost is that the bucket must
be configured to accept cross-origin requests from wherever the web app is
served.

## 11. Importing from Microsoft To Do reads the web app's local database

*November 2026.* The import takes a dump of the IndexedDB database that the
To Do web app keeps in the browser, which the user produces by pasting a short
script into that page's developer console. The importer is
`store-js/src/import/mstodo.js`.

The alternatives were worse:

- **Microsoft's Graph API** (`/me/todo/lists`). For the personal account this
  was first tried on, on a custom-domain address, it returned only a "Flagged
  Emails" list although the To Do apps showed forty lists. It also does not
  expose My Day, manual ordering or list groups. An existing open-source
  exporter uses this API and so had the same result.
- **Outlook PST export.** Needs desktop Outlook installed and connected, and
  then a PST decoder.

The local database has everything the app shows, including My Day
(`committed_day`), manual order (`position`), repeat rules and reminders. The
format is undocumented and could change; it was worked out from one real
account's data (about 11,600 tasks across 40 lists), and the importer's tests
use a made-up file in the same shape.

Choices in the importer:

- Ids are derived from Microsoft's, so importing twice, or on two devices
  that later sync, creates nothing twice.
- Existing records are never modified by an import. It adds what is new.
  (So it cannot pick up changes made in To Do to tasks already imported; if
  a period of running both apps side by side turns out to need that, it will
  need a rule for which side wins.)
- The user chooses how much completed history to bring. Years of use leave
  ten times as many completed tasks as open ones.
- Repeat rules and reminders are kept as Microsoft stored them, in the task's
  `imported` field, until those features exist.

Measured with that account's full history in the web app: import about one
second, start-up a quarter of a second, 7 MB of browser storage, edits and
search a few milliseconds. With three months of history everything is several
times smaller. The "all records in memory" approach (decision 5) holds at
this size. The costly part would be sync: each compaction uploads every
record, about 8 MB with the full history. Record size could be cut
considerably (a stamp is stored per field, and most fields of a record share
one) if that matters.

## 12. The web app is deployed as a container with stack

*November 2026.* `web-app/stack/` packages the app for
[stack](https://github.com/bozemanpass/stack), using its `static-content`
wrapper (nginx serving the repository's files, with `.dockerignore` limiting
them to the app's own). Each push to `main` publishes the image to GHCR. This
is the same arrangement as parking-buddy.

The container is stateless and holds nothing of any user's: tasks are in each
browser, and sync goes from the browser directly to the user's bucket. So
there is nothing to back up, and replacing the container loses nothing.

The stock nginx configuration sends no caching headers, so the service worker
asks the server to revalidate every file it refreshes rather than trusting the
browser's cache. Without that, a browser could mix old and new files after an
update.

## 13. Native apps are fully native, starting with Android

*December 2026.* The mobile apps are written in each platform's own language
and toolkit (Kotlin on Android, Swift on iOS), using only the platform's own
libraries, and include their own ports of the store and sync code. Android
comes first; iOS needs a Mac to build.

The alternatives were to wrap the web app in a native shell (Capacitor), or
to write native screens over the JavaScript libraries running in an embedded
engine. Fully native was chosen because:

- The code is written by AI agents, so the usual cost of needing people
  skilled in each platform does not apply.
- The app is well specified, so keeping three versions in step is mostly a
  matter of checking them against one specification.
- It suits decision 2: no cross-platform framework or toolchain to keep up
  with, only each platform's own.
- The shared core is small (about 1,700 lines) and uses only standard
  cryptography (AES-GCM, HKDF, HMAC, SHA-256) that both platforms provide.

The risk is that the copies of the core disagree, and devices then lose or
corrupt each other's data without any error. To guard against that, the
JavaScript code is the reference; [formats](formats.md) specifies everything
the copies must agree on; test vectors generated from the JavaScript code
are reproduced by every port's tests; and sync between a JavaScript device
and a native one is tested against a real S3 server.

The Microsoft To Do importer stays in the web app only: a user imports there,
and sync carries the result to their other devices.

Each app's repository (`android-app`, later `ios-app`) holds its port of the
core as a separate module within it, not as a repository of its own, since
each port has only one user.

## 14. The Android app uses AndroidX and Jetpack Compose

*December 2026.* This qualifies decision 13's "only the platform's own
libraries". On Android, AndroidX is the platform's library in practice: Google
publishes and supports it, the platform's own documentation assumes it, and
Jetpack Compose, the current way to build Android screens, is part of it.
Without it the app would use the older View system and write by hand what
AndroidX provides (lists, drag to reorder, theming, lifecycle handling).

Decision 2's reasoning, that a large framework costs more than it gives,
applies to the web, where frameworks such as React sit on top of a platform
that already does the job. It does not carry over to a library the platform
vendor maintains as the platform's toolkit.

The port of the core stays without dependencies: it is a translation of plain
JavaScript and has no use for AndroidX. On iOS the question does not arise,
since SwiftUI is part of Apple's SDK.

## 15. App identifiers come from todoalternative.com

*December 2026.* Android application ids and Kotlin packages are named after a
domain the project owns, written backwards. `todo-alternative.com` would give
`com.todo_alternative`, since a hyphen is not allowed, so `todoalternative.com`
was registered as well, and the Android app is `com.todoalternative.app` (its
core `com.todoalternative.core`). An application id cannot change once
published. The iOS bundle id should follow the same pattern.

## 16. A device can be removed: per-device keys and a recovery key

*December 2026. Reverses the accepted cost in decision 8. Built in
`sync-s3-js`, the web app and both phone apps.* For general use, a stolen device must be removable without setting
sync up afresh by hand. The design is in
[removing a device](device-revocation.md). In short:

- The vault keeps one symmetric secret, but the secret can be replaced. Each
  device has its own key pair, and a record signed by a recovery key holds the
  current secret wrapped to each device that belongs. Removing a device means
  a new secret and a new vault for the rest, which reuses what the engine
  already does when its target changes. A list of recipients on every object
  was considered and rejected: it needs the same signed list of devices, and
  changes the object format as well.
- **Only the recovery key can remove a device.** It is kept by the user, off
  every device. Letting any device remove any other would let a thief remove
  the owner's devices first. The cost is that losing the recovery key means
  falling back to setting sync up afresh.
- **Removal is followed by changing the storage credentials**, which the user
  does at their provider and the app passes on to the remaining devices.
  Devices share the bucket's credentials, so nothing less stops a removed
  device deleting objects or adding junk. A hosted storage service could do
  better with credentials per device; that is left until such a service is
  designed.
- The signed record also states the vault's format version, which closes two
  gaps in how format changes are detected today.
- **Algorithms must be ones browsers provide**, so that the web app needs no
  cryptography library (decision 2). The native apps may use a library for
  cryptography if the platform lacks something, which qualifies decision 13.
  The design as proposed needs none: it uses P-256 throughout.
- **No migration.** The only vaults in existence belong to a couple of
  testers, who will set sync up afresh.

## 17. Storage is reached over https, except in testing

*December 2026.* Plain http to the storage server is for CI and for testing on
a developer's machine only. No production use is foreseen without TLS, even for
storage a user hosts at home: the data is encrypted end to end, but the
storage credentials travel with every request.

The shared configuration rules (formats section 7) still accept `http://`
addresses, because the tests and the web app's local testing need them. Each
app then limits where they work:

- **Android:** release builds allow https only (Android's default); debug
  builds also allow plain http to the development machine (`10.0.2.2`,
  `localhost`, `127.0.0.1`). When the sync settings screen is written, a
  release build should refuse an `http://` address with a clear message rather
  than fail later with a network error.
- **Web app:** a page served over https cannot reach an http address anyway
  (browsers block mixed content), except `localhost`, which is what local
  testing uses.
- **A device joins on the word of the device that invited it** (added while
  building). A setup code carries a one-off signing key that the inviting
  device has signed, and the newcomer signs its entry with it. Without this,
  a device about to be removed could overwrite another device's entry with
  its own keys and be handed the next secret. The cost is that a device
  invited by a device that is not kept is dropped too, and is added again.

## 18. On Android, the Keystore holds what a device keeps for sync

*December 2026.* The Android app needs Android 12 or later (API 31; it was 8),
and keeps what sync needs on the device in the Android Keystore:

- **The device's own two private keys** (decision 16) are made inside the
  Keystore and cannot be read out, as a browser's are. Key agreement in the
  Keystore starts with Android 12, which is why the minimum moves.
- **Everything else the device stores for sync** (the vault's secret, the
  storage credentials, the storage configuration) is encrypted under an AES
  key that is also in the Keystore.

So a copy of the app's storage is no use without the device itself. Before
this the private keys were PKCS #8 text beside the tasks.

- **Why raise the minimum:** Android 12 is five years old and itself out of
  security support; there are no Android users yet to leave behind.
- **Not required: unlocking the screen.** Sync runs in the background, so the
  keys are usable whenever the app runs. This protects what is stored, not a
  device whose thief can open the app: that is what removing a device is for.
- **Not promised: secure hardware.** On a device that came with Android 12 or
  later the keys are in its secure hardware. On one upgraded from an older
  version the system may do the key agreement in software; the keys still
  cannot be read out by the app.
- **Tasks themselves are not encrypted on the device**, here or in the
  browser. That is left to the device's own storage encryption.
- The store and sync code stay a plain JVM module: it takes the place keys
  are kept, and what closes the rest, as interfaces, and defaults to keeping
  them in the clear, which is what its tests and vectors use.

## 19. A setup code can be scanned: our own QR encoder in the web app, ZXing in the Android app

*December 2026.* A setup code is about 1,250 characters, and getting it from
a desktop browser to a phone by copy and paste is where setting up a phone
goes wrong (codes arrive cut short). So the web app also shows the code as a
QR code, and the Android app can scan it.

- **The QR code is the setup code's text and nothing else** (formats section
  13), as bytes, at the lowest level of error correction: it is read off a
  screen, and less correction means larger squares. It comes to 117 squares a
  side. Scanning is another way to fill in the same field; everything after
  that is unchanged, and so is what a code is good for (one device, until
  the next removal).
- **The web app draws it with its own encoder** (`js/qr.js`, about 250
  lines), keeping decision 2: no third-party code in the web app.
- **The Android app reads it with ZXing** (`com.google.zxing:core`), with
  CameraX for the camera. This is an exception to decisions 13 and 14, which
  allow only the platform and AndroidX: neither has a QR decoder. The
  alternative was Google's ML Kit scanner, which needs Play services; ZXing
  is plain Java, open source, has no dependencies of its own, and runs
  entirely in the app. Writing our own decoder (finding a code in a camera
  picture) is far more than writing an encoder, and worth less.
- **Tested across the two:** the web app's tests have no decoder, so it
  writes codes it draws to a file and the Android app's tests read every one
  with ZXing. That found that ZXing sometimes takes part of a large code's
  data for one of its corner patterns and reads nothing; the Android app
  then tries the other candidates.
- **The camera** is asked for only when the user chooses to scan, pictures
  are read on the device and dropped, and the app works without it (paste).
- **Not done:** a QR code for the recovery kit (it is meant to be kept off
  the device, not passed between screens); the Android app showing its own
  setup codes as QR codes; scanning in the web app. Scanning with a real
  camera has since been done, on Android phones, from the web app's code.

## 20. On iOS, all cryptography goes through the platform (CryptoKit)

*December 2026. Narrows, for iOS, the allowance in decision 16 that a native
app may use a cryptography library where the platform lacks something.* The
iOS app does its cryptography with CryptoKit and the Security framework only.
It does not bundle a cryptography library, and it does not carry its own
implementation of an algorithm, even a standard one.

The reason is the App Store, not engineering. Every submission must answer
export compliance questions about encryption, and the answer depends on where
the encryption comes from:

- An app that uses only the encryption in Apple's operating systems needs no
  documentation.
- An app that implements standard algorithms itself, or brings them in a
  library, "instead of, or in addition to" the system's, must supply
  documents: among them a declaration to the French authorities before it
  can be distributed in France.
- An app with an algorithm of its own design needs a US export
  classification as well.

So a bundled library would cost paperwork for as long as the app is
published, where the platform costs none. This is the rule as understood when
written; check Apple's export compliance pages at submission.

What follows:

- **Nothing in the current formats is affected.** CryptoKit has all of it:
  SHA-256, HMAC, HKDF, AES-GCM, and ECDH and ECDSA on P-256, and the Secure
  Enclave holds P-256 keys. The S3 request signing needs only HMAC and
  SHA-256.
- **A future change of algorithm must be one CryptoKit provides**, as well as
  one browsers provide (decision 16). An algorithm that only a library could
  supply on iOS is to be avoided, not accommodated.
- **Code that is not cryptography is not covered:** base64url, the signature
  and key encodings, and the like are written in the app as on Android.
- **Tests off Apple's platforms may use swift-crypto.** The port's tests
  also run on Linux, which has no CryptoKit. There, and only there, the
  package depends on Apple's swift-crypto, which has the same API. It is not
  part of anything built for an Apple platform, where the package has no
  dependencies; `ios-app`'s CI checks that.
- With only platform encryption, the app's `Info.plist` can set
  `ITSAppUsesNonExemptEncryption` to say so, and App Store Connect then does
  not ask at each upload. Which value is right is to be settled against
  Apple's questions at the first submission.

Android is unchanged: Google Play makes no such distinction, and the Android
app already uses only the platform's cryptography.

## 21. A reminder is one time on the task, written only by the user

*December 2026. Takes reminders off decision 7's "later" list.* A task can
have a reminder, as Microsoft To Do's "Remind me": a time, apart from its due
date, when the user is notified. The exact rules are in
[formats](formats.md) section 5.6.

- **The field is `reminder` on `task`: a time in ms, or null.** An instant,
  not a date and time without a zone: a reminder set for 15:00 comes at that
  moment wherever the device is by then. (`dueDate` is the opposite, a
  calendar date with no zone.)
- **Only the user writes it.** Nothing is written when the time comes or
  when the notification has been shown; the field stays as it was, and every
  app can see that it has passed. So there is no write at the moment it
  fires, when several devices would all be making it, and nothing for them
  to disagree about. Considered and rejected: clearing the field once shown
  (a device that was off would never show it, and a snooze on one device
  could be undone by another's clearing).
- **A reminder counts only while its task is open and not deleted.**
  Completing a task cancels its reminder by that rule, without touching the
  field. It follows that a task reopened before the time is reminded of
  after all, and one reopened after it is not. That seemed right: the user
  asked to be reminded of this task at that time, and it is to do again.
- **Snoozing is setting a later time**, an ordinary write by the user, so it
  reaches the other devices like any edit.
- **Each device that notifies does so on its own.** A user with two phones
  sees the reminder on both, as with Microsoft's apps. Nothing is synced
  about a notification having been shown or dismissed; completing the task
  or snoozing it from one device's notification is a write, and so quiets
  the others once they sync.
- **The phone apps notify; the web app does not.** It sets and shows
  reminders, and says where they are set that the phone apps deliver them.
  Browser notifications are unreliable once the tab is closed, and widely
  blocked; a reminder that sometimes does not come is worse than none.
- **Import from Microsoft To Do** takes a reminder at a time
  (`reminder_type: 'TimeBased'`) that is still to come as the task's
  reminder. One that has passed is not revived, and other kinds are not
  understood; all are still kept as Microsoft stored them in `imported`.
  As with everything else in the importer, this happens when a task is
  first imported: tasks imported before reminders existed are not changed
  by importing again.
- **Creating a task writes the field** (null if there is none), like every
  other field, so the test vectors for creating tasks all changed; the ports
  follow.

Separate from this, and needing nothing in the data model: the phone apps'
optional daily notification of tasks due that day
([android-app issue 10](https://github.com/todo-alternative/android-app/issues/10)).
It is a preference of each device, off unless asked for.

## 22. A watch app is a client of its phone, not a device

*December 2026.* The first watch apps (Wear OS with the Android app, then
Apple Watch with the iOS app) show My Day, complete and reopen its tasks, and
add tasks to it by voice. The design is in [watch companions](watch.md).

- **The watch does not sync with the storage.** It holds no secret, keys or
  storage credentials, and is not a device for the purposes of decision 16.
  The phone syncs for it. Considered and rejected: making the watch a device
  of its own, which would put the setup, keys and removal of decision 16 on a
  watch, and S3 traffic on its battery, for a few tasks a day.
- **The phone sends a snapshot; the watch sends back records.** The phone
  sends the records the watch needs (today's My Day, cut down to the fields
  it uses), whole, whenever they change. The watch writes through the same
  task model as every app, with stamps of its own, and sends the records it
  changed until the phone has merged them and stored them durably. Per-field
  merging (decision 4) is what makes this safe: a cut-down record merged into
  a full one changes only the fields it has, and repeating a merge does
  nothing.
- **Records, not commands.** The watch could instead send "complete this
  task" for the phone to carry out. That was rejected because the phone would
  stamp the change when it arrived, perhaps hours later, and it would then
  win over changes made on other devices in between.
- **Each platform's own phone–watch link carries it:** the Wearable Data
  Layer on Wear OS, WatchConnectivity on watchOS. The messages are the same
  in shape on both.
- **Wear OS first**, because it can be built and tried now: on Galaxy
  Watches, installed with `adb`, before the app is on Google Play.

## 23. The Windows app wraps the web app, as a first attempt

*December 2026. An exception, for Windows, to decision 13's "fully native".*
The Windows app is a small native program that shows the web app in a
WebView2 window and adds what a browser cannot do. It lives in its own
repository, `windows-app`. It has no port of the store or sync code: the
JavaScript libraries themselves run in it.

The alternatives were a Win32 app in C++ and a WinUI 3 app in C#, each with a
fourth port of the core.

- **Win32** is the one Windows interface that has never been retired, and
  needs nothing installed. But everything a modern app is expected to have
  is written by hand: dark mode (only the title bar's is documented),
  scaling, drag to reorder, a task list that does not look twenty years old,
  and accessibility for whatever is drawn by hand.
- **WinUI 3** gives all of that, and would look like Microsoft To Do, which
  was built the same way. But it is the latest in a line of toolkits that
  Microsoft has replaced one after another (WinForms, WPF, Silverlight, UWP),
  it brings a runtime and a toolchain that changes every year, and
  Microsoft's own large apps (Visual Studio Code, Teams, the new Outlook) are
  web apps in a shell instead.

Wrapping was chosen to start with because:

- It is by far the least work, and has nothing to keep in step: the screens
  and the core are the web app's, already tested.
- Decision 13 rejected wrapping for phones, where a wrapped web app feels
  wrong. On the desktop it is how much of the software people use every day
  is built, Microsoft's included.
- WebView2 is part of Windows 11, and is installed on Windows 10 by
  Microsoft's updates, so it is the platform's own component and not a
  bundled browser (as Electron would be).
- The reasoning of decision 13 still holds for the way back: the code is
  written by AI agents and the app is well specified, so if wrapping falls
  short, a native app can replace it quickly. The user's data would come
  across by sync or by a backup file.

The design:

- **The shell is C++ on Win32**, with the WebView2 SDK as its only
  dependency: one small program, with no runtime to install or to go out of
  support. C# would be less code, but needs the .NET runtime installed or
  shipped with the app. The shell owns the window; the browser engine is
  Microsoft's, runs in WebView2's own processes, and is kept up to date by
  Windows. The shell and the page talk only by passing messages.
- **The web app's files are a committed copy** in `windows-app`, refreshed by
  a script and checked by a test, as `web-app/vendor/` is (decision 3). They
  are served to the WebView from disk under a made-up https host name, so
  that nothing is fetched from the network and the page still has the secure
  context that the cryptography needs.
- **That host name is `app.todoalternative.com` and is permanent.** Browser
  storage belongs to an origin (see [architecture](architecture.md)), so
  changing the name would leave every user's tasks behind. The name is the
  project's own (decision 15) and must never be used for a real site. The
  first build should check it against WebView2's advice on choosing such
  names before anyone's data depends on it.
- **Data is the WebView's IndexedDB**, in a folder the shell chooses under
  `%LOCALAPPDATA%`. Removing the app must not remove it without asking.
- **The web app learns of the shell through one small module**, which does
  nothing in a browser. Through it the web app tells the shell which
  reminders are pending, and the shell tells the web app when a notification
  was clicked. This is the only change to `web-app`.
- **The shell delivers reminders** as Windows notifications, under decision
  21's rules: this device notifies on its own, and nothing is written when it
  does. To learn of reminders set on other devices, the app stays running in
  the notification area after its window is closed, and keeps syncing. It can
  start when the user signs in, if they ask for that.
- **Otherwise it behaves as a desktop app**: one instance, a remembered
  window position, and links opening in the user's browser.

Left as the web app has it, for now:

- **The sync configuration is unencrypted in IndexedDB**, with the device's
  private keys as keys the WebView will use but not export. Having the shell
  keep them with Windows' own key storage is a possible later step.
- **Storage is reached by the page's own requests**, so the bucket needs a
  CORS rule as for the web app, and it must allow the app's own origin,
  `https://app.todoalternative.com`, besides the web app's.

Still to settle when it is built: how it is installed (a plain installer or
an MSIX package), and code signing, without which Windows warns users away
from a downloaded program. (Since settled: a per-user NSIS installer with
the x64 and ARM64 programs in it, and releases signed with Azure Artifact
Signing; see `windows-app`'s README.) Whether the web app's Playwright tests can drive
the shell is to be tried; Playwright documents support for WebView2.

What would send us to a native app after all: reminders that cannot be made
reliable this way, a WebView2 that proves troublesome to depend on, or an app
that plainly feels out of place on Windows.

## 24. A repeating task is a chain of tasks, one per occurrence

*December 2026. Takes recurring tasks off decision 7's "later" list; settles
[overview issue 13](https://github.com/todo-alternative/overview/issues/13).*
A task can repeat, as in Microsoft To Do: daily, on weekdays, weekly (on
chosen days), monthly, yearly, or every so many of any of them. The exact
rules are in [formats](formats.md) section 5.7. This covers the data model,
in `store-js`; each app's screens for it come separately.

- **The rule is a field on the task, `repeat`:** `{ every, interval,
  weekdays, monthDay }`, counted from the task's `dueDate`. A repeating task
  therefore has a due date: setting a rule on a task without one makes it due
  today, and clearing the due date stops the repeating, as in To Do.
- **Each occurrence is a task of its own.** Completing one creates the next,
  with its title, note, importance, list, rule and steps (not done), due on
  the rule's next date. This is how To Do behaves, and it keeps a history of
  completions. Considered and rejected: one task whose due date moves on when
  it is completed. It could not conflict, but it has no history, and it would
  behave differently from the app people are coming from.
- **The next occurrence's id is derived from the completed one's**
  (`repeat:<id>`, hashed as the importer's ids are). Two devices that complete
  the same occurrence before syncing create the same record, which merges
  into one, not two "next" tasks. Deriving it from the completed task alone,
  rather than from the series and the date, also means a device whose rule is
  out of date still makes the same record, and that completing a reopened
  occurrence again makes nothing new.
- **It is written with floor stamps** (time 0, the device's node id), not
  the commit's. Otherwise a device that completed the old occurrence late,
  before it had synced, would recreate the next one with later stamps than
  edits made to it meanwhile elsewhere, and so reopen it if it had been
  completed, or undo a rename. With the lowest stamps, any real write wins.
  This is the one place a write is not stamped by the clock.
- **Monthly and yearly rules keep the day of the month they aim for**
  (`monthDay`), because the due date alone loses it: from 31 January, the
  next is 28 February, and the one after that should be 31 March, not the
  28th. The store keeps it in step when the user changes the due date.
- **Counted from the due date, not from when it was done.** A daily task
  completed three days late is next due the day after its old due date, as in
  To Do.
- **Reminders** (decision 21): the next occurrence gets the reminder moved on
  by as many days as its due date, at the same local time of day, as To Do
  does. It is a new task's field; the completed task's reminder is not
  touched, so "only the user writes it" still holds of every task.
- **No series record.** Editing the rule is editing the open occurrence;
  deleting it, or clearing its rule, ends the series. Past occurrences are
  ordinary completed tasks. To Do has no end dates or counts for a series,
  and neither has this.
- **Import from Microsoft To Do** takes the repeat patterns To Do offers
  (Daily, Weekly with or without days, AbsoluteMonthly, AbsoluteYearly) on
  open tasks. Others, which To Do shows but does not let you make (Outlook's
  "second Tuesday of the month"), stay only in `imported`. Completed tasks
  get no rule, since To Do has already created their next occurrence. As
  with reminders, this happens only when a task is first imported.
- **Creating a task writes the field** (null if there is none), so the test
  vectors for creating tasks changed again (`store-js` and `sync-s3-js`);
  the ports follow.

## 25. A command-line client, in the JavaScript core, shipped as single binaries

*December 2026.* A command-line program, `todo-alt`, in a new repository,
[`cli`](../../cli). It is a client like the apps: it keeps its own copy of
the tasks and syncs as a device among the user's others. It is for
debugging and diagnosis, for scripts and CI (backups, bulk changes), and
for AI agents managing someone's tasks.

- **Written on `store-js` and `sync-s3-js` as they are**, in plain
  JavaScript run by Node, with the libraries vendored as the web app does
  (decision 3). Considered and rejected: Python, as some of our other tools
  are. It would have been a fourth port of the store and sync code, to be
  kept passing the test vectors, for a program whose point is to behave
  exactly as the apps do.
- **Single-file binaries for machines without Node**, made with
  `deno compile`. It embeds the same ES modules with no bundler, so the
  code stays as decision 2 wants it, and it builds for Linux, macOS and
  Windows from one Linux machine. The code uses only `fetch`, Web Crypto and
  a few `node:` modules, so it is not tied to Deno: Node's own single
  executable applications, or Bun, could replace it as a packaging step
  alone. CI runs the built binary through setting up and syncing two
  devices, so a difference in Deno's Web Crypto shows up there. The program
  is also installable with npm, where Node is present.
- **Its data is one JSON file** in a per-user directory (owner-only), as a
  store-js backend. A command reads it, works, syncs, and writes it back,
  under a lock file, so commands started at once (an agent's, say) run one
  after another.
- **Its device keys can be exported.** There is no IndexedDB to keep a
  non-extractable `CryptoKey`, so `sync-s3-js` takes `extractableKeys`, and
  the CLI writes its private keys into its data file as JWK. This is weaker
  than the browser and the phones, where the keys cannot be read out: anyone
  who can read the file can sync as that device. It is accepted because the
  file already holds the storage credentials and the current secret, as the
  web app's database does, and because a device whose file is exposed is
  removed like a lost phone (decision 16). The OS keychain would be the next
  step if this matters.
- **When sync is set up, every command syncs** before it runs and, if it
  changed anything, afterwards, so that a script or an agent sees what the
  apps see. `--offline` skips it. If sync fails, the command is still done
  locally and exits with status 3.
- **Output for programs:** `--json` on every command, exit statuses that
  mean something, nothing interactive, and ids (or the start of them) that
  can be passed back in.

Not done yet: removing a device and recovering with the recovery kit, and
a "stateless" backup that reads the vault
with the recovery kit and keeps nothing between runs (for CI, where keeping
a device's file between runs is awkward).

## 26. The keys move from P-256 to P-384

*December 2026. Changes the curve chosen in decision 16, and with it what
decisions 18 and 20 say about where a device's keys are held.* Every key pair
(a device's agreement and signing keys, an invitation's one-off key, the
recovery signing key) is now on the curve P-384, and signatures are ECDSA
with SHA-384. HKDF-SHA-256 and AES-256-GCM are as before.

Why: on 2 December 2026 the NSA told organisations to list their uses of
"elliptic curves other than P-384 or P-521", after cryptanalysis results
disclosed to it by AI labs. Chrome and Edge will stop accepting certificate
chains with P-256 CA keys in March 2027. No attack on P-256 has been
published, the official statements say there is no immediate threat, and
the estimates in circulation of how far it is weakened are guesses. But what
an attack would give is the vault: an epoch's secret wrapped to each device
sits in the storage beside that device's public key, for anyone who can read
the bucket to keep until they can break it. And the change costs least now,
while there is nothing to migrate.

- **P-384 is not known to be safe from whatever this is.** It is the curve
  the advice still accepts, with more margin, and every platform here has
  it. It is no protection against a quantum computer.
- **Not now: post-quantum algorithms** (ML-KEM, ML-DSA, alone or combined
  with a curve). Too early: browsers would have to provide them (decision
  2), and the choice of scheme is not settled. To be watched. The formats
  can carry a later change the same way as this one.
- **No migration**, as in decision 16: the only vaults belong to testers.
  Setup codes are now `todo-alternative-sync-3.` and recovery kits
  `todo-alternative-recovery-2.`; the earlier ones are refused with a
  message. A device set up under the old keys behaves as one that was never
  set up, and sync is set up afresh. What it left in the storage is not
  read and can be deleted.
- **Sizes:** a public key is 97 bytes (was 65), a signature 96 (64), a
  secret wrapped to a device 157 (125). A setup code is about a fifth
  longer, so its QR code is two sizes denser (version 27 where it
  was 25, with the test storage details).
- **Browsers and the command-line client:** nothing else changes. Web Crypto
  has P-384 everywhere it has P-256, and a browser's keys are still
  `CryptoKey`s that cannot be read out.
- **Android:** nothing else changes. The Keystore makes and holds P-384 keys
  as it did P-256 (decision 18). The app must not ask for StrongBox, which
  holds P-256 only.
- **iOS: the device's keys are no longer in the Secure Enclave**, which
  holds P-256 keys and no others. They are CryptoKit P-384 keys kept in the
  Keychain, for this device only, usable after the first unlock, and left
  out of backups and iCloud Keychain. So a copy of the app's storage is
  still no use without the device; what is lost is that the app's own
  process now handles the private keys when it uses them, where before it
  could only ask the Enclave to. Accepted: the vault's secret is in that
  process too, and a device that is compromised is removed (decision 16).
  Considered and rejected: encrypting the keys under a P-256 key in the
  Enclave, which adds a dependence on the curve being moved away from for
  little more than the Keychain already gives. CryptoKit provides
  everything needed, so decision 20 stands.

## 27. A sync scope: a way to look in, that only looks

*December 2026.* With no server there is nowhere to see what sync is doing,
and the bucket is unreadable by design. Sync works, but a careful user can be
left wondering whether it really is working, or whether it is piling up
objects that are not needed. Most users only want "synced a minute ago" and
should not see more.

- **The web app has a "sync scope"** (as in microscope, stethoscope): what
  this device has on record, what a listing finds in the storage, and every
  request sync has made since the tab was opened. What it shows is described
  in [sync and encryption](sync.md).
- **Out of the way:** a small link under the sync buttons in Your data, and
  its own dialog. Nothing is added to what an ordinary user sees.
- **It only looks.** There are no buttons to force a compaction, move a
  cursor or delete anything. Controls would make the engine's internals
  something to be supported, and a way to break a scheme whose safety
  depends on the order things are done in.
- **Its contents are not an interface.** `inspect()` in `sync-s3-js` reports
  private state as it is, and may change with any change to the engine.
- **Looking in the storage is done only when asked**, because it costs
  listing requests. Nothing is fetched.
- **The request record is kept in memory**, a hundred entries at most, each
  tab its own. A record of sync that itself grew in storage would be a poor
  answer to the worry it is there for.
- **It can be copied as text,** with no credentials, secrets or task content
  in it, so that it can be passed to someone helping. With no server and no
  logs, this is the only report of a sync problem there can be.
- **Web app first, then Android.** The Android app has the same scope, as
  a screen of its own reached from the same place, over its own port of
  `inspect()`; its record of requests is kept for as long as the app's
  process lives, rather than per tab. The iOS port has nothing like it yet,
  and the command-line client does not print it.

## 28. Third-party code: permissive licenses only, with its notices shipped

*December 2026.* The source stays private, so nothing the apps ship may be
under a license that would require publishing it. A review of every
repository's dependencies found none: the web app and the iOS app ship no
code from others at all (decisions 2 and 20), and what the rest ship is under
Apache 2.0, MIT or BSD-style licenses, or, for Google Play services, Google's
own terms. What those licenses do ask is that their notices go with the app,
and none of the apps did that.

- **Nothing copyleft is shipped:** no GPL, LGPL, AGPL, MPL or the like in
  what reaches users. Tools used only to build and test (Gradle's plugins,
  Robolectric, Playwright, swift-crypto on Linux) are not shipped, and their
  licenses do not matter here.
- **The Android apps** carry `notices.json`, made at build time from each
  app's actual runtime classpath, with the notices Play services carries for
  the code inside it; the phone app shows it (Your data, Open-source
  licenses). Each library's license is on record by hand in
  `android-app/notices/libraries.txt`, and a library without one stops the
  build, so a new dependency's license is looked at before it ships.
  Google's oss-licenses plugin was the alternative; it brings a library and
  screens of its own from outside AndroidX (decision 14).
- **The Windows app** ships `THIRD-PARTY-NOTICES.txt` beside the program:
  WebView2's loader (Microsoft's BSD-style license), and LLVM's C++ runtime
  and parts of the MinGW-w64 runtime, which are linked into the program.
- **Still to do:** the command-line client's single binaries contain the
  Deno runtime (decision 25), whose notices (Deno, V8, and its Rust crates)
  are to go with each download. (Done in decision 34.) The iOS app and the
  web app need nothing.

## 29. The web app has the daily summary of tasks due, though not reminders

*December 2026. Narrows decision 21's "the web app does not notify".* The
optional daily notification of tasks due that day, until now for the phone
apps only, is in the web app too: off unless asked for, a setting of that
browser, at a time the user picks.

- **Why this and not reminders.** Decision 21 left notifying to the phones
  because a browser's notification may not come once the tab is closed. That
  still holds for a reminder, which is for a moment. A summary of the day is
  nearly as useful an hour late, so it can be shown late.
- **It comes only while the app is open** in a tab or window, and the setting
  says so. Waking a closed page takes a push server, which this system does
  not have, and which would have to know when each user wants to be told.
- **Late, the same day.** If the app was closed or the computer asleep at
  the chosen time, the summary is shown when the app is next open that day.
  A day that has ended is not made up for.
- **What it lists is worked out when it is shown**, as on Android, after
  waiting a few seconds for a sync if sync is set up. (iOS is given it
  beforehand.) It says the same as on iOS: the open tasks due that day, not
  those overdue, and nothing on a day with none.
- **One between all the tabs** of a browser, kept so by a lock and a note of
  the last day dealt with, beside the setting in `localStorage`. Nothing is
  written to the store.
- **Left out of the Windows app, for now.** Its shell refuses the page
  notifications and shows its own (for reminders), so the setting is hidden
  there. The shell could deliver the summary, and reliably, as it stays
  running; that needs a new message between the two. It was not thought worth
  it: on a desktop the app is likely to be open all day, with the tasks due
  there to see. The summary is of more use on a phone, where the app may not
  be opened.

## 30. Groups of lists, as records of their own

*December 2026.* As in To Do, lists can be put in named groups. All the
apps and the command-line client have it, and are to be released together.

- **A new record type, `group`, and a `groupId` on lists**, with no migration.
  Versions from before this keep and sync both, and show the lists ungrouped.
- **Groups and ungrouped lists are in one order**, so a list can go between
  two groups. To Do's own data works this way. Groups do not nest.
- **Deleting a group keeps its lists**, which take its place. Only deleting a
  list hides tasks.
- **Collapsed or not is each device's own affair**, and not synced, like other
  matters of display.
- **The import from To Do brings groups.** Their names are in a store of To
  Do's database (`listGroups`) that our script did not copy until now, so files
  made before then have none. Lists already here are not put in groups by
  importing again, in keeping with decision 11's rule that an import never
  changes what is here.
- **The file can hold more than one account.** To Do keeps a database for each
  account used in a browser and may leave the old one behind, out of date, when
  the user changes to another. The importer used to take the account with the
  most tasks without saying so. It now lists them, the most recently changed
  first, for the app to ask which is wanted. Nothing found in the data says
  whose an account is, so it is described by what is in it and when it last
  changed.
- **On the phones, a row's place says whether it is in a group.** Rows are
  dragged one at a time, up and down only, so an open group ends with a thin
  row of its own: a list dropped above it is in the group, and below it is
  not. A list's menu also has a choice of group, which is the way into a
  collapsed one.

## 31. The web site and the web app stay on one origin, for now

*Superseded by decision 32.*

*December 2026.* The site at `/` and the app at `/webapp/` share the origin
`https://todo-alternative.com`, so a script on any page of the site could read
the app's data, its sync secret and the storage credentials.

- **Accepted, as the risk is low at present.** We control all of the site's
  content and do not plan to put anything questionable there. Its pages have
  no scripts.
- **Moving the app to an origin of its own was the alternative.** It would
  leave behind the data of everyone already using the web app, to be carried
  over by sync or a backup, so it gets harder as users are added.
- **What would reopen this** is in the [threat model](threat-model.md): chiefly
  a third-party script on the site, content there that others write, or
  opening the app beyond the beta.

## 32. The web app has an origin of its own

*December 2026.* The web app moves from `https://todo-alternative.com/webapp/`
to `https://app.todo-alternative.com`. The site stays where it was. This
reverses decision 31.

- **So that the site cannot reach the app's data,** by accident or through
  something added to it later. It is done now because only a few internal
  testers have to set up again.
- **Nothing is carried over.** Testers set up sync again or import a backup,
  and add the new origin to their bucket's CORS rules.
- **The old address removes what the app left there.** The app's service
  worker would otherwise go on serving it from its cache, and its data would
  stay readable by the site. `/webapp/sw.js` on the site deletes both, and
  `/webapp/` says where the app has gone.
- **Two `stack` deployments,** as stack allows one hostname for each.
- **The name is close to the Windows app's** `app.todoalternative.com`
  (decision 23), which is never served on the web and does not change. A
  bucket used with both needs both in its CORS rules.

## 33. The web app's source may be read and self-hosted, but not resold

*December 2026. Narrows decision 28's "the source stays private".* The web app,
`store-js` and `sync-s3-js` are under a license of our own,
`LICENSE.txt` in each, so that those repositories can be made public. The
copyright is Bozeman Pass, Inc.'s. The other repositories are not covered, and
stay private.

- **Why publish.** Anyone who opens the app is served its source already, and
  users who are asked to trust it should be able to have it reviewed
  ([threat model](threat-model.md)).
- **Allowed:** using our app for anything, work included; reviewing and
  testing the code and publishing the findings; and hosting it for oneself, a
  household, or the members of one's own organization.
- **Not allowed:** offering it to anyone else, paid or free, as that is the
  service we provide; redistributing it; or making another product from the
  code.
- **The code is protected, not the idea.** Someone may write their own from a
  description of what the app does. They are to put in the work of building,
  testing and debugging it, rather than copy ours.
- **Existing licenses did not fit.** An open source one, AGPL included, allows
  a competing service. PolyForm Strict allows only noncommercial use, which
  would leave out using the app at work. PolyForm Shield and the Elastic
  License 2.0 allow redistribution and changed versions. The text borrows its
  approach from MEGA's and Privatemode's code review licenses, and from
  Elastic's limit on hosted services.
- **AI training is not mentioned in it.** GitHub's terms let GitHub and its
  affiliates train on public repositories with no way to opt out, whatever the
  license says.
- **`LICENSE.txt` is served with the app,** as that is how most people get the
  code.
- **Still to do before publishing:** a lawyer's review of the text, and a
  check of each repository's history, issues, pull requests and logs for
  anything that should not be public.

## 34. The command-line client is under the web app's license too

*December 2026. Extends decision 33 to `cli`, which may also be made public.*

- **The same license,** as its `vendor/` holds all of `store-js` and
  `sync-s3-js`: looser terms there would undo theirs. The license's "official
  app" now takes in every app and program we provide, the command-line one by
  name, and its use by scripts and AI agents.
- **Others may not package it** (Homebrew, npm, a public container image)
  without asking, as that is redistribution. We can do so ourselves.
- **The executables carry their notices.** This was left to do in decision 28.
  Deno publishes none for its runtime, so `cli/tools/notices.mjs` makes them
  from its source, and the version of Deno is pinned so that they match what is
  built. `todo-alt license` prints the license, and `todo-alt license notices`
  the notices; both are also published beside the executables.
- **Four small parts of Deno are under MPL-2.0** (`cooked-waker`, `cssparser`,
  `dtoa-short`, `smartstring`), which decision 28 said nothing shipped was. It
  asks only that changes to those files be published, and that people be told
  where to get their source. We do not change them, and the notices give the
  addresses. It does not reach our own code, so it is accepted for the runtime.

## 35. On iOS, the user's iCloud account in place of a bucket, as an experiment

*December 2026.* Setting up a bucket is the hardest part of using sync. Apple
lets an app keep data in the user's own iCloud account (CloudKit's private
database), with nothing to set up, which would suit people with only Apple
devices. The general form of this, and what else might take a bucket's place,
is in [sync and encryption](sync.md), "Storage other than S3".

- **It goes beneath the sync scheme, and not in place of it.** CloudKit has a
  sync engine of its own, but using it would mean a second way of merging, for
  one platform, that had to be shown to lose nothing. As a store for the same
  encrypted objects, it leaves everything above it as it was, and Apple, like
  any provider, holds only what it cannot read.
- **Setup codes and the recovery kit stay.** The vault's secret could go to
  the user's other devices through iCloud Keychain, and adding a device would
  then take no code. Not for now: whoever got into the Apple Account might
  then get the tasks too, and decision 26 keeps the keys out of iCloud
  Keychain. To be looked at again if the experiment succeeds, as without it
  the second device is no easier to add than with a bucket.
- **Not iCloud Drive, nor the key-value store:** the first gives the app
  little say in when files arrive, and the second holds about 1 MB.
- **S3 stays the main way,** and the only one that takes in other platforms.
  The screen says so before iCloud is chosen. Moving to a bucket later means
  setting sync up again on each device. The tasks stay on the devices
  throughout.
- **It is left out of the ordinary build** until it is shown to work. What is
  to be found out is whether a listing made from CloudKit's changes always has
  every finished write. If not, the experiment ends there. It also needs the
  developer account set up
  ([issue 33](https://github.com/todo-alternative/ios-app/issues/33)).

## 36. The Windows app is public, under the web app's license too

*December 2026. Extends decision 33, which had the repositories it does not
cover stay private, to `windows-app`.*

- **Why public.** It is a small shell around the web app, whose source is
  public already and is most of what the repository holds, so there was
  little to be gained by keeping it private.
- **The same license,** as `web/` is a copy of the web app: looser terms
  there would undo those, as with `cli` (decision 34). The license's "official
  app" already takes in apps for desktop computers.
- **Nothing in it conflicts with that.** WebView2's loader is under
  Microsoft's BSD-style license. LLVM's C++ runtime (Apache 2.0 with LLVM's
  exceptions) and the MinGW-w64 runtime (permissive) are linked into the
  program. All three ask only for their notices, which are shipped
  (decision 28).
- **Some of the Windows headers it is built with are under the LGPL:**
  MinGW-w64 has them from Wine, for WinRT notifications among others. They
  only declare Windows' own interfaces, a use that the LGPL (version 2.1,
  section 5) leaves unrestricted, and none of Wine's code is in the program.
- **The installer** contains NSIS's own code, under the zlib license, and its
  LZMA module, under the Common Public License with an exception for
  installers made with it. Neither reaches our code.
