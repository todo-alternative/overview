# Removing a device: proposal

**Status: agreed in outline (decision 16), not built.** Nothing here is in the
code yet. [Sync and encryption](sync.md) and [formats](formats.md) describe
what is built, and stay the reference until this is. The formats below are a
starting point for the implementation, not yet a contract.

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

1. **Each device has its own key pair.** The private half never leaves the
   device. The public half is published in the bucket.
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
5. **Adding a device is still one paste** of a setup code.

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
| Device key | ECDH P-256 | Private half on the device only, not extractable where the platform allows (a non-extractable `CryptoKey` in IndexedDB; the Android Keystore from SDK 31) |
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
<folder>/<root id>/epochs/<epoch, 10 digits>-<random>      signed by the recovery key
<folder>/<root id>/devices/<epoch, 10 digits>/<device id>  a device that joined during that epoch
<folder>/<root id>/storage/<epoch, 10 digits>              new storage credentials, if changed
<folder>/<vault id>/<device id>/<sequence>                 unchanged
```

The **root id** is a hash of the recovery public key, so it names the user's
data for as long as the recovery key lasts, across any number of vaults, and
a device that knows it can check the public key it is given.

**An epoch record** is signed, and holds:

- the epoch number, and the format version the vault uses (see "Format
  versions" below);
- the devices that belong: id and public key;
- the epoch secret wrapped to each of them, and to the recovery unlock
  secret;
- the devices' names and dates added, encrypted under the epoch secret, so
  the storage sees ids and keys but no names.

The name carries a random part so that two records made at once for the same
epoch number are both kept. The rule is: highest number wins, then highest
name. No conditional writes are needed.

**A device entry** is written by a device that joined with a setup code since
the last epoch record: its id, public key and name, encrypted and
authenticated under that epoch's secret. Holding the secret is the proof that
it was given a setup code.

## What each device keeps

Besides what it keeps now: its own key pair; the root id and recovery public
key; the current epoch (number, record name, secret); the newest epoch it has
ever seen; a copy of each epoch record it has accepted; and the first device
entry it saw for each device id.

## Operations

**First set-up.** Make the recovery keys and show the recovery kit, insisting
that it be saved. Make the device key. Write epoch 1, listing this device.
Forget the recovery private key and unlock secret.

**Adding a device.** An existing device shows a setup code: the storage
configuration, the recovery public key, the current epoch's number and
secret. The new device makes its key pair, writes its device entry, and
syncs. A setup code is as sensitive as today, but only until the next epoch.

**Each sync round** starts with a new step, before pulling:

1. List `epochs/` after the current one. If there is a newer record, check
   its signature against the pinned recovery public key and that its number
   is higher than any seen.
2. If this device is listed: unwrap the secret, make that vault the target
   (which queues everything for upload), and carry on with the round there.
   Do not pull from the old vault again.
3. If it is not listed: stop syncing and tell the user this device has been
   removed. Its local data stays.
4. If an epoch record this device has accepted is missing from the bucket,
   put it back. This undoes a removed device hiding the record.
5. Note any new device entries, keeping the first seen for each id.
6. If there are storage credentials for this epoch, adopt them.

**Removing a device.** On any device that belongs, the user pastes the
recovery kit and is shown the devices: those in the current epoch record and
those that joined since. They choose which to keep. Then:

1. Run an ordinary round, so this device holds everything in the bucket.
2. Write the next epoch record, with a new secret wrapped to the kept
   devices.
3. Switch to the new vault and upload everything, as any device would.
4. Delete the old vault's objects and the old device entries.
5. Forget the recovery key, and tell the user to change the storage access
   key now (below).

A crash after step 2 is safe: on restart the device finds the new epoch like
any other device.

**Changing the storage credentials.** The user makes a new access key at
their provider, leaving the old one working, and enters it on one device.
That device writes it under `storage/`, encrypted under the current epoch's
secret, so a removed device cannot read it. The other devices adopt it on
their next round. Once they have, the user deletes the old key at the
provider. A device that did not sync in between is locked out of the bucket
and needs a new setup code. Doing this before the removal would hand the new
key to the device being removed, so the app offers it only afterwards.

**Recovery after losing every device.** Paste the recovery kit into a new
device. It reads the newest epoch record, unwraps the secret with the unlock
secret, and then makes a new epoch listing itself and whichever old devices
the user still wants. Recovery and removal are the same operation.

## What a removed device can still do

| It can | Effect | Remedy |
| --- | --- | --- |
| Keep everything it held | Nothing to be done | None |
| Read objects written to the old vault before the others switched | Sees changes made between its last sync and the removal | Step 4 of removal deletes them; a device slow to switch may write a few more |
| Write to the old vault | A device that has not yet seen the new epoch merges them | Each device looks for a new epoch before pulling, so only if the record is hidden (next row) |
| Delete the epoch record, or everything | Devices that had seen it put it back; data survives on every device | Change the storage credentials |
| Add device entries, or overwrite another's with its own key | Its entries appear in the list at the next removal | The user leaves them out. An entry that differs from the first one seen is flagged and left out, and that device is added again with a setup code |
| Put junk anywhere | Skipped, as now | Change the storage credentials |

It cannot make an epoch record, read the new vault, or put back an old epoch
on a device that has seen a newer one.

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
  key and the unlock secret, about 500 characters. A printable page with a QR
  code would help, and needs the QR encoder that setup codes also want.
- **Helping the user choose which devices to keep.** A removed device can add
  entries with plausible names. Showing when this device first saw each one
  would help, since anything first seen after the loss is suspect.
- **Local protection.** The secret and credentials are stored unencrypted on
  each device. An app lock or platform key storage would make "the thief can
  unlock the device" a higher bar. Separate from this, and complementary.
- **Withheld objects** remain undetected, as now.

## Order of work

1. `sync-s3-js`: the keys, epoch records, device entries and the new round
   step, with test vectors, and the removal, recovery and credential-change
   operations. Extend the simulation with removals and a hostile removed
   device.
2. `formats.md` and `sync.md` updated to match, then the Android port.
3. `web-app`: set-up showing the recovery kit, the device list, removal,
   recovery, and changing storage credentials.
