# Changelog

Release notes are published with each build on the
[Releases page](https://github.com/Stevechaapps/AyoooTalk/releases).

## 1.4.13 — 2026-12-03

- **The connection gauge tells the truth.** A far-away server is no longer read
  as a bad line: 172 ms to the edge now reads "Excellent" rather than "Weak", so
  a good connection on fibre no longer looks broken. The bands start where
  delay actually begins to matter (the E-model's knee, 177 ms one-way).
- **One hiccup no longer moves the grade.** Jitter is a median rather than an
  average, so a single spike cannot drag the reading down, and one lost probe
  out of twelve is treated as noise instead of a two-bar penalty.
- **The label stops jumping.** It moves at most one step per measurement, so it
  settles instead of bouncing between Weak, Fair and Good.
- **Your chosen sound quality is no longer silently downgraded.** The app used to
  force the 24 kbps Data saver profile on evidence as thin as two bars from one
  sample — and since distance already cost a bar, ordinary Wi-Fi jitter was
  enough. It now needs a genuinely failing link held for a full two-minute
  window, and a manually pinned profile wins.
- The dead `recommendedProfileId` helper, which advertised behaviour the app did
  not have, is removed.

## 1.4.12 — 2026-12-02

- **The phone rings, even from a cold start.** The ring used to be played only
  by the app's interface, so a phone that had been asleep — with no app process
  running — showed a call card in silence. The same ringtone now also plays from
  the notification service, so a backgrounded or frozen phone makes sound.
- **One push handler instead of three.** Three push receivers were registered
  and Android picked one per device; on some phones it picked a component that
  does nothing, which is the same as no push. Only the one that rings the phone
  is registered now.
- **Decline actually declines.** The Decline button used to only dismiss the
  card — the other phone kept ringing and the account stayed "in a call". It
  now tells the server, which stops the ring immediately.
- **"Already in a call" self-heals.** A call left behind on this device is
  released at sign-in, and a call that ends while the connection is down no
  longer blocks the next one.
- **A call that never connects now ends.** No connection within 30 seconds is
  called off with an explanation instead of a permanent "Connecting".
- **Actions are honest about being offline.** Placing, answering or ending a
  call while the socket is down used to be silently swallowed; it now says
  "Not connected. Reconnecting".
- **Change password** (Settings), with no email or phone number involved. The
  current password is the only claim of ownership and all other devices are
  signed out on success.
- Release builds refuse to fall back to debug signing, which would otherwise
  produce an APK that installs once and can never be updated.

## 1.4.11 — 2026-12-02

- **Calls survive a server blip.** Losing the signaling connection no longer
  hangs up a call that is still working; the audio path is peer to peer and now
  keeps running, with a clear "Reconnecting" state if the media itself drops.
- **Ringing is reliable in the background.** Incoming calls now ring when the
  phone has been asleep or the app has been in the background, instead of the
  caller hearing ringback while the phone stayed silent.
- **Fixed "you are already in a call"** after a failed or dropped attempt.
- The app now reconnects as soon as it is brought back to the foreground, so a
  phone that slept through a network change is reachable again immediately.
- A call that cannot be reconnected within 25 seconds ends and says so, rather
  than leaving a screen that never resolves.

## 1.4.10 — 2026-11-25

- First public GitHub release.
- Universal APK (one file for every ARM phone).
- Release builds now run R8/minification and Dart obfuscation; mapping and
  symbol files are archived privately for crash reports.
- Signup now states plainly that there is no password or account recovery and
  requires the user to acknowledge it. The privacy design deliberately
  collects no email address or phone number.
- SHA-256 checksums for every asset.
- Public README, licence, security policy, and `llms.txt`.
