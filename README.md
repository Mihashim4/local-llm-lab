# Local LLM Lab

A small, honest record of running open-source language models locally with Ollama, plus the AI coding assistants available on my Windows machine. This is a setup and model-inventory project, not a fine-tuning or performance-optimization claim.

## Local setup

Ollama is installed on Windows. Check the installed model inventory and Ollama version:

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

To install either model on another machine, install Ollama from [ollama.com](https://ollama.com/) and run the matching command. Ollama will download the model if it is not already present. Model availability and hardware requirements can vary; check the model page and your machine before downloading.

## Ollama models installed

Inventory checked on 2026-12-20 using `ollama list`:

| Model tag | Reported size |
| --- | ---: |
| `qwen3.8:27b` | 17 GB |
| `nemotron-3-nano:4b-q8_0` | 4.2 GB |

This is a point-in-time inventory; the installed list may change. These are models available through Ollama on this machine. No fine-tuning, benchmarking, or inference optimization is claimed here.

## AI assistants and coding tools

These tools are separate from the locally installed Ollama models:

- **GitHub Copilot CLI** — used to inspect the local Ollama inventory and help write this documentation. It is an assistant, not a model installed through Ollama.
- **Claude Code** — installed command-line coding assistant; version `2.1.353` when checked.
- **OpenCode** — installed command-line coding assistant; version `1.19.6` when checked.

The assistant tools' underlying model providers/configurations are not inferred here, and they are not counted as locally installed models.

## Scope

This repository documents the local setup and commands for trying the listed models. It does not claim model training, fine-tuning, custom optimization, or measured inference performance.