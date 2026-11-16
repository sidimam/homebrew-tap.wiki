# Maintainer notes

How the three packages are kept in sync with the releases of their projects. Commits are authored with the maintainer's GitHub noreply address; the tap's working clone is separate from the one Homebrew uses (`$(brew --repository sidimam/tap)`).

## Casks (`amule-remote`, `unraid-drive`)

At every release of the app:

1. Publish the GitHub release `v<marketing>-build<build>` with the Developer ID signed, notarized and stapled DMG attached under the fixed asset name the cask expects:

   | Cask | Repository | Asset |
   |---|---|---|
   | `amule-remote` | [sidimam/AmuleRemote](https://github.com/sidimam/AmuleRemote/releases) | `aMuleRemote-macOS.dmg` |
   | `unraid-drive` | [sidimam/unraid-drive](https://github.com/sidimam/unraid-drive/releases) | `Unraid-Drive-macOS.dmg` (plus the versioned `Unraid-Drive-<version>-<build>.dmg`) |

2. Compute the checksum of the exact file that was uploaded: `shasum -a 256 <asset>.dmg`.
3. In `Casks/<token>.rb` set `version "<marketing>,<build>"` and the new `sha256`. The URL is built from `version.csv.first` and `version.csv.second`.
4. Test **before** pushing, from the local tap Homebrew uses:

   ```bash
   cp Casks/<token>.rb "$(brew --repository sidimam/tap)/Casks/"
   brew style sidimam/tap
   brew fetch --cask --force sidimam/tap/<token>     # downloads and verifies the checksum
   brew livecheck --cask sidimam/tap/<token>
   ```

   On a Mac that has the Mac App Store copy of the app installed, do not `brew upgrade` to test: it would replace the App Store install.

5. Add the entry at the top of `changelog.md` (today's section) in the same commit, then commit and push. Users get the new version with `brew update && brew upgrade --cask <token>`.
6. Keep the last three GitHub releases (plus milestone releases): a user with an older tap still finds the DMG it points to. Delete older ones together with their tags.

Conventions: `depends_on macos: :sonoma` for both; `depends_on arch: :arm64` only for `amule-remote` (Unraid Drive is universal); `unraid-drive` has `uninstall quit:` so the File Provider extension is not running while the bundle is replaced; `zap trash` lists the preferences, the containers and the app group of the Developer ID build.

## Formula (`unraid-gateway`)

At every release of the gateway:

1. Tag `vX.Y.Z` in [sidimam/unraid-gateway](https://github.com/sidimam/unraid-gateway) and push the tag (the container image is built from the same tag).
2. Checksum of the source tarball:

   ```bash
   curl -sL https://github.com/sidimam/unraid-gateway/archive/refs/tags/vX.Y.Z.tar.gz | shasum -a 256
   ```

3. In `Formula/unraid-gateway.rb` update `url` and `sha256`, and **remove `revision`** (it restarts from 0 with a new version). Bump `revision` instead when only the formula changes (as for 0.18.0 revision 1, the service launcher).
4. Test from the local tap:

   ```bash
   cp Formula/unraid-gateway.rb "$(brew --repository sidimam/tap)/Formula/"
   brew style sidimam/tap/unraid-gateway
   brew audit --formula sidimam/tap/unraid-gateway
   brew install --build-from-source sidimam/tap/unraid-gateway && brew test unraid-gateway
   ```

5. Add the entry at the top of `changelog.md` (today's section) in the same commit, then commit and push.

Every commit to the tap adds its line to `changelog.md`; wiki changes go on the [Changelog](Changelog) page.

How the service is put together: `brew services` runs `bin/unraid-gateway-service`, a small launcher written by the formula that loads `etc/unraid-gateway/env` (if present, `KEY=value` lines) and then `exec`s the gateway. The service block sets `DATA_ROOT`, `DEVICES_FILE`, `INDEX_DB`, `WEBUI_API_KEY_FILE` (under `var/unraid-gateway`), `LISTEN_ADDR` and `USER_AUTH`; the env file wins over them. `UNRAID_URL` has no default on purpose: the gateway refuses to start without it.

## Moving to the official repositories

When a project reaches Homebrew's notability thresholds (for casks at least 30 forks, 30 watchers or 75 stars; 90/90/225 for a self-submission), the same file can be submitted as a pull request to `Homebrew/homebrew-cask` or `Homebrew/homebrew-core`, and the package can then be removed from this tap.
