# Data handling

This document describes the included v4 Android client, not a legal privacy certification.

- The app asks for a Spotify Client ID and uses OAuth PKCE, without a bundled client secret.
- Spotify access and refresh tokens, settings, and custom lyric edits are stored locally through WebView local storage. This is not equivalent to hardware-backed credential encryption.
- Spotify receives authentication and playback requests. LRCLIB receives track, artist, album and duration metadata for lyrics searches. Spotify artwork is requested from its image host.
- Disconnect Spotify to remove the stored token and pending OAuth session. Android's Clear storage option removes local app data. Spotify access can also be revoked from the Spotify account's app permissions page.
- The included repository files do not contain the user's Spotify account credentials or the private APK signing key.
- Consult the respective services' privacy policies for their handling of network requests.
