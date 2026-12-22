# Unraid Drive (cask `unraid-drive`)

[Unraid Drive](https://github.com/sidimam/unraid-drive) puts your Unraid shares in the **Finder sidebar** through a File Provider extension, like iCloud Drive, with a menu bar panel for the server's health, syncs and transfers. It works at home and away without a VPN, through the [unraid-gateway](unraid-gateway) container on the server. The same app runs on iPhone, iPad, Apple Vision Pro and Apple TV; this cask installs the Mac version. Project wiki: [unraid-drive/wiki](https://github.com/sidimam/unraid-drive/wiki).

## Install

```bash
brew install --cask sidimam/tap/unraid-drive
```

Then:

1. Open **Unraid Drive** once and add your profile (gateway URL and Unraid API key), or let it restore the profiles from iCloud.
2. Enable the extension: **System Settings › General › Login Items & Extensions › File Providers → Unraid Drive**.
3. The shares appear in the Finder sidebar under *Locations*.

Full walkthrough: [Step 7 — Unraid Drive on the Mac](https://github.com/sidimam/unraid-drive/wiki/Step-7-Unraid-Drive-on-the-Mac).

## Requirements

- macOS 14 Sonoma or later, Apple Silicon or Intel
- the [unraid-gateway](https://github.com/sidimam/unraid-gateway) container on your Unraid server (Community Applications), or the [`unraid-gateway` formula](unraid-gateway) on a Mac or Linux box that has the shares mounted
- an Unraid API key

## What the cask contains

| Field | Value |
|---|---|
| Token | `unraid-drive` |
| Current version | `1.5.9,55` (1.5.9, build 55) |
| Download | `https://github.com/sidimam/unraid-drive/releases/download/v<marketing>-build<build>/Unraid-Drive-macOS.dmg` |
| Checksum | SHA-256 of the DMG, verified by Homebrew before installing |
| Livecheck | latest GitHub release tag (`vX.Y-buildN`) |
| `uninstall quit` | `com.sdimambro.unraid-drive`: the app and its extension are quit before the bundle is replaced |
| `zap` | app container, app group `group.com.sdimambro.unraid-drive`, preferences |

**After every upgrade** the cask quits the app (swapping the bundle under a running extension would leave the Finder location in an error state): open Unraid Drive again, it checks the gateway and rebuilds its Finder locations by itself.

## Homebrew build or App Store build?

They are the same app, from the same source. The Mac App Store build is installed by Apple (owned by `root`); the Homebrew/DMG build is Developer ID signed and notarized. Profiles and credentials sync through iCloud in both (the Homebrew build also reads and writes the readable `servers.json` in iCloud Drive). Keep only one copy in `/Applications` (see [Troubleshooting](Troubleshooting#it-seems-there-is-already-an-app-at-applications)).

## Recent versions

- **1.5.9 (build 55):** on the Mac, Settings › Help and what's new opens the walkthrough again.
- **1.5.9 (build 54):** a native Mac app — Finder-style sidebar, Settings in its own window, a cleaner menu bar panel with the activity in its own window; the health dot opens a full Status page.
- **1.5.8 (build 53):** Settings laid out like the system Settings: topics and pages on iPhone, two columns on iPad, Vision Pro and the Mac; explanations behind an (i).
- **1.5.7 (build 52):** System information shows the memory really in use (total minus available, as on the Unraid dashboard); the server dashboard's CPU, memory and used-space labels are translated.
- **1.5.6 (build 51):** security release — the configuration synced through iCloud is encrypted (password in iCloud Keychain), credentials kept in the Keychain on each device, stronger Apple TV pairing.
- **1.5.5 (build 50):** Files and the Finder no longer look for a trash in Unraid Drive locations; the DMG is signed by Apple's Developer ID G2 authority.
- **1.5.4 (build 49):** two columns on iPad, Vision Pro and the open iPhone Duo; the half-open iPhone Duo works like a small laptop. On the Mac nothing changes in the layout.
- **1.5.3 (build 48):** API key, Cloudflare service token and Unraid login live in the profile and sync with iCloud, so a new or reinstalled device is ready at once.
- **1.5.2 (build 47):** urgent fix for the Files location on iPhone and iPad.

Full history: [CHANGELOG](https://github.com/sidimam/unraid-drive/blob/main/changelog.md). Third-party software: libmpv and FFmpeg (LGPL) through MPVKit, for the built-in player.
