# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Self-hosted homelab infrastructure for an MSI Cubi N ADL S-226BEU mini PC (Intel N200). Single `docker-compose.yml` manages all services; everything is driven by a single `.env` file.

## Common commands

All operations use `just` (task runner). Run from repo root:

```bash
just init-env      # Copy env.production.example → .env (first-time setup)
just up            # Start core stack
just stop          # Stop all containers
just update        # Pull latest images and restart
just ps            # Container status
just logs          # Follow all logs
just backup        # Run restic backup manually
just snapshots     # List restic snapshots (optionally: config | immich | data)
just check         # Run healthcheck-smoke.sh
just sync-config   # Copy configs from repo to runtime locations and restart affected containers
```

Direct docker compose (when not using just):
```bash
docker compose up -d
```

Scripts are in `scripts/` — run directly as `sudo bash scripts/install-host.sh`, etc.

## Architecture

### Single-file stack

`docker-compose.yml` defines all 29 services. Two networks:
- `proxy` — services exposed via Traefik (have `traefik.*` labels)
- `internal` — databases, caches and the MQTT broker (never touch Traefik)

No optional profiles — all services run as part of the core stack.

### Networking model

All services resolve via DNS names (`*.michalklos.com`), never by IP. Traefik handles TLS termination and routing on ports 80/443 with Let's Encrypt DNS-01 certs via Cloudflare. Local DNS is provided by AdGuard Home running as a Docker container — config at `config/adguardhome/AdGuardHome.yaml`. Router DHCP hands out `192.168.10.10` as primary DNS and `1.1.1.1` as fallback.

AdGuard Home provides:
- DNS rewrite: `*.michalklos.com` → `192.168.10.10`
- Ad/tracker blocking via AdGuard DNS filter, HaGeZi Pro, and the MajkiIT / Polish Pi-hole lists
- Malware/phishing blocking via HaGeZi Threat Intelligence Feeds, HaGeZi Badware Hoster, and CERT Polska
- LG TV lockdown: two local lists in `config/adguardhome/userfilters/`, every rule scoped to the TV with `$client='192.168.10.12'`. `lg-tv-always.txt` (telemetry, ACR, ThinQ, network scanning) stays enabled; `lg-tv-lockdown.txt` (firmware, app downloads, store) is unticked in the web UI for an update and ticked again afterwards. `pl.nextlgsdp.com` must never be blocked: the TV sets its clock from it and apps fail without it. `config-sync` copies these files to `${APPDATA_ROOT}/adguardhome/work/data/userfilters/`, which AdGuard reads as `/opt/adguardhome/work/data/userfilters/`
- Upstreams: Cloudflare `1.1.1.1`/`1.0.0.1` queried in `parallel` mode, with Quad9 as `fallback_dns`

Note that AdGuard rewrites `AdGuardHome.yaml` itself whenever settings change in its web UI, so the runtime file can drift ahead of the repo copy. Diff before running `sync-config`, or UI changes are lost.

Remote access is Tailscale only (mesh VPN, no port forwarding).

Home Assistant, Tailscale and the Matter server use host networking. qBittorrent has no network of its own — it runs inside Gluetun's namespace (`network_mode: service:gluetun`), so its traffic leaves through the NordVPN WireGuard tunnel and its Traefik labels live on the `gluetun` service. Every other service uses the bridge networks above.

### Zigbee, Thread and Matter

