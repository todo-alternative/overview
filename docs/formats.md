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

**The floor stamp** of a node is `(0, 0, node id)`, `000000000-000-<node id>`:
the lowest it can issue. It is not issued by the clock. Only provisional
writes (section 5.7) use it, so that every real write wins over them.

## 3. Ids

- **Record ids** created by the app: a random UUID version 4, lower-case hex
  with hyphens (`3f0c…-…`), 36 characters.
- **Device id**: the same form, created once per installation, kept in local
  storage for good. Sync relies on its format (section 8.1).
- **The built-in Tasks list** has the fixed id `inbox` and no record.
- **Imported from Microsoft To Do**: the first 16 bytes of
  SHA-256 of the UTF-8 text `mstodo:<kind>:<Microsoft id>`, formatted as a
  UUID (lower-case hex, hyphens after 8, 12, 16 and 20 hex digits, version
  bits *not* set). `kind` is `list`, `group`, `task` or `step`. Ports need this only if
  they import from Microsoft To Do; the plan is that only the web app does.
- **The next occurrence of a repeating task** (section 5.7): derived the same
  way from `repeat:<id of the task completed>`, and each of its steps from
  `repeat:<id of the step it copies>`. Every port needs these.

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
| `list` | `name` (string), `groupId` (string or null), `order` (key), `createdAt` (ms), `deleted` (bool) |
| `group` | `name` (string), `order` (key), `createdAt` (ms), `deleted` (bool) |
| `task` | `listId` (string), `title` (string), `note` (string), `important` (bool), `completedAt` (ms or null), `myDay` (date or null), `myDayOrder` (key or null), `dueDate` (date or null), `reminder` (ms or null), `repeat` (rule or null, section 5.7), `order` (key), `createdAt` (ms), `deleted` (bool); and on some imported tasks `imported` (object) |
| `step` | `taskId` (string), `title` (string), `completed` (bool), `order` (key), `createdAt` (ms), `deleted` (bool) |

A `group` is a group of lists, and a list's `groupId` the id of the group it
is in, or null. Groups do not hold other groups. Lists written before groups
existed (December 2026) do not have the field, and versions from before then
keep and sync `group` records and `groupId` but show every list in one
sequence, by *manual*.

`myDayOrder` is the task's place in My Day, which the user arranges
separately from its place in its list. Tasks written before it existed
(December 2026) do not have the field.

`reminder` is the moment the user asked to be reminded of the task: an
instant, in ms since the Unix epoch, with no time zone (section 5.6). Tasks
written before it existed (December 2026) do not have the field.

`repeat` makes the task repeat: completing it creates the next occurrence
(section 5.7). Tasks written before it existed (December 2026) do not have
the field.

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
| `groupId` | the value if it is the id of a visible group record, else null |
| `order` | the value if a valid order key, else `V` |
| `createdAt` | the value if a finite number, else 0 |
| `completedAt` | the value if a finite number, else absent. A task is completed when this is present (0 counts) |
| `dueDate` | the value if a valid date, else absent |
| `myDay` | the task is in My Day exactly when the value equals today's date as a string |
| `myDayOrder` | the value if a valid order key, else absent |
| `reminder` | the value if a finite number, else absent (0, negative numbers and fractions are times like any other) |
| `repeat` | a rule, read as in section 5.7, or absent |

### 5.3 What is visible

- A record whose `deleted` reads true is ignored entirely.
- A task is visible only if its `listId` is `inbox` or the id of a visible
  list record.
- A step is visible only if its `taskId` is a visible task.
- A list is visible whatever its `groupId`: one whose group is deleted or
  unknown is in no group.
- Records of any other type are ignored by the model (but kept and synced).

### 5.4 Views and sorting

Comparators (all ties fall through to the next rule, ending with order then id):

- *newest*: `createdAt` descending.
- *completion*: `completedAt` descending.
- *due*: `dueDate` ascending (string comparison), then *newest*.
- *manual*: order key, then id.
- *my day*: tasks with a `myDayOrder` first, by that key; then those
  without, by *newest*.

| View | Open tasks | Completed tasks |
| --- | --- | --- |
| My Day | in My Day, by *my day* | in My Day, by *completion* |
| Important | `important`, not completed, by *newest* | none |
| Planned | with a `dueDate`, not completed, by *due* | none |
| Tasks (`inbox`) or a list | in that list, by *manual* | in that list, by *completion* |
| Search | title, note or a step title contains the query, by *newest* | same, by *completion* |

