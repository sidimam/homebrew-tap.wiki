# aMule Remote (cask `amule-remote`)

[aMule Remote](https://github.com/sidimam/AmuleRemote) is a native app that remotely controls an **aMule (`amuled`)** server over the EC (External Connections) protocol: transfers, search, servers and Kad, statistics. The same app runs on Mac, iPhone, iPad, Apple Vision Pro, Apple TV and Apple Watch; this cask installs the Mac version. Project wiki: [AmuleRemote/wiki](https://github.com/sidimam/AmuleRemote/wiki) · [Privacy policy](https://sidimam.github.io/AmuleRemote/).

## Install

```bash
brew install --cask sidimam/tap/amule-remote
```

`aMule Remote.app` lands in `/Applications`. Update with `brew upgrade --cask amule-remote`.

## Requirements

- Apple Silicon Mac (the cask declares `depends_on arch: :arm64`)
- macOS 14 Sonoma or later
- an `amuled` with External Connections enabled and its EC port (4712 by default) reachable from the Mac: see [Server setup](https://github.com/sidimam/AmuleRemote/wiki/Server-setup)

## What the cask contains

| Field | Value |
|---|---|
| Token | `amule-remote` |
| Current version | `1.5.8,39` (1.5.8, build 39) |
| Download | `https://github.com/sidimam/AmuleRemote/releases/download/v<marketing>-build<build>/aMuleRemote-macOS.dmg` |
| Checksum | SHA-256 of the DMG, verified by Homebrew before installing |
| Livecheck | latest GitHub release tag (`vX.Y-buildN`) |
| `zap` | `~/Library/Preferences/com.sdimambro.amule-remote.plist`, saved window state |

## Homebrew build or App Store build?

They are the same app. The Homebrew/DMG build is signed with Developer ID (bundle `com.sdimambro.amule-remote`); the Mac App Store build is distributed by Apple and keeps its own settings. Since 1.5.1 the server profiles, password included, sync through iCloud, so switching between the two needs no new setup once iCloud sync is on. Keep only one copy in `/Applications` (see [Troubleshooting](Troubleshooting#it-seems-there-is-already-an-app-at-applications)).

## Recent versions

- **1.5.8 (build 39):** same look as aMule's web interface: coloured sidebar, category tabs with file counts, status pills, category menu in the rows of Transfers and Search. A deleted server profile no longer comes back at the next launch. (1.5.6 and 1.5.7 were iPhone, iPad and Vision Pro only.)
- **1.5.5 (build 33):** the download category is chosen from the file type in search (Movies, Music, Books, Comics, Software), and you can still pick another one.
- **1.5.4 (build 32):** covers, ratings and *already downloaded* in search results when the optional amule-info service runs next to aMule; new *Rating* sort (Mac: table column). Without the service nothing changes.
- **1.5.3 (build 31):** security update: server passwords only in the Keychain (iCloud Keychain when sync is on), profiles and settings synced as one AES-GCM encrypted file in the app's iCloud folder, an *Unencrypted connection* warning when the server is reachable from the Internet. iCloud Keychain must be on to sync; update every device.
- **1.5.2 (build 29):** explanations and warnings behind an (i) button, iOS 27-style walkthrough icons, texts that say where the server password really lives (the profile, synced through iCloud); the DMG is signed with the new Developer ID certificate from Apple's G2 authority.
- **1.5.1 (build 27):** much lower CPU use when the app sits idle; the server password lives in the profile and syncs through iCloud with it.
- **1.5 (build 26):** hinge-aware layouts for the iPhone Duo and two columns on iPad, server lists (server.met sources and custom URLs), Continuity across devices, iCloud backup of the settings.

Full history: [CHANGELOG](https://github.com/sidimam/AmuleRemote/blob/main/changelog.md).
