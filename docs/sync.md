# Sync and encryption

How a user's devices keep the same tasks, through object storage that cannot
read them. The code is `sync-s3-js`; the hooks it uses are in `store-js`
(`replica.js`). This describes the design as built, then what is still open.

## Goals

- Each device holds a full copy and can write at any time, online or not.
- Devices converge by exchanging data through S3-compatible object storage and
  nothing else. There is no application server.
- **A breach of the storage exposes no user data.** Everything is encrypted on
  the device, with a secret the storage provider never sees. This is the
  primary goal: whoever runs the storage, including us if we ever offer one,
  holds only ciphertext.
- The web app and any native app sync in exactly the same way.

## The secret, and setting up a device

A user's data is protected by a secret: 32 random bytes that every device
syncing it holds. **The secret can be replaced**, which is how a device is
removed: the devices that stay are given a new one and the removed device is
not. Each secret's lifetime is an *epoch*. How that works, and what it can
and cannot promise, is in [removing a device](device-revocation.md); this
document covers what happens within one epoch.

What a device is configured with is the *storage*: its address, region,
bucket, optional folder, access key and secret key. Beyond that:

- **Each device has keys of its own**, made on it and never leaving it. The
  secret is delivered wrapped to each device's key.
- **The user holds a recovery kit**, shown once when sync is first set up and
  kept on no device. It is the only thing that can remove a device, and the
  way back in after losing every device.
- **A setup code** (`todo-alternative-sync-3.…`) adds one device: the user
  copies it from a device that is syncing and pastes it into the new one. It
  holds the storage details, the current secret and a one-off invitation.

Consequences, accepted:

- Anyone with an unused setup code, or the recovery kit, can read and change
  the tasks. A setup code stops being any use when the secret is next
  replaced; the recovery kit never does.
- In the browser, the storage details and the current secret are stored
  unencrypted in the app's own storage (the Android app encrypts them under
  a key in the Android Keystore, decision 18). Either way a compromised
  device is compromised, until it is removed.
- The storage credentials are shared by all devices, so after removing a
  device the user changes them at the provider. The app passes the new ones
  to the other devices.

(Before December 2026 there was one secret for good, carried in a
`todo-alternative-sync-1.…` setup code that was also the backup. Nothing is
carried over from that, and the code for it is gone.)

## Encryption

`crypto.js`, using only the Web Crypto API.

- From an epoch's secret, HKDF-SHA-256 derives the encryption key (AES-256-GCM) and a
  **vault id**, a public 128-bit name for "data under this secret" used in
  object paths. It reveals nothing about the secret.
- Each stored object is `'TDA' | format version | 12-byte random nonce |
  ciphertext and tag`.
- AES-GCM authenticates: an object not made with the secret, or altered, is
  rejected. Each object's path is authenticated with it, so the storage cannot
  substitute one object for another.

**What the storage can see:** the vault id, a random id for each device, how
many objects each device writes, their sizes and when; and each device's
public keys, and when devices were added and secrets replaced. It cannot see any
content, nor list names, counts of tasks, or anything derived from them. Sizes
are not padded.

**What the storage (or someone with its credentials but not the secret) can
do:** delete objects, withhold them, or add junk. Junk is detected and skipped.
Deletion is not data loss, since every device holds a full copy, though devices
would stop receiving each other's changes. Withholding one device's objects
selectively would go unnoticed.

## Layout and protocol

`engine.js`.

```
<folder>/<vault id>/<device id>/<sequence number, 10 digits>
```

Each object is an encrypted batch of records: `{ v: 1, records: [...] }`. A
device writes only under its own id, so no two devices ever write the same
object, and no locking or conditional writes are needed from the storage.

One round of sync:

1. **Pull.** List the device folders. For each other device, list its objects
   after the last one dealt with (a per-device cursor), fetch each in order,
   decrypt, and merge its records into the local store. An object that cannot
   be read is set aside and retried in later rounds (below).
2. **Push.** If the outbox (below) is not empty, upload those records as this
   device's next object.
3. **Compact**, occasionally (below).

A round with nothing to do costs one listing per device and no writes. The app
runs a round at start, about two seconds after a local change, every minute
while open, and when the device comes back online.

**Why this is enough.** Merging records is commutative and idempotent (see
[data model](data-model.md)). So the protocol does not need to deliver each
change exactly once or in order: it only needs every device's records to reach
every other device eventually. Sending or fetching something twice is harmless.

