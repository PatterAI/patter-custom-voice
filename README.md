<p align="center">
  <img src="https://raw.githubusercontent.com/PatterAI/Patter/main/docs/patter-logo-banner.svg" alt="Patter" width="300" />
</p>

# Patter: Custom Voice

Pipeline mode with independent STT and TTS providers -- use Deepgram for speech-to-text and ElevenLabs for text-to-speech, or mix and match any supported provider.

> Part of the [Patter](https://github.com/PatterAI/Patter) Voice AI SDK.

## Prerequisites

- [Twilio](https://www.twilio.com/) account with a phone number
- [OpenAI](https://platform.openai.com/) API key (used for the LLM)
- [Deepgram](https://deepgram.com/) API key for speech-to-text
- [ElevenLabs](https://elevenlabs.io/) API key for text-to-speech

## Quick Start

### Python

```bash
cd python
cp ../.env.example .env   # fill in your keys
pip install -r requirements.txt
python main.py
```

### TypeScript

```bash
cd typescript
cp ../.env.example .env   # fill in your keys
npm install
npx tsx main.ts
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | OpenAI API key (used for the LLM) |
| `TWILIO_ACCOUNT_SID` | Yes | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Yes | Twilio auth token |
| `TWILIO_PHONE_NUMBER` | Yes | Your Twilio phone number (E.164) |
| `DEEPGRAM_API_KEY` | Yes | Deepgram API key for STT |
| `ELEVENLABS_API_KEY` | Yes | ElevenLabs API key for TTS |
| `WEBHOOK_URL` | No | Public URL for webhooks (auto-tunneled if omitted) |

## What This Demonstrates

- `provider="pipeline"` for modular STT + LLM + TTS
- `Patter.deepgram()` for configuring Deepgram speech-to-text
- `Patter.elevenlabs()` for configuring ElevenLabs text-to-speech
- Custom STT/TTS selection independent of the LLM provider

## Next Steps

- [Inbound Agent](https://github.com/PatterAI/patter-inbound-agent) — answer calls with AI
- [Outbound Calls](https://github.com/PatterAI/patter-outbound-calls) — place calls with AMD
- [Tool Calling](https://github.com/PatterAI/patter-tool-calling) — add webhook-backed tools
- [Full documentation](https://docs.getpatter.com)
- [All templates](https://github.com/PatterAI/Patter#templates)

## License

MIT
