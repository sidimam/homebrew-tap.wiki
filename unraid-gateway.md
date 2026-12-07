# unraid-gateway (formula `unraid-gateway`)

[unraid-gateway](https://github.com/sidimam/unraid-gateway) is the server side of [Unraid Drive](Unraid-Drive): a single authenticated port that serves your shares to the Files app and the Finder, and proxies the Unraid API (dashboard, notifications, API keys). It validates every request against your Unraid server's API keys and users, so nobody gets more than their Unraid permissions.

**On Unraid itself, install the Docker container instead** (Community Applications, or the template in the repository). This formula builds the same Go binary for a Mac or Linux box that has the shares mounted, for example a Mac mini next to the NAS. Full documentation: [gateway wiki](https://github.com/sidimam/unraid-gateway/wiki).

## Install

```bash
brew install sidimam/tap/unraid-gateway
```

Homebrew downloads the tagged source (`v0.18.5`), builds it with Go (installed automatically as a build dependency) and installs two commands:

| Command | What it does |
|---|---|
| `unraid-gateway` | the gateway itself; configured only through environment variables |
| `unraid-gateway-service` | what `brew services` runs: loads `$(brew --prefix)/etc/unraid-gateway/env`, then starts `unraid-gateway` |

## Configure

1. **Shares:** the gateway serves the folders under `DATA_ROOT`, one sub-folder per share. With the service the default is `$(brew --prefix)/var/unraid-gateway/data`; link your mounted shares there:

   ```bash
   mkdir -p "$(brew --prefix)/var/unraid-gateway/data"
   ln -s /Volumes/documents "$(brew --prefix)/var/unraid-gateway/data/documents"   # one link per share
   ```

2. **Unraid server (required):** write the LAN URL of the Unraid WebGUI in the service's environment file. Without it the gateway stops at start-up with `UNRAID_URL is required`.

   ```bash
   echo 'UNRAID_URL=http://192.168.1.10' >> "$(brew --prefix)/etc/unraid-gateway/env"
   ```

3. **Anything else** goes in the same file, one `KEY=value` per line; it is read at every (re)start of the service and wins over the service defaults. The most useful ones:

| Variable | Service default | Meaning |
|---|---|---|
| `UNRAID_URL` | — (**required**) | LAN URL of the Unraid WebGUI |
| `DATA_ROOT` | `var/unraid-gateway/data` | folder whose sub-folders are the shares |
| `LISTEN_ADDR` | `:8484` | bind address and port |
| `USER_AUTH` | `off` | `off`: API key only; `optional`/`required`: clients may/must add an Unraid user and password and get that user's share permissions (needs `UNRAID_SMB_ADDR`, the Unraid SMB endpoint, by default the host of `UNRAID_URL` on port 445) |
| `DEVICES_FILE` | `var/unraid-gateway/config/devices.json` | device registry; notification settings, syncs and metrics are kept in the same folder |
| `INDEX_DB` | `var/unraid-gateway/config/index.db` | item index (stable ids, change journal) used by the Files/Finder extensions |
| `WEBUI_API_KEY_FILE` | `var/unraid-gateway/config/webui.key` | API key remembered by the web UI |
| `TLS_CERT` / `TLS_KEY` | — | serve HTTPS directly instead of behind a proxy |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `SMTP_HOST`, `SMTP_*` | — | notification channels (also configurable from the web UI) |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |

The complete list is in the [gateway README](https://github.com/sidimam/unraid-gateway#configuration). `var` and `etc` are under `$(brew --prefix)` (`/opt/homebrew` on Apple Silicon, `/usr/local` on Intel).

## Run

```bash
brew services start unraid-gateway      # start now and at login
brew services restart unraid-gateway    # after editing the env file
brew services stop unraid-gateway
```

- Web UI: <http://localhost:8484/> (sign in with an Unraid API key)
- Health check: `curl http://localhost:8484/healthz` → `{"status":"ok",…}`
- Log: `$(brew --prefix)/var/log/unraid-gateway.log`

To run it in the foreground instead, set the variables yourself, for example `UNRAID_URL=http://192.168.1.10 DATA_ROOT=~/shares unraid-gateway`.

Then publish the port the way the [gateway wiki](https://github.com/sidimam/unraid-gateway/wiki) describes (Cloudflare Tunnel and Access, or an alternative) and add the profile in the Unraid Drive app.

## What the formula contains

| Field | Value |
|---|---|
| Name | `unraid-gateway` |
| Current version | `0.18.5` |
| Source | `https://github.com/sidimam/unraid-gateway/archive/refs/tags/v<version>.tar.gz` |
| `head` | `brew install --HEAD sidimam/tap/unraid-gateway` builds the `main` branch |
| License | MIT |
| Test | `brew test unraid-gateway` starts the binary on a free port and checks `/healthz` |

## Recent versions

- **0.18.5:** memory in use in Health matches Unraid's dashboard (total − available, not counting the file cache).
- **0.18.4:** numbers-only security summary for dashboards (`GET /api/sicurezza/riepilogo`, opened by `POSTURE_TOKEN`).
- **0.18.3:** security level in Settings (a 0–100 score from the real state of the gateway, with what to fix) and a strict Content-Security-Policy.
- **0.18.2:** security maintenance — built with Go 1.27, `golang.org/x/crypto` v0.60.0; the Docker image moves to Alpine 3.24 and is published only after a Trivy scan.
- **0.18.1:** the item index no longer makes requests wait seconds behind its background scan (subtree lookups by path range instead of a full-table `LIKE`), directory moves with accented names keep the ids, the change journal is trimmed every hour.
- **0.18.0:** notification channels configurable from the web UI (`notify.json`), *Send a test* in the Notifications card.
- **0.17.0:** Health tab with charts of load and traffic, user device pop-ups.
- **0.16.0:** `/fs/hash` quick content fingerprint, used by the apps to resolve sync conflicts.

Full history: [Changelog](https://github.com/sidimam/unraid-gateway/wiki/Changelog).
