# 📐 Rutcon Clip Creator — System Architecture & Engineering Reference

> **Engineered & Developed by:** **Rutkay Şahin** ([GitHub](https://github.com/Leukess))

This document describes the internal architecture, data flow, quality-control safeguards, multi-platform publishing protocol, and 24/7 cloud operations of **Rutcon Clip Creator**.

---

## 1. High-Level Design Principles

1. **Creator-Owned & Local-First:** All OAuth2 credentials, API tokens, SQLite queues, and rendered media remain strictly on the creator's own workstation or private cloud VM — zero third-party SaaS lock-in.
2. **Analyze Before Downloading:** Long broadcasts (1–6 hours) are never downloaded in full. Highlight timestamps are computed from metadata, chat logs, or transcripts first, and only the exact selected windows (with small boundary padding) are fetched via `yt-dlp` / FFmpeg.
3. **Fail-Closed Quality Control:** Every automated clip must pass pre-download niche/language screening and post-transcription quality inspection before entering the publishing queue.
4. **Unified Desktop + Cloud Sync:** The Windows Desktop Studio (`ClipCreator.exe`) and the 24/7 Oracle Cloud headless service share the exact same Python codebase and synchronize live over SSH without double-producing content.

---

## 2. Production Pipeline Stages

### Stage A — Parallel Channel Radar & Pre-Filtering (`radar/monitor.py`, `scheduler/autopilot.py`)
- Each niche profile (`finance`, `tech`, `football`, `podcast`, `gaming`) maps to a language-locked pool of verified channels (`en` for global niches, `tr` for Turkish niches).
- Channels are scored dynamically (`cache/channel_scores.json`) using a 70% performance-weighted / 30% exploration split.
- Before any video is analyzed:
  - Previously processed video IDs (`used_videos.json` and `output/`) are skipped.
  - Creators already queued or published on the same calendar day are deprioritized (e.g., grouping related channels under normalized creator keys).
  - `check_video_niche_fit()` evaluates the channel name and video title against strict niche rules and blocklists to reject off-niche uploads immediately.

### Stage B — Highlight Discovery (`pipeline.py`, `analysis/`, `ai/viral_picker.py`)
- **Transcript Mode (YouTube):** Extracts time-coded transcripts without downloading video files and ranks candidate segments across four criteria: **Value (0–3)**, **Emotion (0–3)**, **Curiosity (0–3)**, and **Proof (0–3)**. If a niche-filtered video yields zero qualifying segments, the pipeline cleanly skips the video instead of falling back to low-signal heuristics.
- **Chat Hype Mode (Kick / Twitch):** Cleans bot/command noise (`cleaning.py`), computes rolling-window robust z-scores across message rate, unique users, hype lexicon/emotes, and spam waves (`scoring.py`), then detects non-overlapping highlight peaks (`peaks.py`) and attaches top viewer comments (`comments.py`).

### Stage C — Precision Trimming & Vertical Rendering (`media/`)
- **Buffered Section Download (`downloader.py`):** Downloads only the candidate window with `-4s` lead and `+5s` tail padding.
- **Speech-to-Text & Sentence Snap (`subtitles.py`):** Transcribes the segment with word-level timestamps (`faster-whisper` or Groq `whisper-large-v3-turbo`), snaps start/end timestamps to clean sentence boundaries, and refines topic boundaries so clips begin on a cold-open statement and end cleanly on the payoff.
- **Karaoke Subtitle Generation:** Produces `.ass` karaoke subtitles with word-level highlight colors (`&H18FC53&` Neon Green, `&H3BC8FF&` Gold, `&HFFF500&` Cyan) and Turkish casing rules.
- **9:16 Video Composition (`renderer.py`, `face_detector.py`):** Renders `1080×1920` MP4 output using `h264_nvenc` (when GPU is available) or `libx264` with automatic layout selection (`blur`, `split`, `crop`), EBU R128 loudness normalization, top 3.5-second hook banner, closing takeaway banner, credit tag, and animated retention bar.

### Stage D — Fail-Closed Quality Control Gatekeeper (`ai/viral_picker.py`)
- Reads only the verified spoken transcript from the clip's metadata card (`_extract_transcript_from_info_txt`).
- Enforces:
  1. **Minimum Spoken Density:** Rejects near-silent or music-only clips.
  2. **Sentence Completeness:** Rejects clips beginning with orphan continuation markers or ending on dangling conjunctions.
  3. **Language Alignment:** Rejects mismatched audio languages (e.g., Turkish speech routed to an English global channel).
  4. **Niche & Retention Audit:** Rejects intros, panelist greetings, off-niche topics, or clips scoring below `7/10`.
- Rejected clips are immediately deleted from disk and logged without entering the queue.

### Stage E — Platform-Native Copy & Metadata (`ai/copywriter.py`)
- Generates grounded, high-CTR metadata tailored to each platform:
  - **YouTube Shorts:** Concise curiosity/conflict title (`<= 68 chars + #shorts`), clean of `| ChannelName` suffixes, paired with editorial description and hashtags.
  - **TikTok / Instagram Reels / Facebook Reels:** Platform-native hook captions, debate CTA questions, and clean hashtag sets (`#shorts` stripped automatically).
  - **On-Screen Hook:** Clean, Turkish-aware ALL-CAPS 2–5 word banner text.

### Stage F — Persistent Queue, Warm-Up & 4-Platform Publishing (`scheduler/`, `publish/`)
- **SQLite Queue (`queue_db.py`):** Tracks every job through `pending_approval → queued → uploading → published | failed` with deterministic `source_key` deduplication.
- **Warm-Up & Prime-Time Scheduler (`compute_next_slot`):** Respects per-profile warm-up daily limits and distributes clips across profile-specific prime hours with randomized ±15 minute jitter.
- **Multi-Platform Orchestrator (`orchestrator.py`):**
  - Uploads directly to **YouTube Data API v3** (with per-day quota guard and optional pinned/first comment CTA).
  - Publishes to **TikTok Content Posting API** via OAuth2 PKCE tokens.
  - Stages media transiently to **Cloudflare R2** (`r2_storage.py`) to obtain HTTPS media URLs required by **Instagram Graph API** and **Facebook Graph API**, then cleans up staged objects.
- **Resilience:** Automatic exponential backoff retries (10 min → 30 min) and recovery for uploads stuck longer than 30 minutes.

---

## 3. Operations, Telemetry & Remote Control

| Component | Responsibility |
| :--- | :--- |
| `headless.py` | Orchestrates `SchedulerWorker`, `AutopilotProducer`, `TelegramBotController`, and periodic maintenance loop on Linux servers. |
| `bot/telegram_bot.py` | Provides `/durum`, `/kuyruk`, `/otopilot`, `/uret`, `/rapor`, inline **Publish Now / Delete** controls, and push notifications. |
| `scheduler/health.py` | Monitors disk space, Meta/OAuth token expiry, throttles duplicate error alerts, and builds the 22:00 daily digest report. |
| `utils_cleanup.py` | Runs every 6 hours to purge raw cache segments and aged published media beyond the 48-hour retention window. |
| `gui/remote_oracle.py` | Live SSH telemetry bridge connecting Windows `ClipCreator.exe` directly to the Oracle Cloud `systemd` service and queue database. |

---

## 4. Verification & Automated Testing

The repository includes a `pytest` suite (`tests/`) covering:
- Chat cleaning, hype scoring, peak detection, and report generation
- YouTube transcript extraction and metadata parsing
- Story Diamond scoring and topic boundary refinement
- Pre-download niche filters, fail-closed QC gatekeeper, language guards, and title sanitization
- Multi-platform caption formatting and `#shorts` hygiene
- Autopilot end-to-end cycle, SQLite warm-up scheduling, Telegram bot commands, health alerts, and Studio↔Oracle sync

---

<div align="center">
  <sub>Authored and engineered by <b>Rutkay Şahin</b> (<a href="https://github.com/Leukess">@Leukess</a>)</sub>
</div>
