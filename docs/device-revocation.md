# Removing a device

**Status: agreed (decision 16), built in `sync-s3-js`, not yet in the apps.**
The library has all of it, tested: the keys (`keys.js`), the records
(`epochs.js`), the layer that follows the secret as it changes
(`device-sync.js`) with set-up, joining, removal, recovery and passing on new
storage credentials, and setup codes and recovery kits as text (`config.js`).
Not yet built: test vectors, removals in the randomized simulation, the
Android port, and everything in the web app, which still uses the old single
secret. See "Order of work" at the end.

Until the web app has moved over, [sync and encryption](sync.md) and
[formats](formats.md) describe what users run. The formats here are in the
code but not yet a contract: they go into `formats.md`, with vectors, when
they are complete.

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
something, which qualifies decision 13.

All P-256, with HKDF-SHA-256 and AES-256-GCM as now. Under that rule Ed25519
and X25519 would also be allowed, since current browsers have them and the
Android app could use a library below SDK 33. P-256 is still the choice: it
is in every browser including older ones, needs no library on any platform
(Android from the app's minimum SDK of 26, CryptoKit on iOS), and is the
curve that hardware key storage holds on both phones. The operations below
were tried in Node's Web Crypto; the Android and iOS equivalents have not
been run yet.

| Key | Kind | Held |
| --- | --- | --- |
| Device agreement key | ECDH P-256 | Private half on the device only, not extractable where the platform allows (a non-extractable `CryptoKey` in IndexedDB; the Android Keystore from SDK 31). Secrets are wrapped to the public half |
| Device signing key | ECDSA P-256 with SHA-256 | Likewise. Signs the invitations this device gives out |
| Invitation key | ECDSA P-256 with SHA-256 | A one-off pair made for each setup code. The private half travels in the setup code and nowhere else |
| Recovery signing key | ECDSA P-256 with SHA-256 | Private half in the recovery kit only. Public half pinned by every device |
| Recovery unlock secret | 32 random bytes | In the recovery kit only. Wraps each epoch's secret, so the kit alone can read the vault |
| Epoch secret | 32 random bytes | What "the secret" is now, one per epoch. Derives the object key and vault id exactly as today |

**Wrapping a secret to a device:** make a one-off ECDH key pair, derive a
shared value with the device's public key, run it through HKDF, and encrypt
the 32 bytes with AES-GCM. The result is the one-off public key (65 bytes),
a nonce (12) and the ciphertext with tag (48): 125 bytes per device.

Test vectors for these can only go one way. Web Crypto makes key pairs and
ECDSA signatures from randomness the tests cannot fix, so the vectors give
keys, wrapped secrets and signatures, and a port must unwrap and verify them;
what a port wraps and signs is checked by the cross-implementation sync test.

Notes for ports: Web Crypto and CryptoKit write an ECDSA signature as the two
numbers end to end (64 bytes), Java writes DER by default; public keys here
are the 65-byte uncompressed point, which Java wraps in a fixed prefix.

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

**An epoch record** is `'TDE' | signature (64 bytes) | JSON`, signed by the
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
`todo-alternative-sync-2.` or `todo-alternative-recovery-1.`, then the
base64url of JSON. A setup code holds the storage configuration, the recovery
public key, the epoch's name and secret, and the invitation. A recovery kit
holds the storage configuration and the recovery key. A setup code of the old
kind (`-1.`) is refused with a message saying why.

**Recovery after losing every device** is the operation above, on a new
device, keeping none of the old ones.

## What a removed device can still do

| It can | Effect | Remedy |
| --- | --- | --- |
| Keep everything it held | Nothing to be done | None |
| Read objects written to the old vault before the others switched | Sees changes made between its last sync and the removal | Step 4 of removal deletes them; a device slow to switch may write a few more |
| Write to the old vault | A device that has not yet seen the new epoch merges them | Each device looks for a new epoch before pulling, so only if the record is hidden (next row) |
| Delete the epoch record, or everything | Devices that had seen it put it back; data survives on every device | Change the storage credentials |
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

## Format versions

What exists now: a version byte in each sealed object, `v` in each batch, a
version in the setup code prefix, and versions in backup files and local
storage. A device that meets a newer object stops reading that device's
folder and asks the user to update. Two things are missing:

- **Nothing says what version a vault as a whole uses.** A device learns of a
  newer scheme only by fetching a newer object, and nothing tells it to stop
  writing the old way.
- **The version byte is checked before the object is authenticated**, and has
  to be, since a device cannot authenticate a format it does not know. So
  anyone who can write to the bucket can put `TDA` and a high version byte in
  a device's folder, and every reader stops reading that folder for good and
  holds off compaction. A removed device could do exactly this.

The epoch record fixes both. It states the vault's format version, signed. A
device that does not know that version asks the user to update and does not
sync. Within a vault whose version it does know, an object with an unknown
version byte is junk: retried and given up on like any other unreadable
object, not waited for. The `v` inside a batch is authenticated and keeps its
present meaning.

## Existing vaults

There is no migration. The few vaults that exist belong to testers, who set
sync up afresh once this is released. A device running the new app does not
read or write a vault of the old kind, and says so; the old setup code is
refused with a message to set sync up again.

## Still to settle

- **The recovery kit's form.** It holds the storage configuration, a private
  key and the unlock secret, about 850 characters, and a setup code is about
  1,250. A printable page with a QR
  code would help, and needs the QR encoder that setup codes also want.
- **Keeping devices that the lost device invited.** They are dropped, and
  must be added again. If the lost device is the one that set sync up and
  invited all the others, that is every other device. Two ways to soften
  this: let the recovery key be used at any time to list the current devices
  in a new record (without removing anyone), so that fewer rest on another
  device's word; or let each device remember the entries it has checked, and
  keep those it saw before the loss.
- **An overwritten device entry is not noticed** by its owner, only a deleted
  one. The owner finds out when it is left out of the next epoch.
- **A vault that loses a tie** between two records made at once is never
  deleted from the storage.
- **Local protection.** The secret and credentials are stored unencrypted on
  each device. An app lock or platform key storage would make "the thief can
  unlock the device" a higher bar. Separate from this, and complementary.
- **Withheld objects** remain undetected, as now.

## Order of work

Done, in `sync-s3-js`: keys, epoch records, invitations and device entries,
the new round step, set-up, joining, removal and recovery, passing on new
storage credentials, setup codes and recovery kits as text, and treating an
unknown version byte as junk. The tests include a removed device forging
entries, hiding records and writing junk.

Still to do:

1. `sync-s3-js`: test vectors; removals and a hostile removed device in the
   randomized simulation; removing the old single-secret configuration once
   nothing uses it.
2. `formats.md` and `sync.md` updated to match, then the Android port.
3. `web-app`: set-up showing the recovery kit, the device list, removal,
   recovery, and changing storage credentials.