**The outbox.** `store-js` keeps, in the same storage transaction as each
write, the set of record ids changed on this device and not yet uploaded.
Changes made by the user and imported backups go in; records fetched by sync do
not. After a successful upload the entries are cleared, unless the record
changed again meanwhile. It is kept in storage, not memory, because several
browser tabs share it.

**Crash safety.** The rule is never to record that something was sent or
merged before it safely was:

- The cursor for a device moves only after that object's records are durably
  stored locally.
- The outbox is cleared only after the upload succeeds.
- A sequence number is claimed (saved locally) *before* uploading, and never
  reused. If an upload's fate is unknown, the same records go again under the
  next number. Other devices may already have fetched the first attempt, so
  its number must never come to mean different content.

**Unreadable objects.** An object that will not decrypt is usually junk: not
written with the secret, or damaged for good. But a store can also return the
wrong bytes for a sound object for a while, and treating that as junk would
lose what the object holds. So the engine moves on to the objects after it
(nothing depends on order), remembers it, and tries it again every round. It
gives up, with a warning, only after it has failed at least five times over
at least three days. The cursor for that device does not move to an object
that could not be read, so junk with a high sequence number cannot hide what
the device writes afterwards; the object is remembered separately and skipped
when it is listed again. Until then the object counts as not merged, so this
device's compactions do not cover or delete it. If another device, which could
read it, compacts it away, its contents arrive in that compaction object.

A *newer format* is different: a device stops and tells the user to update,
since what follows may depend on understanding it. What says a vault is in a
newer format is its signed epoch record. Within a vault, a batch that opens
but declares a newer version stops the reading of that device's objects; an
object whose unauthenticated version byte is unknown is treated as junk,
because anyone with the storage credentials can write one.

**Tabs.** Browser tabs share one device id and one outbox, so only one may sync
at a time. The web app uses the Web Locks API for this.

**Pointing at different storage.** Sync state is kept per target (address,
bucket, folder and vault). On first use of a target, everything the device
holds is queued for upload. A new epoch is a new vault, and so a new target.

## Compaction

Without it the storage would grow for ever, and a new device would fetch every
batch ever written.

After about 200 objects have gone by, a device uploads *everything it holds* as
one object, marked with `covers`: for each device, the sequence number up to
which that device's objects are now redundant, because this device had merged
them all. It then deletes those objects.

Why this loses nothing: a device that had not yet fetched a deleted object will
fetch the compaction object instead, because that is new and so lies beyond its
cursor. If a later compaction deletes that object, it does so only after
writing a replacement that includes it. Readers need no special handling; a
compaction object is merged like any other. A reader that finds an object
listed but already deleted stops reading that device for the round and picks
up the compaction object next time.

Deleted records (tombstones) are kept in compaction objects indefinitely. They
are small, and dropping them safely would need knowledge of every device that
ever existed.

## Requirements on the storage

- The S3 operations PutObject, GetObject, DeleteObject and ListObjectsV2, with
  Signature Version 4. `s3.js` implements these directly; there is no SDK.
- **Consistency:** once an upload succeeds, later listings and reads see it.
  AWS S3 provides this, as do the common alternatives as far as we know; check
  before relying on another.
- **For the web app, CORS:** the bucket must allow the app's origin, methods
  GET, PUT and DELETE, and any request headers.
- Credentials that can read, write, list and delete within the folder.

## Storage other than S3

Nothing in the engine is particular to S3. It needs a store with four
operations, so other storage can take the bucket's place beneath it, with the
encryption, setup codes, recovery kit and removal of devices as they are. The
reason to want that is that a bucket is hard to set up (see the end of this
document), while many people already have storage that an app may use a
private corner of.

The iOS app has the first of these, through iCloud
([decision 35](decisions.md)). **It is an experiment: tested only against a
CloudKit held in memory, and not yet run against the real one.** This section
is for whoever tries another.

**What the engine needs** (`ObjectStore` in the iOS app, with
`CloudObjectStore` as the example; the object given as `objects` in
`sync-s3-js`):

| Operation | What it must do |
| --- | --- |
| put | Write an object of any size under a key, over what is there, if anything. Return only once it is stored. |
| get | Give the object's bytes, or say that there is none, as distinct from failing. |
| delete | Succeed whether or not the object was there. |
| list | Give the keys under a prefix, after a given key, in byte order; and with the delimiter `/`, the distinct "folders" instead. |

