# Fine Music Player — Android Music Player & Internet Radio

**Fine Music Player** (formerly *Totem*) by **Cainari Factory** is an Android audio player for a local music library and user-added internet radio streams. Playback runs on AndroidX Media3 / ExoPlayer with a native Android `MediaSessionService`, so music continues in the background and can be controlled from the notification shade, lock screen, and compatible Bluetooth or Android Auto media controls.

The AndroidX Media3 libraries are published under the Apache License 2.0. Actual format support depends on the Android version, device hardware/software decoders, and the stream server.

## Download

Find published APKs on the [GitHub Releases page](https://github.com/Cainari-Factory/totem-offline-mp3-player./releases). Commits to `main` build and test an APK artifact in GitHub Actions; a public Release is created only for a new matching version tag, never for ordinary pushes.

## Features

- **36-band bass-reactive spectrum analyzer:** Studio/club-style LED spectrum analyzer (`60Hz–16kHz`) with peak-hold caps, reacting in real time to bass and audio frequencies via Android `Visualizer` FFT (with smooth fallback if audio-session permission is declined).
- **Local music library:** Import multiple tracks using Android's system file picker (`ACTION_OPEN_DOCUMENT`). Media3/Android decoders support common formats such as MP3, FLAC, WAV, AAC, M4A, OGG, and Opus, subject to device codec support.
- **Internet radio:** Add a station name and an HTTP or HTTPS stream URL. The address is saved locally on the device and used only when selected. HTTPS is recommended; HTTP streams are unencrypted.
- **Background playback:** AndroidX Media3 `ExoPlayer`, `MediaSessionService`, system media notification, and lock-screen controls.
- **Bluetooth & car controls:** Standard Android media-session actions (play/pause, next/previous, seek) work with compatible headsets and car systems.
- **System equalizer:** Six built-in presets (`Flat`, `Pop`, `Rock`, `Jazz`, `Classic`, `Bass`) applied through Android's `Equalizer` audio-effect API when supported by the device.
- **WAV ringtone export:** Trim a local audio file to a clip of up to 30 seconds and save it as WAV via Android's document picker.
- **Visual themes & languages:** Four animated themes (`Dark`, `Space`, `Nature`, `New York`) and four interface languages (`English`, `Russian`, `Italian`, `Romanian`).
- **About & Support (`i`):** Built-in info modal with project overview and one-tap IBAN copy.

## Permissions

- `RECORD_AUDIO`: Used strictly by Android's `android.media.audiofx.Visualizer` API to read real-time FFT frequency data from the player's own `audioSessionId` for the spectrum analyzer. Audio is never recorded, stored, or transmitted.
- `POST_NOTIFICATIONS` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: Required on modern Android for persistent background playback controls.
- `INTERNET`: Used solely when playing user-added internet radio stream URLs.

## Build and Automated Checks

The Android source is maintained in `TotemOfflineMP3Player-v8-equalizer-fitted.zip`. GitHub Actions extracts the project, validates `app.js` and `AndroidManifest.xml`, builds the APK with JDK 17 and Gradle `8.11.1`, then launches it in an Android emulator and runs a 500-event Monkey stress test.

To publish a release, create a new version tag matching `versionName` in `android/app/build.gradle` (for example, `v1.3.0`). Existing GitHub Releases are protected from replacement.

## Privacy

Local audio files remain on the device; Fine Music Player does not upload files, collect analytics, or include ads. See [PRIVACY.md](./PRIVACY.md) for full details.

## Support the Project

If you enjoy **Fine Music Player**, you can support further development via bank transfer:

- **IBAN:** `MD37VI022520100012543MDL`
- **Beneficiary:** `CONSTANTIN ISTRATII`
- **Bank:** `BC "VictoriaBank" S.A.`
- **SWIFT:** `VICBMD2X`

---

© 2026 Constantin Istratii · Cainari Factory · Licensed under the [MIT License](./LICENSE).
