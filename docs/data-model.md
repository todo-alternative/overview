# Data model

The code is the reference: `store-js/src/record.js`, `replica.js` and
`todo.js`. This explains the shape and the reasoning.

## Why it looks like this

The first version only stores data locally, where a plain table of tasks would
do. But the destination is several devices writing independently and syncing
through dumb object storage, with no server to decide who wins. Data written by
the first version must be mergeable later without a migration, so the storage
format is designed for that now. The cost today is small: a stamp beside each
field, and deletion by marking rather than removing.

## Records

Everything stored is a record:

```js
{
  id: '3f0c…',            // random UUID
  type: 'task',           // 'list' | 'group' | 'task' | 'step'; never changes
  f: { title: 'Buy milk', important: false, … },   // field values
  s: { title: '0mj1x2k9a-000-k3v9q0zt', important: '…', … }   // stamp of each field's last write
}
```

**Merging** two versions of a record takes, field by field, the value with the
higher stamp. This is commutative, associative and idempotent, so any two
devices that have seen the same set of writes hold identical data, whatever
order the writes arrived in and however many times. That property is what
allows sync without coordination. The technical name is a last-writer-wins map,
a simple state-based CRDT.

Merging is per field, so one device renaming a task while another completes it
keeps both changes. If both change the same field, the later write wins and the
earlier is lost. For a single person's task list that is the right trade:
simple, predictable, and conflicts are rare.

**Stamps** come from a hybrid logical clock (`hlc.js`): wall-clock
milliseconds, a counter, and an id unique to the running store instance, as a
fixed-width string that sorts correctly as text. They follow real time closely
enough that "later" means what the user expects, never go backwards on one
device even if its clock does, and never collide between devices.

**Deletion** sets a `deleted` field. Records are never removed, because a
device that has not yet heard about a deletion would otherwise bring the record
back. They are kept indefinitely; see [sync](sync.md).

Anything arriving from outside (an import, or sync) is validated and
merged; fields with unusable values are read as defaults rather than trusted.

## Tasks, lists and steps

| Type | Fields |
| --- | --- |
| `list` | `name`, `groupId`, `order`, `createdAt`, `deleted` |
| `group` | `name`, `order`, `createdAt`, `deleted` |
| `task` | `listId`, `title`, `note`, `important`, `completedAt`, `myDay`, `myDayOrder`, `dueDate`, `reminder`, `repeat`, `order`, `createdAt`, `deleted`, and on some imported tasks `imported` |
| `step` | `taskId`, `title`, `completed`, `order`, `createdAt`, `deleted` |

Points that are not obvious:

- **The built-in Tasks list has no record.** It has the fixed id `inbox`. If it
  were a record, two fresh devices would each create one and sync would produce
  two.
- **A list knows its group**, not the other way round, so that moving a list
  writes one record and two devices moving different lists never conflict.
  Groups and the lists in no group share one order, as in To Do, so they can
  be mixed. A list whose group is gone is read as being in none, so nothing is
  lost if one device deletes a group while another adds a list to it. Whether
  a group is shown collapsed is up to each device, and not stored here. See
  [decision 30](decisions.md).
- **`myDay` is a date**, the day the task was added to My Day, and the task is
  in My Day only while that is today. Nothing has to run at midnight, and
  devices cannot disagree about whether a reset has happened.
- **My Day has an order of its own**, `myDayOrder`, apart from each task's
  place in its list: it is the user's agenda for the day, arranged by hand,
  and arranging it must not shuffle the lists the tasks came from. A task
  goes to the top when it is added to My Day and gets a new key each time,
  so nothing has to clear the keys overnight either.
- **`dueDate` is a calendar date** (`'2026-12-03'`) with no time or zone. Due
  on the 3rd means the 3rd wherever the user is.
- **`completedAt` is a time** (ms) or null, so completed tasks can be listed
  most recent first.
