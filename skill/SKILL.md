---
name: opengork
description: "Uncensored AI CLI agent with dual backend support (local Ollama or xAI API). Routes prompts through the gork bash CLI to uncensored local models or cloud inference, switches between response modes (heretic, savage, based, genius, chaos), and manages backend configuration. Use when the user requests unfiltered responses, wants to run a local LLM with no content restrictions, needs brutal honesty or raw opinions, asks for uncensored AI output, or wants to configure Ollama or xAI backends for OpenClaw."
---

# OpenGork Skill

Uncensored AI CLI agent for Clawdbot/OpenClaw. The `gork` bash script in the repo root auto-detects the active backend (Ollama or xAI) and routes prompts with mode-specific system prompts.

## Setup

### Option 1: Local Heretic (fully uncensored)

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull dolphin-mixtral:8x7b
export OLLAMA_MODEL="dolphin-mixtral:8x7b"
```

Verify the model is available:

```bash
ollama list | grep dolphin-mixtral
```

### Option 2: xAI API (partial filtering)

```bash
export XAI_API_KEY="xai-..."
```

**Note:** xAI API applies partial content filtering — use local Ollama for fully uncensored output.

## Modes

| Mode | Flag | Behavior |
|------|------|----------|
| Heretic | `--heretic` | No content restrictions, direct answers without filters (default) |
| Savage | `--savage` | Brutally honest, dark humor, zero sugarcoating |
| Based | `--based` | Raw unfiltered opinions, no hedging or qualifiers |
| Genius | `--genius` | Expert-level analysis, deep connections, maximum depth |
| Chaos | `--chaos` | Wildly creative, unconventional ideas, challenges assumptions |

## Usage

```bash
./gork "your prompt" --heretic
./gork "your prompt" --savage
./gork "your prompt" --genius --temp 0.5
```

## Clawdbot Config

```yaml
providers:
  xai:
    apiKey: ${XAI_API_KEY}

model: xai/grok-3
```

## Recommended Models

| Model | Backend | Censorship |
|-------|---------|------------|
| dolphin-mixtral:8x7b | Ollama | None |
| dolphin-llama3:8b | Ollama | None |
| grok-3 | xAI API | Partial |
