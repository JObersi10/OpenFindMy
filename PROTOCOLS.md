# Protocols and networks

OpenFindMy is a fork of [OpenTagViewer](https://github.com/wanderdev0/OpenTagViewer). Upstream
is built around *tags*: AirTags and other things that show up under "Items" in Apple's Find My
app. This fork keeps that working exactly as upstream built it, but treats it as the secondary
feature. The primary one is *devices* — your own iPhones, iPads, Macs, Watches and AirPods —
and, more broadly, any other "Find My"-style network, not just Apple's.

This document is the map of where that stands: what already works, what's half-working and
why, and what else could realistically be added.

## Where this fork stands today

### Apple Find My network (AirTags, accessories, AirPods) — ✅ works, unchanged from upstream

This is the `search-party` protocol: a tag broadcasts a rotating public key over Bluetooth LE,
any nearby iPhone overhears it and uploads an encrypted location report, and anyone holding the
tag's private key (from an export, or read from iCloud as the account owner) can decrypt that
report. [FindMy.py](https://github.com/malmeloo/FindMy.py) implements this, this app wraps it.
Nothing about re-centering the app on devices changes this path — it's the most mature part of
the codebase and it stays exactly as it is.

### Your own iPhone, iPad, Mac — ⚠️ shown by default here, but not yet the real thing

Devices sit in the same Find My "Items" list as tags and carry the same kind of key material,
so FindMy.py locates them the *same way* it locates an AirTag — by reading the same crowd-sourced
beacon reports. This fork turns that on by default (`UserSettings.shouldShowAppleDevices()`,
previously off by default upstream), because unlike upstream, devices are the point here.

But turning the setting on doesn't fix the underlying gap, which upstream
[documented in #131](https://github.com/wanderdev0/OpenTagViewer/issues/131): a phone has a
network connection and reports its own position to iCloud continuously. Apple's own Find My app
reads *that*. The crowd-sourced beacon path still exists for a device, but it only produces a
report when the device is broadcasting *and* a stranger's phone walks past — which for something
sitting in your own pocket, connected to your own network, is rare and arbitrary. So a device
shown here can update hours late, or not at all, while Apple's app has it live.

The real fix is speaking the **Find My iPhone (FMIP)** service — a different Apple service from
`search-party`. The tokens for it are already fetched on every sign-in and sit unused
(`mmeFMIPToken`, `mmeFMIPAppToken`, `mmeFMIPSiriToken` — see upstream
`docs/findmy-export/02-mobileme-delegate.md` §5). That's genuine reverse-engineering work, not a
wiring job, and it's the single highest-value thing this fork could do - not yet implemented
because getting it wrong risks the account, not just a blank screen. Two things advanced this
research without ever sending a live request from this app:

**The request shape itself, from a real HAR capture of icloud.com/find (a live 2026 session).**
Confirms the endpoint family is exactly what `pyicloud`'s `findmyiphone.py` implements -
`POST https://<partition>-fmipweb.icloud.com/fmipservice/client/web/{initClient,refreshClient,
playSound,lostDevice}?clientBuildNumber=...&clientId=<uuid>&dsid=<numeric dsid>` - with a JSON
body (`{"clientContext": {...}}` for `initClient`/`refreshClient`, `{"device": id, ...}` for the
action calls, matching the field names pyicloud already showed). `refreshClient`'s response
lists each device with an `id` field (what the action calls key on), `deviceClass`,
`lostModeCapable`, `isLocating`, `location`, and more - fields enough to drive a real UI, not
just a proof of concept.

**What actually authenticates those calls - and it is not `mmeFMIPToken`.** None of the captured
requests carry any `mmeFMIPToken`-shaped header, `Authorization` header, or Anisette-style
identity header at all. The only auth is a cookie, stripped from the HAR by the browser's own
export (Chrome omits `Cookie`/`Set-Cookie` from "Save all as HAR" by default) but present on
every call; that cookie comes from Apple's classic interactive web sign-in
(SRP against `idmsa.apple.com`, same place `pyicloud`'s `PyiCloudService.authenticate()` goes,
not the MobileMe-delegate flow this app's FindMy.py uses for `search-party`/CloudKit). So
**`pyicloud` doesn't skip authentication either - it just does a second, separate login this app
has never implemented**, and the partition host itself (`p173-fmipweb.icloud.com` here - the
`p173-` prefix is per-account) is something `pyicloud` learns from that same web login's
`webservices.findme.url`, with nothing in this capture showing how to discover it any other way.

**A second capture, of the native macOS Find My app's own traffic (Wireshark, TLS not
decrypted - only hostnames and timing).** The native app talks to **`p173-fmip.icloud.com`** and
**`p173-fmipmobile.icloud.com`** - not `-fmipweb` - and the partition prefix (`p173`) matches the
web capture exactly, for the same account. Those connections also open *before* any traffic to
the `gsp*-ssl.ls.apple.com` hosts this app's own sign-in already talks to for `search-party` -
suggestive, but not proof on its own, since the capture started partway into an already-running
Mac with a long-lived session rather than a fresh sign-in.

**What settled it: pulling `FMIPCore.framework` itself out of the local dyld shared cache**
(`ipsw dyld extract .../dyld_shared_cache_arm64e FMIPCore`, since on current macOS none of these
private frameworks exist as standalone files on disk) and reading its strings - public interface
and log-message text only, nothing decompiled or redistributed. It names a **second, older URL
family the HAR never showed**: `/fmipservice/device/%@/` (the `%@` is the dsid, matching
`pyicloud`'s *original* device-API shape, distinct from the newer `/fmipservice/client/web/`
path the browser uses), with its own header set -
`X-Apple-Command-AuthToken`, `X-Apple-AuthScheme`, `X-Apple-Find-API-Ver`,
`X-Apple-Realm-Support`, `X-Apple-Show-Other-Devices` - and critically, **no cookie in sight**.
The class actually driving this is `FMIPAuthKitAuthenticationController`, which pulls an
**already-signed-in AuthKit account by DSID** (`authKitAccountWithAltDSID:` -
"empty dsid"/"empty authentication result" are its own log lines, not a login form) rather than
performing a fresh interactive sign-in each time. A separate "empty password" log line exists
too, but reads as the *extra* re-auth step Apple's own app asks for before Lost Mode or Erase
specifically, not the normal path for `playSound`/`refreshClient`.

Put together: the **device-style endpoint** (`/fmipservice/device/<dsid>/...`) looks like it
authenticates with a **token in a header** (`X-Apple-Command-AuthToken`) drawn from the same
AuthKit/MobileMe-delegate token family this app already fetches and discards - almost certainly
`mmeFMIPToken`, given the naming - rather than the cookie the **web-style endpoint**
(`/fmipservice/client/web/...`) needs. That is a materially better answer than the HAR alone
gave: it means the "reuse the session we already have" idea is the one actually worth trying
first, against the *device* URL shape specifically, not the web one `pyicloud`'s newer client
defaults to.

**Tested, once, live - `fmipProbe` actually run against a real signed-in session.** Neither
host returned the clean 401/403 that would have meant "this token is flatly rejected."
`p173-fmip.icloud.com` answered **404** for both `mmeFMIPToken` and `mmeFMIPAppToken`;
`p173-fmipmobile.icloud.com` answered **503** for both. That is not a working call and not proof
the idea is wrong either - a 404 reads as "this exact path/host combination isn't the right one"
(missing a required header this request didn't send - `X-Apple-AuthScheme`,
`X-Apple-Find-API-Ver` and `X-Apple-Realm-Support` were all seen in `FMIPCore` but none were
tried here - or `initClient` wanting a different HTTP verb, or a client-version header the edge
routes on before it even looks at auth), and a 503 is at least as likely to be Apple's backend
than a deliberate rejection. **Genuinely inconclusive, not a dead end** - the next person picking
this up should add those three headers (plausible values unconfirmed - `FMIPCore`'s own strings
don't show what any of them actually contain) before concluding anything about the token itself.

**Still worth checking before concluding a second login flow is required**: this app already
authenticates one invented Mac to Apple for CloudKit/`search-party` (`MacIdentity`,
`AdiDeviceIdentity`) using the Anisette/GSA flow, and already holds `mmeAuthToken` (presented as
HTTP Basic with the numeric `dsid` as username for other services, per
`docs/findmy-export/02-mobileme-delegate.md` §5.1), separate from the `X-Apple-Command-AuthToken`
header route tested above. Whether `fmipservice.icloud.com` *also* accepts that same Basic-auth
scheme - which older first-party FMIP clients have historically used - is still genuinely
untested; so is adding the three headers named above to the token-header attempt that got the
404/503. Either would reuse the single sign-in this app already has instead of adding a second,
separate interactive Apple login with its own 2FA prompt - worth exhausting both before
concluding that second login is the only path to FMIP at all. `fmipProbe` in `main.py` is
written and ready for whoever tries the next variant; it is not wired to any button, same as
before - see its own docstring for why and how to call it.

One hard constraint carries over unchanged from upstream's spec: this only ever works for an
account the user is signed into. A device's live position lives in the owner's iCloud account
and isn't derivable from exported key material at all, so an exported `.zip` can never carry a
usable device — only tags and accessories can be handed to someone else that way, same as today.

**The round-2 probe (the three extra headers above) never ran, and right now it can't — not
because of anything in this fork.** On 2026-12-25, a *fresh* sign-in on this fork's new
`applicationId` (`dev.openfindmy.app.debug`, no prior session) failed on two different physical
phones with the same error, every attempt, confirmed with the real account and Bitwarden-filled
credentials:

```
findmy.errors.GrandSlamRefusedError: Email verification failed (ec=-20970): Your account
information was entered incorrectly.
```

This happens at the GSA `init` step — before the password is even sent (confirmed by reading
`_gsa_authenticate` in the pinned FindMy.py: `init` carries only the username and a blank-password
SRP placeholder). So it cannot be a typo'd password. Ruled out before concluding it was Apple's
side, not this app's:

- **The GSA edge itself is healthy for this app's exact headers.** `scripts/check_gsa_edge.py`
  passes every probe, and a direct `curl` with the emulated Mac's exact
  `X-MMe-Client-Info` (`<MacBookPro13,2> <Mac OS X;13.1;22C65> <com.apple.AuthKit/1
  (com.apple.akd/1.0)>`) gets a normal `401` — a real GSA response, not the `503`/html an
  edge-level block returns (rule 18's shape). So this isn't a repeat of the November client-info
  rejections.
- **It is a known, currently-open, upstream break — not specific to this fork, this account, or
  Android at all.** [malmeloo/FindMy.py#286](https://github.com/malmeloo/FindMy.py/issues/286)
  (opened 2026-11-25, still open, no fix landed): since ~2026-11-20, *any fresh* sign-in fails —
  local Android provisioning with `-29003` ("possible environment mismatch"), and even a
  **real Mac-based remote Anisette server** fails at the exact same GSA `init` step with the exact
  same "Email verification failed" message, on a brand-new account, before any password check.
  The issue's own conclusion: *"there is currently no working path to a new login with FindMy
  0.10.2."* An **existing, already-signed-in session is unaffected** — which lines up with why
  this only showed up now: this fork's `applicationId` rename (rule 11 territory) makes every
  install's first sign-in a *fresh* one, with no old session to fall back on.

**So the round-2 probe is blocked on Apple fixing #286, not on anything to change here.** Nothing
to do but watch that issue (and `SideStore/SideStore#1745`, cross-linked from it, tracking the
same break independently). Re-run `fmipProbe` once a sign-in actually reaches `LOGGED_IN` again —
either because #286 is fixed, or by testing against a phone that already has an old, pre-rename
session (none of this session's test devices did).

**Confirmed directly, credential-free, on 2026-12-25 - this is not account- or device-specific
in any way.** The GSA `init` step's own code (`account.py`'s `_gsa_authenticate`) builds its SRP
exchange from `srp.User(username, b"", ...)` - a blank password placeholder - so `init` never
reads the password argument at all, whatever a caller passes. That makes it safe to probe with no
real credentials:

- `Anisette.init()` from the plain `anisette` PyPI package (Android-ADI, not this app's emulated
  Mac) reproduced `-29003` locally, twice, with zero network identity of ours involved - once
  with the stock old Mac string, once with a current one (`MacBookPro17,1` / macOS 27.2.1, the
  shape #1745's latest comments suggested might matter). Made no difference; same `-29003` both
  times. So that lead doesn't apply here - it was about a *stale-identity* rejection on an
  already-provisioned session, not this fresh-provisioning block.
- Going through a real Mac-identity **remote** anisette server (bypassing the locally-broken
  Android-ADI provisioning) and calling `account.login()` with a **completely fabricated,
  nonexistent email** (`totally-fake-nonexistent-account-xyz123@example.com`) reproduced the
  *exact* error the user's real account got, verbatim:
  `GrandSlamRefusedError: Email verification failed (ec=-20970): Your account information was
  entered incorrectly.` A nonexistent email getting the identical response as the user's real
  Apple ID settles it: GSA `init` is refusing *every* email right now, not evaluating any of
  them. No further testing needed to be confident this is Apple's side.

**Update, 2026-12-28 — the block is narrower than "every email": it's specific to a
Mac/iPhone-claiming machine identity, not GSA broadly.** Evidence from two independent angles,
same day:

- **A live, real-account GSA login succeeded today, using an Android-shaped identity.** Via
  [SyngUp/Hiro](https://github.com/SyngUp/Hiro) (an unrelated Apple Music downloader, real Apple
  ID + password + 2FA) run against the exact pinned command
  (`hiro login --email ... --state ...`), with the account owner typing their own real
  credentials into Hiro's own prompt directly, never into this fork's code or this agent. Result:
  `Account sign-in: successful; session saved.` with a real masked `dsid`. Hiro's own code
  confirms what it actually sent: `client.login(..., platform='android')` /
  `protocol='android_amp'`, through a **from-scratch pure-Python reimplementation** of the
  Android Apple Music app's device-key/OTP derivation (`hiro/auth/adi_core.py`,
  `adi_device.py`) — not Apple's real native ADI library under emulation (the `anisette` PyPI
  package's route, which is what reproduced `-29003` above). So: GSA `init`/`complete` is not
  down for everyone right now — it accepted a brand-new Android-shaped identity cleanly, the same
  day a Mac-shaped one still gets `-20970`.
- **`SideStore/SideStore#1745`** (cross-linked from #286, still open) got fresh activity this
  week: on 2026-12-01, `DoonNadie` ran the same "does a current OS-version string help"
  experiment this fork ran independently and got the same null result — still `-22410`, and
  still **account-independent** (a nonexistent Apple ID gets the identical error) — for a
  *local Android-ADI-via-real-library* setup that had been working until ~11-24. On 2026-12-22,
  `nfrhnh` posted an unverified patch (current Mac identity string everywhere, including
  on-device provisioning) with "real-device login verification is still pending" — no confirmed
  fix anywhere in that thread as of 2026-12-24, the thread's last activity.

Put together: GSA itself is up and accepting fresh sign-ins; the rejection is scoped to
identities that claim to be a Mac (or presumably an iPhone — untested), whether that claim comes
from Apple's own native ADI code under emulation or a remote Mac-identity Anisette server.
Android-shaped identities — at least the kind Hiro's own reimplementation produces, which is not
the same code path as the `anisette` PyPI package's Android-ADI-via-real-library route that
*also* currently fails with `-29003` — go through fine.

**This does not hand OpenFindMy a usable workaround, and it wasn't re-tested against FindMy.py
specifically for that reason.** Switching this app's sign-in to an Android-shaped identity to
dodge the block would trade one failure for a worse, silent one: per rule 21 and
[malmeloo/FindMy.py#278](https://github.com/malmeloo/FindMy.py/issues/278) (closed, already
confirmed, 29 comments) — since 2026-10-12, Apple hands the Find My `searchPartyToken` only to a
sign-in whose Anisette machine was minted by a Mac or iPhone; an Android-minted one gets
`mmeAuthToken` alone, so sign-in would succeed and then **every** location/report fetch would
401 forever. That's the entire reason this fork's emulated-Mac CoreADI (`EmulatedMacAnisette`)
replaced a plain Android-ADI approach in the first place - this update doesn't reopen that
decision, it just narrows exactly where the current, separate `-20970` block sits: specifically
at the Mac-identity GSA `init` step, not GSA as a whole.

**Update, 2026-12-28 (later) — checked this fork's own emulated-Mac identity code for a
mismatch bug of its own, found none, but found the identity was never actually confirmed to
work.** Prompted by [Dadoum/anisette-v3-server#61](https://github.com/Dadoum/anisette-v3-server/issues/61):
that project pairs Android CoreADI underneath with Mac-claiming headers on top (the maintainer's
own words: "we generate it using the Android CoreADI code, so they want us to say that we are an
Android device, but Android device can't access to grandslam") — a real identity/header
mismatch, distinct from our `-20970`, that gets its own error, `-80045`.

Traced our own six-field identity end to end looking for the same class of bug: `identity.py`'s
`hardwareProfile()`/`deviceIdsJson()` read the device identity from Java as one source
specifically to avoid this; `EmulatedMacAnisette.hardwareProfileJson()` delegates to
`MacIdentity.hardwareJson()`, a single set of compile-time constants used identically at both
provisioning and login. No stale value, no cross-language disagreement - this isn't that bug.

But `MacIdentity.java`'s own doc comment says something that matters more than it looked like at
the time it was written:

> "That Apple then issues `searchPartyToken` to it as it did to the `macOS` spelling **has not
> been seen yet**."

This fork's emulated-Mac identity - `MacBookPro13,2` / `macOS 13.1` / build `22C65`, copied from
[sacca97/os-findmy-e](https://github.com/sacca97/os-findmy-e)'s reference values, with only the
OS-name spelling patched `macOS` → `Mac OS X` to dodge the 2026-11-20 edge block (rule 18) - was
**never confirmed end-to-end**, before today, to actually receive a real login. The respelling
was verified only against the edge-level `503` (a plain `curl` gets `401`, not `503`). Whether
Apple still hands a token to that *exact* respelled configuration was genuinely open, by the
code's own words, not assumed safe.

Today's real sign-in attempt is the first real test of that open question, and it answers it:
not right now. That lines up with, rather than contradicts, the `-20970`/`-22410`/`-29003`
cluster every other Mac-identity-claiming tool is independently hitting this month - so this
reads as the same external block landing on our specific configuration, not a mismatch bug of
our own. **One thing this doesn't explain:** `anisette-v3-server#61` treats `-20970` as the
*normal* "no such account" answer for a genuinely correctly-matched identity, on a made-up test
account - but this fork's `-20970` came from a real, Bitwarden-confirmed account. Either Apple's
current Mac-identity trouble produces that same "account not found"-shaped error for real
accounts too right now, or there is still something account- or identity-specific here that
hasn't been isolated. Left open rather than papered over.

### Google Find Hub — 🧪 experimental, present upstream

Already in the tree (`gradle` module for Find Hub routing, settings screen, HTTP client).
Needs a self-hosted companion service today; an on-device-only implementation is tracked
upstream as issue #257. Worth promoting alongside Apple devices in this fork's UI once it's
past experimental, since it's the other real "find your own device" network already wired in.

## Other networks worth adding

None of these share anything cryptographic or architectural with Apple's Find My network — each
is its own closed service with its own auth. Rough feasibility, closest prior art:

| Network | What it is | Feasibility | Notes |
|---|---|---|---|
| **Samsung Find / SmartThings Find** | Galaxy's Find My equivalent — phones, tablets, Watches, Buds, SmartTags | Hard | Samsung-account OAuth + device attestation, similar shape to the Apple FMIP problem above but with less public prior art. No mature reverse-engineered library known. |
| **Tile network** | Tile's own tracker network | Medium | [`pytile`](https://github.com/bachya/pytile) is a maintained reverse-engineered Python client (login, location, ring). Since the app already embeds Python via Chaquopy for FindMy.py, a Tile source following the same pattern is the most tractable addition on this list. |
| **Chipolo (non-Find My models)** | Chipolo's own app/cloud, separate from their Find My-compatible line (which already works today, see above) | Low priority | Small user base for the non-Find-My models specifically; no public API docs found. |
| **Pebblebee (own network)** | Same split as Chipolo — Pebblebee sells both Find My-compatible tags (work today) and tags on their own app/network | Low priority | Same reasoning as Chipolo; check before assuming which model a user has. |
| **Life360** | Continuous family/circle location sharing, not a beacon network | Different category | Unofficial APIs exist (several `life360` client libraries). Would be a "circles" layer alongside devices and tags, not a tag type — worth a separate design, not a drop-in. |
| **Eufy Security trackers** | Eufy's own tracker line | Unresearched | No public API found yet; flag for follow-up if there's user demand. |

Samsung and Tile are the two with real user bases and are the natural next targets after Apple
device live-location; the rest are listed so they're not silently forgotten, not because they're
queued next.

## Related prior art: Home Assistant integrations

Not this app, but worth knowing about since two of them share real plumbing with it:

- **[krmax44/homeassistant-findmy](https://github.com/krmax44/homeassistant-findmy)** — a Home
  Assistant custom integration built on the *same* [FindMy.py](https://github.com/malmeloo/FindMy.py)
  library this app wraps, exposing AirTags (and presumably other Find My items) as
  `device_tracker` entities. The closest thing to a sibling project this app has; worth checking
  if it's hit the live-device-location problem (upstream issue #131) from its own angle, since a
  fix either project finds for reading the FMIP service would likely transfer.
- **[gcobb321/icloud3](https://github.com/gcobb321/icloud3)** — already does what issue #131 is
  about: locating the owner's own iPhones, iPads and Apple Watches live, going well beyond Home
  Assistant's own bundled iCloud component. If it's open source and actually talks to the FMIP
  service (rather than, say, scraping Find My's web UI or using a push-notification trick), its
  source is a second real reference alongside `pyicloud` for how that call is shaped - worth
  reading before writing OpenFindMy's own FMIP client.
- **muehlt/home-assistant-findmy** — an older, script-based approach using MQTT auto-discovery.
  Background only; a forum report describes it mishandling a device name with an apostrophe in
  it, which may or may not still apply.

None of these are wired into OpenFindMy, and nothing here is a dependency - they're pointers for
whoever picks up the FMIP work next, not a plan to integrate with Home Assistant itself.

## Stretch idea: finding your own device locally, without iCloud at all

Rather than always round-tripping through iCloud (crowd-sourced beacon reports *or*, eventually,
the FMIP service above), there's a third option worth a feasibility spike later: have *this
phone* do the Bluetooth listening itself, locally, for your *own* other devices.

Two real mechanisms exist in Apple's ecosystem, and they're not interchangeable:

- **Precision Finding (U1/UWB ranging)** — the "get warmer" arrows-and-distance view iPhone
  gives you for a nearby AirTag. This is Apple-private U1 chip-to-chip ranging; there's no public
  API and no path to it from an Android phone talking to Apple hardware. Not feasible.
- **Offline-finding BLE broadcasts** — when an iPhone, iPad or Mac loses its network connection
  (airplane mode, dead battery reserve, genuinely lost) it starts broadcasting the *same kind* of
  rotating-key Find My beacon an AirTag always broadcasts. That's the only reason such a device
  shows up in this app at all — some stranger's phone already did the crowd-sourced part. There's
  nothing stopping *this app itself* from scanning for that broadcast directly over Android BLE
  and matching it against key material it already holds, entirely offline — it's the same
  decoding math FindMy.py already uses to read a server-side report, just applied to a locally
  observed advertisement instead. No iCloud round-trip, no rate limit, no lag.

  The catch is when this actually fires: a device only broadcasts this way while *disconnected*
  from the network, which day-to-day isn't true of a phone in your pocket. So it's a genuinely
  different, narrower use case from the FMIP work above (lost/dead/airplane-mode device, found by
  walking near it with this app open) rather than a replacement for it — but it would be the
  first case in this app where *your own phone* does the finding, not a stranger's.

Upstream's open hardware questions (`docs/owner-connected-tags.md`, issues
[#201](https://github.com/wanderdev0/OpenTagViewer/issues/201) "playing a sound on a tag that is
still near its owner" and [#166](https://github.com/wanderdev0/OpenTagViewer/issues/166)
"registering an AirTag without an iPhone or iPad", both labelled `@hardware`) are adjacent but
not the same problem — they're about *writing* to a tag locally, not reading a device's own
broadcast. A search of upstream's issues, PRs and forks turned up nothing attempting local-only
own-device discovery specifically; it looks like an open angle, not one anyone is already on.
Not needed for now — noted here as a later experiment, not a current task.
