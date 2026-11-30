# Troubleshooting

## All packages

### `brew search` shows `sidimam/tap/<name>`, not just `<name>`

That is how Homebrew displays packages that live in a third-party tap. Install, info and upgrade all accept the short name once the tap is added (`brew tap sidimam/tap`). Only packages accepted into the official `homebrew/cask` and `homebrew/core` repositories appear without the prefix, and that requires the project to meet Homebrew's notability thresholds.

### Checksum mismatch during install

Each cask pins the SHA-256 of the DMG attached to the release, the formula the SHA-256 of the source tarball. A mismatch means the download was corrupted or you have an old copy of the tap: run `brew update` and try again. If it persists, open an issue in the project's repository.

### Download fails with HTTP 404

The tap on your Mac is older than the releases on GitHub (old releases are pruned: the last three are kept). `brew update` fetches the current casks.

### Download fails with HTTP 5xx or times out

GitHub's release downloads are temporarily unavailable (it happens): wait a few minutes and run the same command again. Behind a corporate VPN or proxy that rewrites DNS for `github.com`, try from another network.

### `brew audit` / `brew style` fail with an OpenSSL certificate error

That is a local problem of Homebrew's bundled Ruby (missing CA certificates on the machine), not of the packages. Installing and upgrading work normally.

## Mac apps (`amule-remote`, `unraid-drive`)

### "It seems there is already an App at '/Applications/…'"

You already have the app from the DMG or from the Mac App Store. Either keep that copy and skip Homebrew, or remove it first and install again, or install the Homebrew copy elsewhere with `--appdir=~/Applications`. The Mac App Store copy belongs to `root`: remove it from the Finder or Launchpad (or with `sudo rm -rf "/Applications/<App>.app"`), not with a plain `rm`.

### Is the app really signed and notarized?

Yes, and you can check it yourself:

```bash
codesign -dv --verbose=2 "/Applications/aMule Remote.app" 2>&1 | grep -E "Authority|TeamIdentifier"
spctl -a -vv "/Applications/Unraid Drive.app"
```

Expected: `Authority=Developer ID Application: SIMONE DI MAMBRO (X5SR67A8AL)` and `source=Notarized Developer ID`. From Unraid Drive 1.5.5 (and the next aMule Remote release) the certificate is issued by *Developer ID Certification Authority (G2)*: `codesign -dvv` prints the same names, the G2 shows in the intermediate certificate (`OU=G2`). The apps open without Gatekeeper warnings and without Keychain password prompts.

### aMule Remote does not connect to my server

Not a Homebrew issue: see the project's [Server setup](https://github.com/sidimam/AmuleRemote/wiki/Server-setup) and [FAQ](https://github.com/sidimam/AmuleRemote/wiki/FAQ) (External Connections enabled on `amuled`, EC port 4712 reachable, password set).

### Unraid Drive: no shares in the Finder sidebar

- The extension must be enabled once: **System Settings › General › Login Items & Extensions › File Providers → Unraid Drive**.
- After `brew upgrade` the cask quits the app on purpose: open Unraid Drive again and it rebuilds its Finder locations.
- Running a second copy (for example from the mounted DMG) next to the installed one shows a Finder error for that copy: the system always uses the extension of the installed app.
- Everything else (gateway unreachable, Cloudflare Access, API key) is covered by the app's [Troubleshooting](https://github.com/sidimam/unraid-drive/wiki/Troubleshooting).

## Gateway (`unraid-gateway`)

### The service starts and stops at once

Read the log: `tail -n 20 "$(brew --prefix)/var/log/unraid-gateway.log"`. `UNRAID_URL is required` means the environment file is missing: write `UNRAID_URL=http://<unraid-ip>` in `$(brew --prefix)/etc/unraid-gateway/env` and run `brew services restart unraid-gateway`. Before 0.18.0 revision 1 the service ignored that file: `brew upgrade unraid-gateway` fixes it.

### Port 8484 is already in use

Another gateway (or another program) listens there. Put `LISTEN_ADDR=:8485` (or any free port) in the environment file and restart the service.

### Devices, the remembered web UI key or the index disappear after a restart

The state folder is not writable or not the one you expect. With the service it is `$(brew --prefix)/var/unraid-gateway/config`; if you run `unraid-gateway` by hand, set `DEVICES_FILE`, `INDEX_DB` and `WEBUI_API_KEY_FILE` to a writable folder (otherwise the defaults point to `/config`, the container's volume).

### The shares are empty or missing

`DATA_ROOT` must contain one folder (or symlink) per share, and the user running the service must be able to read the mounted volumes. Check with `ls "$(brew --prefix)/var/unraid-gateway/data"`.
