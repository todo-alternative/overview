# Formats and rules every implementation must match

This is the contract between implementations of todo-alternative: the
JavaScript libraries (`store-js`, `sync-s3-js`) used by the web app, and the
native ports in the Android and iOS apps. Devices running different
implementations share one bucket and merge each other's records, so anything
here that differs between them can lose or corrupt a user's data, usually
without any error.

**The JavaScript code is the reference.** Where this document and the code
disagree, the code is right and this document is wrong; fix it. The test
vectors (see the end) are generated from the JavaScript code, and a port is
correct when it reproduces all of them.

Explanations of *why* things are as they are live in
[data model](data-model.md) and [sync and encryption](sync.md). This document
says only *what*, precisely.

Conventions: "string comparison" always means comparing UTF-16 code units, as
JavaScript's `<` does (Kotlin's `String.compareTo` does the same; Swift's `<`
on `String` does **not**, so compare `utf16` views). Every string this
document defines a format for is ASCII, where this is the same as comparing
bytes. "JSON" means RFC 8259 JSON encoded as UTF-8 with no byte-order mark.

## 1. Records

Everything stored and synced is a record, a JSON object:

```json
{ "id": "…", "type": "task", "f": { "title": "Buy milk" }, "s": { "title": "0mj1x2k9a-000-k3v9q0zt" } }
```

- `id`: a non-empty string.
- `type`: a non-empty string. It never changes once a record exists.
- `f`: an object of field values. Values are any JSON value.
- `s`: an object of stamps (section 2), one per field: the stamp of the write
  that set that field.

**Valid record.** An object with `id` and `type` non-empty strings, `f` and
`s` non-null objects (see the note), and every value in `s` a valid stamp. A field in `f` with no stamp in `s` is ignored when merging into a
record already held (but see merge rule 1). Records that
are not valid are skipped wherever records arrive from outside (sync, backup
import), never fatal.

> Note: the JavaScript check is `typeof x === 'object' && x`, which also
> accepts arrays for `f` and `s`. An array there has no useful keys, so a port
> may reject it; it must not crash on it.

**Preserve everything.** A port must store and forward record types, fields
and values it does not understand, unchanged. Newer versions of the app add
fields (and may add types), and an older device that dropped them would
destroy them for everyone when it next compacts (section 8.5). In practice:
keep each field's value as a raw JSON value, not only as typed properties.
Numbers must round-trip exactly: values written by JavaScript are IEEE 754
doubles (times in ms are integers below 2^53).

