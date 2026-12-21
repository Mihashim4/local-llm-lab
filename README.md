# Local LLM Lab

A small, honest record of running open-source language models locally with Ollama and Magnitude, the laptop used for them, separate AI coding assistants, and how Antigravity CLI is used to produce and upload videos. This is a setup, inventory, and workflow project, not a fine-tuning or performance-optimization claim.

## Laptop hardware

System information checked on 2026-12-20:

| Component | Specification |
| --- | --- |
| Laptop | ASUS V16 (V3607VM) |
| CPU | Intel Core 7 240H (10 cores / 16 logical processors) |
| System memory | 16 GB DDR5-5600 (15.6 GiB reported by Windows) |
| Discrete GPU | NVIDIA GeForce RTX 5060 Laptop GPU (8,151 MiB / about 8 GiB VRAM) |
| Integrated GPU | Intel Graphics |
| Operating system | Windows 11 Pro for Workstations, 64-bit |

The Ollama model sizes below are on-disk sizes, not estimates of runtime memory use. In particular, the 27B model may need CPU/RAM offload because its reported file size is larger than the laptop's reported system memory and its GPU has about 8 GiB VRAM. Actual fit and speed depend on quantization, context length, and Ollama's placement; no benchmark or performance claim is made here. `ollama ps` can show how a running model is currently placed.

## Local setup

Ollama (`0.40.24`, checked on 2026-12-20) is installed on Windows. Check the installed model inventory and Ollama version:

```powershell
ollama --version
ollama list
```

Run an installed model in the terminal:

```powershell
ollama run qwen3.8:27b
```

Or:

```powershell
ollama run nemotron-3-nano:4b-q8_0
```

