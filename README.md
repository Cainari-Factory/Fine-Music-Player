# Fine Music Player — Android Local Music Player

**Fine Music Player** (formerly *Totem*) by **Cainari Factory** is a 100% offline Android audio player for local music libraries, folders, and custom playlists. Playback runs on AndroidX Media3 / ExoPlayer with a native Android `MediaSessionService`, so music continues in the background and can be controlled from the notification shade, lock screen, and compatible Bluetooth or Android Auto media controls.

The AndroidX Media3 libraries are published under the Apache License 2.0. Actual format support depends on the Android version and device hardware/software decoders.

## Download

Find published APKs and AABs on the [GitHub Releases page](https://github.com/Cainari-Factory/Fine-Music-Player/releases). Commits to `main` build and verify `app-debug.apk` and `app-release.aab` in GitHub Actions and publish them to the release.

## Features

- **36-band bass-reactive spectrum analyzer:** Studio/club-style LED spectrum analyzer (`60Hz–16kHz`) with peak-hold caps, reacting in real time to bass and audio frequencies via Android `Visualizer` FFT (with smooth fallback if audio-session permission is declined).
- **Local music & folder import:** Import individual audio files (`ACTION_OPEN_DOCUMENT`) or entire music folders recursively (`ACTION_OPEN_DOCUMENT_TREE`). Media3/Android decoders support common formats such as MP3, FLAC, WAV, AAC, M4A, OGG, and Opus, subject to device codec support.
- **Custom playlists:** Create playlists, add individual tracks or whole folders with one tap, and play or manage them directly in the library.
- **Repeat modes:** Switch between **Off**, **Song**, **Folder**, and **Playlist** repeat modes synced with Media3 queue playback.
- **Background playback:** AndroidX Media3 `ExoPlayer`, `MediaSessionService`, system media notification, and lock-screen controls.
- **Bluetooth & car controls:** Standard Android media-session actions (play/pause, next/previous, seek) work with compatible headsets and car systems.
- **System equalizer:** Six built-in presets (`Flat`, `Pop`, `Rock`, `Jazz`, `Classic`, `Bass`) applied through Android's `Equalizer` audio-effect API when supported by the device.
- **WAV ringtone export:** Trim a local audio file to a clip of up to 30 seconds and save it as WAV via Android's document picker.
- **Languages:** Four interface languages (`English`, `Russian`, `Italian`, `Romanian`).
- **About & Support (`i`):** Built-in info modal covering ringtone creation, data privacy, MIT license, GitHub Star / Bug Report links, and per-field copy buttons for support details.

## Permissions

- `RECORD_AUDIO`: Used strictly by Android's `android.media.audiofx.Visualizer` API to read real-time FFT frequency data from the player's own `audioSessionId` for the spectrum analyzer. Audio is never recorded, stored, or transmitted.
- `POST_NOTIFICATIONS` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: Required on modern Android for persistent background playback controls.
- **No `INTERNET` permission:** The app operates completely offline on the device.

## Build and Automated Checks

GitHub Actions builds `app-debug.apk` and `app-release.aab` with JDK 17 and Gradle `8.11.1`, uploads build artifacts, and updates the release on pushes to `main`.

## Privacy

Local audio files, folders, and playlists remain strictly on your device; Fine Music Player has no internet access, does not upload files, does not collect analytics, and includes no ads. See [PRIVACY.md](./PRIVACY.md) for full details.

## Feedback & Issues

- **Star the project:** [Fine Music Player on GitHub](https://github.com/Cainari-Factory/Fine-Music-Player)
- **Report a bug:** [GitHub Issues](https://github.com/Cainari-Factory/Fine-Music-Player/issues)

## Support the Project

If you enjoy **Fine Music Player**, you can support further development via bank transfer:

- **IBAN:** `MD37VI022520100012543MDL`
- **Beneficiary:** `CONSTANTIN ISTRATII`
- **Bank:** `BC "VictoriaBank" S.A.`
- **SWIFT:** `VICBMD2X`

---

© 2026 Constantin Istratii · Cainari Factory · Licensed under the [MIT License](./LICENSE).