> Notes for ports, from the Android one. Platform JSON libraries tend to differ
> from JavaScript's `JSON` in small ways that matter here: how a double is
> written (JavaScript writes the shortest digits that read back as the same
> double, `1e+21` but `100000000000000000000`, `1.5e-7` but `0.000001`), which
> characters a string escapes (only `"`, `\`, control characters and lone
> surrogates), and whether a repeated key keeps its first position (it does).
> The Android port has its own small reader and writer for this reason, tested
> against Node's output. One JavaScript behaviour no port need copy: objects
> list keys that look like array indices (`"2"`) first. No format here uses
> such keys, but where a value is compared as JSON text (section 5.5, "equal by
> value"), the key order of an object value matters.

**Merge.** Merging an incoming record into the local one (same `id`):

1. If there is no local record, the incoming one is taken as it is, including
   any value that has no stamp.
2. If the `type`s differ, the incoming record is ignored.
3. Otherwise, for each field in the incoming `s`: if the local record has no
   stamp for it, or the incoming stamp is greater (string comparison), take
   the incoming value and stamp. Equal stamps keep the local value.

Records are never removed. Deletion is a field (`deleted: true`), merged like
any other.

## 2. Stamps and the clock

A stamp is a 22-character string:

```
mmmmmmmmm-ccc-nnnnnnnn
```

- `m`: milliseconds since the Unix epoch, base 36, lower case, zero-padded to 9.
- `c`: a counter, base 36, zero-padded to 3 (0 to 46655).
- `n`: the node id, 8 characters of `[0-9a-z]`.

Valid: matches `^[0-9a-z]{9}-[0-9a-z]{3}-[0-9a-z]{8}$`. Stamps order by string
comparison.

**Node id.** Random, chosen afresh each time a store is opened (it is not
saved). The JavaScript code takes 8 random bytes, each `% 36`, as base-36
digits; any uniformly random choice will do.

**The clock** holds `(ms, counter)`, starting at `(0, 0)`.

- *Issuing* a stamp: read the wall clock `t` (ms). If `t > ms`, set
  `ms = t, counter = 0`. Else if `counter < 46655`, increment `counter`. Else
  `ms += 1, counter = 0`. The stamp is `(ms, counter, node id)`.
- *Observing* a stamp `(m, c, _)`: if `m > ms`, or `m == ms` and
  `c > counter`, set `ms = m, counter = c`.
- Every stamp of every record is observed when records are loaded from local
  storage and whenever a record changes by merge, so that later local writes
  sort after everything this device has seen.

## 3. Ids

- **Record ids** created by the app: a random UUID version 4, lower-case hex
  with hyphens (`3f0c…-…`), 36 characters.
- **Device id**: the same form, created once per installation, kept in local
  storage for good. Sync relies on its format (section 8.1).
- **The built-in Tasks list** has the fixed id `inbox` and no record.
- **Imported from Microsoft To Do**: the first 16 bytes of
  SHA-256 of the UTF-8 text `mstodo:<kind>:<Microsoft id>`, formatted as a
  UUID (lower-case hex, hyphens after 8, 12, 16 and 20 hex digits, version
  bits *not* set). `kind` is `list`, `task` or `step`. Ports need this only if
  they import from Microsoft To Do; the plan is that only the web app does.

Ids are compared, as a tie-break in ordering, by string comparison.

## 4. Order keys

`order` fields hold a fractional key: the base-62 digits of a fraction in
(0, 1), using the digit alphabet

```
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
```

which is in ASCII order, so string comparison matches numeric order. Valid:
matches `^[0-9A-Za-z]*[1-9A-Za-z]$` (no trailing zero digit).

Items with order keys are sorted by key, then by id (both string comparison).

**Generating keys**: `keyBetween(before, after)`, either side possibly absent.
Ports must generate exactly the same keys as `store-js/src/order.js`. Other
keys would still sort correctly, but would not match the test vectors, and
could grow longer. Below, `D` is the alphabet, `digit(ch)` a character's index
in it, `x[i..j)` a substring.

- Neither side: `V`.
- Only `before` = `a`: for the first `i` where `digit(a[i]) < 61`, return
  `a[0..i) + D[digit(a[i]) + 1]`. If every digit is `z`, return `a + "1"`.
- Only `after` = `b`: for each `i` in turn, with `d = digit(b[i])`: if
  `d > 1`, return `b[0..i) + D[d - 1]`; if `d == 1` and `i` is not the last
  index, return `b[0..i+1)`. If the loop ends (`b` is zeros then a single
  `1`), return `b` without its last digit, then `0z`.
- Both: `before >= after` is an error; otherwise `midpoint(before, after)`:

```
midpoint(a, b):            # a: lower digits ("" = 0); b: upper digits, or none (= 1)
  if b is present:
    n = number of leading positions where (a[n] if n < len(a) else '0') == b[n]
    if n > 0: return b[0..n) + midpoint(a[n..], b[n..])
  da = digit(a[0]) if a else 0
  db = digit(b[0]) if b is present else 62
  if db - da > 1: return D[(da + db + 1) / 2]      # integer division: half rounds up
  if b is present and len(b) > 1: return b[0]
  return D[da] + midpoint(a[1..], none)
```

## 5. The task model

### 5.1 Record types and fields

| Type | Fields as written |
| --- | --- |
| `list` | `name` (string), `order` (key), `createdAt` (ms), `deleted` (bool) |
| `task` | `listId` (string), `title` (string), `note` (string), `important` (bool), `completedAt` (ms or null), `myDay` (date or null), `dueDate` (date or null), `order` (key), `createdAt` (ms), `deleted` (bool); and on some imported tasks `imported` (object) |
| `step` | `taskId` (string), `title` (string), `completed` (bool), `order` (key), `createdAt` (ms), `deleted` (bool) |

A *date* is `YYYY-MM-DD`, a calendar date with no time zone, and must be a
real date (`2026-02-30` is not). "Today" is the device's local date.

### 5.2 Reading fields

Values from other devices are not trusted. When interpreting a record, each
field is read as follows, whatever is stored (the raw value is still kept and
synced as it is):

| Field | Read as |
| --- | --- |
| `deleted`, `important`, `completed` | JavaScript truthiness: false for absent, `null`, `false`, `0`, `""`; true for anything else, including `"false"`, `[]` and `{}` |
| `name`, `title`, `note`, `taskId` | the value if a string, else `""` |
| `listId` | the value if a non-empty string, else `inbox` |
| `order` | the value if a valid order key, else `V` |
| `createdAt` | the value if a finite number, else 0 |
| `completedAt` | the value if a finite number, else absent. A task is completed when this is present (0 counts) |
| `dueDate` | the value if a valid date, else absent |
| `myDay` | the task is in My Day exactly when the value equals today's date as a string |

### 5.3 What is visible

- A record whose `deleted` reads true is ignored entirely.
- A task is visible only if its `listId` is `inbox` or the id of a visible
  list record.
- A step is visible only if its `taskId` is a visible task.
- Records of any other type are ignored by the model (but kept and synced).

### 5.4 Views and sorting

Comparators (all ties fall through to the next rule, ending with order then id):

- *newest*: `createdAt` descending.
- *completion*: `completedAt` descending.
- *due*: `dueDate` ascending (string comparison), then *newest*.
- *manual*: order key, then id.

| View | Open tasks | Completed tasks |
| --- | --- | --- |
| My Day | in My Day, by *newest* | in My Day, by *completion* |
| Important | `important`, not completed, by *newest* | none |
| Planned | with a `dueDate`, not completed, by *due* | none |
| Tasks (`inbox`) or a list | in that list, by *manual* | in that list, by *completion* |
| Search | title, note or a step title contains the query, by *newest* | same, by *completion* |

User lists are sorted by *manual*; steps within a task by *manual*.
Planned groups (Earlier, Today, Tomorrow, Later) are by comparison with today
and today + 1 day.

**My Day suggestions** are open tasks not in My Day, in groups. Each task
goes in the first group it fits, and empty groups are left out:

| Group | Tasks | Sorted |
| --- | --- | --- |
| `yesterday` | `myDay` is the date before today | *newest* |
| `overdue` | `dueDate` before today | *due* |
| `today` | `dueDate` is today | *newest* |
| `upcoming` | `dueDate` after today | *due* |
| `recent` | `createdAt` at or after now minus 7 × 86,400,000 ms | *newest* |

`myDay` here is the stored value, read as a date (anything that is not a
valid date counts as none).

Search: trim the query; if empty there are no results. Otherwise compare
lower-cased text (Unicode default lower-casing, not locale-specific) by
substring.

Counts (shown beside each view) are the number of open tasks.

### 5.5 Writes

Each user action is one *commit*: every field it writes gets the same newly
issued stamp. A field whose value would not change (equal by value, and
already stamped) is not written. Stamping a field rewrites it in `f` and `s`
only; other fields keep their stamps.

Which fields each action writes matters, because conflicts are settled per
field:

| Action | Fields written |
| --- | --- |
| Create list | all four: `name` (trimmed; `Untitled list` if empty), `order` = key after the last list, `createdAt` = now, `deleted` = false |
| Rename list | `name` (trimmed; ignored if empty) |
| Delete list | `deleted` = true (its tasks are untouched) |
| Create task | all ten fields (title trimmed; ignored if empty). `order` = key before the first open task in the list. `myDay` = today if created in My Day |
| Edit task | only what changed among `title` (trimmed; ignored if empty), `note`, `dueDate` |
| Move task to another list | `listId` and `order` (key before the first open task there) |
| Complete / uncomplete | `completedAt` = now / null |
| Star / unstar | `important` |
| Add to / remove from My Day | `myDay` = today / null |
| Delete task | `deleted` = true |
| Create step | all six, `order` = key after the last step |
| Edit step | `title` (trimmed; ignored if empty) and/or `completed` |
| Delete step | `deleted` = true |
| Reorder | `order` of the moved item only, the key between its new neighbours |

**Reorder with equal neighbours.** If the new neighbours have equal keys
(two devices generated the same key), there is no key between them. Instead,
one commit renumbers every sibling, in the new order, with successive
`keyBetween(previous, none)` starting from none.

New records are created with all their fields, so that every field has a
stamp from the start.

## 6. Encryption

Inputs: the **secret**, 32 random bytes, written as base64url without
padding (43 characters).

**Base64url** throughout: the URL-safe alphabet (`-` and `_`), no padding on
output, and padding not accepted on input.

**Derivation**, with HKDF-SHA-256 (RFC 5869), input key material = the 32
secret bytes, salt = the UTF-8 bytes of `todo-alternative/v1`:

- the object key: 32 bytes with info `object-encryption`, used for
  AES-256-GCM;
- the **vault id**: 16 bytes with info `vault-id`, written as 32 lower-case
  hex digits.

**A sealed object** is:

```
'T' 'D' 'A' | 0x01 | nonce (12 bytes) | ciphertext | tag (16 bytes)
```

AES-256-GCM with a fresh random 12-byte nonce, and as additional
authenticated data the UTF-8 bytes of the object's **name**: its key in the
bucket with the folder prefix removed, `<vault id>/<device id>/<sequence>`.

Opening, in this order:

1. Shorter than 16 bytes, or not starting with `TDA`: not ours ("format").
2. Version byte not 1: from a newer version ("version").
3. Decryption or authentication fails: wrong secret or altered ("auth").

## 7. Sync configuration and setup codes

A configuration has eight string fields, normalised as follows (the error
messages are the user's, so ports should keep their meaning):

| Field | Rule |
| --- | --- |
| `endpoint` | trimmed, parsed as a URL (see below), scheme `http` or `https`; stored as its origin: `scheme://host[:port]`, host lower-case, default port dropped, any path or query dropped |
| `region` | trimmed; `us-east-1` if empty |
| `bucket` | trimmed; must match `^[A-Za-z0-9][A-Za-z0-9._-]{1,62}$` |
| `prefix` (the folder) | trimmed, leading and trailing `/` removed; must match `^[A-Za-z0-9._/-]*$` and not contain `//`. May be empty |
| `accessKeyId`, `secretAccessKey` | trimmed; both required |
| `addressing` | `virtual` if exactly that, otherwise `path` |
| `secret` | must be a valid secret (base64url of exactly 32 bytes); not trimmed |

"Parsed as a URL" means by the [WHATWG URL Standard](https://url.spec.whatwg.org/),
which is what JavaScript's `URL` does. Platform URL classes (Java's `URI`,
Foundation's `URL`) are stricter and differ in detail, so a port may need to
extract the origin itself. What matters for `http` and `https`: the scheme is
case-insensitive; any number of `/` or `\` may follow `scheme:`; the host ends
at the first `/`, `\`, `?` or `#`; anything up to the last `@` is user
information and is dropped; a port may be given with leading zeros; text with
no scheme (`s3.example.com`) is not a URL; any other scheme is "must start with
https:// or http://", not "not a web address".

**A setup code** is

```
todo-alternative-sync-1.<base64url of the UTF-8 JSON of the normalised configuration>
```

Encoders write the JSON keys in the order above, with no whitespace, so that
every implementation produces the same code. Decoders: remove all whitespace
from the input (codes get wrapped when pasted); if it starts with
`todo-alternative-sync-<digits>.` but not `…-1.`, it is from a newer version;
otherwise decode, parse, and normalise as above, accepting keys in any order.

## 8. Sync

### 8.1 Layout

```
<folder>/<vault id>/<device id>/<sequence>
```

- `<folder>/` is absent when the folder is empty.
- `<sequence>` is 10 decimal digits, zero-padded, from `0000000001`.
- Readers ignore device folders whose name is not 36 characters of
  `[0-9a-f-]`, and objects whose name is not 10 digits.

### 8.2 Objects

Each object is a sealed (section 6) UTF-8 JSON **batch**:

```json
{ "v": 1, "records": [ … ] }
{ "v": 1, "records": [ … ], "covers": { "<device id>": 41, … } }
```

The second form is a **compaction** object (section 8.5). Readers:

- An object that will not open, is not UTF-8 JSON, or whose `records` is not
  an array: *unreadable* (section 8.4).
- `v` not exactly the number 1, or the envelope version not 1: *newer*. Stop
  reading that device's objects for this round, and tell the user to update.
- Otherwise merge every valid record in `records`; skip invalid ones. Unknown
  top-level keys are ignored. It is a compaction object if `covers` is present
  and truthy.

### 8.3 Local state

Per *target*, the string `<endpoint>/<bucket>/<folder>/<vault id>` (with
`<folder>/` absent when empty), kept in local storage:

- `seq`: the last sequence number used. Starts at 0.
- `cursors`: for each other device, the sequence number of the last object
  merged.
- `since`: objects seen or written since the last compaction.
- `retry`: objects that could not be read, by key: `{ since: ms, tries }`.
- `ignored`: objects beyond their device's cursor that have been given up on,
  by key: `true`.

and which target is current. Switching to a target that is not current queues
every local record for upload (and starts that target's state afresh if new).

Also kept: the **outbox**, the set of ids of records changed on this device
and not yet uploaded, each with a token (the stamp of the change). It must be
updated in the same local transaction as the record write. Records changed by
local commits and by backup import go in; records received by sync do not.
Clearing an entry after upload removes it only if its token is unchanged.

### 8.4 A round

Rounds never overlap on one device (including between processes sharing its
storage).

1. **Retry** each object in `retry`: fetch and merge it. If it merged, or is
   now missing, drop the entry. If unreadable again or newer, increment
   `tries`; give up on it (drop it, with a warning, and add it to `ignored`)
   only when it is unreadable, `tries` is at least 5, and at least 3 days have
   passed since `since`.
2. **Pull.** List the device folders under `<folder>/<vault id>/` (delimiter
   `/`). For each device other than this one, list its objects after its cursor
   (`start-after` the key of the cursor's sequence), and for each, in order:
   - already in `retry` or `ignored`: skip it;
   - missing when fetched (listed but deleted since): stop this device for the
     round;
   - newer: stop this device for the round;
   - unreadable: add to `retry` with `tries` = 1, add 1 to `since`, and **leave
     the cursor where it is**;
   - otherwise merge its records **and wait until they are durably stored**.
     Then, and only then, set the cursor to its sequence number and save, and
     set `since` to 0 if it was a compaction object, else add 1.

   The cursor moves only to objects that were merged. If it moved to
   unreadable ones, junk with a high sequence number, which anyone holding the
   storage credentials can put in a device's folder, would hide everything
   that device wrote afterwards. (This changed in December 2026; before, the
   cursor moved past unreadable objects.)

   After each device, drop from `ignored` any of its keys that were not in
   the listing or are not beyond its cursor; after all devices, any key of a
   device no longer listed.
3. **Push.** If the outbox is not empty: read it (with the records as stored),
   claim the next sequence number (`seq + 1`) and **save it before
   uploading**, upload the batch, clear the outbox entries, add 1 to `since`
   and save. A sequence number is never reused, even if the upload's fate is
   unknown.
4. **Compact**, if no device was stopped early in the pull and `since` is at
   least 200 (section 8.5).

Any error talking to the store ends the round; everything above is safe to
repeat.

### 8.5 Compaction

1. `covers` = the cursors, except that for each object in `retry`, its
   device's entry is lowered to that object's sequence number minus 1.
2. Write, as the next object (claiming the number as in a push), a batch of
   **every record in local storage** (read from storage, not from memory),
   with `covers`.
3. Add this device: `covers[this device] = that sequence number - 1`.
4. For each device in `covers`, list its objects and delete those with a
   sequence number at or below its entry.
5. Set `since` to 0 and save.

## 9. S3 requests

Four operations, signed with AWS Signature Version 4 (service `s3`, region
from the configuration), with headers `x-amz-date`, `x-amz-content-sha256`
(the SHA-256 of the body, also for empty bodies) and `host` signed:

| Operation | Request | Notes |
| --- | --- | --- |
| Put | `PUT /<bucket>/<key>` | body = the sealed bytes |
| Get | `GET /<bucket>/<key>` | 404 means missing |
| Delete | `DELETE /<bucket>/<key>` | 404 is success |
| List | `GET /<bucket>?list-type=2&prefix=…[&delimiter=/][&start-after=…][&continuation-token=…]` | follow `NextContinuationToken` while `IsTruncated` is true |

With `virtual` addressing the bucket goes in the host name
(`<bucket>.<host>`) instead of the path. Each path segment and query value is
percent-encoded as SigV4 requires (everything but `A-Z a-z 0-9 - . _ ~`).

## 10. Backup files

```json
{ "format": "todo-alternative-export", "version": 1, "exportedAt": "<ISO 8601>", "records": [ … ] }
```

`records` is every record, including deleted ones, with stamps. Importing
rejects the file if `format` or `version` differ or any record is invalid, and
otherwise merges all of them and queues the changed ones for upload.

## 11. Local storage

How a device stores its records is its own affair, and need not match between
platforms, with these requirements: writes merge into what is stored (section
1) rather than overwrite; the outbox is updated in the same transaction as the
records; and data written by a newer schema version is refused, not read.

## 12. Test vectors

Generated from the JavaScript code by `tools/make-vectors.mjs` in each library
repository (`npm run vectors`), and checked there by `test/vectors.test.mjs`,
which fails if the files no longer match the code. Each file begins with an
`about` saying how to use it. A port's tests load these files and must
reproduce every output.

| File | Covers |
| --- | --- |
| `store-js/vectors/stamps.json` | Section 2: stamp format, validity, and clock runs |
| `store-js/vectors/order.json` | Section 4: `keyBetween` (300 cases), errors, long insertion runs, validity, sorting |
| `store-js/vectors/records.json` | Section 1: record validity and merging |
| `store-js/vectors/dates.json` | Section 5.1: date validity and arithmetic, Planned groups |
| `store-js/vectors/model.json` | Sections 5.2 to 5.4: one set of records full of awkward values, and every view, count, search, suggestion group and read value it gives |
| `store-js/vectors/actions.json` | Section 5.5: sequences of user actions and every record they change |
| `sync-s3-js/vectors/crypto.json` | Section 6: derivation, sealing with given nonces, opening and its failures, secrets, base64url |
| `sync-s3-js/vectors/setup-codes.json` | Section 7: normalising configurations; encoding and decoding setup codes |
| `sync-s3-js/vectors/s3-requests.json` | Section 9: exact HTTP requests, signatures included, and how responses are read |
| `sync-s3-js/vectors/bucket.json` | Section 8: a bucket left by real devices (with a compaction, a newer-format object, a damaged object and names to ignore), and the records and sync state a new device must reach in two rounds |
| `sync-s3-js/vectors/compaction.json` | Section 8.5: a device compacting, and what remains |

What they do not cover, and the port's own tests or the cross-implementation
sync test must: crash safety and the order of steps within a round (section
8.4), objects that are listed but gone, and local storage.

**Changing the format.** A change to the JavaScript code that changes any
vector is a change to this contract. Regenerate the vectors, update this
document, and change every port to match before releasing any of them: a
device running an old port would disagree with the rest without noticing.
