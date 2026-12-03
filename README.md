<div align="center">
  <img src="assets/icon-192.png" width="100" alt="SpotLyrics icon" />
  <h1>SpotLyrics</h1>
  <p><b>Sound in motion.</b></p>
  <p>A cinematic Android companion for Spotify, built around expressive lyrics and album-inspired color.</p>
  <p><img src="https://img.shields.io/badge/version-4.0-9d7cff" alt="Version 4.0" /> <img src="https://img.shields.io/badge/platform-Android-3ddc84" alt="Android" /> <img src="https://img.shields.io/badge/status-beta-orange" alt="Beta" /></p>
  <p><a href="downloads/SpotLyrics-Mobile-v4-Fixed.apk?raw=true"><b>Download SpotLyrics 4.0 APK</b></a></p>
</div>

## Overview

SpotLyrics is an independent music companion. It displays the current Spotify track, artwork and available lyrics, while offering remote playback controls for your active Spotify device. The app also includes an offline demo with original sample audio and text.

<p align="center"><img src="docs/preview.png" width="330" alt="SpotLyrics 4.0 interface running with simulated data" /></p>

## Features

- Spotify-first interface with playback controls kept visible while lyrics scroll independently.
- Kinetic typography using available line timestamps and estimated word timing (permission-dependent).
- Reading mode for plain lyrics, plus a local lyrics editor and timing adjustment.
- Album-inspired colors, dark and light themes, and Afterglow, Solar and Lagoon moods.
- Play/pause, previous/next, seek, shuffle, repeat, likes and volume where Spotify supports them.
- Spotify OAuth Authorization Code with PKCE, token refresh and connection diagnostics.
- Runtime lyrics lookup through LRCLIB, with retries and clear fallback states.
- Offline demo and reduced-effects setting.

## Install on Android

1. Download the [fixed APK](downloads/SpotLyrics-Mobile-v4-Fixed.apk?raw=true) to your phone.
2. Open the file and follow Android's installation prompts. If asked, allow your trusted browser or file manager to install this particular APK; you can revoke that permission afterward.
3. Launch SpotLyrics. The offline demo works without a Spotify account.

This is the corrected v4.0 package whose installation the project owner confirmed on an Android phone. It is not a Google Play release. No iOS binary is included, and APK files cannot run on iOS. Device compatibility beyond that phone is not yet established.

## Connect Spotify

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Create or select a Web API app and register the exact redirect URI:

   ```text
   spotlyrics-mobile://callback
   ```

3. Copy your own Client ID into SpotLyrics and approve the authorization request.
4. Open Spotify and start a track on an active device.

Spotify Premium and appropriate API access are needed for playback controls. Development-mode apps have user restrictions; this package does not grant public Spotify API access. Check [Spotify developer documentation](https://developer.spotify.com/documentation/web-api) for current requirements.

Spotify itself plays the music. This companion does not stream Spotify audio. Enable synchronized lyrics only for recordings you have the applicable rights or permissions to synchronize; see [Spotify Developer Policy](https://developer.spotify.com/policy). Word timing is estimated from line timestamps, not extracted from vocals. Unsynced lyrics stay in reading mode.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| App not installed | Download the fixed APK rather than the original v4 package. Check storage and Android's installation prompt. |
| Spotify login fails | Verify the Client ID, registered redirect URI and Spotify user authorization. Update Android System WebView. |
| Nothing playing | Start music in Spotify on an active device, then refresh connection. |
| Playback control unavailable | Check account eligibility and device capabilities. |
| Lyrics missing or out of sync | Retry lyrics, use reading mode or adjust timing in settings where permitted. |

## Technical details

The Android release uses a lightweight WebView shell and HTML/CSS/JavaScript interface. This repository contains the **exact web assets extracted from the working APK**, not a complete reproducible native Android build project. The signed APK is included as the original unchanged binary.

| Path | Purpose |
| --- | --- |
| `downloads/SpotLyrics-Mobile-v4-Fixed.apk` | Installable Android package |
| `downloads/SHA256SUMS.txt` | SHA-256 checksum for download verification |
| `assets/index.html` | UI markup |
| `assets/style.css` | Responsive layout, themes and animation |
| `assets/app.js` | Spotify, lyrics, playback, settings and demo logic |
| `assets/icon-*.png` | App branding |
| `docs/preview.png` | Simulated interface screenshot |
| `CHANGELOG.md` | Release notes |
| `PRIVACY.md` | Data handling summary |

## Release quality

- Owner-confirmed Android installation of the corrected v4 package.
- ZIP archive integrity checked; APK checksum included.
- Previous simulated UI tests covered playback controls, narrow-screen layouts and lyric scrolling.
- Full physical-device regression testing, broad Android compatibility and iOS support remain future work.

## Credits and rights

SpotLyrics is not affiliated with or endorsed by Spotify. Spotify and LRCLIB are external services. Song lyrics, artwork and recordings belong to their respective rights holders; no commercial song lyrics are bundled with this release. Only authorized uses are intended. No open-source license is assigned here until the project owner chooses one.
