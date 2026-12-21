# Watch companions

**Status: agreed in outline (decision 22), and both companions are begun.**
The Wear OS one is in `android-app` (its `watchlink` and `wear` modules):
everything here up to new tasks by voice is written, and the part that needs
no device is tested, but neither end has yet run on a phone and watch. The
Apple Watch one is in `ios-app` (the `TodoWatch` library and the `Watch`
app target), on the same design: it has run in a pair of simulators, where
the watch's changes did not reach the phone app, and not yet on hardware
(see that repository's README). This document is the design; the message formats as first built are
under [Messages](#messages), and move to [formats](formats.md) if the two
watches are to share them.

## What it is for

The watch covers the moments when the phone is out of reach (charging in
another room, say) but the watch is being worn:

- **What should I be doing now:** the watch shows the open tasks in **My
  Day**, in the same order as on the phone, and the ones completed today below
  them.
- **Marking something done** as soon as it is done: any task shown can be
  completed, or reopened.
- **Writing down a task before it is forgotten:** a new task, entered by
  voice, goes into My Day (and the Tasks list), at the top, as if added on the
  phone.

Nothing else for now: no other views, lists, steps, notes, due dates or
reminders. Reminders already reach the watch as the phone's notifications.
Later, perhaps: a view of the watch's own (some other filter of tasks than My
Day), and a glanceable summary outside the app (a Tile on Wear OS; a widget
or complication on watchOS).

## The shape

```
  S3 bucket  <-- sync (sync.md) -->  phone app  <-- snapshot / changes -->  watch app
                                     (a device)                             (not a device)
```

- **The phone is the only device that syncs.** The watch never talks to the
  storage and holds no secret, keys or storage credentials. It is not a
  device in the sense of [removing a device](device-revocation.md), and none
  of that design applies to it: losing the watch is handled by unpairing it,
  and its data goes with the phone's.
- **The phone is the watch's storage, filtered.** The watch is a Replica
  like any other, with the store's task model (`TodoStore`), but it holds only
  the records the phone sends it, and its changes go to the phone instead of
  to the bucket. The phone merges them and syncs them on as its own.
- **Snapshot down, changes up.** The phone sends the watch the whole of what
  the watch should hold, each time anything in it changes. The watch sends
  the phone the records it has changed, until the phone says they are safely
  stored.

### Why records, and why this is safe

Records merge field by field, by stamp ([formats](formats.md) section 1), and
merging is safe to repeat and in any order. Three things follow that make the
filtered copy work:

- **The phone can send records cut down to a few fields.** A merge only
  touches the fields present in the incoming record, so when the watch sends
  back a cut-down record, the fields the watch never had are left as they are
  on the phone. Nothing is lost by the watch not having them.
- **Sending a change twice does no harm**, so the watch can resend until it
  hears back, and the link between them need not be reliable.
- **The watch's changes keep the time they were made.** The watch stamps them
  itself. If a task is completed on the watch at 10:00, reopened on a laptop
  at 10:30, and the watch's change reaches the phone at 11:00, the reopening
  still wins, as it should. Sending commands instead ("complete this task")
  for the phone to carry out would stamp them when they arrived, and the
  watch's late change would wrongly win. For the same reason the watch must
  keep its clock as section 2 says, observing every stamp it receives.

Cut-down records never reach the storage: the watch does not sync or compact,
and the phone only merges them into its full copies. So the rule that a port
must preserve every field (section 1) is kept.

## The snapshot

What the phone sends, as records in the usual JSON form, with their stamps:

- **Every task in today's My Day**, open and completed, that is visible
  (section 5.3), with the fields `title`, `listId`, `deleted`, `completedAt`,
  `myDay`, `myDayOrder`, `createdAt` and `order`.
- **The list records those tasks are in**, with `deleted` (and `name`, if the
  watch is to show it), so that the store's visibility rule holds on the
  watch.
- **The first open task of the Tasks list** (`inbox`), with the same fields,
  even if it is not in My Day. Creating a task writes `order` as the key
  before the first open task in its list (section 5.5); with this one record
  the watch's store computes that correctly, and the store needs no special
  case. The watch shows only My Day, so the extra task is not seen.
- **For a task in My Day that repeats** (decision 24), also `note`,
  `important`, `dueDate`, `reminder` and `repeat`, and its visible steps'
  records, whole. Completing a repeating task creates its next occurrence
  from these, on the device where it is completed (formats section 5.7), and
  a merge on the phone does not: so the watch must be able to. The new
  records go to the phone with the watch's other changes. The watch does not
  show them, as the next occurrence is not in My Day.
- **The phone's date**, for diagnosis only. The watch decides for itself what
  today is, so that a snapshot left over from yesterday shows an empty My Day
  after midnight rather than yesterday's.
- A version number for the message format.

A snapshot is a few kilobytes. It is sent whole, never as differences,
because a whole snapshot also says what has *left* My Day: a task removed from
it or deleted on another device is simply no longer there. Records are never
removed from a Replica, so the watch does not merge a snapshot into what it
has: it **starts its store afresh from each snapshot, then merges its own
changes not yet acknowledged on top.** Those have newer stamps where they
matter, so the watch goes on showing what the user did there until the phone
has it.

The phone sends a snapshot when its store changes in a way that affects one
(by a local write, by sync, or by merging the watch's changes), when the date
changes, and when the watch asks for one.

## Changes from the watch

The watch writes through `TodoStore` as any app does: `setCompleted` to
complete or reopen, and creating a task in My Day, which writes all the
fields a new task has, with `myDay` today and `myDayOrder` at the top. Each
write goes into the Replica's outbox as usual.

The watch sends the outbox's records to the phone as a batch with an id,
again and again until it is acknowledged. The phone merges the batch with
`mergeDurably(records, publish = true)`, so that the records go into the
phone's own outbox and on to the bucket at its next sync, and **only then**
acknowledges the batch id. The watch then calls `acknowledge` with that
batch's entries, which clears only those whose records have not changed again
since. On getting a batch the phone also runs a sync round, so the change
reaches the other devices without waiting, and sends a fresh snapshot. It
sends that snapshot *before* acknowledging, so that the watch has its changes
back from the phone before it forgets them, and nothing flickers.

A batch holds the outbox's records that are not in an earlier batch still
waiting, so a record changed again while its batch waits goes in a second
one, and batches can be acknowledged in any order.

**Asking for a refresh.** When the watch app opens, it asks the phone for a
snapshot, and the phone runs a sync round first. Otherwise the watch is only
as fresh as the phone, which syncs about hourly when out of view.

**Out of reach.** When the phone cannot be reached at all, the watch shows
the last snapshot (with its own changes on top) and keeps its outbox, which
goes when the phone is back. The app should say, quietly, when it last heard
from the phone.

## Messages

As first built (`android-app`, `watchlink/.../Messages.kt`). Both are JSON in
UTF-8, with records in their usual form:

```
snapshot  { "format": "todo-alternative-watch-snapshot", "v": 1,
            "date": "YYYY-MM-DD", "sentAt": ms, "records": [ ... ] }
changes   { "format": "todo-alternative-watch-changes", "v": 1,
            "id": "<batch id>", "records": [ ... ] }
```

`sentAt` is the phone's time. It makes each snapshot differ from the last,
so one sent in answer to a refresh request is delivered even when nothing
else has changed, and the watch knows it has heard from the phone.

`v` is raised only by a change that a reader of the older version would get
wrong; keys a reader does not know are ignored. **A reader refuses a message
with a higher `v` than it knows, and leaves things as they are:** the watch
goes on showing what it has, and says that it needs updating; the phone
leaves the batch unacknowledged, so the watch keeps its changes until the
phone app is updated. (The phone does not yet tell the user that.)

## Voice

New tasks are entered by voice, with typing as the fall-back the platform
offers. Both platforms have system text input that starts with dictation
(Wear OS's `RemoteInput`, or the speech recognizer; watchOS's `TextField`),
so the app needs no speech recognition of its own. Whether dictation works
on the watch with the phone out of reach depends on the watch and its
network, and is to be tried on the watches we test with.

## Wear OS

- **A `:wear` module in `android-app`**, using `:core` unchanged (it is plain
  Kotlin on the JVM). The watch's store can be kept in memory and saved to a
  file, or use the `:sqlite` module; it is small either way.
- **Transport: the Wearable Data Layer.** The snapshot is a `DataItem` at a
  fixed path, which the system keeps and delivers when the two are connected.
  Each batch of changes is a `DataItem` of its own; the phone deleting it
  after merging is the acknowledgement, as the deletion reaches the watch in
  turn. (The watch app, when it starts, takes a batch it sent whose
  `DataItem` is gone as acknowledged. Clearing Google Play services' data on
  the watch would so lose changes not yet delivered; accepted.) A refresh is
  a `MessageClient` message. The phone receives all of it
  in a `WearableListenerService`, which the system starts when needed, so the
  phone app need not be running.
- **Both apps must have the same application id and be signed with the same
  key**, or the Data Layer will not connect them. Release builds from
  `keystore.properties` do; debug builds made on different machines do not.
- **Reach.** The Data Layer uses Bluetooth, and can also go over Wi-Fi or
  through Google's servers when both are online; whether that works on the
  Galaxy Watches with the phone in another room is to be checked.
- **Testing before Google Play:** enable developer options and wireless
  debugging on the watch, `adb pair` and `adb connect` over Wi-Fi, and
  `adb install` the watch's APK. On Google Play, the watch app is installed
  from the watch (installing the phone app does not install it), and the
  internal testing track supports Wear OS.

## Apple Watch

The same design, on different plumbing. Apple's and Google's watches ended
up with much the same facilities, so the mapping is close.

- **A watchOS app target in `ios-app`**, embedded in the iOS app and
  distributed with it (one App Store listing; TestFlight includes it). It uses
  the `TodoCore` package, which needs only Foundation (CryptoKit is in it, but
  the watch does no cryptography), and `TodoSQLite` if the store is kept in
  SQLite, which watchOS has.
- **Transport: WatchConnectivity (`WCSession`).**
  - The snapshot is the *application context*
    (`updateApplicationContext`): the system keeps only the latest one and
    delivers it when it can, which is exactly a snapshot's meaning.
  - A batch of changes is a *user info transfer* (`transferUserInfo`):
    queued, delivered in order, even if the receiving app is not running.
  - The acknowledgement goes back the same way, or as the reply to a
    message when the two are in touch.
  - A refresh is a message (`sendMessage`), which can wake the iOS app in
    the background when the phone is reachable.
- **Reach.** The watch talks to its iPhone over Bluetooth, or over Wi-Fi when
  both are on a known network. What it can do with the phone off or out of
  range (cellular models included) is to be checked.
- **Decision 20 is not touched:** the watch app does no cryptography, and
  WatchConnectivity's is the platform's.
- **Glanceable:** a WidgetKit widget (watch face complication and Smart
  Stack) is the equivalent of a Wear OS Tile.
- **Testing** needs a Mac with Xcode, an Apple developer account, and a
  paired iPhone and Apple Watch. CI can build it and run it in a simulator,
  as with the iOS app now.

## Order of work

1. Try the phone's existing notifications on the Galaxy Watches (nothing to
   build), and check how far the Data Layer reaches with the phone in another
   room.
2. The Wear OS app: My Day shown and updated by snapshot; complete and
   reopen; the outbox and acknowledgement; then new tasks by voice.
3. A Tile with the first few open tasks in My Day.
4. The Apple Watch app (begun; the iOS app has run on an iPhone).

## Open questions

- How fresh the watch can be when the phone is out of view for a long time:
  whether a refresh request reliably wakes the phone to sync, on both
  platforms.
- Whether to show completed tasks on the watch at all, or only for a short
  while to allow undoing. As first built, all of those in My Day are shown,
  under the open ones.
- The phone app updated without the watch app, or the reverse: see
  [Messages](#messages) for what is done so far, which is the least that
  loses nothing. On Wear OS the two are installed separately; on watchOS they
  come together.
- A new day: the phone sends a snapshot only when something prompts it (a
  change, a request, its hourly background sync), not at midnight. The watch
  needs none to empty My Day, as it goes by its own date.