- **Once a put has returned, every later get and list, from any device, must
  see it.** This is the requirement most likely to fail, and quietly: the
  cursor for a device moves past an object that a listing left out, if a
  later one was in it, and that object is then not fetched. Its contents may
  still come in a later compaction, but a device that missed it may also
  compact, and delete it as though it had been merged.
- **Nothing else is asked of it:** no locks, conditional writes or
  transactions, as no two devices write the same task object.
- Folders need not exist. A store with flat names can hold whole keys as
  names, and the listing can be worked out on the device.

**What doing it for iCloud taught:**

- **Do not list with a query or search** unless it is documented to be up to
  date. They often read an index that lags behind the writes. A feed of
  changes since a token, where there is one, is a better source: keep the
  names of all the objects, ask for the changes before each listing, and
  start again from nothing when the token is refused. Compaction keeps the
  names to a few hundred, so they can be held in memory.
- **Tie the configuration to one account,** and check it before every
  operation. An account, unlike a bucket, can be switched under the app, and
  the tasks must not follow into another person's or an employer's.
- **Do not put back what the user deleted.** Make the container only when
  sync is set up. If it is missing later, say so and stop.
- **Removing a device cannot revoke its access to the storage.** There is no
  storage key to change: it can read nothing new, but can damage what is
  there for as long as it is signed in. The app has to say so, and tell the
  user to remove the device from the account as well.
- **Fail soon.** Platform libraries may hold an operation back and retry for
  hours or days. A round should fail, and be tried again by the app.
- **The provider learns who the user is,** as it holds the account, though
  still nothing of the tasks. What the storage can see is otherwise as above.
- **Other apps will be handed its setup codes,** so a new kind of storage
  needs an entry in [formats](formats.md) section 7.

**Candidates.** iCloud serves Apple devices only. These two have web APIs, so
that one might serve every platform and people with a mixture of devices.
Neither has been tried. Each needs a sign-in flow in every app and our
registration with the provider, and the consistency of each is not known.

| | For | To find out |
| --- | --- | --- |
| Google Drive's [application data folder](https://developers.google.com/workspace/drive/api/guides/appdata) | Hidden, and only for the app. Its scope, `drive.appdata`, is classed as non-sensitive. The [change feed](https://developers.google.com/workspace/drive/api/reference/rest/v3/changes/list) can be asked about that folder. | Whether that scope alone is enough for the change feed, on which the reference contradicts itself. Whether the feed has every finished write. |
| OneDrive's [app folder](https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/special-folders-appfolder?view=odsp-graph-online) | A folder for the app, with a delta feed. | The permission for that folder alone is [for personal accounts only](https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/permissions_reference?view=odsp-graph-online). There is an unanswered [report](https://learn.microsoft.com/en-us/answers/questions/5983388/personal-onedrive-newly-consented-apps-get-403-acc) of it failing for users new to an app. |

## Looking in: the sync scope

With no server between the devices, there is nowhere to look to see whether
sync is working or what it has left in the storage, and the bucket itself
holds only encrypted objects with numbers for names. Most people need only
"synced a minute ago". For those who want more, the web app has a **sync
scope**, reached by a small link under the sync buttons in Your data
([decision 27](decisions.md)). It only looks; nothing in it changes how sync
behaves.

It shows three things:

- **On this device:** what the device has on record. Its id and epoch, the
  folders it works in, how many changes wait in the outbox, the cursor for
  each other device, how many objects have gone by since the last
  compaction (and so how near the next is), whether the last round left it
  holding everything the storage did, and any objects being retried or given
  up on.
- **In the storage:** for each device, how many objects its folder holds,
  their total size, when the newest was written, and how much of it this
  device has merged. Also the size of the membership records, and any other
  folder beside them that looks like sync's: an old vault that could not be
  cleared away after a device was removed, or another set of devices sharing
  the folder. This takes listings (one each for the vault, the membership
  records and the folder, and one more for each such other folder; no
  object is fetched), so it is done only when the user asks.
- **Activity:** every request to the storage since the tab was opened, round
  by round: what brought the round on, what it received and sent, and each
  request's object, status, size and time. Rounds with nothing to do, which
  come one a minute, are kept as a single entry. This is held in memory
  only, and each tab has its own.

