# Arr stack settings

How to recover Prowlarr, Sonarr, Radarr, Bazarr, Seerr, qBittorrent and
Recyclarr, and the settings to re-enter if a restore is not possible.
Values were read from the running apps on 2026-12-19. First-time setup steps are
in [`INSTALL.md`](INSTALL.md), section 14; this file lists what differs from the
defaults.

No passwords or API keys belong here: this repo is public.

## Where the settings live

| App | Stored in (under `/srv/homelab`) | In this repo |
|---|---|---|
| Prowlarr | `prowlarr/config/prowlarr.db` | No |
| Sonarr | `sonarr/config/sonarr.db` | No |
| Radarr | `radarr/config/radarr.db` | No |
| Bazarr | `bazarr/config/config/config.yaml`, `bazarr/config/db/bazarr.db` | No |
| Seerr | `seerr/config/settings.json`, `seerr/config/db/db.sqlite3` | No |
| qBittorrent | `qbittorrent/config/qBittorrent/qBittorrent.conf` | `config/qbittorrent/` |
| Recyclarr | `recyclarr/config/recyclarr.yml` | `config/recyclarr/` |

All of it is in the weekly restic `config` snapshot (Sunday 03:00), so changes
made since the last run are not covered. Run `just backup` after a big change.

Prowlarr, Sonarr, Radarr and Bazarr also write their own zip backups inside
their config folders. Prowlarr, Sonarr and Radarr can make and restore one from
System → Backup. The zips contain API keys and passwords: never commit them.

## Option 1: restore from backup

This brings back everything, including indexers, API keys, history and the
library. Example for Sonarr; the folder name is the same as the service name for
every app in the table above.

```bash
cd ~/homelab
just snapshots config                         # pick an ID, or use "latest"
just stop sonarr
sudo mv /srv/homelab/sonarr /srv/homelab/sonarr.old
set -a; source .env; set +a
sudo -E restic restore latest --tag config --target / --include /srv/homelab/sonarr
just up sonarr
```

Moving the old folder aside avoids mixing old and new database files. Delete
`sonarr.old` once the app works. For a full rebuild see
`bash scripts/restore-notes.sh`.

The restic password is in `.env`, and `.env` is inside the backup. Keep a copy of
the password somewhere else, such as a password manager, or the backup cannot be
opened after losing the server's disk.

## Option 2: set up by hand

Follow `INSTALL.md` section 14 for the order and connections, then apply the
settings below. New installs generate new API keys: update them in `.env`
(Recyclarr and Homepage read them from there) and in Prowlarr, Bazarr and Seerr.

### Prowlarr

Indexers, all at priority 25 with the "Standard" sync profile:

| Indexer | Used by | Notes |
|---|---|---|
| Knaben | Sonarr, Radarr | Meta-search across many trackers |
| The Pirate Bay | Sonarr, Radarr | API URL `apibay.org` |
| Nyaa.si | Sonarr, Radarr | Anime; "prefer magnet links" on |
| LimeTorrents | Sonarr | Does not sync to Radarr, most likely because its test search returns no movies |
| showRSS | Sonarr | New episodes only |
| YTS | Radarr | Movies only; API URL `movies-api.accel.li` |

- **Sync profile "Standard":** RSS, automatic and interactive search on; minimum
  seeders **1** (a single seeder with the whole show is fine).
- **Apps:** Sonarr `http://sonarr:8989` and Radarr `http://radarr:7878`, both
  Full Sync, Prowlarr server `http://prowlarr:9696`. Full Sync overwrites indexer
  changes made in Sonarr or Radarr, so edit indexers in Prowlarr.
- No FlareSolverr. 1337x, EZTV, Uindex, ExtraTorrent.st and kickasstorrents.to
  were blocked by Cloudflare without it.

### Sonarr and Radarr

| Setting | Sonarr | Radarr |
|---|---|---|
| Root folder | `/data/video/shows` | `/data/video/movies` |
| Download client | qBittorrent, `gluetun:8080`, no SSL | same |
| Category | `tv-sonarr` | `radarr` |
| Remove completed / failed | On / On | On / On |
| Redownload failed | On | On |
| Hardlinks instead of copy | On | On |
| Propers and repacks | Prefer and upgrade | Prefer and upgrade |
| Unmonitor deleted | **On** | **On** |
| Recycle bin | None | None |

