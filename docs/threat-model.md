# Threat model: who has to be trusted

**Status: December 2026. The analysis describes the system as it is; of the
measures under "What we plan to do", none is built yet.**

We say that we do not hold the user's data and cannot read it. This sets out
how far that is true, what it depends on, and what can be done about the part
that is weakest: the web app's code comes from our server each time it
changes, and that code can read everything.

## What is being protected

| What | Where it is | What having it gives |
| --- | --- | --- |
| The tasks | Every device, unencrypted in a browser's IndexedDB | The user's data |
| The current secret | Every syncing device | With the storage credentials, reading and changing the tasks, until the secret is replaced |
| The storage credentials | Every syncing device | Reading (ciphertext), writing and deleting whatever the key allows, until it is changed at the provider |
| A device's private keys | That device. In a browser, usable by the page but not exportable | Acting as that device; unwrapping later secrets sent to it |
| The recovery kit | With the user. On the screen when it is made, or typed in to remove a device or recover | Everything, for good: see [sync](sync.md) |

## Who might attack, and what stops them

| Attacker | Outcome today |
| --- | --- |
| The storage provider, or someone who breaks into it | Cannot read the tasks. Can delete or withhold objects, and sees sizes and timing ([sync](sync.md)) |
| Someone on the network | Stopped by https (decision 17) |
| Someone with a stolen device | Has what the device holds. Can be shut out of later changes ([removing a device](device-revocation.md)) |
| **Us, acting in bad faith or under compulsion** | **Not stopped in the web app.** We could serve code that sends the data anywhere |
| **Someone who takes over our server, domain, cluster, GitHub organisation or a developer's machine** | **Not stopped in the web app**, and we might not notice |
| **Someone who compromises what we build with** | **Not stopped**, though there is little to compromise: see below |
| A malicious browser, browser extension or operating system | Out of scope. Nothing an app does can prevent it |

The rest of this document is about the three in bold.

## The weak point: delivery of the web app

A web app's user trusts whoever controls its address, again at every update.
The service worker refreshes the app's files in the background, so a changed
file is running the next time the app is opened, with nothing to see.

What makes it worse:

- **One bad load is enough, and its effect lasts.** The secret and the storage
  credentials can be read and sent away, and then used from elsewhere after
  the bad code has gone.
- **The web app is the weakest link for all of a user's devices.** They share
  the secret and the credentials, so someone who uses the Android app
  everywhere and the web app once is exposed through the web app.
- **One user could be singled out**, by network address for example, and sent
  code that nobody else sees.

What makes it better:

- **There are no third-party runtime libraries and no build step** (decision
  2). The files served are the files in the repository, readable as they are.
- **There are no accounts**, so the server has little to tell users apart by.
- **The code served is already public in effect**: whoever can open the app
  can read all of it. Keeping the repository private hides little of the web
  app.

### The installed apps

These have the same kind of trust, in a better form. A release is a fixed
file, can be kept and examined, and is not replaced each time the app is
opened. The Windows app is the web app's own code served from disk, so it has
this advantage too. The user still trusts us for each release, the signing
keys, and the store if there is one.

## The supply chain, as it stands

What can change the code that reaches a user of the web app:

- The `web-app`, `store-js` and `sync-s3-js` repositories. The libraries are
  copied in by hand and the copy is committed, so a change shows in a diff.
- **`publish-images.yml`**, which downloads the latest release of `stack` and
  runs it in a job that can publish our images. Nothing checks which version
  it got. The actions it uses are named by tag, not by commit.
- **The `static-content` wrapper.** `stack.lock` pins its commit, but its
  `Containerfile` starts from `nginx:latest`, so the web server itself is not
  pinned.
- The container registry, the cluster and its admin credential, DNS, and the
  certificate issuer.

Neither the app nor the wrapper's nginx configuration sets a
Content-Security-Policy. (Read from the configuration; the live app's headers
have not been checked.)

## What browsers offer

As of December 2026. This is changing, so check before relying on it.