- **`reminder` is a time** (ms) or null: the moment the user asked to be
  reminded of the task ("Remind me"). It is an instant, the opposite of
  `dueDate`: a reminder set for 15:00 comes at that moment, not at 15:00 in
  whatever zone the device is in later. **Only the user writes it.** Nothing
  is written when its time comes, or when the task is completed: a reminder
  simply counts only while its task is open and its time is still to come.
  So devices have nothing to disagree about at the moment it fires, and a
  task reopened before the time is still reminded of. Snoozing is the user
  setting a later time. See [decision 21](decisions.md).
- **`repeat` is a rule** or null: every so many days, weeks (on chosen days
  of the week, or not), months or years, counted from `dueDate`. **Each
  occurrence is a task of its own**, as in Microsoft To Do: completing one
  creates the next, due on the rule's next date, with the same title, note,
  importance, list and steps (not done), and its reminder moved on as far as
  its due date. The completed one stays as history. There is no series
  record: a series is a chain of tasks, and ends when its open one is deleted
  or its rule cleared. Two devices completing the same occurrence before
  syncing must not make two "next" tasks, so the next one's id is derived from
  the completed one's, and both devices create the same record. And it is
  written with the lowest possible stamps, so that a device that creates it
  late cannot undo what was done to it meanwhile elsewhere. See
  [decision 24](decisions.md); the exact rules are in [formats](formats.md)
  section 5.7.
- **`order` is a fractional key** (`order.js`): a string that sorts between its
  neighbours' keys. Reordering writes one field of one record. Two devices
  can produce the same key independently, so ties are broken by id, and the
  store renumbers if asked to insert between two equal keys.
- **`imported`** is set on tasks brought from another app that had settings
  with no equivalent here yet: `{ from: 'microsoft-todo', recurrence, reminder }`
  in that app's own format. Nothing reads it after the import. (The importer
  takes a reminder still to come as the task's `reminder`, and the kinds of
  repeat To Do offers as the task's `repeat`, and keeps the originals here as
  well.)
- **Deleting a list does not touch its tasks.** A task is visible only if its
  list exists; likewise steps and their task. One write, and no problem if
  another device adds a task to the list at the same moment.

## The views

The built-in views are computed, not stored:

| View | Contents |
| --- | --- |
| My Day | tasks whose `myDay` is today; open as the user arranged them, then completed |
| Important | open tasks with `important` |
| Planned | open tasks with a `dueDate`, by date; the app groups them as Earlier, Today, Tomorrow, Later |
| Tasks, or a list | open tasks in manual order, then completed, most recent first |

My Day also offers **suggestions**, tasks to add to it: open tasks left in
yesterday's My Day, then overdue, due today, and due later, then tasks added
in the last week. Leftovers from yesterday can be found because `myDay` keeps
the date rather than a yes/no. Microsoft To Do's suggestions also use a
model to pick out tasks that seem important; these are plain rules, so every
app gives the same ones. The exact rules are in [formats](formats.md).

## Not synced

How a device displays things (for example whether Completed is collapsed) is
kept in `localStorage` by the web app and is not part of the store.

Nor is anything about delivering reminders: which a device has already shown,
or whether it shows them at all. The phone apps notify; the web app sets and
shows reminders but does not (decision 21). Every device that notifies shows
the same reminder, each on its own.

## Storage layout and versions

IndexedDB database `todo-alternative`: object stores `records` (keyed by `id`),
`outbox` (ids of records changed here and not yet uploaded by sync; see
[sync](sync.md)) and `meta` (`schemaVersion`, `deviceId`, and sync's
configuration and state). The store refuses to open data with a
schema version newer than it understands, so an old cached copy of the app
cannot damage data written by a new one.

The export file is `{ format: 'todo-alternative-export', version: 1,
exportedAt, records }`, with complete records including stamps and deletions,
which is why importing is a merge and is safe to repeat.

## Planned additions

Fields can be added to a record type without a migration: old records simply
lack them. `myDayOrder`, `reminder`, `repeat` and a list's `groupId` were added this way.
Record types can be added too, as `group` was: older versions keep and sync
those they do not know. Expected: list appearance.
Attachments will need thought, as they are large and do not belong in records.