To install either model on another machine, install Ollama from [ollama.com](https://ollama.com/) and run the matching command. Ollama will download the model if it is not already present. Check the model page and your machine's available memory before downloading.

## Ollama models installed

Inventory checked on 2026-12-20 using `ollama list`:

| Model tag | Reported on-disk size |
| --- | ---: |
| `qwen3.8:27b` | 17 GB |
| `nemotron-3-nano:4b-q8_0` | 4.2 GB |

This is a point-in-time inventory; the installed list may change. These are models available through Ollama on this machine. No fine-tuning, benchmarking, or inference optimization is claimed here.

## Magnitude

Magnitude (`0.3.44`, desktop app + CLI, checked on 2026-12-20) is also installed and running locally at `http://127.0.0.1:10100` (`Owner: Desktop`, `Runtime: Ready`). Check its status and installed models:

```powershell
magnitude --version
magnitude status
magnitude models list --all
```

Downloaded model reported by `magnitude models list`:

| Model | Quant | Size | Reported speed | Context | Status |
| --- | --- | ---: | --- | --- | --- |
| **Mistral 5 Nano 95B** | `2-bit magnitudedev IQ2_XXS` | 33.1 GB | `~10 tok/s` | `32K of 1M` | `Ready` (active model) |

Model ID:

```text
hf:magnitudedev/NemoChonk-Nano-95B-A7B-Preview-GGUF/IQ2_XXS/NemoChonk-Nano-95B-A7B-Preview-IQ2_XXS.gguf
```

The `~10 tok/s` value above is the figure reported by `magnitude models list`, not an independent benchmark run here.

Magnitude also lists the two Ollama models on this machine:

- `qwen3.8:27b` (`4-bit Q4_K_M`, 17.7 GB reported by Magnitude): `Doesn't fit - needs 12 GB more, even at 32K`.
- `nemotron-3-nano:4b-q8_0`: cannot run in Magnitude (no `nemotron_h` kernels, unsupported tokenizer/parts, unreadable chat template).

`magnitude connections list` reports `OpenCode` and `Claude Code` as installed (`Disconnected`), and `Hermes` as `Not installed`.

## AI assistants and coding tools

These are separate from the locally installed Ollama models:

| Tool | Configuration / notes |
| --- | --- |
| **GitHub Copilot CLI** | Used to inspect the local inventory and help write this README. This CLI session uses Auto mode, which selects the underlying model dynamically; a specific model ID is not pinned here. |
| **Claude Code** | Installed, version `2.1.353`. Uses an API from `freeai.com` (per user note). Local `~/.claude/settings.json` sets `ANTHROPIC_BASE_URL` to `http://127.0.0.1:3080` with default Opus/Sonnet/Haiku model `auto/coding:free`. |
| **OpenCode** | Installed, version `1.19.6`. Uses the Ollama API (per user note; `~/.config/opencode/opencode.jsonc` currently only contains `$schema`). |
| **Antigravity CLI (`agy`)** | Installed, version `1.6.1`. Used to re-check the local inventory, update this README, and run local video creation and publishing workflows via custom skills (see below). Active model in this session: **Gemini Helium (High)**. |

These assistants are not counted as locally installed models. Except where noted above, their exact active model/provider configuration should not be inferred from the tool names or versions.

### Previously used

- **Hermes Agent** — previously used with the Ollama API (per user note; not found on `PATH` or standard user directories on 2026-12-20).

## Video creation and publishing workflow

Antigravity CLI (`agy`) is also used with four local skills under `~/.gemini/config/skills/` to turn scripts into narrated Tamil tech videos (with English subtitles) and upload them to YouTube (`@mihashim4`) and Instagram Reels directly from this laptop.

### Installed media and upload stack

Versions checked on 2026-12-21:

| Component | Version / notes |
| --- | --- |
| FFmpeg (`ffmpeg` / `ffprobe`) | `9.1-full_build` (Gyan build; supports `libx264` and NVIDIA `h264_nvenc`) |
| Python | `3.12.10` |
| `moviepy` / `pillow` | `2.2.1` / `11.3.0` |
| `edge-tts` | `7.4.2` (cloud neural TTS + SRT fallback) |
| `faster-whisper` | `1.2.1` (local Whisper STT + SRT captions) |
| `google-api-python-client` / `google-auth-oauthlib` | `2.204.1` / `1.6.0` (YouTube Data API v3) |
| `requests` | `2.34.2` (Meta Graph API resumable Reels upload) |
| `IndicF5` (`ai4bharat/IndicF5`) | Local Tamil voice cloning, configured in an isolated venv (`~/.venvs/indicf5`, CUDA + `Vocos` + `DiT` via `safetensors`, per local skill notes) |

### Pipeline overview

```mermaid
flowchart LR
    A["Script (scenes.json): Tamil narration + English SRT"] --> B["Voiceover: IndicF5 (local GPU) or edge-tts"]
    B --> C["Render and assemble: FFmpeg / MoviePy / Pillow"]
    C --> D["Verify: ffprobe + frame check"]
    D --> E["YouTube Data API v3: upload_youtube.py (private first)"]
    D --> F["Meta Instagram Graph API: upload_reel.py (resumable 9:16)"]
```

### Local skills used

1. **`voice-tts-stt`**
   - **Local Tamil voiceover (`generate_indicf5.py` / `generate_indicf5_batch.py`)**: Synthesizes narration in a local reference voice using `ai4bharat/IndicF5`. Because `IndicF5` skips raw ASCII digits (`0-9`) and Latin letters (`A-Z`) inside Tamil text, numbers and tech abbreviations are written phonetically in Tamil script (for example, `5060` → `ஃபிஃப்டி சிக்ஸ்டி`, `8 GB` → `எயிட் ஜிபி`).
   - **Cloud TTS + captions (`tts_edge.py`)**: Fast alternative via `edge-tts` that generates both MP3 audio and timed `.srt` subtitles.
   - **Transcription (`stt_whisper.py`)**: Local `faster-whisper` speech-to-text exporting `.txt`, `.srt`, and timestamped `.json`.

2. **`video-studio`**
   - Edits, trims, joins, normalizes audio (`loudnorm=I=-14:TP=-1.5:LRA=11` for YouTube), burns in SRT subtitles, extracts thumbnails, and encodes MP4 outputs (`1920x1080` landscape for YouTube, `1080x1920` vertical for Shorts/Reels, H.264 `yuv420p` + AAC + `-movflags +faststart`).
   - Uses `h264_nvenc` on the RTX 5060 when speed matters, or `libx264` for wide compatibility, and verifies every output with `ffprobe` (duration, resolution, pixel format, audio stream).
   - Includes `make_video.py` for quick image + audio + SRT assembly, while tutorials and Shorts prefer dynamic visuals / animated terminal captures with `xfade` transitions over static slides.

3. **`youtube-auto-publisher`**
   - Uploads videos via the official **YouTube Data API v3** (`upload_youtube.py`) using a Desktop OAuth 2.0 client and resumable 8 MB upload chunks, attaching title, description, tags, category ID, optional thumbnail, and optional `--publish-at` scheduling.
   - Defaults to `--privacy private` so every upload can be reviewed in YouTube Studio before switching to `unlisted` or `public`.
   - OAuth credentials live locally at `~/.config/youtube-uploader/client_secrets.json` and `token.json` (never committed to Git).

4. **`instagram-auto-publisher`**
   - Cross-posts local `9:16` MP4 Reels directly to an Instagram Professional account via Meta's official **resumable upload flow** (`upload_reel.py`: `upload_type=resumable` → `rupload.facebook.com`, Graph API `v21.0` default) — no public MP4 URL or cloud bucket is required.
   - Supports `--dry-run` validation before posting and pulls per-Reel metrics (`reach`, `likes`, `comments`, `shares`, `saved`, `ig_reels_avg_watch_time`, `ig_reels_video_view_total_time`) via `ig_insights.py`.
   - Because Meta's Graph API publishes immediately (no native `publishAt` parameter), scheduled posts are triggered externally via Windows Task Scheduler or Antigravity's `/schedule`.
   - Credentials live locally at `~/.config/instagram-uploader/config.json` (never committed to Git).

### Example local projects produced

Folder summary checked on 2026-12-21 (media files and scripts stay local and are not committed here):

- `LocalLLMLab_Sample/` — sample renders testing cloned Tamil voiceover and spoken-number fixes.
- `GitHubSeries/` — 3 episodes (`ep01`–`ep03`) covering free/open-source GitHub tools, AI coding stacks, and repos, with paired English `.srt` captions and thumbnails.
- `Remakes/` — 5 short/explainer remakes (`remake01`–`remake05`) covering quantization, RAM vs. VRAM, external HDDs, offline AI, and running large models on 8 GB VRAM.

### Credentials and privacy

No API keys, OAuth secrets (`client_secrets.json`, `token.json`), Meta access tokens (`config.json`), Hugging Face tokens, reference voice recordings, or rendered MP4 files are stored in this repository.

## Scope

This repository documents the local setup, hardware, model run commands, and the Antigravity video creation and upload workflow. It does not claim model training, fine-tuning, custom optimization, or measured inference performance.