| Mechanism | Helps against | Does not help against |
| --- | --- | --- |
| Subresource Integrity: a hash on each script | A changed file on some other host | Our server: it serves the hashes as well |
| A service worker that checks updates | Accidents, a half-finished deployment | Our server: the browser fetches a new `sw.js` from it regardless |
| Content-Security-Policy | Injected scripts; requests to other hosts | Our server, which sets the policy. Sending data out by navigating to another page |
| [Connection-Allowlist](https://developer.chrome.com/docs/modern-web-guidance/guides/security/restrict-outbound-connections) (Chrome 152 on) | The same, and also navigations, redirects and WebRTC | Our server, which sets it. Browsers other than Chromium's |
| [WEBCAT](https://securedrop.org/news/webcat-update-independent-evaluation-waict-and-a-growing-team/), a Firefox extension | Our server: code is checked against what the publisher has committed to | Users without it. It was still an alpha in May 2026 |
| [WAICT](https://waict.dev/), a proposed standard | Our server: the browser refuses code that is not in a public log | Anyone yet: it is a [prototype in Firefox Nightly](https://hacks.mozilla.org/2026/05/trustworthy-javascript-for-the-open-web/), and other browsers have taken no position |

Two conclusions:

- **No widely used browser can yet hold us to a version of the code.** WAICT
  is the proposal that would.
- **A browser can limit where a page sends data, but does not vouch for that
  to the user.** We found no browser that shows it. The sync scope is not
  evidence either, as it is the app reporting on itself.

## What we plan to do

In this order. None of it makes the web app proof against us. The first limits
what injected code can do, the second makes tampering something others can
detect, and the third gives users a way to rely on us less.

### 1. Limit what the page can do, and pin what we build with

- **A strict Content-Security-Policy**: scripts from the app's own files only
  (the inline import map needs its hash listed), and no plugins, frames or
  `<base>`.
- **Limit connections to the user's bucket.** The address is the user's
  choice, so it cannot be in a fixed header. The service worker could add it
  to the page it serves, as a Content-Security-Policy and a
  Connection-Allowlist. This needs a trial: the first visit has no service
  worker, setting up sync changes the address, and the Windows app does not
  use the service worker. The rule must name the bucket and not only the
  provider's host, or data could go to an attacker's bucket at the same
  provider.
- **Pin the build**: `stack` to a version and checksum, actions to commits,
  and the wrapper's base image to a digest.

### 2. Make what we serve checkable

- **A manifest for each release**: the commit, and a SHA-256 hash of every
  file served. With no build step this can be made directly from the
  repository.
- **Sign it and put it in a public log**, such as Sigstore's, so that we
  cannot quietly publish a second version or deny the first. Check first what
  a log entry reveals about a private repository.
- **A script anyone can run** to compare the live app with the manifest, and
  **a monitor that runs it** somewhere that is not our infrastructure and
  does not share its credentials.
- **Publish the source of the web app and its two libraries**, if we are
  willing. The manifest can then be followed back to readable history. This is
  a separate choice from the license it is under.

The limit: a monitor sees what it is served, not what a singled-out user is
served. Only a check in the user's own browser closes that, which is what
WEBCAT and WAICT are for. The manifests should be useful groundwork for
either.

**An outside audit** is the alternative if the source stays private, and worth
having if it does not. It should name the hashes it covers, or it says nothing
about what is served. It is an opinion of one version, not proof that there is
no back door.

### 3. Offer ways not to rely on our server

- Recommend the installed apps to those who want the stronger guarantee, and
  say why. It holds only if they do not also sync the web app.
- Document serving the web app oneself. It is a directory of static files.

### 4. Say exactly what is true

The privacy page says of the tasks "We have no copy of it and no way to see
it", and of synced tasks that we "could not read them if we did" receive them.
These are true of the code as it is, and of the storage design. They do not
tell a user of the web app that they depend on us to go on serving that code.
Proposed, in addition:

> We never receive your tasks or your keys. As with any web app, you rely on
> us to deliver honest code each time it loads.

Once there are manifests, add how to check, and how to avoid relying on us.

## Accepted for now: one origin for the site and the app

The web site (`/`) and the web app (`/webapp/`) are both at
`https://todo-alternative.com`. Browser storage belongs to an origin, not a
path, so a script on any page of the site could read the app's tasks, secret
and credentials.

This is accepted (decision 31). We write all of the site's content, and its
pages have no scripts. A separate origin would not help against someone who
takes over the server either, as one cluster serves both.

It depends on the site staying that way. **Look at it again before:**

- adding any script to the site from elsewhere (analytics, a chat or payment
  widget, an embedded video's script);
- serving content there that others write, or managing it with a CMS;
- giving anyone edit access to the site who would not be trusted with the app;
- **opening the app beyond the beta.** Browser data does not move with a
  change of origin, so every user would have to move by sync or a backup file,
  and add the new origin to their bucket's CORS rules. It is cheapest while
  there are few users.

A cheap safeguard meanwhile is a Content-Security-Policy on the site's pages
that allows no scripts, so that one cannot be added without someone noticing.

If it is ever moved, the new origin must not be `app.todoalternative.com`,
which the Windows app uses (decision 23).

## If it happens

If bad code was ever served, assume that the secret and the storage
credentials of everyone who opened the app in that time are known to someone
else. Fixing the server is not enough. Each such user has to:

1. Use a client known to be good: an installed app, or the web app once fixed
   and checked.
2. Replace the secret, with the recovery kit
   ([removing a device](device-revocation.md)). Do not keep any browser that
   ran the bad code, as it may have replaced that browser's keys with ones the
   attacker holds. Clear the app's data there, and add it again as a new
   device.
3. Make a new access key at the storage provider, and delete the old one once
   the other devices have the new one.
4. If the recovery kit was shown or typed in during that time, set up sync
   afresh, as a stolen kit cannot be revoked.

What was already read cannot be taken back. We have no accounts and so no way
to contact users: the web site, and a notice in the app, are all there is.

## Open questions

- Whether to publish the source, and under what license.
- Whether the service worker can set the connection rules reliably.
- Whether the web app should tell the user when its code has changed, and let
  them decline. That would guard against accidents, not against us.
- Whether replacing the secret while keeping every device is easy enough to
  do in the apps as they are. It was designed for removing one.
