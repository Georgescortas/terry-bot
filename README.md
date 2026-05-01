# Terry 👻

Personal AI assistant running 24/7 on a Hetzner VPS, reachable via Telegram.

Built on the [Moltis](https://moltis.dev) framework — Terry has a persistent personality, long-term memory, web search, browser automation, and voice support.

## What Terry can do

- Answer questions and hold conversations in French, English, or Lebanese Arabic
- Search the web and fetch/summarize pages
- Remember context across sessions via persistent memory
- Execute code (Python, Node.js, Go, Java, and more) in a sandboxed environment
- Browse the web with a headless browser for complex tasks
- Voice input via Groq Whisper STT

## Stack

- **Framework:** Moltis (self-hosted AI gateway)
- **Model:** Gemini 2.5 Flash
- **Channel:** Telegram
- **Infra:** Hetzner CX23 VPS (Ubuntu)
- **STT:** Groq Whisper

## Setup

1. Install Moltis on your server
2. Copy `moltis.example.toml` → `moltis.toml`
3. Fill in your API keys (Gemini, Telegram bot token, Groq)
4. Place your agent personality files in the `agents/` folder
5. Run `moltis gateway`

## Agent config

Terry's personality is defined in `agents/SOUL.md` and `agents/IDENTITY.md`. These files are loaded at startup and injected into the system prompt — edit them to change how Terry behaves.
