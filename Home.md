# sidimam/homebrew-tap

This Homebrew tap distributes the Mac builds of Simone Di Mambro's apps outside the Mac App Store, plus the server side of Unraid Drive. Every cask installs the very same **Developer ID signed and notarized** DMG that is attached to the GitHub release of its project; the formula builds the gateway from its tagged source. Nothing is rebuilt or re-signed here.

## What the tap contains

| Package | Type | Version | What it is | Page |
|---|---|---|---|---|
| `amule-remote` | cask | 1.5.3 (build 31) | Native remote control for an aMule (`amuled`) server over the EC protocol | [aMule Remote](aMule-Remote) |
| `unraid-drive` | cask | 1.5.5 (build 50) | Your Unraid shares in the Finder sidebar (File Provider) with a menu bar panel | [Unraid Drive](Unraid-Drive) |
| `unraid-gateway` | formula | 0.18.2 | The server side of Unraid Drive: authenticated file API and Unraid API proxy, as a background service | [unraid-gateway](unraid-gateway) |

Versions as of 11 November 2026; the live values are always in [`Casks/`](https://github.com/sidimam/homebrew-tap/tree/main/Casks) and [`Formula/`](https://github.com/sidimam/homebrew-tap/tree/main/Formula).

## Install

Install with the full name and Homebrew adds the tap by itself:

```bash
brew install --cask sidimam/tap/amule-remote
brew install --cask sidimam/tap/unraid-drive
brew install sidimam/tap/unraid-gateway
```

Or add the tap once and use the short names:

```bash
brew tap sidimam/tap
brew install --cask amule-remote unraid-drive
brew install unraid-gateway
```

## Update and remove

```bash
brew update
brew upgrade --cask amule-remote unraid-drive
brew upgrade unraid-gateway
```

```bash
brew uninstall --cask amule-remote            # add --zap to remove its settings too
brew uninstall --cask unraid-drive            # add --zap to remove its settings and app group too
brew services stop unraid-gateway && brew uninstall unraid-gateway
brew untap sidimam/tap                        # only after removing everything above
```

## Requirements at a glance

| Package | macOS | Mac |
|---|---|---|
| `amule-remote` | 14 Sonoma or later | Apple Silicon only |
| `unraid-drive` | 14 Sonoma or later | Apple Silicon or Intel |
| `unraid-gateway` | any macOS or Linux supported by Homebrew | builds with Go (installed automatically as a build dependency) |

## Versions and tags

The casks use the version scheme `<marketing>,<build>` (for example `1.5.4,49`) and download from the release tagged `v<marketing>-build<build>`. `brew livecheck` follows the latest GitHub release of each project. The formula follows the gateway's tags (`v0.18.0`).

## Pages

- **[aMule Remote](aMule-Remote)**, **[Unraid Drive](Unraid-Drive)**, **[unraid-gateway](unraid-gateway)**: what each package installs, requirements, first steps
- **[Troubleshooting](Troubleshooting)**: install and upgrade problems, signature checks, the gateway service
- **[Maintainer notes](Maintainer-notes)**: how each package is updated at every release

## Projects

| Project | Repository | Wiki | App Store |
|---|---|---|---|
| aMule Remote | [sidimam/AmuleRemote](https://github.com/sidimam/AmuleRemote) | [wiki](https://github.com/sidimam/AmuleRemote/wiki) | [aMule Remote](https://apps.apple.com/app/amule-remote/id6800020841) |
| Unraid Drive | [sidimam/unraid-drive](https://github.com/sidimam/unraid-drive) | [wiki](https://github.com/sidimam/unraid-drive/wiki) | [Unraid Drive](https://apps.apple.com/app/id6809862123) |
| unraid-gateway | [sidimam/unraid-gateway](https://github.com/sidimam/unraid-gateway) | [wiki](https://github.com/sidimam/unraid-gateway/wiki) | — (Docker container on Unraid, or this formula) |
