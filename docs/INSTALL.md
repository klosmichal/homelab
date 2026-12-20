# Installation guide

Complete from-scratch setup for the homelab stack on MSI Cubi N ADL S-226BEU (Intel N200, 16 GB RAM).

---

## 1. Install Ubuntu Server 24.04 LTS

1. Boot the installer, select **Ubuntu Server (minimized)**.
2. Enable OpenSSH during installation.
3. After first boot, update the system:
   ```bash
   sudo apt update && sudo apt full-upgrade -y && sudo reboot
   ```

---

## 2. Configure a static IP

Set a DHCP reservation in your router for the server's MAC address, targeting `192.168.10.10`.

---

## 3. Clone the repository

```bash
git clone https://github.com/klosmichal/homelab.git ~/homelab
cd ~/homelab
cp env.production.example .env
```

---

## 4. Set up Cloudflare

You need a domain on Cloudflare for HTTPS certificates (DNS-01 challenge).

### 4a. Point your domain to Cloudflare nameservers

In your domain registrar's control panel, replace the nameservers with the two Cloudflare assigns (shown in Cloudflare dashboard → your domain → DNS → Nameservers). Wait for propagation.

### 4b. Create a Cloudflare API token

Cloudflare dashboard → My Profile → API Tokens → **Create Token** → use the *Edit zone DNS* template, scope it to your domain. Copy the token — you only see it once.

### 4c. Get your NordVPN WireGuard private key (for the arr stack VPN)

1. Go to **my.nordaccount.com** → **Services** → **NordVPN** → scroll to **Access token** → **Generate new token** (choose "doesn't expire").
2. Run the following to extract the WireGuard private key:
   ```bash
   curl -s -u token:YOUR_ACCESS_TOKEN \
     https://api.nordvpn.com/v1/users/services/credentials | jq -r .nordlynx_private_key
   ```
   Copy the output — this is your `NORDVPN_PRIVATE_KEY`.

---

## 5. Edit `.env`

Open `~/homelab/.env` and fill in all values:

| Variable | Description |
|---|---|
| `CF_DNS_API_TOKEN` | Cloudflare API token from step 4b |
| `ACME_EMAIL` | Your email for Let's Encrypt notifications |
| `IMMICH_DB_PASSWORD` | Strong random password |
| `NORISH_DB_PASSWORD` | `openssl rand -hex 24` — hex only, it is embedded in a `postgres://` URL |
| `NORISH_MASTER_KEY` | `openssl rand -base64 32` — encrypts secrets Norish stores (AI keys, OAuth settings); changing it later makes them unreadable |
| `NORISH_OBSCURA_TOKEN` | `openssl rand -hex 32` — shared by `norish` and `norish-obscura` |
| `RESTIC_PASSWORD` | Strong random passphrase for backup encryption |
| `SAMBA_PASSWORD` | Samba share password |
| `TAILSCALE_AUTHKEY` | Optional — leave empty to authenticate manually |
| `NORDVPN_PRIVATE_KEY` | WireGuard private key from step 4c |
| `MQTT_PASSWORD` | Strong random password for the Mosquitto broker (`MQTT_USERNAME` defaults to `homelab`) |
| `ZIGBEE_ADAPTER_URL` | `tcp://<slzb-ip>:6638` — the SLZB-MR5U's Zigbee radio, filled in during step 14 |
| `HOST_LAN_INTERFACE` | LAN network interface, `enp3s0` on this host (`ip route show default`) |
| `USER_DATA_ROOT` | Personal files on the SSD, `/mnt/data` by default — shown in FileBrowser and backed up weekly |
| `RESTIC_BIN` | The capability-enabled restic copy from step 15, `/usr/local/bin/restic-backup` by default |

All `*_HOST` variables are pre-set to `*.michalklos.com`. Change the domain if differs.

---

## 6. Create the Traefik basic auth file

The Traefik dashboard is protected by HTTP basic auth. Generate a hashed password with `htpasswd`:

