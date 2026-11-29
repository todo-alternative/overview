# Sync and encryption: notes

**Status: early thinking, nothing designed or built.** This records the goal,
what the current code already provides towards it, and the questions a design
has to answer. Replace it with a real design document when that work starts.

## Goal

A user's devices each hold a full copy of their tasks and can each write at any
time, online or not. They converge by exchanging data through object storage
(S3 or anything compatible) and nothing else: no application server.

- A power user points the app at their own bucket. Others might use a store we
  run or resell.
- The storage provider is not trusted with content. Task data is encrypted on
  the device, so a breach of the store exposes nothing readable.
- Some metadata will have to be readable by the store for the scheme to work.
  It should be the minimum, and written down.
- Losing a device must not mean losing the data, and adding a device must be
  easy without being a way to shoot oneself in the foot.

## What exists already

- Records merge without coordination (see [data model](data-model.md)). A sync
  mechanism only has to get every device's records to every other device,
  eventually, in any order, with duplicates allowed.
- `Replica.merge(records)` accepts records from elsewhere;
  `Replica.subscribe()` reports each change and whether it was made locally.
- Each installation has a stable `deviceId`.
- Export and import already move a whole data set between devices by hand.

## A possible shape

Offered as a starting point to argue with:

- Each device only ever writes objects under its own prefix, so two devices
  never write the same key and object storage's weak guarantees are enough.
- A device periodically uploads the records it has changed as an immutable,
  encrypted batch, named by device id and a sequence number.
- Other devices list the bucket, download batches they have not seen, decrypt
  and merge them.
- Now and then a device writes a full snapshot so that a new device, or one
  long offline, need not replay every batch, and old batches can be removed.

## Open questions

- **What is visible to the store?** With the shape above: device ids, object
  counts, sizes and timing. Is that acceptable? Can it be reduced?
- **Keys.** How is the data key created, held on each device, and given to a
  new device? What does the user keep so that losing every device is
  recoverable (a recovery phrase, a printed key)? How is a lost device shut
  out, given that it holds the key?
- **Cleaning up.** When can batches, and deleted records, be removed for good
  without a device that was offline for months bringing old data back?
- **Clocks.** A device with a clock set far in the future would win every
  conflict until real time catches up. Reject stamps too far ahead?
- **Tracking what to upload.** Stamps do not currently identify the device
  that made a write (the id in a stamp is per running instance, so that
  browser tabs do not collide). The sync layer will need its own record of
  what it has uploaded.
- **Browsers.** Calling S3 from a web page needs CORS configured on the
  bucket and credentials held in the browser. Is that acceptable for the web
  app, or is sync for installed apps only?
- **Versions.** Devices will run different versions of the app. Batches need a
  format version, and old apps must leave alone fields they do not understand.
  (The record format already preserves unknown fields.)
- **Attachments**, if they are ever supported.