All of it can be copied as text, to keep or to send to someone who is
helping. It contains object names (which are ids and numbers), the storage
address, and device names; no credentials, secrets, or task content. The
request record keeps a request's method and address and never its headers,
which carry the signature.

The first two come from `inspect()` in `sync-s3-js`, on `DeviceSync` and
`SyncEngine`. **What `inspect()` returns is a description for people, not an
interface:** it reports the engine's private state, and will change whenever
the engine does. Nothing should make decisions from it. The object store's
`list()` takes `details: true` to give sizes and dates for this; a store that
does not is reported as "size not known". The activity record is the web
app's own (`js/scopelog.js`), a wrapper around the `fetch` it gives the
storage client.

The Android app has the same scope, a screen reached from the same place in
Your data, over its own port of `inspect()` and `list()` with details. Its
activity record wraps the HTTP transport it gives the storage client, and
covers everything since the app's process started (background rounds
included), as Android has no tabs. The iOS app has it too, in the same way: a
screen from the same place, over its own port of `inspect()`, with its
record kept for as long as the app's process lives. The command-line client uses `sync-s3-js` and
could print `inspect()` with little work; it does not yet.

## Verification

- The request signing reproduces the worked examples in the AWS documentation.
- The engine has hand-written tests for each crash point above, for
  unreadable and newer-format objects, and for compaction.
- **A second randomized simulation** (`simulation-devices.test.mjs`) does the
  same for devices being added and removed, including a stolen device that
  misbehaves for as long as it can. See
  [removing a device](device-revocation.md).
- **A randomized simulation** (`sync-s3-js/test/simulation.test.mjs`) is the
  main evidence that the scheme converges and loses nothing. Up to five
  devices, some with two tabs sharing storage, make random edits and run sync
  rounds that are interleaved at every request to the object store. Requests
  fail; uploads and deletions succeed without the device hearing back; some
  reads return rubbish or half an object; devices
  crash mid-round and restart from storage; devices join part-way; every
  device's clock is different and sometimes jumps back; and compaction
  thresholds are small, so devices compact concurrently with each other and
  with everything else. An oracle merges every edit directly as it is made.
  At the end every device, and one that joins only then, must hold exactly
  the oracle's records: that checks both that devices agree and that what
  they agree on includes every edit. Each run is replayable from its seed.
  100 runs are part of the normal tests. Soaks of 5,000 runs (about 1.1
  million edits, 90,000 crashes, 35,000 compactions) and, after garbled reads
  were added, 3,000 more (23,000 garbled reads) passed.
- The simulation was checked for its ability to find faults by breaking the
  engine deliberately. It fails when the outbox is cleared before the upload,
  when a sequence number is reused, when compaction reads from memory rather
  than storage, when compaction deletes more than it merged, when an
  unreadable object is skipped at once rather than retried, and when
  compaction covers an object still being retried. Advancing a
  cursor before the records are stored is caught by a hand-written test
  instead. Two other changes (moving past a listed-but-missing object, and
  compacting after an incomplete pull) turn out to be harmless on a consistent
  store; the code keeps the cautious behaviour.
- **What the simulation does not model:** an object store that is not
  read-after-write consistent; two installations sharing a device id;
  failures and delays inside local storage operations (covered only by the
  hand-written tests); and the browser itself (the Web Locks mutual exclusion
  between tabs is stood in for by a flag).
- `sync-s3-js/tools/fake-s3.mjs` is a small stand-in S3 server that checks
  signatures. The library's tests and the web app's browser tests run against
  it over HTTP, the latter from real pages (so CORS and browser-set headers are
  exercised).
- Both of those also run against a real S3-compatible server, SeaweedFS, in
  CI and on request locally: the library's client and a sync round trip with
  compaction (`sync-s3-js/test/real-s3.test.mjs`), and the web app's browser
  sync tests. SeaweedFS is used rather than MinIO because of MinIO's licence
  change.
- A TLA+ model of the engine (`sync-s3-js/spec/`), an experiment, checks
  every order of steps for a few devices stopping at any point, and finds
  nothing lost; so far run at small sizes only.