```bash
sudo apt install -y apache2-utils
htpasswd -nb admin YOUR_PASSWORD > ~/homelab/config/traefik/traefik-users
```

Or without `apache2-utils`:

```bash
docker run --rm httpd:2 htpasswd -nb admin YOUR_PASSWORD > ~/homelab/config/traefik/traefik-users
```

The compose file mounts `env/traefik-users` into the Traefik container.

---

## 7. Mount the disks

This host uses four storage areas:

| Mount | Device | Holds |
|---|---|---|
| `/` (NVMe SSD) | internal | OS, `${APPDATA_ROOT}` (`/srv/homelab`), and the Immich library (`${IMMICH_LIBRARY_ROOT}` = `/srv/data/immich/library`) |
| `/mnt/media` (8 TB USB HDD) | external | `${MEDIA_ROOT}` — Jellyfin library (`video/`) + qBittorrent/*arr downloads (`downloads/`) |
| `/mnt/data` (NVMe SSD) | internal | `${USER_DATA_ROOT}` — personal files, browsable in FileBrowser next to the media disk |
| `/mnt/backup-usb` (2 TB USB HDD, ext4) | external | restic backup repository |

Jellyfin's library and the download pipeline live together on `/mnt/media` so Radarr/Sonarr can **hardlink** imports (instant, no double disk usage). Immich stays on the SSD, kept separate via its own `IMMICH_LIBRARY_ROOT` variable so it isn't pulled onto the media HDD.

### 7a. Media disk (8 TB HDD → `/mnt/media`)

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL    # confirm the device (e.g. /dev/sda) and size

# Partition + format (DESTROYS the disk — verify the device first):
sudo parted /dev/sda mklabel gpt
sudo parted -a optimal /dev/sda mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L media -m 0 /dev/sda1     # -m 0: no reserved space on a media disk

sudo mkdir -p /mnt/media
sudo blkid /dev/sda1                        # copy the UUID

# add to /etc/fstab (use the UUID above):
echo 'UUID=YOUR-MEDIA-UUID /mnt/media ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

sudo mount -a
df -h /mnt/media                            # confirm mounted at full size
```

`nofail` lets the host boot if the disk is disconnected. Trade-off: if the disk is missing at boot, `/mnt/media` is an empty folder on the SSD and containers see an empty library — after any reboot, confirm `df -h /mnt/media` before trusting it.

### 7b. Backup disk (2 TB HDD → `/mnt/backup-usb`)

The Seagate Expansion disk ships as exFAT. Reformat it to ext4: exFAT has no journal, so a power cut during a backup can damage the restic repository.

```bash
lsblk -o NAME,SIZE,FSTYPE,TRAN,MODEL           # confirm the device (e.g. /dev/sdb) and size
ls -l /dev/disk/by-id | grep Seagate_Expansion  # and that it is the Seagate, not the media disk

# Partition + format (DESTROYS the disk — verify the device first):
sudo parted /dev/sdb mklabel gpt
sudo parted -a optimal /dev/sdb mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L backup -m 0 /dev/sdb1

sudo mkdir -p /mnt/backup-usb
sudo blkid /dev/sdb1                           # copy the UUID

# add to /etc/fstab (use the UUID above):
echo 'UUID=YOUR-BACKUP-UUID /mnt/backup-usb ext4 defaults,nofail,noatime 0 2' | sudo tee -a /etc/fstab

sudo mount -a
sudo chown mklos:mklos /mnt/backup-usb         # backups run as your user
df -h /mnt/backup-usb                          # confirm ~1.8T
```

The backup script refuses to run when `/mnt/backup-usb` is not a mountpoint, so a missing disk cannot put the repository on the SSD.

---

## 8. Prepare the host

Installs Docker Engine, UFW firewall rules, Intel GPU drivers, and tools:

```bash
sudo bash scripts/install-host.sh
```

It finishes by running `scripts/setup-matter-host.sh`, which prepares the host for the Matter server: UFW rules for Thread and link-local IPv6, a longer UDP conntrack timeout, and unprivileged ping. On a host installed before that script existed, run it on its own: `sudo bash scripts/setup-matter-host.sh`.

---

## 9. Prepare data directories and configs

Creates all required directories — app data under `/srv/homelab`, the media library + downloads under `${MEDIA_ROOT}` (`/mnt/media`), the Immich library under `${IMMICH_LIBRARY_ROOT}` (`/srv/data/immich/library`) plus its `db-dump/` sibling, and `${USER_DATA_ROOT}` (`/mnt/data`) — and seeds initial configs for AdGuard Home, Samba, qBittorrent, and Zigbee2MQTT. Idempotent — safe to re-run after adding new services:

```bash
bash scripts/prepare-folders.sh
```

To re-apply managed configs to running containers (AdGuard Home, Samba, qBittorrent) without recreating them:

```bash
just sync-config
```

---

## 10. Start the stack

```bash
cd ~/homelab
just up
```

Watch startup:
```bash
just logs
```

All containers should reach `healthy` or `running` within ~60 seconds. Check with:
```bash
just ps
```

---

## 11. Configure AdGuard Home

1. On first launch AdGuard Home needs an admin user. Connect to the homelab and run:
   ```bash
   docker exec -it adguardhome /opt/adguardhome/AdGuardHome -c /opt/adguardhome/conf/AdGuardHome.yaml --web-addr 0.0.0.0:3000
   ```
   Actually, just open `http://192.168.10.10:3000` directly (bypassing DNS since it isn't set up yet) and follow the setup wizard. The DNS rewrite for `*.michalklos.com → 192.168.10.10` is already in the config — you only need to create an admin password.

2. Verify the rewrite is active: AdGuard Home → Filters → DNS rewrites — you should see `*.michalklos.com → 192.168.10.10`.

3. Verify the blocklists loaded: AdGuard Home → Filters → DNS blocklists should list a rule count for every entry, including **LG TV — always blocked** and **LG TV — lockdown**. Those two are local files: `prepare-folders.sh` seeds them from `config/adguardhome/userfilters/` into `${APPDATA_ROOT}/adguardhome/work/data/userfilters/`, and `just sync-config` keeps them in sync afterwards.

### 11a. LG TV

The LG TV lists scope every rule to `192.168.10.12`, so the TV must keep that address:

1. In the router (TP-Link Archer BE230): Advanced → Network → DHCP Server → Address Reservation → reserve `192.168.10.12` for the TV's MAC address.
2. On the TV, turn off what DNS blocking cannot stop:
   - Live Plus
   - Under User Agreements: Viewing Information, Voice Information and Interest-Based Ads
   - Home promotions and recommendations, and the voice wake-word
   - Always Ready and network standby ("TV On with Wi-Fi/Mobile")
   - Turn **on** Limit Ad Tracking

Known gaps, accepted because the BE230 cannot filter outbound traffic per device: the TV still gets `1.1.1.1` as fallback DNS from DHCP, and connections to hardcoded IPs (LG's firmware fallback `156.147.69.32`, DNS sent straight to `8.8.8.8`) never reach AdGuard.

To install or update apps, see "Updating apps on the LG TV" in the README.

---

## 12. Configure your router to use AdGuard Home as DNS

In your router's DHCP settings, set the **primary DNS server** to `192.168.10.10`. This makes all devices on your network resolve `*.michalklos.com` locally.

After saving, reconnect your devices to pick up the new DNS (or wait for DHCP lease renewal).

At this point `https://jellyfin.michalklos.com` should load in your browser with a valid Let's Encrypt certificate (Traefik requests it automatically on first access — allow up to a minute).

---

## 13. Configure Tailscale

Tailscale provides secure remote access to all services without exposing ports publicly.

### 13a. Authenticate the node

If you left `TAILSCALE_AUTHKEY` empty, authenticate manually:
```bash
docker exec -it tailscale tailscale up
```

Follow the printed URL to approve the device in the Tailscale admin console.

### 13b. Approve subnet routes

The container advertises `192.168.10.0/24` as a subnet route so remote clients can reach LAN services (including AdGuard Home's DNS at `192.168.10.10`).

In the [Tailscale admin console](https://login.tailscale.com/admin/machines):
1. Click the `cubi-homelab` machine → **Edit route settings**
2. Enable `192.168.10.0/24`

### 13c. Configure split DNS

This makes `*.michalklos.com` resolve correctly on remote devices without routing all traffic through the homelab.

In the [Tailscale admin console](https://login.tailscale.com/admin/dns):
1. Under **Nameservers** → **Add nameserver** → **Custom**
2. Enter `192.168.10.10` (AdGuard Home)
3. Check **Restrict to domain** and enter `michalklos.com`

Remote devices (mobile, laptop) will then query AdGuard Home for `*.michalklos.com` → get `192.168.10.10` → reach Traefik via the subnet route.

---

## 14. First-time service configuration

### Jellyfin
Open `https://jellyfin.michalklos.com` → follow the setup wizard → in **Dashboard → Playback → Transcoding**, enable hardware acceleration: **Intel QuickSync (QSV)** or **Video Acceleration API (VAAPI)**, device `/dev/dri/renderD128`.

### Immich
Open `https://immich.michalklos.com` → create admin account. Hardware ML acceleration (OpenVINO) is pre-configured via the `immich-machine-learning` container.

### Norish
Open `https://recipes.michalklos.com` → sign up with email and password. The first account becomes the admin, and registration closes after that sign-in. AI import, extra sign-in providers and the page renderers are configured in **Settings → Admin**. Obscura is already seeded from `OBSCURA_ENDPOINT`, so importing from a recipe URL works without further setup.

Uploads live in `${APPDATA_ROOT}/norish/uploads` and the database in `${APPDATA_ROOT}/norish/postgres`, both covered by the weekly `config` snapshot.

### Home Assistant
Home Assistant runs in `network_mode: host` so it can access Bluetooth, mDNS, and other LAN protocols. Because of this it can't join the Docker `proxy` network, so Traefik reaches it via `host.docker.internal` (mapped to the Docker bridge gateway via `extra_hosts: host-gateway` on the Traefik service) rather than by container name.

HA must trust Traefik as a reverse proxy, otherwise it rejects forwarded headers and `ha.michalklos.com` answers 400. In current HA releases the HTTP settings live in the UI, not in `configuration.yaml` (an `http:` block there is ignored and raises a repair warning). After first-time setup at `http://192.168.10.10:8123`, go to **Settings → System → Network** and set:

- Use X-Forwarded-For: on
- Trusted proxies: `127.0.0.1`, `192.168.10.10`, `172.16.0.0/12`

`172.16.0.0/12` is Docker's whole private pool rather than the `proxy` network's subnet, because that subnet is not pinned and has drifted before (172.18 → 172.20).

UFW must also allow port 8123 from Docker's private range and the LAN — this is handled by `install-host.sh`. If HA is unreachable through Traefik (504), check that these UFW rules are present:
```bash
sudo ufw status | grep 8123
# should show rules for 172.16.0.0/12 and 192.168.0.0/16
```

Open `http://192.168.10.10:8123` for first-time setup (before DNS is ready), or `https://ha.michalklos.com` once DNS is working.

### Zigbee and Matter (SMLIGHT SLZB-MR5U)

The SLZB-MR5U sits on the LAN over Ethernet (PoE, or USB-C for power). It has two EFR32MG24 radios: one is the Zigbee coordinator for Zigbee2MQTT, the other runs Thread with the OpenThread border router on the device itself, so there is no OTBR container.

1. **Coordinator.** Connect it, find its IP in the router's DHCP list and reserve it (Archer BE230: Advanced → Network → DHCP Server → Address Reservation). In its web UI at `http://<slzb-ip>`:
   - update SLZB-OS first, then the firmware of both radios. Use stable releases.
   - set a web UI password and the timezone
   - set the Zigbee radio to Zigbee coordinator over Ethernet (EmberZNet firmware) and note its TCP port on the dashboard (6638 by default)
   - set the Thread radio to Mode → **Thread + OTBR running on device**
   Channel plan: 2.4 GHz Wi-Fi fixed on channel 1 at 20 MHz width (router: Advanced → Wireless → Wireless Settings), Zigbee on 25, Thread on 15–22. On 40 MHz or "auto", Wi-Fi can land on top of either radio.
2. **`.env`.** Set `ZIGBEE_ADAPTER_URL=tcp://<slzb-ip>:<port>` and `MQTT_PASSWORD`.
3. **Start.** `bash scripts/prepare-folders.sh`, then `just up mosquitto zigbee2mqtt matter-server`.
4. **Home Assistant** → Settings → Devices & services → Add integration:
   - **MQTT**: broker `127.0.0.1`, port `1883`, `MQTT_USERNAME` / `MQTT_PASSWORD`. Zigbee2MQTT devices then appear through MQTT discovery
   - **SMLIGHT SLZB**: usually discovered automatically; adds firmware update entities and coordinator sensors
   - **OpenThread Border Router**: `http://<slzb-ip>:8080`
   - **Thread**: Configure → ⋮ on the border router → **Reset border router**. The SLZB ships with the well-known OpenThread example credentials (network key `00112233…eeff`, name `OpenThread-ESP`); the reset replaces them with a random network and stores it in Home Assistant as preferred. The firmware picks the channel itself: reset again until it lands on 15–22. Never use **Change channel** — on this firmware it replaces the network with a new random one that Home Assistant does not know about, and once devices have joined that means re-pairing them
   - **Matter**: `ws://localhost:5580/ws`
   - In the Companion app on your phone, sync the Thread credentials before commissioning any Thread device
5. **Check routing.** `just verify` must show a route to the Thread network in section 5 (`fd…::/64 via fe80::…`). Reboot the SLZB and run it again: the route has to come back. If it never appears, the host is not accepting the border router's advertisements: check `networkctl status enp3s0` and that the netplan config does not set `accept-ra: false`.
6. **Pair Zigbee devices** at `https://z2m.michalklos.com` (behind Traefik basic auth) → Permit join. For a Sonoff TRVZB, open its OTA tab after pairing and update the firmware before configuring it: valve opening control needs v1.1.4+, temperature accuracy v1.3.0+, and the adaptive (PID) valve control v1.4.4+.

`${APPDATA_ROOT}/zigbee2mqtt/data` holds the Zigbee network key and coordinator backup, and `${APPDATA_ROOT}/matter-server` the Matter fabric. Losing either means re-pairing every device.

### Homepage
The dashboard config lives in `config/homepage/` in the repo and is synced to `${APPDATA_ROOT}/homepage/config/` (mapped to `/app/config` in the container). See the [Homepage docs](https://gethomepage.dev).

Widget secrets (API keys, passwords) are **not** stored in `services.yaml`. Instead they are kept in `.env` and injected into the container as `HOMEPAGE_VAR_*` variables; `services.yaml` only references them via `{{HOMEPAGE_VAR_...}}` placeholders, which Homepage substitutes at runtime. To enable the widgets, fill in these values in `.env`:

| Variable | Where to get it |
|---|---|
| `ADGUARD_USERNAME` / `ADGUARD_PASSWORD` | Your AdGuard Home admin login |
| `IMMICH_API_KEY` | Immich → Account Settings → API Keys |
| `JELLYFIN_API_KEY` | Jellyfin → Dashboard → API Keys |
| `HOMEASSISTANT_TOKEN` | Home Assistant → Profile → Long-lived access tokens |
| `QBITTORRENT_USERNAME` / `QBITTORRENT_PASSWORD` | qBittorrent WebUI login |
| `SEERR_API_KEY` | Seerr → Settings → General → API Key |
| `PROWLARR_API_KEY` | Prowlarr → Settings → General |
| `RADARR_API_KEY` | Radarr → Settings → General |
| `SONARR_API_KEY` | Sonarr → Settings → General |
| `BAZARR_API_KEY` | Bazarr → Settings → General |
| `PORTAINER_API_KEY` | Portainer → Account Settings → Access Tokens |

After updating `.env`, recreate the container so it picks up the new environment: `docker compose up -d homepage`.

### Arr stack (Seerr, Radarr, Sonarr, Prowlarr, qBittorrent, Bazarr)

Configure in this order — each service's API key is needed by the next. The exact values in use (indexers, quality profile, naming, subtitles) and how to restore them from backup are in [`ARR.md`](ARR.md).

**0. qBittorrent** (`https://qbit.michalklos.com`)
- On first start a temporary password is printed to logs: `just logs qbittorrent | grep password`.
- Log in with `admin` + temp password, then immediately set a permanent password: **Tools → Options → Web UI → Authentication**.
- Do this **before** configuring Radarr/Sonarr — they store the password and will silently fail to add torrents if it changes later.
- Set the default save path to `/data/downloads/complete`: **Tools → Options → Downloads → Default Save Path**.
- Seeding stops after 10 minutes (set by the seeded config). Radarr/Sonarr remove imported torrents once seeding has stopped (`removeCompletedDownloads` is enabled in both).

**1. Prowlarr** (`https://prowlarr.michalklos.com`)
- Create an admin account on first visit.
- Add indexers: Settings → Indexers → Add Indexer.
- Connect Radarr and Sonarr so indexers sync automatically: Settings → Apps → Add → Radarr (host: `radarr`, port: `7878`, API key from Radarr's Settings → General). Repeat for Sonarr (host: `sonarr`, port: `8989`).

**2. Radarr** (`https://radarr.michalklos.com`)
- Settings → Download Clients → Add → qBittorrent → Host: `gluetun`, Port: `8080`.
- Settings → Media Management → Root Folders → Add → `/data/video/movies`.
- Enable **Rename Movies** under Media Management.

**3. Sonarr** (`https://sonarr.michalklos.com`)
- Same as Radarr. Root folder: `/data/video/shows`.

**4. Bazarr** (`https://bazarr.michalklos.com`)
- Settings → Radarr → enable, host: `radarr`, port: `7878`, API key from Radarr.
- Settings → Sonarr → enable, host: `sonarr`, port: `8989`, API key from Sonarr.
- Settings → Languages → add profile: English (required), Polish (optional).
- Settings → Providers → add at least one subtitle provider (e.g. OpenSubtitles).

**5. Seerr** (`https://seerr.michalklos.com`)
- First-visit wizard: connect Jellyfin → host: `jellyfin`, port: `8096`.
- Add Radarr: host: `radarr`, port: `7878`, API key, default root folder `/data/video/movies`.
- Add Sonarr: host: `sonarr`, port: `8989`, API key, default root folder `/data/video/shows`.
- Create your admin account — this is the URL you share with household users.

**qBittorrent notes**
- On first start, a random WebUI password is printed to the container logs: `just logs qbittorrent | grep password`.
- The host header validation is disabled by the seeded config so Traefik proxying works out of the box.
- Set seeding limits to zero if you want downloads to stop seeding immediately: Tools → Options → BitTorrent → Seeding Limits → set ratio to `0`.

---

## 15. Schedule weekly backups

With the backup disk mounted (step 7b):

```bash
sudo bash scripts/setup-backup.sh
just backup          # first full run, as your user — takes a while (~50 GB of Immich)
just snapshots       # three snapshots: config, immich, data
```

`setup-backup.sh` is the only step that needs root:

- **`/usr/local/bin/restic-backup`** — a copy of restic carrying the `cap_dac_read_search` capability. It can read any file, including the root-only Docker volumes and `/srv/homelab/mosquitto`, but cannot write them. It is owned `root:mklos` with mode `0750`, so only your user can run it. Because `mklos` is already in the `docker` group, which is root-equivalent, this grants nothing new. **Re-run `setup-backup.sh` after every restic upgrade**: apt replaces `/usr/bin/restic` but not this copy, and `backup.sh` refuses to run if the copy has lost its capability.
- **`/etc/cron.d/homelab-backup`** — from `config/cron/homelab-backup`: Sunday 03:00, as `mklos`, logging to `/var/log/homelab-backup.log`.

Each run of `scripts/backup.sh` makes three snapshots, one per tag:

| Tag | Contents | Stack |
|---|---|---|
| `config` | `/srv/homelab` (including Norish's uploads and Postgres data), this repo including `.env`, and the Docker volumes `letsencrypt`, `jellyfin_config`, `portainer_data`, `stirling_data`, `filebrowser_data`, `filebrowser_db`. Logs, AdGuard's query log and Jellyfin's cache/transcodes are excluded. | Stopped for 1–2 minutes, except Tailscale, so SQLite databases and Norish's Postgres are consistent. DNS falls back to 1.1.1.1 meanwhile |
| `immich` | `/srv/data/immich`: the photo library plus `db-dump/immich-postgres.sql`, a `pg_dumpall` taken first | Running |
| `data` | `/mnt/data` | Running |

`immich_pgdata` is covered by the dump and `immich_model_cache` is re-downloadable, so neither is backed up. Retention is `RESTIC_RETENTION_WEEKLY` weekly + `RESTIC_RETENTION_MONTHLY` monthly snapshots per tag (8 + 6), and each run verifies 5% of the repository data.

To roll back one service, see `bash scripts/restore-notes.sh`, e.g.:

```bash
just stop radarr
set -a; source .env; set +a
sudo -E restic restore latest --tag config --target / --include /srv/homelab/radarr
just up radarr
```

---

## 16. Verify services after a restart

Run this after any reboot, `just up`, `just update`, or power loss:

```bash
just verify
```

`scripts/verify.sh` checks, in order of blast radius:

1. **External disks mounted** — because the disks use `nofail`, the host boots even if a disk didn't come up, and containers would then write to an **empty folder on the SSD**. This is the first thing to confirm: `/mnt/media` and `/mnt/backup-usb` must be real mountpoints, and the media layout (`video/`, `downloads/`) must be present. A `FAIL` here means **do not start the stack** — fix the mount first (`sudo mount -a`; check the cable/enclosure and `sudo dmesg | grep sda`).
2. **Containers up & healthy** — every expected container is `running`; those with healthchecks report `healthy` (`starting` is a transient warning right after boot).
3. **VPN egress** — Gluetun is up and returns a public IP; qBittorrent has no network if Gluetun is down. Confirm the printed IP is the VPN's, not your home IP.
4. **Public routes** — each key `*.michalklos.com` host answers through Traefik with a valid cert. `200/301/302/401/403` are all fine; `000` is a DNS/Traefik/cert problem; `502/503/504` means the backing container is down.
5. **Thread routing** — the host has a route to the Thread network through the SLZB-MR5U's border router. Without it, Matter-over-Thread devices are unreachable. It is a warning rather than a failure.

The script exits non-zero if any hard check fails. Investigate failures with `just logs <service>`. For a quick container-only presence check, `just check` still runs the lightweight smoke test.

After a clean run, eyeball the essentials in a browser: Jellyfin plays a title (confirms `/mnt/media` is readable + hardware transcode), Immich loads photos (confirms the SSD library), and the Homepage dashboard shows green widgets.

---

## 17. Ongoing updates

```bash
cd ~/homelab
just update          # pull latest images, recreate containers
sudo apt update && sudo apt upgrade -y   # host OS
```

Run every 2–4 weeks.
