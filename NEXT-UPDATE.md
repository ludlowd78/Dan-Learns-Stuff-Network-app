# Next round of changes — Dan Learns Stuff Network Android app

Running list of changes for the next app update. Daniel adds to this list as
he thinks of things; the next update implements everything on it, then the
list is cleared and a fresh one started.

## Done in v0.2.3 (2026-11-29) — lock-screen controls + artwork

Daniel reported the lock-screen play/skip buttons didn't work and the show
artwork didn't show. Root causes: (1) MediaSession commands were evaluated
as `__dlsnControl(...)` in the share page's top frame, where the
cross-origin app iframe's `<audio>` is unreachable — the relay had no
control path, so the commands silently did nothing. Fix: new
`dlsn-control` relay message (`window.__dlsnSendControl`, MainActivity
prefers it, `__dlsnControl` kept as fallback) + a `dlsn-control` listener
in the web app (v110) driving the player audio element. Skip stays ±15 s
(both directions, in the MediaSession callbacks and the notification
actions). (2) Artwork URLs arrived as relative asset paths, which native
never fetched. Fix: the web app now sends absolute artwork URLs in
`dlsn-state`, and PlaybackService resolves any relative path against the
app URL before fetching (4s timeouts, 512px downscale, dedupe per URL
kept). Changed files: MainActivity.kt, PlaybackService.kt,
app/build.gradle.kts (versionCode 5, versionName 0.2.3), README.md, and
the web app (v110, unshared). Daniel installs the new APK over 0.2.2
after the web v110 re-share; lock-screen buttons/artwork cannot be
verified without the new APK on his phone.

## Queued

1. **Notifications when something new is added (Daniel, 2026-11-26).**
   When a new episode lands, the phone should notify him. Design: the
   web app publishes a tiny manifest in the artifact (latest episode +
   series + timestamp, updated whenever an episode is added), and the
   native app runs a periodic background check (WorkManager, hourly,
   network required) that fetches the manifest and posts a local
   notification when it changes. Trigger: the manifest is updated by
   Smith at the moment a new episode is posted, so the notification is
   tied to posting, not to a timer — the hourly check just picks it up
   soon after. No server or push service — all
   on-device. (The Weekly Flyer app already has its own version: a
   Thursday-morning notification, since the flyer is weekly.)

## Process for the next update

- Edit the code in this folder, upload the changed files to GitHub
  (ludlowd78/Dan-Learns-Stuff-Network-app), let Actions build, download the
  new APK from Releases → "Latest build", install over the old one.
- Content updates (new episodes) do NOT need an app rebuild — the app
  loads the public link, which updates when the web app is re-shared.