- **Hosted services: used from the apps, and one tested in CI.** People
  have synced through hosted S3-compatible storage from the apps on their
  devices. `sync-s3-js`'s CI has a job that runs the real-server test against
  DigitalOcean Spaces, in an account used only for testing, once its bucket
  and key are set up (that repository's README, "Tests"). Nothing runs
  against AWS S3 itself.

## Open questions and known limits

- **Removing a device** has limits of its own, listed in
  [removing a device](device-revocation.md): what the removed device already
  holds, and what it can still do until the storage credentials are changed.
- **Setup by QR code** goes one way only: the web app shows a setup code as a QR code and the
  Android app scans it (decision 19). The Android app shows its codes as text, and the web app
  does not scan.
- **A cloned device.** If a device's storage is copied to another machine, the
  two share a device id and will overwrite each other's objects. Where the
  storage supports conditional writes (`If-None-Match: *`), using them would
  turn this into a detectable error.
- **Clocks.** Conflicts are settled by timestamp. A device whose clock is far
  ahead wins conflicts it should lose until others have seen its stamps; after
  that the hybrid clock keeps ordering correct, though stamps no longer track
  real time. Nothing currently rejects absurd stamps.
- **Junk delays cleanup.** Because an unreadable object is retried for three
  days before being given up on, genuine junk in a device's folder holds back
  compaction of that folder for that long. Harmless, but objects accumulate
  meanwhile.
- **Withheld objects** are not detected (sequence numbers may have gaps by
  design). A signed per-device manifest could address this.
- **Setting up a bucket is too hard for most people.** Creating a bucket,
  an access key and CORS rules, then filling in the form, was confusing even
  for a technical user setting up DigitalOcean Spaces. Options include
  step-by-step guides per provider, storage the user already has (see
  "Storage other than S3"), and the hosted option below. The first now
  exists: the site's [help with setting up storage](https://todo-alternative.com/storage-setup.html),
  which every app's set-up form links to (December 2026).

  One trap, met in December 2026: the form wants the provider's address and
  the bucket separately, as S3 has them, but DigitalOcean's site offers an
  "origin endpoint" to copy with the bucket (and region) already in it,
  `https://<bucket>.<region>.digitaloceanspaces.com`. That is not what goes
  in "URL" (called "Storage address" until December 2026). For a Space
  `my-space` in `sfo3`:

  | Field | Value |
  | --- | --- |
  | URL | `https://sfo3.digitaloceanspaces.com` |
  | Bucket | `my-space` |
  | Region | blank (`us-east-1`); this worked |
  | Bucket name in the host name | not ticked |

  Pasting the origin endpoint as it is would apply the bucket twice: by the
  code, everything would land under a folder named after the bucket, or
  with the box ticked the host would not exist. Neither has been tried. The
  form could recognise such an address and split it (in the web, Android and
  iOS apps alike). Left for now, until more is known about what other
  providers show.

  Another, the same month: an access key made with read permission only.
  DigitalOcean's page for making a key does not make the choice obvious.
  Every write is then refused with 403, but in the browser it looks like a
  CORS fault ("No 'Access-Control-Allow-Origin' header is present"), because
  the storage's refusal carries no CORS headers and the browser hides it
  from the page. The app can say only that it could not reach the storage.
  A CORS fault of the bucket's own fails earlier, at the preflight. Asking
  the storage from outside a browser (the command-line client) shows its
  real answer.

  The region is a smaller trap. Left blank it means `us-east-1`, which is
  what requests are then signed with. DigitalOcean and Backblaze both worked
  with it blank (tried in December 2026), so the apps' forms say "leave
  blank if unsure". Amazon is the exception: a bucket in another region is
  expected to refuse the request, and the app's message then blames the keys
  ("The storage refused the access key or secret key").

  An idea for later: **provider-aware warnings** in the form. Where the URL
  shows which provider it is, the form could point out values that look
  wrong for it. They would be warnings that do not stop the user going on,
  since what a provider accepts cannot be predicted for certain. Two to
  start with:

  - An Amazon URL that names a region (`https://s3.us-west-2.amazonaws.com`)
    with the region blank or different. The form could offer to fill it in.
  - A URL with the bucket's name already in it, as above.

  The checks could go in sync-s3-js, for the web and Windows apps to share,
  with test vectors for the Android and iOS versions.
- **A hosted option** for users without their own bucket needs an account
  service to issue per-user storage credentials. The encryption design already
  means such a service would hold nothing readable.
- **Large stores.** A compaction object is the whole data set in one upload,
  held in memory. Fine for task data; attachments would need another approach.
- **Format changes.** The signed epoch record states the format of its
  vault, and a device that meets a newer one stops and tells the user to
  update. Moving to a new format is therefore a new epoch. No such move has
  been made yet, so the path is untried.
