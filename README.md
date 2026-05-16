# Video-Player-ANE

**Video Player ANE** is a high-performance Adobe AIR Native Extension (ANE) for Android designed to provide full native video playback capabilities inside ActionScript 3 applications.

It bridges Adobe AIR with modern Android media frameworks (Media3 / ExoPlayer), enabling advanced video playback with high efficiency, low latency, and full native-level control.

---

## 🚀 Key Features

### 🎬 Core Playback
- Play video from remote URLs (HTTP/HTTPS)
- Play local video files
- Adaptive streaming support
- Native hardware decoding (MediaCodec)
- High-performance rendering using SurfaceView / TextureView
- Fast startup with optimized buffering strategy

---

### 🌐 Streaming Support
- HLS (.m3u8)
- MPEG-DASH (.mpd)
- Progressive MP4 streaming
- Live streaming (HLS live)
- RTSP (device dependent)

---

### 🎮 Playback Controls
- Play / Pause / Stop
- Seek with frame-accurate seeking
- Playback speed control (0.25x → 2.0x+)
- Volume control
- Mute / Unmute
- Loop / Repeat playback
- Buffering state handling

---

### 🧩 Advanced Features
- Picture-in-Picture (PiP) mode support
- Fullscreen mode handling
- Custom overlay UI support from ActionScript 3
- Multiple audio track switching
- Subtitle track selection
- Native event dispatching (buffering, ready, progress, complete, error)

---

### 💬 Subtitle Support
- SRT (SubRip)
- WebVTT (.vtt)
- TTML / XML subtitles
- SSA / ASS (basic support)

---

### 🔊 Audio Support
- AAC / AAC-LC / HE-AAC
- MP3
- Opus
- Vorbis
- FLAC
- PCM / WAV
- AC3 / E-AC3 (device dependent)
- DTS (device dependent)
- TrueHD (limited support)

---

### 🎥 Video Codec Support
- H.264 / AVC (Baseline / Main / High Profile)
- H.265 / HEVC
- VP8
- VP9
- AV1 (Android 10+ / hardware dependent)
- MPEG-2 (device dependent)
- Dolby Vision (device dependent)
- HDR10 / HDR10+

---

### 📦 Container Formats
- MP4 / M4V
- MKV (Matroska)
- WebM
- MPEG-TS (.ts)
- MPEG-PS
- FLV (limited support)
- OGG
- AVI (device dependent)
- MOV (device dependent)

---

### 🔐 DRM Support
- Widevine DRM (L1 / L3)
- ClearKey DRM
- PlayReady (device dependent)

Powered by Android MediaDrm system integration.

---

### 📡 Event System
- onReady
- onPlay
- onPause
- onStop
- onBufferingStart / End
- onProgress
- onComplete
- onError
- onSeekComplete
- onTrackChanged

---

### 🖥️ Rendering Modes
- SurfaceView (high performance recommended)
- TextureView (UI overlay support)
- Secure Surface (DRM-protected playback)

---

### ⚙️ Performance
- Hardware accelerated decoding (MediaCodec)
- Low latency playback optimization
- Adaptive buffer control
- Efficient memory management
- Frame-accurate seeking support

---

## 📱 Platform Support
- Android 5.0+
- ARMv7 / ARM64
- Adobe AIR SDK 51+
- ActionScript 3 integration via ExtensionContext

---

## 🧑‍💻 Usage Example (ActionScript 3)

```actionscript
var player:MXVideo = MXVideo.getInstance();

player.init();
player.load("https://example.com/video.m3u8");
player.play();


---

⚠️ Notes

DRM-protected content may block screen capture or recording

Performance depends on device codec capabilities

Some formats (DTS / TrueHD / Dolby Vision) are device-specific

RTSP support varies across Android versions

ASS/SSA subtitles may have partial rendering support



---

🏗️ Built With

Android Media3 (ExoPlayer)

Kotlin / Java Native Development

Adobe AIR Native Extension (ANE)

ActionScript 3 Bridge Layer



---

📌 Summary

MXVideo ANE provides a production-ready native video engine for Adobe AIR applications, combining modern Android media capabilities with flexible ActionScript 3 control for advanced video streaming applications.