# Pi AI Setup

Two independent containers for local LLM inference and autonomous AI assistant.

## 1. llama-server (Qwen3.5-4B)

### Setup

1. Create models directory:
```bash
mkdir -p llama-server/models
```

2. Download Qwen3.5-4B GGUF model:
```bash
cd llama-server/models
# Q4_K_M quantization (recommended - ~2.5GB)
wget -O qwen3.5-4b-instruct-q4_k_m.gguf "https://huggingface.co/unsloth/qwen3.5-4b-instruct-GGUF/resolve/main/qwen3.5-4b-instruct-q4_k_m.gguf?download=true"

# Or use HuggingFace CLI:
# huggingface-cli download unsloth/qwen3.5-4b-instruct-GGUF qwen3.5-4b-instruct-q4_k_m.gguf --local-dir ./models
```

3. Start container:
```bash
cd llama-server
docker-compose up -d
```

4. Verify:
```bash
curl http://localhost:8081/v1/models
```

### Usage

- API endpoint (external): `http://<pi-ip>:8081/v1`
- API endpoint (internal for NullClaw): `http://llama-qwen:8080/v1`
- OpenAI-compatible - works with any OpenAI client

---

## 2. NullClaw (Discord AI Assistant)

### Prerequisites

1. **Create Discord Bot:**
   - Go to https://discord.com/developers/applications
   - Create new application → Bot → Reset Token
   - Enable Message Content Intent in Bot settings
   - Invite bot: OAuth2 → URL Generator → bot scope → Send Messages → Copy URL

2. **Get Channel ID:**
   - Enable Developer Mode in Discord
   - Right-click channel → Copy Channel ID

3. **Get API Key (cloud fallback):**
   - OpenRouter: https://openrouter.ai (free credits available)
   - Or use Anthropic, OpenAI, etc.

### Setup

1. Copy environment file:
```bash
cd nullclaw
cp .env.example .env
nano .env  # Fill in your values
```

2. Create data directory:
```bash
mkdir -p nullclaw/data
```

3. Start container:
```bash
cd nullclaw
docker-compose up -d
```

4. Check logs:
```bash
docker logs nullclaw
```

### Multi-Provider Configuration

To use multiple providers (local + cloud), create `nullclaw/data/.nullclaw/config.json`:

```json
{
  "api_key": "",
  "default_provider": "ollama",
  "default_model": "qwen3.5-4b",
  "gateway": {
    "port": 3000,
    "host": "::",
    "allow_public_bind": true
  },
  "providers": {
    "ollama": {
      "api_key": "local",
      "base_url": "http://llama-qwen:8080/v1"
    },
    "openrouter": {
      "api_key": "sk-or-v1-...",
      "base_url": "https://openrouter.ai/api/v1"
    }
  },
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_DISCORD_TOKEN",
      "channel_ids": ["YOUR_CHANNEL_ID"]
    }
  }
}
```

### Commands

- `docker logs nullclaw` - View logs
- `docker exec -it nullclaw nullclaw status` - Check status
- `docker exec -it nullclaw nullclaw doctor` - Diagnostics
- `docker exec -it nullclaw nullclaw channel start discord` - Start Discord channel

---

## Architecture

```
┌─────────────────┐     ┌─────────────────┐
│   Discord       │────▶│    NullClaw     │
│   User          │     │   (port 3002)   │
└─────────────────┘     └────────┬────────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
              ┌─────▼─────┐           ┌──────▼──────┐
              │  Ollama   │           │  OpenRouter │
              │ (port 8081)           │   (cloud)   │
              └───────────┘           └─────────────┘
```

---

## Hardware Notes

- **Raspberry Pi 5** (16GB RAM, 512GB NVMe)
- Qwen3.5-4B Q4_K_M: ~5.5GB RAM during inference
- NullClaw: ~1MB RAM
- Leave ~10GB for system and overhead
