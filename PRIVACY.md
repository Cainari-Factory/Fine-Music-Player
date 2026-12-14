# Privacy Policy — Fine Music Player

**Developer:** Constantin Istratii (Cainari Factory)  
**Effective Date:** December 14, 2026

Fine Music Player is designed to operate locally on your device without user accounts, advertisements, analytics SDKs, or cloud tracking.

## 1. Data Stored on Your Device
- **Local Music & Playlists:** File references (Android Storage Access Framework URIs), track titles, playback preferences, equalizer presets, and themes are stored locally on your device and are never uploaded to any server.
- **User-Added Radio Streams:** Stream names and URLs you manually add are saved locally in the app's storage.

## 2. Permissions Used
- **`RECORD_AUDIO` (Audio Spectrum Visualization):** Android requires this permission to attach `android.media.audiofx.Visualizer` to the player's internal `audioSessionId` for the real-time 36-band spectrum analyzer. Fine Music Player **never** activates the microphone, **never** records voice or ambient audio, and **never** transmits audio data. If you decline this permission, playback still works normally using a fallback visual animation.
- **`INTERNET`:** Used strictly to connect to the internet radio stream URLs you explicitly enter and start playing.
- **`POST_NOTIFICATIONS` & `FOREGROUND_SERVICE_MEDIA_PLAYBACK`:** Used to display the system media playback notification and keep music playing in the background.

## 3. Third-Party Services
Fine Music Player does not include third-party advertising or analytics frameworks. When you play a custom internet radio stream, your device connects directly to the stream server URL you entered. Prefer `HTTPS` stream URLs because `HTTP` streams are not encrypted in transit.

## 4. Contact
For questions regarding this policy, contact **Constantin Istratii (Cainari Factory)** via the project's [GitHub repository](https://github.com/Cainari-Factory/totem-offline-mp3-player.).
