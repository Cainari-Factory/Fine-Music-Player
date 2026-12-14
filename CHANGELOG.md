# Changelog

## Unreleased (`main`) — Fine Music Player Rebrand & Audio-Reactive EQ
- **Rebrand:** Renamed app label and UI branding from *Totem* to **Fine Music Player** by **Cainari Factory**.
- **36-Band Studio Spectrum Analyzer:** Replaced continuous wave visualizer with a compact `115px` 36-band LED spectrum analyzer (`60Hz–16kHz`) featuring peak-hold caps.
- **Real Bass & Audio Reactivity:** Integrated Android `Visualizer` FFT capture in `PlaybackService` (`audioSessionId`) streamed to the WebView UI, with `RECORD_AUDIO` runtime request and automatic smooth fallback.
- **New Icons:** Replaced adaptive launcher icons (`ic_totem_background.xml`, `ic_totem_foreground.xml`), `mipmap-*` PNGs, and `favicon.svg` with the Cainari Factory 3-layer cyan-emerald stack.
- **About & Support Modal (`i`):** Added an `i` button in the top bar with project details, bank transfer info (`IBAN`, `SWIFT`, `Beneficiary`, `Bank`), and one-tap IBAN copy.

## v1.0.0
- Initial release with AndroidX Media3 / ExoPlayer `MediaSessionService`, 6 system equalizer presets, custom HTTP/HTTPS radio streams, WAV ringtone export, and 4 languages (`EN`, `RU`, `IT`, `RO`).