Groups and the lists in no group are sorted together, by *manual*; the lists
within a group by *manual*; steps within a task by *manual*. Wherever all the
user's lists are given in one sequence, a group's lists are where the group
is.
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
| Create list | all five: `name` (trimmed; `Untitled list` if empty), `groupId` = the group given, or null, `order` = key after the last of its siblings, `createdAt` = now, `deleted` = false |
| Rename list | `name` (trimmed; ignored if empty) |
| Delete list | `deleted` = true (its tasks are untouched) |
| Move list | as Reorder, among the siblings of the group it is moved to (by default the one it is in); and `groupId`, only if that changes |
| Create group | all four: `name` (trimmed; `Untitled group` if empty), `order` = key after the last sibling, `createdAt` = now, `deleted` = false |
| Rename group | `name` (trimmed; ignored if empty) |
| Move group | as Reorder, among its siblings |
| Delete group | `deleted` = true; and its lists take its place: for each, in order, `groupId` = null and `order` = the key between the one before (at first, the group's previous sibling) and the group's next sibling |
| Create task | all thirteen fields (title trimmed; ignored if empty). `reminder` = the time given, or null. `repeat` = the rule given, made as in section 5.7, or null; given a rule and no due date, `dueDate` = today. `order` = key before the first open task in the list. If created in My Day, `myDay` = today and `myDayOrder` as for adding to My Day; otherwise both null |
| Edit task | only what changed among `title` (trimmed; ignored if empty), `note`, `dueDate`. If the task has a `repeat` and `dueDate` is given: with null, `repeat` = null too; with a date, `repeat` = the rule as read, with `monthDay` set to the new date's day for `month` and `year` |
| Move task to another list | `listId` and `order` (key before the first open task there) |
| Complete / uncomplete | `completedAt` = now / null. Completing a task with a `repeat` also creates its next occurrence, in the same commit (section 5.7) |
| Star / unstar | `important` |
| Add to My Day | `myDay` = today and `myDayOrder` = the key before that of the first open task in My Day (before none, if there is no such task or it has no key). Ignored if the task is in My Day already, so that it keeps its place |
| Remove from My Day | `myDay` = null (`myDayOrder` is left). Ignored if the task is not in My Day |
| Set / clear reminder | `reminder` = the time (ms) / null. A time that has already passed is written like any other. Ignored if the task is not visible |
| Set / clear repeat | `repeat` = the rule given, made as in section 5.7 / null; setting a rule on a task with no due date also writes `dueDate` = today. A rule that is not usable is an error, and nothing is written. Ignored if the task is not visible |
| Delete task | `deleted` = true |
| Create step | all six, `order` = key after the last step |
| Edit step | `title` (trimmed; ignored if empty) and/or `completed` |
| Delete step | `deleted` = true |
| Reorder | `order` of the moved item only, the key between its new neighbours |
| Reorder in My Day | `myDayOrder` of the moved task only, the key between those of its new neighbours among the open tasks in My Day. Ignored if the task is not in My Day |

**Siblings**, for lists and groups: the lists in one group are siblings of
each other, and so are the groups and the lists in no group, together.

**Reorder with equal neighbours.** If the new neighbours have equal keys
(two devices generated the same key), there is no key between them. Instead,
one commit renumbers every sibling, in the new order, with successive
`keyBetween(previous, none)` starting from none. Deleting a group does the same
if the siblings on either side of it have equal keys, with its lists in its
place.

In My Day the same is done, with `myDayOrder`, for the open tasks in My Day;
and also whenever one of them, other than the task being moved, has no
`myDayOrder`.

Because `myDayOrder` is written every time a task enters My Day, one left
from an earlier day is never read. A device running a version from before
the field existed adds tasks to My Day without it (or leaves an old one in
place); those are arranged as best the rule above allows until the user
moves something.

New records are created with all their fields, so that every field has a
stamp from the start.

### 5.6 Reminders

`reminder` is written only by the user's own actions (section 5.5): setting,
moving or clearing it, and snoozing, which is setting it to a later time.
(Completing a repeating task gives its *next occurrence*, a new task, a
reminder moved on from this one's: section 5.7.) **No implementation writes
it for any other reason.** In particular nothing
is written when a reminder's time comes, when it has been shown, or when its
task is completed, reopened or deleted.

The tasks *with a reminder* are the visible tasks that are not completed and
whose `reminder` is present, sorted by `reminder` ascending, then *newest*.
A reminder is *to come* while its task is in that list and `reminder` is
after now. An implementation that notifies does so for reminders to come, at
their time, and for nothing else; so:

- completing or deleting a task (or its list) cancels its reminder, on every
  device, once the change has synced, without touching the field;
- a task reopened before its reminder's time is reminded of, and one
  reopened after it is not;
- each device that notifies does so on its own. The same reminder appears
  on every such device, and dismissing it on one does nothing on another
  (completing the task, or snoozing, does: those are writes).

A device may show a reminder late if it was off or had not yet synced at the
time; how late is still worth showing is its own affair. Which devices
notify is not part of this contract: the web app shows and sets reminders
and does not notify.

**Imported from Microsoft To Do**: a task whose `reminder.reminder_type` is
`TimeBased` and whose `reminder.reminder_date.date_time` (UTC, without
saying so) is after the moment of the import is created with that time as
its `reminder`. Otherwise `reminder` is null. The original is kept in
`imported.reminder` either way.

### 5.7 Repeating tasks

Each occurrence of a repeating task is a task of its own. Completing one
creates the next, due on the date its rule gives; the completed one stays, as
history. There is no record of a series.

**The rule.** `repeat` is null or an object with these keys, written in this
order (it matters where values are compared as JSON text):

| Key | |
| --- | --- |
| `every` | `day`, `week`, `month` or `year` |
| `interval` | an integer, 1 to 999 |
| `weekdays` | `week` only, and only if not empty: integers 0 (Sunday) to 6, ascending, none twice |
| `monthDay` | `month` and `year` only: an integer, 1 to 31, the day of the month aimed for |

**Reading** a stored value: it is a rule if it is an object (not an array)
whose `every` is one of the four; otherwise there is none. `interval` is the
value if an integer from 1 to 999, else 1. `weekdays` (for `week`) is the
values that are integers from 0 to 6, without repeats, ascending, and is
absent if none are left. `monthDay` (for `month` and `year`) is the value if
an integer from 1 to 31, else absent. Other keys are ignored.

**Making a rule** from what the user chose (create task, set repeat): `every`,
`interval` (1 if not given) and, for `week` only, `weekdays` (any order,
repeats dropped). Anything not usable is an error. `monthDay`, for `month` and
`year`, is the day of the task's due date, or of today if it has none.

**The next due date** after an occurrence due on date *D* (its `dueDate`, or
today if it has none):

- `day`: *D* + `interval` days.
- `week` without `weekdays`: *D* + 7 × `interval` days.
- `week` with `weekdays`: let *w* be *D*'s day of the week (Sunday 0). If
  some day in `weekdays` is after *w*, the first of them in the same week:
  *D* + (that day − *w*) days. Otherwise *D* + (7 × `interval` − *w* +
  `weekdays[0]`) days. (Weeks begin on Sunday.)
- `month`, `year`: the month `interval` months (× 12 for `year`) after *D*'s,
  on day `monthDay` (or *D*'s day, if absent), or on that month's last day if
  it is shorter. So a task due on the 31st is due on 30 April and 31 May, and
  one due on 29 February is due on 28 February in other years.
- If that is after `9999-12-31`, there is no next occurrence.

**Completing** a visible task that has a rule (open to completed) also
creates, in the same commit, its next occurrence, unless there is no next due
date or a record with its id already exists here (in any state, deleted
included). The id *N* is derived from the completed task's (section 3).

- Task *N*, with all thirteen fields: `listId`, `title`, `note`,
  `important`, `repeat` and `order` as read from the completed task;
  `completedAt`, `myDay` and `myDayOrder` null; `dueDate` the next due date;
  `reminder` null if the completed task has none, else that time moved on by
  as many calendar days as from *D* to the next due date, at the same local
  time of day (JavaScript: `d = new Date(ms); d.setDate(d.getDate() + days)`,
  keeping any fraction of a millisecond); `createdAt` now; `deleted` false.
- For each visible step of the completed task, in order, unless a record with
  its id exists already: a step whose id is derived from the step's, with
  `taskId` *N*, `title` and `order` as read, `completed` false, `createdAt`
  now, `deleted` false.
- These records are written **provisionally**: each field is stamped with
  this device's floor stamp (section 2), not the commit's stamp, and is
  written only if the record has no stamp for it or a lower one.

Two devices that complete the same occurrence before syncing so create the
same records, which merge into one. Because of the floor stamps, a device
that creates the next occurrence late does not undo anything done to it
since on another device (edited, completed, deleted): every real write wins.
Between two provisional writes, the higher node id wins, as always.

Reopening a completed occurrence changes only its `completedAt`; completing
it again creates nothing, since its next occurrence exists. A series ends
when its open occurrence is deleted, or its rule is cleared.

**Imported from Microsoft To Do**: an open task whose `recurrence.type` is
`Daily`, `Weekly`, `AbsoluteMonthly` or `AbsoluteYearly` (in any case) gets
that rule: `every` `day`, `week`, `month` or `year`; `interval` from
`recurrence.interval` (1 if not a positive integer, at most 999); for weekly,
`weekdays` from `recurrence.days_of_week` (names in any case, or numbers 0 to
6; any other value and the rule is not taken). Its due date is To Do's, or
failing that the day of `recurrence.start_date`, or today. Other types, and
completed tasks (To Do has already created their next occurrence), get null.
The original is kept in `imported.recurrence` either way.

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

## 7. Storage configuration

Where the storage is and the credentials for it: seven string fields,
normalised as follows (the error messages are the user's, so ports should
keep their meaning):

| Field | Rule |
| --- | --- |
| `endpoint` | trimmed, parsed as a URL (see below), scheme `http` or `https`; stored as its origin: `scheme://host[:port]`, host lower-case, default port dropped, any path or query dropped |
| `region` | trimmed; `us-east-1` if empty |
| `bucket` | trimmed; must match `^[A-Za-z0-9][A-Za-z0-9._-]{1,62}$` |
| `prefix` (the folder) | trimmed, leading and trailing `/` removed; must match `^[A-Za-z0-9._/-]*$` and not contain `//`. May be empty |
| `accessKeyId`, `secretAccessKey` | trimmed; both required |
| `addressing` | `virtual` if exactly that, otherwise `path` |

"Parsed as a URL" means by the [WHATWG URL Standard](https://url.spec.whatwg.org/),
which is what JavaScript's `URL` does. Platform URL classes (Java's `URI`,
Foundation's `URL`) are stricter and differ in detail, so a port may need to
extract the origin itself. What matters for `http` and `https`: the scheme is
case-insensitive; any number of `/` or `\` may follow `scheme:`; the host ends
at the first `/`, `\`, `?` or `#`; anything up to the last `@` is user
information and is dropped; a port may be given with leading zeros; text with
no scheme (`s3.example.com`) is not a URL; any other scheme is "must start with
https:// or http://", not "not a web address".

**iCloud in place of a bucket.** The iOS app can make one other kind of
configuration, as an experiment (decision 35). It has the same seven fields,
so that setup codes and recovery kits keep their format: `endpoint` is exactly
`icloud:`, `bucket` is an opaque id for the iCloud account (it may start with
`_`, so the rule above does not apply; it may not be empty), `addressing` is
`path`, and the others are empty, `region` and the credentials included. The
object keys are the same as in a bucket.

An app that cannot sync through iCloud must refuse it. By the rules above it
does already, with the message about `https://`, but that is no help to
someone who was given a setup code. It should look for `icloud:` first and say
that these tasks are synced through iCloud, which works only on Apple devices.
None of the apps but iOS does this yet. It is not in the test vectors.

The text that carries a configuration between devices, with what else a
device needs to join, is the setup code of section 13.8.

(Until December 2026 a configuration also held one secret, for good, and a
setup code was `todo-alternative-sync-1.` followed by the base64url of its
JSON. Nothing reads those now; section 13.8 says how they are refused.)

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

(Section 13, after this one, was added later and keeps its number so that
references to sections 1 to 12 stay good.)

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
| `store-js/vectors/repeat.json` | Sections 3 and 5.7: reading rules, days of the week, next due dates (month ends, 29 February, the year 9999), moving a reminder on, derived ids |
| `store-js/vectors/model.json` | Sections 5.2 to 5.4, 5.6 and 5.7: one set of records full of awkward values, and the lists with their groups, every view, count, search, suggestion group, read value (rules included) and the list of tasks with a reminder that it gives |
| `store-js/vectors/actions.json` | Sections 5.5 and 5.7: sequences of user actions and every record they change, completing repeating tasks included (with floor stamps on what that creates) |
| `sync-s3-js/vectors/crypto.json` | Section 6: derivation, sealing with given nonces, opening and its failures, secrets, base64url |
| `sync-s3-js/vectors/storage.json` | Section 7: normalising storage configurations |
| `sync-s3-js/vectors/s3-requests.json` | Section 9: exact HTTP requests, signatures included, and how responses are read |
| `sync-s3-js/vectors/bucket.json` | Section 8: a bucket left by real devices (with a compaction, a newer-format object, a damaged object and names to ignore), and the records and sync state a new device must reach in two rounds |
| `sync-s3-js/vectors/compaction.json` | Section 8.5: a device compacting, and what remains |
| `sync-s3-js/vectors/devices.json` | Section 13: signatures, wrapped secrets, epoch records, device entries and which devices they admit, storage-credential objects, setup codes and recovery kits, and what a device makes of the records it finds in a round. **Read-only: see below** |

**`devices.json` goes one way.** Key pairs, signatures and wrapped secrets
are random, so it cannot be regenerated the same and a port cannot reproduce
its bytes. It holds things the JavaScript code made, with the keys used, and
what must be read from each; `tools/make-device-vectors.mjs --check` (and
`test/device-vectors.test.mjs`) check that the code still reads them so. That
a port *writes* these correctly is shown only by the JavaScript code reading
what it wrote: sign, wrap and seal in the port's own tests and read back, and
rely on the cross-implementation sync test for the rest. Not covered at all:
the operations of sections 13.6 and 13.7 beyond the round's first three
steps.

What they do not cover, and the port's own tests or the cross-implementation
sync test must: crash safety and the order of steps within a round (section
8.4), objects that are listed but gone, and local storage.

**Changing the format.** A change to the JavaScript code that changes any
vector is a change to this contract. Regenerate the vectors, update this
document, and change every port to match before releasing any of them: a
device running an old port would disagree with the rest without noticing.

## 13. Devices that come and go

How a vault's secret is replaced so that a device can be removed. The reasons
are in [removing a device](device-revocation.md); the code is `keys.js`,
`epochs.js` and `device-sync.js` in `sync-s3-js`.

### 13.1 Keys, signatures and wrapped secrets

Everything is on the curve P-384 (P-256 until December 2026, decision 26;
nothing made then is read).

- **A public key** is the 97-byte uncompressed point (`0x04 | X | Y`), written
  in base64url.
- **A private key**, where one is written down (the recovery signing key, an
  invitation's one-off key), is PKCS #8 DER in base64url. A device's own
  private keys are never written anywhere; keep them where the platform can
  use them but not export them, if it offers that.
- **A signature** is ECDSA with SHA-384, as 96 bytes `r | s` (each 48 bytes,
  big-endian; IEEE P1363). **Not DER**, which is what Java and Apple
  platforms produce and expect by default: convert. Verifying anything
  malformed (wrong length, a point not on the curve) gives false, not an
  error.
- **What is signed** is always the UTF-8 bytes of `<what>\n<name>\n` followed
  by the bytes in question, exactly as stored:

  | `<what>` | `<name>` | bytes | signed by |
  | --- | --- | --- | --- |
  | `epoch` | the epoch record's name | the record's JSON | the recovery key |
  | `invite` | the epoch record's name | the 97 bytes of a one-off public key | the inviting device's signing key |
  | `entry` | the device entry's name | the entry's body | that one-off key |

- **The root id** is the first 16 bytes of SHA-256 of the recovery public
  key's 97 bytes, as 32 lower-case hex digits.
- **A secret wrapped to a device** (157 bytes, in base64url):

  ```
  one-off public key (97) | nonce (12) | ciphertext and tag (48)
  ```

  Make a one-off ECDH key pair. The shared value is the ECDH result with the
  device's agreement public key (the X coordinate, 48 bytes). The wrapping
  key is HKDF-SHA-256 of it, 32 bytes, salt as in section 6, info the UTF-8
  bytes of `secret-wrap` followed by the one-off public key (97 bytes) and
  the device's public key (97 bytes). Encrypt the 32 secret bytes with
  AES-256-GCM, a random nonce, and as additional data the UTF-8 bytes of the
  **context**, `<epoch record's name>/<device id>`.
- **A secret wrapped to the recovery key** (60 bytes, in base64url) is
  `nonce (12) | ciphertext and tag (48)`, with wrapping key HKDF-SHA-256 of
  the 32 bytes of the unlock secret, same salt, info `recovery-wrap`, and
  context `<epoch record's name>/recovery`.

### 13.2 Layout

Beside the vaults of section 8.1, under the same folder:

```
<root id>/epochs/<tail>                    an epoch record
<root id>/devices/<tail>/<device id>       a device entry
<root id>/storage/<tail>/<number>          new storage credentials
```

`<tail>` is the epoch's number as 10 decimal digits, `-`, and 16 lower-case
hex digits chosen at random (`^\d{10}-[0-9a-f]{16}$`). Tails are compared as
strings: a greater tail is a newer epoch, and of two with the same number the
greater wins. `<number>` is 10 decimal digits from `0000000001`. Names that do
not match are ignored. The vault of an epoch is the vault (section 6) of that
epoch's secret.

### 13.3 Epoch records

```
'T' 'D' 'E' | signature (96 bytes) | JSON
```

```json
{ "v": 1, "epoch": 2, "format": 1,
  "devices": { "<device id>": { "agree": "…", "sign": "…", "secret": "…" } },
  "recovery": "…", "info": "…" }
```

`epoch` is the number in the tail. `format` is the version of the vault's
objects (section 8.2). Each device has its two public keys and the epoch's
secret wrapped to it; `recovery` is the secret wrapped to the recovery key.
`info` is base64url of a sealed object (section 6) under the object key of
the epoch's secret, with name `<record's name>/info`, holding the JSON
`{ "<device id>": { "name": "…", "addedAt": <ms> } }`. If `info` cannot be
opened the names are simply unknown.

Reading, in this order:

1. The tail does not match, the bytes are shorter than 67, do not start with
   `TDE`, or the signature does not verify under the pinned recovery public
   key for this name: **not a record**. Ignore it, as if it were not there.
2. The JSON does not parse to an object, `v` is not 1, `epoch` is not the
   tail's number, `format` is not 1, `devices` is not an object, `recovery`
   or `info` is not a non-empty string, or any device's id does not match
   `^[0-9a-f-]{36}$` or lacks a non-empty string `agree`, `sign` or `secret`:
   **genuine but not understood**. The device stops and tells the user to
   update the app.
3. Otherwise it is understood.

There is deliberately no version outside the signature.

### 13.4 Invitations and device entries

**An invitation** is `{ invitedBy, signingKey, publicKey, signature }`: the
inviting device's id, a one-off signing key pair made for it, and the
inviter's signature (section 13.1, `invite`) over the public half, for the
epoch current when it was made. It travels in a setup code and is stored
nowhere.

**A device entry** is a sealed object (section 6) under the object key of the
epoch's secret, with its own name (from `<root id>/`) as the name, holding

```json
{ "body": "<base64url of the body's JSON bytes>", "signature": "<base64url>" }
```

where the body is

```json
{ "id": "…", "name": "…", "addedAt": 0, "agree": "…", "sign": "…",
  "invitedBy": "…", "inviteKey": "…", "inviteSignature": "…" }
```

and the signature is by the invitation's one-off key (section 13.1, `entry`)
over the body's bytes as they are in `body`, not re-encoded.

An entry is **sound** if it opens, both layers parse to objects, `id` is the
device id in its name, `invitedBy` matches `^[0-9a-f-]{36}$`, `agree`, `sign`,
`inviteKey` and `inviteSignature` are non-empty strings, and the signature
verifies under `inviteKey`. Anything else is ignored.

**Which devices belong**, given an understood record and the sound entries of
its epoch:

1. Every device in the record, in the record's order, **listed**, with names
   and dates from `info` (name `""` and date null if unknown).
2. Set aside entries whose id is in the record. Then repeatedly go through
   the remaining entries in order: one whose `invitedBy` is a device already
   known, and whose `inviteSignature` verifies under that device's `sign` key
   for this epoch's record name, is added, with `via` = its inviter followed
   by the inviter's `via`. One whose inviter is known but whose invitation
   does not verify is dropped. Stop when a pass adds nothing.

Entries are listed from `<root id>/devices/<tail>/` in key order.

### 13.5 What a device keeps, and a round

Beside the engine's state (section 8.3, per vault), one value:

- `rootId`, `recoveryPublicKey`, `name`, and its two key pairs;
- `epoch`: the tail, the secret, and **the record's bytes**;
- `entry`: the bytes of its own entry, if it joined this epoch by invitation;
- `removed`: the tail of the epoch that left it out, if one has;
- for storage credentials (section 13.7): `credentials`, `credentialsFor`,
  `credentialsSeen`, `superseded`, `passedOn`.

Everything in this section runs under the lock that rounds run under
(section 8.4).

**A round.** If not set up, or `removed` is set, fail with that reason
without touching the storage. Otherwise:

1. List everything under `<root id>/`.
2. For each epoch tail greater than the current one, greatest first: fetch
   and read it (section 13.3). Not a record: try the next. Not understood:
   fail with `update`. Understood: **take it up** and go to step 6.
3. If the current epoch's record is not in the listing, put it back from the
   kept bytes. Likewise this device's entry, if it has one.
4. Storage credentials (section 13.7): take up new ones, or put back the
   last.
5. If credentials were superseded, try them (section 13.7).
6. Run the engine's round (section 8.4) on the current epoch's vault, with
   one difference from section 8.2: an envelope version other than 1 is
   *unreadable*, not *newer*. (Anyone with the storage credentials can write
   one; the signed `format` is what says the vault is newer.) A batch whose
   `v` is not 1 is still *newer*.
7. After a complete round without warnings, publish the applicable rotation
   confirmations (section 13.9).

**Taking up a record.** If this device is in it with exactly its own two
public keys and the secret wrapped to it unwraps: the epoch becomes that
record's (tail, secret, bytes), `entry` and `passedOn` are cleared,
`credentialsSeen` returns to zero, and the state is saved.
Otherwise set `removed` to the tail, save, and fail with `removed`.

Failures have a reason: `not-set-up`, `removed`, `update`, `setup` (a setup
code is no longer good), `recovery` (wrong recovery key, or nothing there
goes with it), `devices` (the choice of devices to keep cannot be honoured).

### 13.6 Operations

**Set up.** Make a recovery key (a signing key pair and 32 random bytes, the
unlock secret), device keys, a secret, and the record of epoch 1 listing this
device. Save the state, then put the record. Return the recovery key to be
shown; do not keep it.

**Invite.** Make an invitation (section 13.4). What the other device needs is
the recovery public key, the current tail and secret, and the invitation.

**Join.** Fetch the record the setup names and read it under the setup's
recovery public key. Not a record: fail with `setup`. Not understood:
`update`. Then:

- If this device already has state for the same root id, and either the
  record lists it with its own keys and the secret unwraps, or it has an
  entry of its own in this same epoch and is not removed: keep its keys and
  place. In the first case take the record up as in a round. Clear
  `credentials`, `credentialsSeen`, `superseded` and `passedOn`, and save.
- Otherwise make new device keys and an entry signed with the invitation's
  key, save the state (epoch from the setup, the entry), then put the record
  and the entry.

**Replace the secret** (removal, and recovery), with the recovery key and the
ids of the devices to keep:

1. Check the key pair signs and verifies. List the epochs under its root id
   and take the newest that is a record. If this device has state for the
   same root id and the storage has no record at least as new as its own,
   use its own kept record. None at all: fail with `recovery`. Not
   understood: `update`. Unwrap the secret with the unlock secret; failure:
   `recovery`.
2. Work out which devices belong (section 13.4). Each device to keep must be
   among them (`devices` if not), and every device in its `via`, other than
   this one, must be kept too (`devices` if not).
3. Run the engine on the old vault until a round reports it read everything,
   at most three times.
4. This device keeps its keys if it has state for the same root id and is
   among the devices with those keys; otherwise it makes new ones. The new
   record has number + 1 and a new random tail and secret, and lists this
   device first, then the kept ones in the order given. Save the state
   (keeping the storage-credential fields), then put the record.
5. Run the engine on the new vault. A vault this device has not synced with
   before is a new target (section 8.3), so everything it holds is uploaded.
6. Only if step 3 read everything: delete the old vault, the old epoch's
   `devices/`, `storage/` and `confirm/` objects, and every older epoch record.

**Leave.** Delete the state. Nothing in the storage changes.

### 13.7 Storage credentials

New credentials are passed on as sealed objects (section 6) under the object
key of the epoch's secret, named `<root id>/storage/<tail>/<number>` (from
the root id, as for entries), holding

```json
{ "accessKeyId": "…", "secretAccessKey": "…" }
{ "accessKeyId": "…", "secretAccessKey": "…", "republish": true }
```

`credentials` in the state, when set, are used in place of the ones the
device was configured with, but only while `credentialsFor` equals the
configured ones (as the JSON text of `{accessKeyId, secretAccessKey}`). If
the device has since been configured with others, `credentials` and
`superseded` are dropped.

**Changing them.** List under the root id with the new credentials, to prove
they work. Then **pass on**: write an object numbered one more than the
greatest of `credentialsSeen` and those listed, using the credentials still
in use; add the previous credentials to `superseded` if they differ; set
`credentials`, `credentialsFor`, `credentialsSeen` and `passedOn` (the number
and bytes written); save; use the new ones.

**In a round (step 4).** Let *n* be the greatest number listed for the
current epoch.

- *n* not greater than `credentialsSeen`: if `passedOn` has that number and
  its object is not in the listing, put it back. Done.
- Otherwise fetch and open object *n*. If it does not hold two non-empty
  strings, ignore it. If its credentials differ from those in use, list with
  them: refused (401 or 403) means ignore them; any other failure ends the
  round. If accepted: add the previous credentials to `superseded` (when
  they differ), set `credentials`, `credentialsFor` and `passedOn`; and if
  it says `republish`, clear `superseded` and **reassert** (below). In every
  case set `credentialsSeen` to *n* and save.

**In a round (step 5).** List with each of `superseded`. Those refused (401
or 403) are dropped; any other failure ends the round. When the last is
dropped, whoever else held them is shut out: **reassert**, then pass on the
credentials in use with `republish: true`.

**Reassert:** queue every record this device holds for upload again, and put
the current epoch's record and this device's own entry, whether or not they
are listed.

### 13.8 Setup codes and recovery kits

```
todo-alternative-sync-3.<base64url of UTF-8 JSON>
todo-alternative-recovery-2.<base64url of UTF-8 JSON>
```

```json
{ "storage": { … }, "recoveryPublicKey": "…", "epoch": "<tail>", "secret": "…",
  "invite": { "invitedBy": "…", "signingKey": "…", "publicKey": "…", "signature": "…" } }
{ "storage": { … }, "recovery": { "signingKey": "…", "publicKey": "…", "unlock": "…" } }
```

`storage` is the configuration of section 7, normalised, with its fields
written in that order. Encoders write the keys in the order shown with no
whitespace. Decoders remove all whitespace from the input first, then:

- A setup code: text starting `todo-alternative-recovery-<digits>.` is a
  recovery kit, said so; `todo-alternative-sync-1.` or `-sync-2.` is from an
  older version;
  `todo-alternative-sync-<digits>.` otherwise is from a newer one; anything
  else is not a setup code. Every field shown must be a non-empty string and
  `secret` a valid secret, or the code is "incomplete or damaged"; then the
  storage is normalised, with its own messages.
- A recovery kit: text starting `todo-alternative-sync-<digits>.` is a setup
  code, said so; `todo-alternative-recovery-1.` is from an older version;
  `todo-alternative-recovery-<digits>.` otherwise is from a newer one;
  anything else is not a recovery kit; then as above.

The vectors hold the exact messages.

### 13.9 Rotation confirmations

Clients can show which devices have completed a sync after a vault or
storage key change. Older clients ignore these objects and may stay
unconfirmed even when they have switched keys.

Each object contains the raw 96-byte device signature (section 13.1) over
the UTF-8 bytes of the full object name, excluding the user's storage
prefix, followed by a colon and the payload below. These signatures use
the device signing key directly.

| Object name | Payload |
| --- | --- |
| `<root id>/confirm/<tail>/vault/<device id>` | Empty string |
| `<root id>/confirm/<tail>/<n>/<device id>` | Base64url of the exact encrypted credential object in `passedOn` |

Write the vault confirmation for epochs after the first. Write the storage
confirmation using the adopted credentials when `passedOn` has the number
in `credentialsSeen`. Here `n` is decimal without leading zeroes. Skip
objects already in the round's listing. A later round restores missing
confirmations.

Verify against the signing key of the current member with that device ID.
For storage, use the greatest number seen locally or listed for this epoch.
Only count a confirmation if the local `passedOn` matches that number and
the signature verifies over its bytes. Otherwise show the vault confirmation
if valid, or waiting for confirmation. A missing or invalid signature leaves
the device unconfirmed. A confirmation records a past successful sync. It
cannot establish that the old storage key has been revoked.
