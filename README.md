# Pi AI Setup

Two independent containers for local LLM inference and autonomous AI assistant.

## Shared Network (Important for Separate Dokploy Apps)

If `llama-server` and `nullclaw` are deployed as separate apps, create one shared Docker network on the host first:

```bash
docker network create ai-internal
```

Both compose files in this repo already attach to this external network, so `nullclaw` can reach:

`http://llama-qwen:8080/v1`

NullClaw image note: this repo uses the official image `ghcr.io/nullclaw/nullclaw:latest`.

Ingress note: `nullclaw` keeps port `3002` published by default. When you want stricter exposure, set `NULLCLAW_ALLOW_PUBLIC_BIND=false` in `nullclaw/.env`.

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

3. **Optional cloud API key (fallback):**

- Not required for local `llama.cpp` provider
- Needed only if you also enable OpenRouter/Anthropic/OpenAI fallback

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

Local-first defaults in this repo:

- `NULLCLAW_PROVIDER=custom:http://llama-qwen:8080/v1`
- `NULLCLAW_MODEL=qwen3.5-4b-instruct`
- `NULLCLAW_API_KEY` can be empty for local-only runs

### Multi-Provider Configuration (optional)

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

### Post-Deploy Runbook (Dokploy)

Run these commands on the Pi host after both apps are deployed:

```bash
# 1) One-time shared network (safe if rerun)
docker network inspect ai-internal >/dev/null 2>&1 || docker network create ai-internal

# 2) Verify local model server responds
curl http://127.0.0.1:8081/v1/models

# 3) Verify nullclaw container is running
docker ps --filter name=nullclaw

# 4) Check nullclaw health
docker exec -it nullclaw nullclaw status
docker exec -it nullclaw nullclaw doctor

# 5) Quick local model test
docker exec -it nullclaw nullclaw agent -m "hello from local qwen"

# 6) Start Discord channel worker
docker exec -it nullclaw nullclaw channel start discord

# 7) Tail logs while testing from Discord
docker logs -f --tail=100 nullclaw
```

If local model calls fail, test internal container DNS/connectivity:

```bash
docker exec -it nullclaw sh -lc "wget -qO- http://llama-qwen:8080/v1/models"
```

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
              │ llama.cpp │           │  OpenRouter │
              │ (port 8081)           │   (cloud)   │
              └───────────┘           └─────────────┘
```

---

## Hardware Notes

- **Raspberry Pi 5** (16GB RAM, 512GB NVMe)
- Qwen3.5-4B Q4_K_M: ~5.5GB RAM during inference
- NullClaw: ~1MB RAM
- Leave ~10GB for system and overhead
