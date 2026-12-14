# Totem — Android Music Player and Internet Radio

Totem is an Android audio player for a local music library and user-added internet radio streams. Playback uses AndroidX Media3 / ExoPlayer with a native Android media session, so music can continue while the app is in the background and can be controlled from the notification, lock screen, and compatible Bluetooth or Android Auto media controls.

The Media3 libraries are published under the Apache License 2.0. The formats available in practice depend on the Android version, device decoders, and the stream server.

## Download

Find published APKs on the [GitHub Releases page](https://github.com/Cainari-Factory/totem-offline-mp3-player./releases). Commits to `main` build and test an APK artifact in GitHub Actions; a public Release is created only for a new matching version tag, never for ordinary pushes.

## Features

- **Local music library:** import multiple files using Android's system file picker. Media3/Android decoders support common formats such as MP3, FLAC, WAV, AAC, M4A, and OGG, subject to device codec support.
- **Internet radio:** add a station name and an HTTP or HTTPS stream URL. The address is saved in the app's local library and is used for playback only when selected. HTTPS is recommended; HTTP streams are unencrypted.
- **Background playback:** AndroidX Media3 `ExoPlayer`, `MediaSessionService`, system media notification, and lock-screen controls.
- **Bluetooth media controls:** standard Android media-session actions, including play/pause and track navigation, are available to compatible headsets and car systems.
- **Native equalizer:** six built-in presets are applied through Android's audio-effect API when the device supports an Equalizer effect.
- **Playlists and controls:** play/pause, previous/next, seeking, volume, and the existing local library are retained.
- **WAV ringtone export:** trim a local audio file to a clip of up to 30 seconds and save it through Android's document picker.
- **Interface languages:** English, Russian, Italian, and Romanian.

## Build and automated checks

The Android source is maintained in `TotemOfflineMP3Player-v8-equalizer-fitted.zip`. GitHub Actions extracts that project, checks the JavaScript and manifest, builds the APK with JDK 17/Gradle, then launches it in an Android emulator and runs a Monkey stress test. The workflow does not claim Firebase Test Lab coverage or real-device testing.

To publish a release, create a new version tag matching the `versionName` in `android/app/build.gradle` (for example, `v1.3.0`). Existing GitHub Releases are protected from replacement; a tag that already has a release will fail instead of overwriting it.

## Privacy notes

Local audio files remain on the device; Totem does not upload them as part of playback. Internet radio necessarily connects to the URL the user enters. Prefer HTTPS because an HTTP stream is not encrypted in transit.

© 2026 Constantin Istratii · Cainari-Factory.
