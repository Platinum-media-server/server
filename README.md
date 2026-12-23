# Platinum Media Server

Your movies, TV shows, live TV and recordings in one place, on your own computer or home server, watched in any
modern web browser.

![Platinum's home page with recently watched and recently added movies](screenshots/home.jpg)

Platinum doesn't include, sell or link to any media, channels or playlists. You add your own files and the channel
sources you're entitled to use.

**[Release notes](CHANGELOG.md)** · **[Report a problem](https://github.com/Platinum-media-server/server/issues)** · **[Terms of use](LICENSE.md)**

## What it does

- **Movies and TV shows:** scans your folders, finds posters, cast and descriptions, and remembers where you stopped.
- **Plays what your browser can't:** converts video while you watch, using an Intel, AMD or NVIDIA graphics card if you have one.
- **Subtitles and sound:** pick audio tracks and subtitles, search for missing subtitles, even out loud scenes and bring out dialogue.
- **Skip Intro and Skip Credits.**
- **Live TV:** M3U and Xtream sources with a programme guide, groups and favorites.
- **Antenna TV:** HDHomeRun tuners on your network.
- **Recording:** single programmes or whole series.
- **For the household:** accounts, profiles, PINs and rating limits.
- **Trakt:** two-way watch history, per profile.

## Take a look

| | |
| --- | --- |
| ![A movie's page with its description and cast](screenshots/movie.jpg) | ![The player with its playback settings open](screenshots/player.jpg) |
| ![Live TV with the channel list and a channel playing](screenshots/live-tv.jpg) | ![The programme guide](screenshots/guide.jpg) |
| ![Themes and layout in Settings](screenshots/themes.jpg) | |

The films shown are in the public domain in the United States or free to use, and the channels are made up. See
[the picture credits](screenshots/CREDITS.md).

## What you need

- A computer that stays on: Linux, a NAS or a small server, with an Intel/AMD (`amd64`) or 64-bit ARM (`arm64`) processor.
- [Docker](https://docs.docker.com/engine/install/) with Compose.
- 2 GB of free memory or more. Converting video needs more, and a graphics card helps a lot.

## Install

1. Make a folder for Platinum and download the settings file into it:

   ```bash
   mkdir platinum && cd platinum
   curl -fLO https://raw.githubusercontent.com/Platinum-media-server/server/main/docker-compose.yml
   ```

2. Open `docker-compose.yml` and change `/path/to/movies` and `/path/to/tv` to your folders, and `TZ` to your
   [time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

3. Start it:

   ```bash
   docker compose up -d
   ```

4. On the same network, open `http://<address of that computer>:8420` and create your administrator account. Do this
   straight away: the first person to open the page sets the server up.

5. In **Settings**, add your libraries. Inside Platinum your folders are called `/media/movies` and `/media/tv`.

For posters and descriptions, add a free [TMDB](https://www.themoviedb.org/settings/api) key under Settings.

## Update

Read the [release notes](CHANGELOG.md), then make a backup and update:

```bash
docker compose stop
sudo cp -a config "config-backup-$(date +%F)"
docker compose pull
docker compose up -d
```

### Go back to an earlier version

An update can change the database in ways an older version can't read, so go back with the backup you made before it:

1. `docker compose down`
2. Rename `config` to `config-new`, and your backup to `config`.
3. In `docker-compose.yml`, put the version you want after the colon, such as `server:1.0.0`.
4. `docker compose up -d`

## Graphics card

For Intel and AMD, remove the `#` in front of the two `devices` lines in `docker-compose.yml` and run
`docker compose up -d`. Then turn on **Hardware acceleration** under Settings → Transcoder, which also tests the card.

For NVIDIA, install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
and give the container the card with the `compute,video,utility` capabilities.

Without a card, converted video is limited to 1080p. Files your browser plays as they are aren't affected.

## Watching away from home

Don't open port 8420 to the internet. Use a VPN such as Tailscale or WireGuard, or a reverse proxy with HTTPS.

## Options

These go under `environment` in `docker-compose.yml`. Most things are easier to set in Platinum's Settings.

| Name | Normally | What it does |
| --- | --- | --- |
| `TZ` | UTC | Your time zone |
| `PORT` | `8420` | The port Platinum uses |
| `TMDB_API_KEY` | empty | Your TMDB key, if you'd rather not enter it in Settings |
| `HWACCEL` | `none` | `auto` uses a graphics card that passes a test |
| `IPTV_REFRESH_HOURS` | `12` | How often channels and the guide are refreshed; `0` turns it off |
| `LAN_DISCOVERY` | on | `false` stops the server announcing itself on your network |
| `REQUIRE_HTTPS` | off | `true` only behind a working HTTPS reverse proxy |
| `TRUSTED_PROXIES` | empty | Extra networks your reverse proxy connects from |

## Help

[Report a problem](https://github.com/Platinum-media-server/server/issues) with your Platinum version (Settings) and
what you see. Everyone can read reports, so leave out passwords, playlist links and provider logins. For security
problems see [SECURITY.md](SECURITY.md).

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. It uses Trakt but is not endorsed or
certified by Trakt. Streaming availability comes from JustWatch. Video conversion uses [FFmpeg](https://ffmpeg.org/).
The licences of included software are in the download at `/app/THIRD_PARTY_NOTICES.txt`.