An SMLIGHT SLZB-MR5U on the LAN (Ethernet) carries both radios; nothing is passed through over USB.
- **Zigbee:** Zigbee2MQTT reaches the coordinator at `ZIGBEE_ADAPTER_URL` (`tcp://<slzb-ip>:6638`, ember adapter) and publishes to Mosquitto. Mosquitto is on `internal` and published on `127.0.0.1:1883` only, which is how host-networked Home Assistant reaches it. Its password file is generated from `MQTT_USERNAME`/`MQTT_PASSWORD` on every container start; `config/mosquitto/mosquitto.conf` is mounted read-only straight from the repo
- **Zigbee2MQTT config:** `config/zigbee2mqtt/configuration.yaml` is a seed that `prepare-folders.sh` copies once. Zigbee2MQTT then owns the runtime file and writes the network key into it, so it is deliberately left out of `config-sync.sh`: a pull would commit the key. Adapter address and MQTT credentials come from `ZIGBEE2MQTT_CONFIG_*` env vars instead
- **Thread:** the OpenThread border router runs on the SLZB itself (mode "Thread + OTBR running on device", REST API on `:8080`); there is no OTBR container. It advertises the route to the Thread mesh by IPv6 router advertisement, so the host must accept RAs on `HOST_LAN_INTERFACE` and keep IPv6 forwarding off. `just verify` warns when the route is missing
- **Matter:** `matter-server` (matter.js) listens on `127.0.0.1:5580` only. `scripts/setup-matter-host.sh` (run by `install-host.sh`) opens UFW to `fd00::/8` and `fe80::/10` on the LAN interface, raises the UDP conntrack timeout to 3600 s for sleepy devices, and allows unprivileged ping

### Home Assistant YAML

`configuration.yaml` is the only HA file the repo owns outright. `automations.yaml`, `scenes.yaml` and `scripts.yaml` are pull-only in `config-sync.sh` because the HA UI rewrites them, so repo-owned automations and scenes go into `config/homeassistant/packages/*.yaml` instead, loaded by `homeassistant: packages: !include_dir_named packages`. Those files push like any other config; the tradeoff is that they are not editable from the UI.

- `packages/salon.yaml` — the living-room TRVZB regulates on the ALPSTUGA room sensor (`external` mode, fed by an automation), with a calibrated fallback to its own sensor when the room sensor is unavailable or frozen, push notifications, and the living-room scenes
- `packages/lights.yaml` — a daily random plan that lights the living-room wall light (75 %) and Gniazdko #1 one at a time between 17:00 and 22:00, retrying because the plug often drops off Thread
- `packages/updates.yaml` — a Sunday 10:00 push listing pending `update.*` entities; nothing installs automatically
- `packages/dashboard.yaml` — `sensor.dom_problemy` and `sensor.dom_aktualizacje`, the counts behind the dashboard's badges

The "Dom" dashboard is YAML-mode and repo-owned too: `config/homeassistant/dashboards/dom.yaml`, registered under `lovelace: dashboards:` in `configuration.yaml`, with its images in `config/homeassistant/www/dom/` (served as `/local/dom/`). `config-sync.sh` pushes both directories. The images themselves (the apartment plan drawings, `www/dom/*`) are gitignored because the repo is public; they are copied to the server's checkout with `scp`. It needs the Bubble Card and mini-graph-card HACS frontend cards; frontend resources stay in storage mode so HACS manages them.

`docs/HA.md` describes all of this in detail — devices, the fallback and its calibration data, known device issues, and how to query the recorder DB and matter-server from the dev machine. Read it before changing HA config, and update it in the same commit.

### Configuration

- `env.production.example` — production values for this specific hardware
- `.env` — actual secrets (gitignored, never committed)
- `config/traefik/traefik-users.example` — htpasswd-format credentials for Traefik dashboard

