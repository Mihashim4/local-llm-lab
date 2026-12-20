# Local LLM Lab

A small, honest record of running open-source language models locally with Ollama, the laptop used for them, and separate AI coding assistants. This is a setup and model-inventory project, not a fine-tuning or performance-optimization claim.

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

## AI assistants and coding tools

These are separate from the locally installed Ollama models:

| Tool | Configuration / notes |
| --- | --- |
| **GitHub Copilot CLI** | Used to inspect the local inventory and help write this README. This CLI session uses Auto mode, which selects the underlying model dynamically; a specific model ID is not pinned here. |
| **Claude Code** | Installed, version `2.1.353`. Uses an API from `freeai.com` (per user note). Local `~/.claude/settings.json` sets `ANTHROPIC_BASE_URL` to `http://127.0.0.1:3080` with default Opus/Sonnet/Haiku model `auto/coding:free`. |
| **OpenCode** | Installed, version `1.19.6`. Uses the Ollama API (per user note; `~/.config/opencode/opencode.jsonc` currently only contains `$schema`). |
| **Antigravity CLI (`agy`)** | Installed, version `1.6.1`. Used to re-check the local inventory and update this README. Active model in this session: **Gemini Helium (High)**. |

These assistants are not counted as locally installed models. Except where noted above, their exact active model/provider configuration should not be inferred from the tool names or versions.

### Previously used

- **Hermes Agent** — previously used with the Ollama API (per user note; not found on `PATH` or standard user directories on 2026-12-20).

## Scope

This repository documents the local setup, hardware, and commands for trying the listed models. It does not claim model training, fine-tuning, custom optimization, or measured inference performance.