# NuvioMobile

An Android media app build focused on local-network playback and richer
episode metadata, maintained as a personal open-source project.

## Features

- **Network Shortcuts** — browse and play media directly from SMB, FTP, and
  SFTP shares on your home network, without running a separate media server.
  Find them under Settings → Media Server → Network Shortcuts.
- **Trakt integration** — sign in with OAuth PKCE (Client ID only) to sync
  your watch history and progress.
- **Per-episode IMDb ratings** — episode ratings shown right on the episode
  badge, so you can spot standout episodes at a glance.
- **Skip intro** — intro timestamps via the public IntroDB API.
- **Title-logo watermark** — an adjustable Cinemeta title logo overlay in the
  player, with realtime preview and controls for size, opacity, corner, and
  offset.

## Building

The app is built for `arm64-v8a` with GitHub Actions
(`.github/workflows/build-apk.yml`). The Android source is currently shipped
in this repository as `NuvioMobile-1.0.1.zip`; the workflow unpacks it and
produces the APK.

Optional integrations (official server, Trakt, ratings) are configured at
build time through GitHub Actions secrets. Never commit API keys or tokens
to the repository.

## Installing

Builds are signed with a fresh debug key, so uninstall the previous APK
before installing a new build. Note that uninstalling also removes saved
Network Shortcuts.

## Status

Actively developed and tested on device. Issues and suggestions are welcome.
