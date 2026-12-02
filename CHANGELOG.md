# Changelog

Release notes are published with each build on the
[Releases page](https://github.com/Stevechaapps/AyoooTalk/releases).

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
