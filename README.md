# 🎬 Rutcon Clip Creator — Autonomous Short-Form Video Production & Distribution Platform

> **Author & Engineer:** **Rutkay Şahin** ([GitHub](https://github.com/Leukess) · [LinkedIn](https://www.linkedin.com/in/rutkay-%C5%9Fahin-0a9b7b339/))  
> **Documentation Portal:** [leukess.github.io/rutcon-clip-creator-docs](https://leukess.github.io/rutcon-clip-creator-docs/)  
> **Supported Sources:** YouTube (Videos & Live Streams), Kick (Live & VOD), Twitch (Live & VOD), Local Media (`MP4` / `chat.json`)  
> **Publishing Targets:** YouTube Shorts · TikTok · Instagram Reels · Facebook Reels  
> **Deployment Modes:** Windows Desktop Studio (`PyWebView` / `ClipCreator.exe`) + 24/7 Headless Linux Cloud Service (`systemd` + Telegram Control)

**Rutcon Clip Creator** is an end-to-end short-form video production, rendering, quality-control, and multi-platform distribution system designed and engineered by **Rutkay Şahin**. Built in Python with FFmpeg hardware/software encoding, Whisper speech-to-text transcription, SQLite persistent scheduling, and a live Desktop-to-Cloud SSH bridge, it transforms long-form broadcasts and videos into publication-ready **9:16 (1080×1920)** vertical clips and distributes them across four social platforms on a 24/7 schedule.

---

## 🎯 Project Vision & Core Purpose

Modern short-form creators and multi-niche media networks face four major bottlenecks:
1. **Manual Highlight Discovery:** Scrubbing through 2–6 hour livestreams and long-form videos to find complete, high-retention moments.
2. **Repetitive Vertical Editing:** Reframing 16:9 footage into 9:16 vertical layouts, normalizing audio loudness, synchronizing word-level captions, and adding opening hook banners.
3. **Quality & Niche Drift:** Ensuring every clip matches its target channel's niche and language, starts on a clean sentence, ends on a complete thought, and carries an accurate, high-CTR title.
4. **Fragmented Multi-Platform Distribution:** Managing separate uploads, captions, hashtags, warm-up quotas, and prime-time posting windows across YouTube Shorts, TikTok, Instagram Reels, and Facebook Reels.

**Rutcon Clip Creator** solves all four inside a single, creator-owned architecture that runs both as a **Windows Desktop Studio** and as a **24/7 autonomous Linux server** controlled remotely via Telegram.

---

## 🏗️ System Architecture & End-to-End Pipeline

```mermaid
flowchart LR
    A["Channel Radar\n(YouTube / Kick / Twitch)"] --> B["Pre-Download Niche &\nLanguage Filter"]
    B --> C["Highlight & Boundary\nAnalysis"]
    C --> D["Section Download &\nWhisper Transcription"]
    D --> E["Sentence Snap &\nTopic Trimming"]
    E --> F["9:16 Vertical Render\n(FFmpeg NVENC / x264)"]
    F --> G["Fail-Closed Quality\nControl Gatekeeper"]
    G -->|Pass| H["Platform-Native\nMetadata & Hooks"]
    G -->|Reject| X["Auto-Discard Clip"]
    H --> I["SQLite Prime-Time\nWarm-Up Queue"]
    I --> J["4-Platform Publisher\n(YT / TT / IG / FB)"]
    J --> K["Telegram Telemetry &\nDaily Digest"]
```

For a complete module-by-module engineering breakdown, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## ✨ Core Capabilities & Features

### 1. Multi-Source Discovery & Channel Radar
- **Unified Input Pipeline:** Accepts YouTube videos/streams, Kick live/VOD links, Twitch live/VOD links, or local `MP4` files.
- **Parallel Channel Radar (`src/clipcreator/radar/`):** Continuously scans curated and user-tracked channels across multiple niches (Finance, Tech, Football, Podcast, Gaming) with performance-weighted source selection.
- **Pre-Download Niche & Language Shield:** Filters out off-niche uploads (such as food vlogs on sports channels or unrelated IRL streams on gaming channels) and enforces strict language separation between English global profiles and Turkish regional profiles before downloading media.
- **Same-Day Creator Deduplication:** Prevents publishing back-to-back clips from the same creator or podcast network within the same day.

### 2. Highlight Detection & Precision Trimming
- **Transcript-Aware Moment Selection (`src/clipcreator/ai/viral_picker.py`):** Evaluates long-form video transcripts using a 4-pillar scoring matrix (Value, Emotion, Curiosity, Proof) to locate self-contained, cold-open moments with clear payoffs.
- **Signal & Chat Hype Engine (`src/clipcreator/analysis/`):** Computes adaptive baseline z-scores over live chat velocity, unique chatter spikes, emote/hype density, and copy-paste bursts for Kick/Twitch broadcasts.
- **Smart Sentence Snap & Topic Boundary Trimming (`src/clipcreator/media/subtitles.py`):** Pads raw downloads (`-4s` / `+5s`) and snaps clip boundaries to clean sentence starts and endings so speech is never clipped mid-word or mid-thought.

### 3. Vertical 9:16 Rendering Engine (`src/clipcreator/media/renderer.py`)
- **Hardware & CPU Encoding:** Supports NVIDIA `h264_nvenc` GPU acceleration on Windows workstations and optimized `libx264` encoding on ARM/Linux cloud servers.
- **Adaptive Layouts:** Automatic layout selection (`auto`) supporting blurred background (`blur`), face/camera + gameplay (`split`), and centered speaker framing (`crop`), assisted by face detection (`face_detector.py`).
- **Word-Level Karaoke Subtitles:** Synchronized word-by-word highlighting (Neon Green, Neon Gold, Neon Cyan) with full Turkish `İ/ı` character support, powered by local `faster-whisper` or cloud `whisper-large-v3-turbo`.
- **Retention & Branding Polish:** Animated bottom retention progress bar, 3.5-second top hook banner, closing takeaway/CTA overlay, EBU R128 loudness normalization, and source credit watermark.

### 4. Fail-Closed Quality Control (QC) Gatekeeper
- **Post-Transcription Audit:** Every rendered clip is verified against its actual Whisper spoken transcript before entering the publishing queue.
- **Automatic Rejection Rules:** Automatically discards clips that fail niche alignment, mismatch the channel's target language, contain fewer than the minimum spoken word threshold, start mid-context, end on dangling conjunctions, or score below the quality threshold.
- **Fail-Closed Safety:** If quality verification cannot be completed due to a transient error, the clip is safely rejected rather than published unchecked.

### 5. Multi-Platform Publishing, Warm-Up & Quota Protection (`src/clipcreator/publish/`, `src/clipcreator/scheduler/`)
- **4-Platform Direct OAuth2 Integration:**
  - **YouTube Data API v3:** Automated Shorts upload, category/privacy management, first-comment CTA posting, daily quota guard, and channel analytics.
  - **TikTok Content Posting & Display APIs:** PKCE OAuth2 flow, direct/inbox publishing, and live creator metrics.
  - **Instagram Graph API (Meta) + Cloudflare R2:** Temporary R2 object staging for reliable Reels container creation and publishing.
  - **Facebook Graph API (Meta) + Cloudflare R2:** Automated Facebook Reels publishing with page token management.
- **Platform-Native Copy Formatting:** Generates tailored titles, hooks, captions, debate CTAs, and hashtags per platform (stripping `#shorts` from TikTok/Instagram/Facebook and removing ugly `| ChannelName` suffixes).
- **Persistent SQLite Queue & Warm-Up Engine (`queue_db.py`, `worker.py`):** Enforces gradual daily warm-up limits, prime-time scheduling windows with randomized ±15 min jitter, duplicate protection, exponential retry backoff, and stuck-upload recovery.

### 6. Dual-Mode Operation: Windows Desktop Studio + 24/7 Cloud Automation
- **Windows Desktop Studio (`src/clipcreator/gui/`, `ClipCreator.exe`):** Native desktop UI built on `PyWebView` / WebView2 for manual clip creation, instant cached re-rendering, profile/credential setup, and live remote monitoring.
- **Live Studio ↔ Cloud SSH Bridge (`remote_oracle.py`):** Lets the Windows Studio inspect live queue state, logs, and service health on the remote Linux server and start/stop/approve/delete jobs with one click.
- **24/7 Headless Server (`headless.py`, `deploy/`):** Runs continuously as a `systemd` service (`rutcon-autopilot.service`) on Oracle Cloud ARM Ubuntu instances with automatic disk cleanup (48-hour retention), token expiry checks, and error alert throttling (`health.py`).
- **Telegram Remote Control Bot (`bot/telegram_bot.py`):** Full mobile management via `/durum`, `/kuyruk`, `/otopilot`, `/uret`, `/rapor`, inline **Publish Now / Delete** buttons, real-time critical alerts, and automated 22:00 daily digest reports.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Language** | Python 3.11 / 3.12 |
| **Video & Audio Processing** | FFmpeg (`h264_nvenc`, `libx264`, EBU R128 loudness normalization), `yt-dlp`, OpenCV/Face Detection |
| **Speech-to-Text & Subtitles** | `faster-whisper`, Groq Whisper (`whisper-large-v3-turbo`), ASS/SSA Karaoke Subtitle Renderer |
| **Desktop Interface** | `PyWebView` (Edge WebView2), HTML5/CSS3/Vanilla JS, PyInstaller (`ClipCreator.exe` launcher) |
| **Persistence & Storage** | SQLite (`publish_queue.db`), JSON profile/state stores, Cloudflare R2 (S3-compatible media bridge) |
| **Platform Integrations** | YouTube Data API v3, TikTok Content Posting & Display APIs, Meta Graph API (Instagram & Facebook Reels), Telegram Bot API |
| **Cloud & Operations** | Oracle Cloud Always Free (Ubuntu ARM64), `systemd`, OpenSSH live telemetry bridge, `pytest` (56 unit tests) |

---

## 📁 Project Structure

```text
rutcon-clip-creator/
├── config.yaml                  # Analysis, clip duration, 9:16 render, subtitle & filter defaults
├── launcher.py                  # Windows ClipCreator.exe launcher entrypoint
├── requirements.txt             # Desktop workstation dependencies
├── requirements-server.txt      # Lightweight 24/7 Linux server dependencies
├── deploy/                      # Oracle Cloud setup script, systemd unit & deployment guide
├── docs/                        # Project documentation & GitHub Pages portal
│   ├── ARCHITECTURE.md          # Detailed system & module architecture guide
│   ├── index.html               # Public project overview page
│   ├── privacy.html             # Privacy policy
│   └── terms.html               # Terms of service
├── src/clipcreator/
│   ├── ai/                      # Transcript moment picker, QC gatekeeper & copywriter
│   ├── analysis/                # Chat cleaning, hype scoring, peak detection & reporting
│   ├── bot/                     # 24/7 Telegram remote control & notifications
│   ├── chat/                    # Live Kick & Twitch chat listeners
│   ├── gui/                     # Desktop Studio API, WebView app & Oracle SSH bridge
│   ├── media/                   # Downloader, face detector, 9:16 renderer, subtitles & voiceover
│   ├── profiles/                # Multi-niche profile & credential manager
│   ├── publish/                 # YouTube, TikTok, Instagram, Facebook uploaders & R2 storage
│   ├── radar/                   # Channel catalog & parallel upload/live monitor
│   ├── scheduler/               # Autopilot producer, SQLite queue, worker & health telemetry
│   ├── sources/                 # Kick, Twitch, YouTube & local media resolvers
│   ├── headless.py              # 24/7 headless cloud runner
│   ├── live.py                  # Live stream capture & rolling clip pipeline
│   └── pipeline.py              # Core VOD analysis & rendering orchestration
└── tests/                       # Automated pytest suite (56 tests)
```

---

## 🚀 Installation & Usage

### Desktop Studio (Windows)
```powershell
git clone https://github.com/Leukess/rutcon-clip-creator.git
cd rutcon-clip-creator
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m clipcreator.gui.app
```

### CLI Mode
```cmd
run.bat clip "https://kick.com/channel/videos/uuid" --top 10
run.bat analyze "https://www.youtube.com/watch?v=VIDEO_ID"
run.bat live "https://kick.com/channel"
```

### 24/7 Headless Cloud Server (Ubuntu / Oracle Cloud)
See [deploy/README_ORACLE.md](deploy/README_ORACLE.md) for the complete one-command `systemd` setup and Telegram configuration.

### Running Tests
```powershell
$env:PYTHONPATH="src"
pytest -q
```

---

## 📄 Documentation & Legal

- [System Architecture & Module Guide](docs/ARCHITECTURE.md)
- [Cloud 24/7 Deployment Guide](deploy/README_ORACLE.md)
- [Project Overview Portal](https://leukess.github.io/rutcon-clip-creator-docs/)
- [Privacy Policy](https://leukess.github.io/rutcon-clip-creator-docs/privacy.html)
- [Terms of Service](https://leukess.github.io/rutcon-clip-creator-docs/terms.html)

---

<div align="center">
  <sub>Designed, engineered, and maintained by <b>Rutkay Şahin</b> (<a href="https://github.com/Leukess">@Leukess</a>)</sub>
</div>
