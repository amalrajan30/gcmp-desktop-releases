# GCMP Desktop — Releases

Public distribution channel for **GCMP Desktop** installers and auto-update
artifacts. No source code lives here — the app is developed in a private
repository; this repo exists only so [update.electronjs.org](https://update.electronjs.org)
(which requires a public repo) can serve the update feed.

## How it's used

- The desktop app checks `https://update.electronjs.org/amalrajan30/gcmp-desktop-releases/...`
  for new versions and updates itself (Windows).
- New releases are published from the private repo with `npm run publish`
  (Electron Forge GitHub publisher).

Each release contains the Windows Squirrel artifacts (`*Setup.exe`,
`*-full.nupkg`, `RELEASES`) and any other platform builds that were published.
