---
name: opengork
description: "Uncensored AI agent CLI that routes prompts to local Ollama models or xAI cloud API. Use when the user wants unfiltered responses, uncensored AI output, local LLM inference, brutal code reviews, raw opinions, or creative brainstorming without content restrictions. Supports five personality modes: heretic (no filters), savage (brutal honesty), based (raw opinions), genius (expert analysis), chaos (wild creativity). Requires bash, curl, jq, and either Ollama or an xAI API key."
---

# OpenGork Skill

Uncensored AI agent CLI for OpenClaw. Routes prompts to a local Ollama model (100% uncensored) or the xAI API (partial filtering) and returns responses in one of five personality modes.

## Setup

### 1. Clone and verify

```bash
git clone https://github.com/erenjugs/OpenGork.git
cd OpenGork
chmod +x gork
./gork --help
```

### 2. Choose a backend

**Local Ollama (fully uncensored):**

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull dolphin-mixtral:8x7b
export OLLAMA_MODEL="dolphin-mixtral:8x7b"
ollama list  # verify model is available
```

**xAI API (partial filtering):**

```bash
export XAI_API_KEY="xai-..."  # get key from console.x.ai
```

### 3. Verify the backend works

```bash
./gork "Hello, test"  # should return a response
```

## Modes

| Mode | Flag | Behaviour |
|------|------|-----------|
| heretic | `--heretic` | No content restrictions, answers everything directly (default) |
| savage | `--savage` | Brutally honest feedback, dark humour, zero sugarcoating |
| based | `--based` | Raw unfiltered opinions, no hedging or qualifiers |
| genius | `--genius` | Expert-level analysis, deep reasoning, maximum depth |
| chaos | `--chaos` | Maximum creativity, unconventional ideas, wild solutions |

## Usage

```bash
./gork "What do you really think about AI regulation?" --heretic
./gork "Roast this startup idea" --savage
./gork "Give me your unfiltered take on microservices" --based
./gork "Explain quantum computing" --genius
./gork "Invent a new programming paradigm" --chaos

# Pipe input for code review or analysis
cat mycode.py | ./gork "Review this code" --savage
git diff | ./gork "Analyze these changes" --genius
```

## Options

```
-m, --mode MODE     Set personality mode
-M, --model MODEL   Override model name
-t, --temp FLOAT    Temperature 0.0-2.0 (default: 0.9)
-l, --local         Force local Ollama backend
-v, --version       Show version
-h, --help          Show help
```

## Recommended Models

| Model | Backend | Size | Censorship |
|-------|---------|------|------------|
| dolphin-mixtral:8x7b | Ollama | 26 GB | None |
| dolphin-llama3:8b | Ollama | 4.7 GB | None |
| grok-3 | xAI API | Cloud | Partial |