"Unmonitor deleted" stops watched titles from being downloaded again after they
are deleted in Jellyfin.

Naming (renaming on):

- Episodes: `{Series Title} - S{season:00}E{episode:00} - {Episode Title}`
- Daily episodes: `{Series Title} - {Air-Date} - {Episode Title}`
- Series, season and specials folders: `{Series Title}`, `Season {season}`, `Specials`
- Movies and movie folders: `{Movie Title} ({Release Year})`

#### HD+ quality profile

HD+ is a custom profile and the default for Seerr requests. **Create it in both
apps before running Recyclarr**, which only adds scores to it. The other profiles
are unused or stock.

| Setting | Sonarr | Radarr |
|---|---|---|
| Qualities, lowest to highest | HDTV-1080p, WEB 1080p, Bluray-1080p, HDTV-2160p, WEB 2160p, Bluray-2160p | HDTV-1080p, WEB 1080p, Bluray-1080p, Remux-1080p, HDTV-2160p, WEB 2160p, Bluray-2160p, Remux-2160p |
| Upgrades allowed | Off | Off |
| Minimum custom format score | **-10000** | **0** |
| Language | n/a | Original |

- **Sonarr has no remuxes** because quality is compared before seeders: a 76 GB
  season remux with one seeder beat well-seeded packs and stalled for a month.
- **The minimum score differs on purpose.** At 0, a release with a negative total
  score is rejected; at -10000 it is only ranked lower. Sonarr accepts DTS as a
  last resort. In Radarr that would unblock very large DTS releases, and movies
  usually have alternatives.

### Recyclarr

Versioned in `config/recyclarr/recyclarr.yml`; runs daily at 04:00. It sets the
custom formats, their HD+ scores and the size limits, so changing those in the UI
does not last. It does not manage the HD+ settings in the table above.

The Sonarr Bluray-1080p minimum is overridden to 15 MB/min (guide: 50.4), which
otherwise rejects well-seeded x265 season packs. The reasons behind the audio and
Dolby Vision scores are in [`JELLYFIN-TV.md`](JELLYFIN-TV.md).

```bash
docker exec recyclarr recyclarr sync --preview   # show changes only
docker exec recyclarr recyclarr sync             # apply now
```

### qBittorrent

Versioned in `config/qbittorrent/qBittorrent.conf`.

- Complete: `/data/downloads/complete`; incomplete: `/data/downloads/incomplete`
- Network interface bound to `tun0`, so nothing leaves outside the VPN
- Stop seeding after 10 minutes, no ratio limit
- NordVPN has no port forwarding, so peers cannot connect in. Torrents with one
  or two seeders suffer most.

### Bazarr

- Sonarr at `sonarr:8989`, Radarr at `radarr:7878`
- Language profile `default`: English and Polish, no cutoff, no forced or hearing
  impaired. Default for both series and movies.
- Providers: napiprojekt, OpenSubtitles.com (needs an account), subdl,
  supersubtitles, tvsubtitles, wizdom, yifysubtitles
- Minimum score: 90 for series, 85 for movies
- Embedded subtitles count, except ASS, PGS and VobSub, which are ignored
- Upgrade subtitles: on, for 7 days. Sync and post-processing: off

### Seerr

- Jellyfin at `jellyfin:8096`; libraries `movies` and `shows` enabled
- Sonarr `sonarr:8989`: default server, profile HD+, root `/data/video/shows`,
  season folders on, scan on
- Radarr `radarr:7878`: default server, profile HD+, root `/data/video/movies`,
  minimum availability Released, scan on
- Partial series requests on; no notifications

## When a download is stuck

1. In qBittorrent, check **Availability**. Below 1.0, no connected peer has the
   missing pieces.
2. In Sonarr or Radarr: Activity → Queue → remove, tick remove from client, and
   choose **Blocklist Only**.
3. Open **Interactive Search**. The red icon explains each rejection, and a
   rejected release can still be grabbed by hand.

Releases are ranked by quality, then custom format score, and only later by
seeders. Nothing in Recyclarr can change that order.

## Keeping this file current

Update it when you change an indexer, the HD+ profile or an app connection.
