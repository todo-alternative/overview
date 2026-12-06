# Removing a device

**Status: agreed (decision 16), built in `sync-s3-js`, the web app, the Android app and the iOS app.**
The library has all of it, tested: the keys (`keys.js`), the records
(`epochs.js`), the layer that follows the secret as it changes
(`device-sync.js`) with set-up, joining, removal, recovery and passing on new
storage credentials, and setup codes and recovery kits as text (`config.js`).
A randomized simulation with a stolen device that misbehaves checks it (see
"A device that does not go quietly"). The web app uses it (see "In the web
app"). The exact formats and rules are in [formats](formats.md) section 13,
with test vectors (`sync-s3-js/vectors/devices.json`). The Android app has
its own port (see "On Android"); the app has been run on real phones and
synced there with the web app. See "Order of work" near the end.

## The problem

Every device holds the same secret and the same storage credentials (decision
8). If one is stolen and the thief can unlock it, the thief can read every
later change and add changes of their own, and the only remedy is to set sync
up afresh by hand on every remaining device. That is not acceptable for
general use.

## What removing a device can and cannot do

- **It cannot take back what the device already holds.** Every device has a
  full copy. Removal protects what is written afterwards.
- **It stops the device reading later changes**, because they are encrypted
  under a secret it is never given.
- **It stops the device's later changes reaching the others**, because they
  stop reading the place it can write to.
- **It cannot, alone, stop vandalism.** The device still has the storage
  credentials, so it can delete objects, add junk, and hide the removal from a
  device that has not yet seen it. Only changing the storage credentials stops
  that.

So with a bucket the user supplies, removal has two steps: remove the device
in the app, then change the bucket's access key. A hosted storage service
could issue credentials per device and make it one step; that is left for
when such a service is designed.

## The design in brief

The vault stays as it is: one symmetric secret, one folder of per-device
objects, the same pull, push and compact. What changes is that the secret can
be *replaced*, and the replacement delivered to the devices that remain
without the user carrying it.

1. **Each device has its own keys.** The private halves never leave the
   device. The public halves are published in the bucket.
2. **A recovery key, kept off every device**, is the only authority. It is
   made on the first device, shown once, and kept by the user in a password
   manager or on paper. It replaces the setup code's role as the way back in
   after losing every device.
3. **An epoch record**, signed by the recovery key, names the devices that
   belong and holds the current secret wrapped to each one's public key.
4. **Removing a device is making a new epoch**: a new secret, hence a new
   vault, given only to the devices the user keeps. Each remaining device
   notices, switches, and uploads everything it holds to the new vault. The
   engine already does this when its target changes.
5. **Adding a device is still one paste** of a setup code, which also
   carries the inviting device's word for the newcomer.

There is no central authority. The recovery key decides, the bucket carries
its signed records, and each device remembers the newest epoch it has seen so
that it cannot be taken back to an older one.

## Why a new vault, not a list of recipients on each object

A recipient list on every object (each object's key wrapped once per device)
needs the same agreed, signed list of devices, so the epoch record has to
exist either way. It would also put a wrapped key per device in every object,
change the object format, and leave the question of which old objects from a
removed device still count. Replacing the vault answers that question by
construction: what the remaining devices held when they switched is what
counts, and nothing in the old vault is read again.

Re-encrypting existing data is needed only when a device is removed, and the
upload into the new vault is that re-encryption. Adding a device needs none.

## Why only the recovery key can remove a device

If any device could remove any other, a thief with an unlocked device could
remove the owner's devices first. With the recovery key as the only
authority, a stolen device can do nothing to the membership that lasts: the
next epoch restates the whole list.

The cost: a user who has lost the recovery key cannot remove a device, and
falls back to setting sync up afresh with a new recovery key, as now.

## Keys and algorithms

**The rule for choosing algorithms:** the web app must do all of this with
what browsers provide, without a cryptography library (decision 2). The
native apps may use a library for cryptography where the platform lacks
something, which qualifies decision 13. The iOS app may not: decision 20.

All P-384, with ECDSA over SHA-384, and HKDF-SHA-256 and AES-256-GCM as now.
P-384 is in every browser including older ones and needs no library on any
platform (the Android Keystore, CryptoKit on iOS). It was P-256 until
December 2026, chosen partly because hardware key storage on both phones
holds it; decision 26 says why it changed, and that on iOS the keys are
therefore in the Keychain and not the Secure Enclave, which holds P-256
only. The operations below
were tried in Node's Web Crypto; the Android and iOS equivalents have not
been run yet.

| Key | Kind | Held |
| --- | --- | --- |
| Device agreement key | ECDH P-384 | Private half on the device only, not extractable where the platform allows (a non-extractable `CryptoKey` in IndexedDB; the Android Keystore from SDK 31; on iOS it is in the Keychain, decision 26). The command-line client has nowhere to keep such a key, and writes it to its data file (decision 25). Secrets are wrapped to the public half |
| Device signing key | ECDSA P-384 with SHA-384 | Likewise. Signs the invitations this device gives out |
| Invitation key | ECDSA P-384 with SHA-384 | A one-off pair made for each setup code. The private half travels in the setup code and nowhere else |
| Recovery signing key | ECDSA P-384 with SHA-384 | Private half in the recovery kit only. Public half pinned by every device |
| Recovery unlock secret | 32 random bytes | In the recovery kit only. Wraps each epoch's secret, so the kit alone can read the vault |
| Epoch secret | 32 random bytes | What "the secret" is now, one per epoch. Derives the object key and vault id exactly as today |

**Wrapping a secret to a device:** make a one-off ECDH key pair, derive a
shared value with the device's public key, run it through HKDF, and encrypt
the 32 bytes with AES-GCM. The result is the one-off public key (97 bytes),
a nonce (12) and the ciphertext with tag (48): 157 bytes per device.

Test vectors for these can only go one way. Web Crypto makes key pairs and
ECDSA signatures from randomness the tests cannot fix, so the vectors give
keys, wrapped secrets and signatures, and a port must unwrap and verify them;
what a port wraps and signs is checked by the cross-implementation sync test.

Notes for ports: Web Crypto and CryptoKit write an ECDSA signature as the two
numbers end to end (96 bytes), Java writes DER by default; public keys here
are the 97-byte uncompressed point, which Java wraps in a fixed prefix.

## What is stored

```
<folder>/<root id>/epochs/<epoch, 10 digits>-<16 hex digits>            signed by the recovery key
<folder>/<root id>/devices/<the same number and hex>/<device id>       a device that joined during that epoch
<folder>/<root id>/storage/<the same number and hex>/<number, 10 digits>  new storage credentials
<folder>/<vault id>/<device id>/<sequence>                             unchanged
```

The **root id** is a hash of the recovery public key, so it names the user's
data for as long as the recovery key lasts, across any number of vaults, and
a device that knows it can check the public key it is given.

**An epoch record** is `'TDE' | signature (96 bytes) | JSON`, signed by the
recovery key over its own name and the JSON. It holds:

- its own version, the epoch number, and the format version the vault uses
  (see "Format versions" below);
- the devices that belong: id and both public keys;
- the epoch secret wrapped to each of them, and to the recovery unlock
  secret;
- the devices' names and dates added, encrypted under the epoch secret, so
  the storage sees ids and keys but no names.

There is deliberately no version byte outside the signature. Anything that
can be changed without the recovery key could be used to stall every device,
which is the weakness the sealed objects' version byte has.

The name carries a random part so that two records made at once for the same
epoch number are both kept. The greater name wins, which puts the higher
number first. No conditional writes are needed.

**A device entry** is written by a device that joined with a setup code since
the epoch record was made, so that the next record can include it. It holds
the device's id, name and public keys, and is encrypted under the epoch
secret.

**Holding the secret is not enough for an entry to be believed.** If it were,
a device about to be removed could overwrite another device's entry with its
own keys, and be handed the next secret under that device's name. This was
the design at first, and it fails in an ordinary case: a phone is stolen, its
owner sets up a new phone before removing the old one, and the thief
overwrites the new phone's entry.

So the inviting device vouches for the newcomer, without the two having to
talk. A setup code carries a one-off signing key, and the inviting device's
signature over its public half. The newcomer signs its entry with the one-off
key and includes the signature it was given. An entry is believed only if:

- it is signed by the one-off key it names, and
- that key is signed by the device it says invited it, and
- that device is in the signed epoch record, or has a believed entry itself.

A device being removed never saw another device's one-off key, so it cannot
make an entry that rests on anyone's word but its own. And when it is
removed, so is everything that rests on its word: **a device invited by a
device that is not kept cannot be kept**, and is added again afterwards with
a new setup code. That is safe but blunt, since it also drops devices the
lost device invited honestly, long before it was lost.

Signatures are always over bytes exactly as stored, never over JSON that a
reader has re-encoded, so ports need not agree on how to write JSON.

## What each device keeps

Besides what it keeps now: its own keys; the root id and recovery public key;
the current epoch's name, secret and record (to put back if it goes missing);
its own device entry, if it joined in this epoch; if it has been removed, the
epoch that left it out; and any storage credentials it has taken up since it
was set up, with the number of the last such object it looked at.

## Operations

**First set-up.** Make the recovery keys and show the recovery kit, insisting
that it be saved. Make the device key. Write epoch 1, listing this device.
Forget the recovery private key and unlock secret.

**Adding a device.** An existing device makes an invitation and shows a
setup code: the storage configuration, the recovery public key, the current
epoch's name and secret, and the invitation. The new device checks that the
epoch record is there and genuine, makes its keys, writes its device entry,
and syncs. A setup code is for one device, and is as sensitive as today, but
only until the next epoch.

**Each sync round** starts with a new step, before pulling. It costs one
listing:

1. List everything under the root. If there are epoch records with greater
   names than the current one, fetch them, newest first, until one is
   genuine: signed by the pinned recovery key, for that name.
2. If this device is listed in it, with its own keys: unwrap the secret, make
   that vault the target (which queues everything for upload), and carry on
   with the round there. Do not pull from the old vault again.
3. If it is not listed: stop syncing and tell the user this device has been
   removed. Its local data stays. It can be added again with a setup code.
4. If the record is genuine but from a newer version of the app: do not sync,
   and ask the user to update.
5. If there was nothing newer, and the current record or this device's own
   entry is missing from the bucket, put it back. This undoes a removed
   device deleting them.

6. If there are storage credentials for this epoch with a higher number than
   the last looked at, read the highest. If they open under the epoch's
   secret, differ from those in use, and work when tried, use them from now
   on. Credentials the storage refuses are not taken up.
7. If this device changed credentials and has not yet seen the old ones
   refused, try them. Once they are refused, upload everything again and
   tell the other devices to (see "A device that does not go quietly").

**Removing a device, and recovery.** One operation, `replaceSecret`, on any
device, whether or not it belongs. The user pastes the recovery kit and
chooses which devices to keep. Then:

1. Find the newest genuine epoch record, and unwrap its secret with the
   recovery unlock secret.
2. Read the device entries, and work out which devices are believed and on
   whose word. Refuse if a device to be kept rests on one that is not.
3. Sync the old vault until this device holds everything in it. On a new
   device with only the recovery kit, this is where the data comes from.
4. Save the new epoch locally, then write its record, listing this device
   and those kept, with a new secret. Saving first means a failed upload is
   put right by step 5 of the next round.
5. Sync the new vault, uploading everything.
6. Delete the old vault's objects, the old device entries and older epoch
   records. **Only if step 3 read everything**: if some object would not
   open, the old vault is left in place and the user is told, since that
   object may be the only copy of something.
7. Forget the recovery key, and tell the user to change the storage access
   key now (below).

Every device kept is listed in the new record, so its place no longer rests
on any other device's word.

**Changing the storage credentials.** The user makes a new access key at
their provider, leaving the old one working, and enters it on one device.
That device tries it, then writes it under `storage/`, encrypted under the
current epoch's secret, so a removed device cannot read it. The other devices
take it up on their next round (step 6). Once they have, the user deletes the
old key at the provider. A device that did not sync in between is locked out
of the bucket and needs a new setup code. Doing this before the removal would
hand the new key to the device being removed, so the app should offer it only
afterwards. Setup codes and recovery kits made after the change carry the new
key, so **a recovery kit saved before it holds a key that no longer works**:
the user should save a new one, or will need to get the key from their
provider when recovering.

**Setup codes and recovery kits** are each one line of text:
`todo-alternative-sync-3.` or `todo-alternative-recovery-2.`, then the
base64url of JSON. A setup code holds the storage configuration, the recovery
public key, the epoch's name and secret, and the invitation. A recovery kit
holds the storage configuration and the recovery key. Setup codes and
recovery kits of the earlier kinds (from before devices had keys, and from
when the keys were on P-256) are refused with a message saying why.

**Recovery after losing every device** is the operation above, on a new
device, keeping none of the old ones.

## What a removed device can still do

| It can | Effect | Remedy |
| --- | --- | --- |
| Keep everything it held | Nothing to be done | None |
| Read objects written to the old vault before the others switched | Sees changes made between its last sync and the removal | Step 4 of removal deletes them; a device slow to switch may write a few more |
| Write to the old vault | A device that has not yet seen the new epoch merges them | Each device looks for a new epoch before pulling, so only if the record is hidden (next row) |
| Delete or overwrite what other devices write to the new vault, before the rest have read it | Devices miss each other's changes, and cannot tell | Change the storage credentials: once the old key is refused, every device uploads everything again |
| Delete the epoch record, or everything | Devices that had seen it put it back; data survives on every device | Change the storage credentials |
| Overwrite the epoch record with junk | A device that had not seen it stays on the old vault; nobody new can join | Removal still works, from the removing device's own copy. Once the old key is refused, every device writes the record again |
| Put junk with a high number in another device's folder | Nothing: readers skip it and still see what that device writes next | None needed |
| Invite devices of its own | They appear in the list, resting on its word | They go when it goes |
| Overwrite or delete another device's entry | That device is not believed, or is believed only on the removed device's word, and so cannot be kept. A deleted entry is put back by its owner; an overwritten one is not noticed | That device is added again with a setup code. It is never handed the secret under another's name |
| Put junk anywhere | Skipped, as now | Change the storage credentials |

It cannot make an epoch record, read the new vault, put back an old epoch on
a device that has seen a newer one, or get itself into the next epoch under
another device's name.

**Changes it made before it was removed stay.** They were merged like any
others. Removal is not an undo; a backup is.

**If the recovery kit itself leaks,** whoever has it can read and take over
everything, since it holds the storage credentials too. The remedy is a new
recovery key, which means setting sync up afresh.

## A device that does not go quietly

A removed device that keeps the storage credentials can go on doing damage
until the old access key is deleted, and each kind of damage needs something
to undo it. Working through that case by simulation changed the code in six
places:

- **The engine's cursor no longer moves past an object it could not read.**
  Before, one piece of junk with a high sequence number in a device's folder
  hid everything that device wrote afterwards, from every reader, for good.
  This is a change to the engine itself, and so to
  [formats](formats.md) section 8 and its vectors: **the Android port needs
  the same change.**
- **When the old access key dies, everything is uploaded again.** A device
  that changed credentials tries the old ones once a round. When the storage
  refuses them, whoever else held them is shut out, and only then is it safe
  to repair: the device queues everything it holds for upload, writes the
  epoch record and its own entry again, and leaves a note in the storage at
  which every other device does the same. Until then the app can show that
  the old key is still in use (`status().oldCredentialsWork`).
- **Removal works from the removing device's own copy of the epoch record**
  if the storage has nothing genuine as new. Otherwise a device could
  prevent its own removal by overwriting the record.
- **Passed-on credentials deleted from the storage are put back** by any
  device that has them.
- **A device locked out of the storage keeps its place** when it is given a
  new setup code: it keeps its keys and its entry in the signed record, and
  takes only the new storage details.
- **Storage details given to a device afresh take precedence** over
  credentials it took up earlier, which may be dead.

**The simulation** (`sync-s3-js/test/simulation-devices.test.mjs`) is built
like the engine's: it holds every request to the storage and decides which
happens next, fails requests, loses responses, garbles reads, crashes
devices mid-operation and gives them different clocks. On top of that,
devices join with setup codes, are removed (some innocent, which find out
and join again; some stolen), access keys are changed and old ones deleted,
sometimes before every device has the new one. A stolen device forges
entries for other devices, and once removed writes changes of its own to its
old vault, and for as long as its key works deletes objects, overwrites them
with junk and plants junk under names of its choosing, anywhere in the
bucket.

At the end, every honest device, and one that joins only then, must hold
exactly what an independent record of every honest edit holds: nothing lost,
and nothing the thief wrote after its removal. No stolen device or key of
one may be in the epoch record in force.

1,200 runs passed (337,000 edits, 21,500 crashes, 3,400 removals, 546
thefts, 6,700 acts of vandalism, 3,000 forged entries, 3,100 changes of
access key). Forty runs are part of the normal tests. Broken deliberately,
the code fails the simulation when: the cursor moves past unreadable objects;
nothing is uploaded again when the old key dies; a device may rest on the
word of one not kept; an entry's one-off signature is not checked; a new
epoch is not taken up; a deleted epoch record is not put back; and removal
relies on the record in the storage. It does not catch the old vault being
deleted before all of it was read, which loses data only when the storage
held the only copy; a hand-written test covers that.

**What it showed cannot be promised**, and steers round:

- **What only the stolen device held is lost with it.**
- **A round already under way when a device is removed** may still read the
  old vault, and pick up what the removed device writes there in that
  moment.
- **A removed device that hides the record of its own removal** (deletes or
  overwrites it before some device has seen it) keeps that device reading
  the old vault, the removed device's writes included, until another device
  puts the record back. Then those writes spread to the rest. Every fourth
  run has a thief that does this, and is held to a weaker check: the honest
  devices agree, and hold every honest edit except where a write of the
  thief's to the same field is newer.

The second and third are the same weakness: merging cannot be undone, so a
device that reads the removed device's writes before learning of the removal
keeps them. Both end when the old access key is deleted.

## Order of work

Done: `sync-s3-js`, the web app, the formats and vectors, the Android port
(its Keystore code tested on an emulator in CI), and the removal of the old
single-secret configuration and setup code from `sync-s3-js` and the Android
`core`. The Android app has been run on real phones and synced with the web
app by hand.

Still to do: the same on an iPhone, for the iOS app's port.

## In the web app

All in the Your data dialog (`web-app/js/sync.js`), tested in a browser
against an S3 server whose access keys the test changes:

- **Set up** asks for a name for the device and ends by showing the recovery
  kit, which must be ticked as saved. It is held in memory until then and
  never stored; if the page is closed first it is gone, and sync has to be
  set up again.
- **Devices** lists them; **Remove a device** asks for the kit, shows the
  devices to keep, and afterwards leads to **Change storage key**.
- While the old key still works the dialog says so
  (`status().oldCredentialsWork`), and stops when a round finds it refused.
- After a key change, the saved kit holds a dead key. **Update my recovery
  kit** takes the old kit and gives one with the new key.
- **I have a recovery kit**, on a device that is not syncing, lists the
  devices, lets the user choose which to keep, and starts syncing.
- A removed device shows that it was removed, and a device refused by the
  storage is offered **Use a new setup code**; both join again with a code.
- A device with the old single-secret configuration is told sync has to be
  set up again. Nothing is carried over.
- A device set up when the keys were on P-256 (its stored recovery public
  key is not 97 bytes) is as one never set up: decision 26.

What it stores: the storage configuration under `sync.storage`, and the
library's own state under `sync.device`, both in the replica's storage.

A setup code can be scanned as well as pasted: the web app shows it as a QR
code too, and the Android app reads that with the camera (decision 19).

Not done there yet: showing its own setup codes as QR codes; a way to correct the
storage key in an old kit by hand when recovering after the key in it has
been deleted (the user would need the updated kit); and a warning to devices
resting on a removed device's word before they are dropped with it (the
library refuses with a message, and the user unticks them).

## On Android

`android-app/core` ports `keys.js`, `epochs.js` and `device-sync.js` to
Kotlin (`Keys.kt`, `Epochs.kt`, `DeviceSync.kt`), and the engine's cursor
change. The app's Your data screen has the same flows as the web app's
dialog.

- It reads every case in `devices.json`.
- **`CrossDeviceTest` is the evidence that the two implementations agree in
  both directions.** A Kotlin device and JavaScript devices, through a real
  S3 server: each sets up and the other joins with its setup code; each
  removes a device with a recovery kit the other made; a JavaScript device
  recovers with the kit alone into what Kotlin wrote; and JavaScript takes
  up storage credentials Kotlin passed on.
- A device's private keys are in the Android Keystore and cannot be read
  out, as in the browser; and the secret, the storage credentials and the
  rest of what the device keeps are stored encrypted under a Keystore key,
  which the browser does not do (decision 18). This needs Android 12.
- The recovery kit is offered to the system's share sheet as well as the
  clipboard.
- Not ported: the randomized simulation. The Kotlin code follows the
  JavaScript line for line, and is tested by the vectors, its own end-to-end
  test (`DeviceSyncTest`) and the cross tests.
