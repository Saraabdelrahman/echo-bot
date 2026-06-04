# Echo Bot 🔊

A bilingual (Arabic/English) Telegram bot that transcribes voice messages and summarizes them using OpenClaw + Groq Whisper.

## What It Does

Send a voice message → get a full transcription + bullet-point summary.

- 🎙️ Voice → Text (Groq Whisper)
- 📋 Auto summarization
- 🌍 Arabic & English support
- ⚡ Fast, no fluff

---

## Requirements

- [OpenClaw](https://openclaw.ai) installed
- A Telegram bot token → get it from [@BotFather](https://t.me/BotFather)
- A Groq API key (free) → get it from [console.groq.com](https://console.groq.com)

---

## Setup

### 1. Install OpenClaw

Follow the official guide: [docs.openclaw.ai](https://docs.openclaw.ai)

### 2. Clone this repo into your OpenClaw workspace

```bash
cd ~/.openclaw/workspace
git clone https://github.com/Saraabdelrahman/echo-bot.git .
```

### 3. Configure OpenClaw

Copy the template config:

```bash
cp openclaw.template.json openclaw.json
```

Open `openclaw.json` and fill in:
- `YOUR_TELEGRAM_BOT_TOKEN` → your bot token from BotFather
- `YOUR_GROQ_API_KEY` → your Groq API key

### 4. Start the gateway

```bash
openclaw gateway start
```

### 5. Test it

Send a voice message to your Telegram bot — you should get a transcription + summary! 🎉

---

## Project Structure

```
echo-bot/
├── AGENTS.md         ← Workspace behavior rules
├── IDENTITY.md       ← Bot name, vibe, emoji
├── SOUL.md           ← Bot personality and response format
├── TOOLS.md          ← Audio provider config notes
├── USER.md           ← User profile (public bot)
├── openclaw.template.json  ← Config template (fill in your keys)
└── README.md
```

---

## License

MIT
