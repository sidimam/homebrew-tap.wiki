# Changelog

Changes to the tap and to this wiki, newest first. The full list of tap commits (one line per cask or formula bump, with its hash) is in [`changelog.md`](https://github.com/sidimam/homebrew-tap/blob/main/changelog.md) in the repository; what changed inside each app is in its own changelog, linked from the package pages.

## 2026-12-22
- **aMule Remote 1.5.8 (build 39)**: same look as aMule's web interface (coloured sidebar, category tabs, status pills, category menu in the rows); a deleted server profile no longer comes back. DMG signed with the Developer ID G2 certificate and notarized.
- **Unraid Drive 1.5.9 (build 55)**: Mac fix — Settings › Help and what's new opens the walkthrough again.
- **Unraid Drive 1.5.9 (build 54)**: a native Mac app (Finder-style sidebar, Settings window, cleaner menu bar panel) and a full Status page behind the health dot.

## 2026-12-19
- **Unraid Drive 1.5.8 (build 53)**: Settings laid out like the system Settings (topics on iPhone, two columns on iPad, Vision Pro and Mac).

## 2026-12-08
- **Unraid Drive 1.5.7 (build 52)**: memory in use matches Unraid's dashboard; dashboard labels translated.

## 2026-12-18
- **aMule Remote 1.5.5 (build 33)**: downloads from search go into the aMule category that matches the file type (Movies, Music, Books, Comics, Software), still editable. DMG signed with the Developer ID G2 certificate and notarized.
- **aMule Remote 1.5.4 (build 32)**: covers, ratings and *already downloaded* in search, from the optional amule-info service; new Rating sort. DMG signed with the Developer ID G2 certificate and notarized.

## 2026-12-07
- **unraid-gateway 0.18.5**: memory in use matches Unraid's dashboard.
- **unraid-gateway 0.18.4**: security summary for dashboards (`GET /api/sicurezza/riepilogo`, `POSTURE_TOKEN`).

## 2026-12-06
- **unraid-gateway 0.18.3**: security level in Settings, strict Content-Security-Policy.
- **Unraid Drive 1.5.6 (build 51)**: security release (encrypted iCloud configuration, credentials in the Keychain, stronger Apple TV pairing); DMG signed by Developer ID G2.
- **aMule Remote 1.5.3 (build 31)**: security update (passwords only in the Keychain, encrypted iCloud configuration, unencrypted connection warning). DMG signed with the Developer ID G2 certificate and notarized.
- **unraid-gateway 0.18.2**: security maintenance (Go 1.27, `x/crypto` v0.60.0). Formula and [unraid-gateway](unraid-gateway) page updated.

## 2026-11-30
- **aMule Remote 1.5.2 (build 29)**: explanations behind an (i) button, iOS 27-style walkthrough icons, up-to-date wording about the password; DMG signed with the Developer ID G2 certificate. Cask stanzas reordered for the current `brew style` rules.
- **Unraid Drive 1.5.5 (build 50)**: no trash lookups in Files and the Finder; DMG signed by the Developer ID G2 authority. Cask stanzas reordered and description shortened for the current `brew style` rules.

## 2026-11-16
- New **Changelog** page (this one), linked from the sidebar. The repository's history file is now `changelog.md`, and every commit adds its entry there.
- Changelog links on the package pages point to `changelog.md`.

## 2026-11-12
- **unraid-gateway 0.18.1**: index subtree queries and journal pruning. Formula and [unraid-gateway](unraid-gateway) page updated.

## 2026-11-11
- **Wiki created**: [Home](Home) with the table of the three packages, one page per package ([aMule Remote](aMule-Remote), [Unraid Drive](Unraid-Drive), [unraid-gateway](unraid-gateway)), [Troubleshooting](Troubleshooting) and [Maintainer notes](Maintainer-notes). The repository README became an index that points here.
- **unraid-gateway 0.18.0 revision 1**: `brew services` now runs `bin/unraid-gateway-service`, which loads `etc/unraid-gateway/env`. Before this fix the env file was never read, so the service exited at once ("UNRAID_URL is required"). State moved under `var/unraid-gateway/config`.

## 2026-11-09
- **Unraid Drive 1.5.4 (build 49)**: two columns on iPad, Vision Pro and the open iPhone Duo.

## 2026-11-02
- **aMule Remote 1.5.1 (build 27)**: lower idle CPU; the password is stored in the server profile.

## Earlier
- **Unraid Drive**: 1.5.3 (48) on 1 Nov 2026, 1.5.2 (47) on 25 Oct, 1.5.1 (46) on 22 Oct, 1.5 (45) on 21 Oct, then the 1.4 and 1.3 series back to the first cask, 1.0 (17), on 9 Sep 2026.
- **unraid-gateway**: 0.18.0 on 22 Oct 2026, back to the first formula, 0.4.0, on 9 Sep 2026.
- **aMule Remote**: 1.5 (26) on 21 Oct 2026, the 1.4 series in September, back to the first cask, 1.2 (17), on 8 Sep 2026.
