# HGreat's RiffHarbor

Learn guitar with your electric guitar plugged in via a USB guitar cable – the app listens and checks what you play.
User interface in English, German, Spanish, French and Italian.

- **Chords** with chord check (which note is missing, which string rings wrongly), chord-change trainer, **free play** (shows the chord you are playing)
- **Riffs** with running tab, note-by-note check and tempo ladder; famous public-domain melodies included, paste your own tabs
- **Timing trainer** – every strum measured in milliseconds, optional silent bars
- **Strumming patterns** – 11 patterns plus your own, checks early, late, missed and extra strokes
- **Weak spots** – finds the chords and changes that still trip you up and builds a 5-minute practice session
- **Ear training** – find notes on the fretboard, major/minor, intervals, play back a note
- **Jam** – drums, bass and chords in any key, the matching scale lights up on the fretboard
- **Looper** – record a few bars in time and layer up to 8 tracks, with or without backing
- **Songbook** – paste chords + lyrics, transpose, capo, auto-scroll
- **Play-along** – slow down songs from your music folder (subfolders included) without changing the pitch, A–B loop
- **Practice plan & history**, recording, tuner, metronome, amp sounds (clean to 60s garage, doom and heavy) with gain, tone and cabinet controls, reverb/echo/noise gate

Part of the TuneHarbor family.

- **Windows / Linux app:** download from [Releases](https://github.com/Team-HGreat/riffharbor/releases) – the Windows setup and the Linux AppImage update themselves automatically.
- **Server / NAS:** run it as a Docker container and use it in the browser on any device in your network (see below).

## Docker

The image is available for **x86-64 (amd64)** and **ARM64** (Raspberry Pi 4/5, many NAS):

```
ghcr.io/team-hgreat/riffharbor:latest
```

### docker compose

```yaml
services:
  riffharbor:
    image: ghcr.io/team-hgreat/riffharbor:latest
    container_name: riffharbor
    restart: unless-stopped
    ports:
      - "8557:8557"                          # web UI: https://<server>:8557
    environment:
      - RIFFHARBOR_IP=192.168.1.10           # your server's IP (goes into the certificate), optional
      # - RIFFHARBOR_PASSWORD=change-me      # optional, see "Sign-in"
    volumes:
      - ./riffharbor-data:/daten             # progress, settings, recordings
      - /path/to/your/music:/musik:ro        # your music for play-along (optional)
      - ./riffharbor-certs:/certs            # certificate (created on first start)
```

```
docker compose up -d
```

Then open `https://<your-server>:8557` and accept the certificate warning once.
**HTTPS is required** – browsers only allow access to the audio input (your guitar) on secure pages, so the container creates a self-signed certificate on first start. To use your own, put `riffharbor.crt` and `riffharbor.key` into the certificate folder.

### Sign-in

The web UI asks for a user name and password. On the first start the container creates a random password and prints it to its log:

```
docker logs riffharbor
```

User name: `riffharbor`. Optional settings (`environment:`):

| Variable | What it does |
|---|---|
| `RIFFHARBOR_PASSWORD=…` | Your own password (set at every start). |
| `RIFFHARBOR_USER=…` | Your own user name (default `riffharbor`). |
| `RIFFHARBOR_NO_AUTH=1` | No sign-in – only if nobody else can reach the server (e.g. behind your own reverse proxy with sign-in). |

### Folders

| Path in the container | What it is |
|---|---|
| `/daten` | Progress, settings, songs, practice history (`state.json`) and recordings (`aufnahmen/`). **Keep this folder** to keep your data across updates. All browsers using the server share this data. |
| `/musik` | Your music for *Mitspielen* (play-along). Read-only is enough. |
| `/certs` | HTTPS certificate and the password hash (`riffharbor.htpasswd`). |

### Update

```
docker compose pull && docker compose up -d
```

Or let [Watchtower](https://containrrr.dev/watchtower/) do it automatically.

## Desktop app

| File | |
|---|---|
| `RiffHarbor-Setup-<version>.exe` | Windows installer, updates automatically |
| `RiffHarbor-Portable-<version>.exe` | Windows, no installation (data next to the .exe) |
| `RiffHarbor-<version>-x86_64.AppImage` | Linux, updates automatically (`chmod +x`, then start) |
| `riffharbor_<version>_amd64.deb` | Debian / Ubuntu package |

The app is not code-signed, so Windows SmartScreen may warn on the first start (*More info → Run anyway*).

## Guitar cable

1. Plug in the USB guitar cable, click *Gitarre anschließen* (top right), choose the device, *Verbinden*.
2. Set the input level so the meter moves strongly when you strum but never turns red.
3. Only one ear / no sound: choose left or right under *Kanal*.

© 2026 Team HGreat · team.hgreat@icloud.com
