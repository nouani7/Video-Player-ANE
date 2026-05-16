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

## 🎮 Playback Controls
- Play / Pause / Stop
- Seek with frame-accurate seeking
- Playback speed control (0.25x → 2.0x+)
- Volume control
- Mute / Unmute
- Loop / Repeat playback
- Buffering state handling

---

## 🧩 Advanced Features
- Picture-in-Picture (PiP) mode support
- Fullscreen mode handling
- Custom overlay UI support from ActionScript 3
- Multiple audio track switching
- Subtitle track selection
- Native event dispatching (buffering, ready, progress, complete, error)

---

## 📦 Supported Container Formats
- MP4 (.mp4, .m4v)
- Matroska (.mkv)
- WebM (.webm)
- MPEG-TS (.ts, .m2ts)
- MPEG-PS (.mpg, .mpeg)
- Ogg (.ogg, .opus)
- FLV (.flv) *(limited support)*
- 3GP (.3gp)
- AAC raw streams (.aac, .adts)
- MP3 (.mp3)
- WAV (.wav)
- FLAC (.flac)

---

## 🎥 Supported Video Codecs
- H.264 / AVC
- H.265 / HEVC
- VP8
- VP9
- AV1 *(Android 10+ / hardware dependent)*
- MPEG-2 *(device dependent)*
- Dolby Vision *(device dependent)*
- HDR10 / HDR10+

---

## 🔊 Supported Audio Codecs
- AAC (LC / HE-AAC)
- MP3
- Opus
- Vorbis
- FLAC
- PCM (WAV)
- AC3 *(device dependent)*
- E-AC3 (Dolby Digital Plus)
- DTS *(limited / device dependent)*
- TrueHD *(very limited support)*
- ALAC *(device dependent)*
- AMR-NB / AMR-WB

---

## 🌐 Streaming Protocols
- HLS (.m3u8)
- MPEG-DASH (.mpd)
- SmoothStreaming
- Progressive HTTP streaming
- RTSP *(device / version dependent)*

---

## 🔐 DRM Support
- Widevine DRM
- PlayReady
- ClearKey

---

## 💬 Subtitle Formats
- SRT (SubRip)
- WebVTT
- TTML / XML
- SSA / ASS *(partial support)*
- CEA-608
- CEA-708

---

## 📡 Event System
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

## 🖥️ Rendering Modes
- SurfaceView *(recommended for performance)*
- TextureView *(for UI overlays)*
- Secure Surface *(DRM-protected playback)*

---

## ⚙️ Performance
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

📌 Summary

MXVideo ANE provides a production-ready native video engine for Adobe AIR applications, combining modern Android media capabilities with flexible ActionScript 3 control for advanced video streaming applications.