Key env variable groups:
- `HOST_*` — server identity and network (LAN IP: `192.168.10.10`)
- `*_ROOT` — filesystem mount points (`APPDATA_ROOT=/srv/homelab`, `MEDIA_ROOT=/mnt/media` on the 8 TB HDD, `IMMICH_LIBRARY_ROOT=/srv/data/immich/library` and `USER_DATA_ROOT=/mnt/data` on the SSD). FileBrowser mounts `MEDIA_ROOT` and `USER_DATA_ROOT` as `media/` and `data/`; the backup disk is deliberately not exposed
- `*_HOST` — service DNS names (`JELLYFIN_HOST=jellyfin.michalklos.com`, etc.)
- `RESTIC_*`, `BACKUP_MOUNT_POINT` — backup repository, password, retention and the capability-enabled `RESTIC_BIN`
- `MQTT_*`, `ZIGBEE_ADAPTER_URL` — broker credentials and the SLZB-MR5U's Zigbee radio (an IP, so Zigbee does not depend on AdGuard Home)
- `NORISH_*` — Norish's DB password (hex only, it is embedded in a `postgres://` URL), `MASTER_KEY` (encrypts stored secrets; never rotate it) and the Obscura CDP token shared by `norish` and `norish-obscura`. Norish's uploads and Postgres data are bind mounts under `${APPDATA_ROOT}/norish/`, so the `config` backup covers them
- `PUID`/`PGID` — UID/GID for linuxserver.io containers (default `1000`)
- `TZ=Europe/Warsaw`

### Hardware integration

`/dev/dri` is mounted into Jellyfin and Immich ML containers for Intel Quick Sync / VA-API hardware transcoding and OpenVINO inference.

### Backup

`scripts/backup.sh` backs up to `/mnt/backup-usb/restic`, a 2 TB ext4 USB disk. It runs as the login user, never root: `RESTIC_BIN` (`/usr/local/bin/restic-backup`) is a restic copy with `cap_dac_read_search`, installed by `sudo bash scripts/setup-backup.sh`. That script must be re-run after every restic upgrade. It also installs `config/cron/homelab-backup` to `/etc/cron.d/` (Sunday 03:00).

Each run writes three tagged snapshots:
- `config` — `APPDATA_ROOT`, the repo checkout including `.env`, and the compose-managed Docker volumes except `immich_pgdata` and `immich_model_cache`. The stack, except Tailscale, is stopped for this phase so SQLite databases and Norish's Postgres data directory are consistent; an `EXIT` trap restarts whatever was running
- `immich` — `/srv/data/immich`, which includes `db-dump/immich-postgres.sql` (`pg_dumpall`, taken before the stack stops)
- `data` — `USER_DATA_ROOT`

Retention is 8 weekly + 6 monthly, grouped by host and tag. A new compose named volume must be added to the `config` phase by hand. Restore steps are in `scripts/restore-notes.sh`.

## Key docs

- `docs/INSTALL.md` — full step-by-step deployment
- `docs/JELLYFIN-TV.md` — LG G4 playback settings and measured codec compatibility
- `docs/HA.md` — Home Assistant: integrations, devices, packages, known device issues, troubleshooting
- `docs/ARR.md` — arr stack: restoring it, indexers, HD+ quality profile and other settings that live only in the apps' databases

## Keeping docs in sync with the stack

Any architecture change must be reflected in the Markdown docs **in the same commit** — not left for later. This includes adding or removing a service, renaming a host, changing networks or ports, moving a config file, changing how remote access or DNS works, and adding or removing a `just` recipe.

Update whichever of these the change touches:
- `README.md` — the architecture diagram, the service tables (both the routed one and the no-web-UI one), the daily operations list, and the Stack summary
- `CLAUDE.md` — the service count, the networking model, the configuration section
- `docs/INSTALL.md` — setup steps and the `.env` variable table
- `docs/HA.md` — any change to a Home Assistant package, integration or automation-relevant device
- `docs/ARR.md` — any change to an indexer, the HD+ profile or an arr app connection

Verify against reality rather than trusting the existing text, which has drifted before:
```bash
docker compose ps --format "{{.Service}}\t{{.Status}}"   # what actually runs
grep -nE "^  [a-z0-9_-]+:" docker-compose.yml            # what is defined
grep -nE "_HOST=" env.production.example                 # hostnames
```
Docs describing services that do not exist are worse than no docs: this repo once documented Vaultwarden behind a Cloudflare Tunnel and an Uptime Kuma instance, neither of which was ever in `docker-compose.yml`.
