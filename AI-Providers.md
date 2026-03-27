# AI Providers

Jarvis supports five AI backends. You can configure multiple providers and Jarvis will automatically failover between them if one is unavailable or out of credits.

---

## Choosing a Provider

Set `ai.provider` in `config.yml`:

| Value | Behavior |
|---|---|
| `auto` | Tries providers in `provider-priority` order until one succeeds |
| `openai` | Use OpenAI exclusively |
| `claude` | Use Anthropic Claude exclusively |
| `grok` | Use xAI Grok exclusively |
| `gemini` | Use Google Gemini exclusively |
| `ollama` | Use local Ollama exclusively |

**Recommended:** Keep `auto` and fill in the API keys for the providers you have. This gives you automatic failover.

---

## OpenAI

1. Get an API key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Add to config:

```yaml
ai:
  openai:
    api-key: "sk-..."
    model: gpt-4o-mini    # Recommended for cost efficiency
    timeout-seconds: 30
```

**Recommended models:**
- `gpt-4o-mini` — fast and cheap, good for most commands
- `gpt-4o` — more capable, higher cost
- `gpt-4-turbo` — previous generation, still capable

---

## Anthropic Claude

1. Get an API key at [console.anthropic.com](https://console.anthropic.com)
2. Add to config:

```yaml
ai:
  claude:
    api-key: "sk-ant-..."
    model: claude-sonnet-4-20250514
    timeout-seconds: 30
```

**Recommended models:**
- `claude-sonnet-4-20250514` — excellent balance of speed and capability
- `claude-haiku-4-5-20251001` — fastest and cheapest Claude model

---

## xAI Grok

1. Get an API key at [console.x.ai](https://console.x.ai)
2. Add to config:

```yaml
ai:
  grok:
    api-key: "..."
    model: grok-4
    timeout-seconds: 30
```

---

## Google Gemini

1. Get an API key at [aistudio.google.com](https://aistudio.google.com/app/apikey)
2. Add to config:

```yaml
ai:
  gemini:
    api-key: "..."
    model: gemini-1.5-flash    # fast and free-tier eligible
    timeout-seconds: 30
```

**Recommended models:**
- `gemini-1.5-flash` — fast, generous free tier
- `gemini-1.5-pro` — more capable, higher cost

---

## Local Ollama (No API Key Required)

Ollama lets you run AI models entirely on your own machine — no API costs, no internet dependency.

### Setup

1. Install Ollama: [ollama.com/download](https://ollama.com/download)
2. Pull a model:

```bash
ollama pull mistral        # recommended baseline
ollama pull llama3         # larger, more capable
ollama pull phi3           # small and fast
```

3. Confirm it's running:

```bash
ollama list
curl http://localhost:11434/api/tags
```

4. Configure Jarvis:

```yaml
ai:
  ollama:
    endpoint: "http://localhost:11434"
    model: mistral
    keep-alive: "5m"
    timeout-seconds: 60    # local models can be slower; increase if needed
```

> **Note:** If your Ollama instance is on a different machine than your Minecraft server, replace `localhost` with that machine's IP or hostname.

### Tips for Ollama

- Larger models (llama3, mixtral) give better results but are slower
- Increase `timeout-seconds` to 120+ if responses time out
- `keep-alive: "5m"` keeps the model loaded in GPU VRAM between requests

---

## Multi-Provider Failover

When `ai.provider` is set to `auto`, Jarvis tries each provider in `provider-priority` order:

```yaml
ai:
  provider: auto
  provider-priority: [claude, openai, grok, gemini, ollama]
```

If Claude fails (network error, quota exceeded, invalid key), Jarvis automatically retries with OpenAI, then Grok, and so on. Providers with empty or missing API keys are skipped.

---

## Testing Your API Key

If Jarvis isn't responding to AI commands, you can verify your API key works with curl. For OpenAI:

```bash
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer sk-..."
```

For Claude:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: sk-ant-..." \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-4-5-20251001","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}'
```

A valid response means the key works. If you get a 401 or 403, the key is invalid or lacks permissions.

---

## Caching

Jarvis can cache AI responses to reduce API costs:

```yaml
performance:
  cache-ai-responses: true
  cache-duration: 3600    # seconds — 1 hour
```

Identical prompts within the cache window return the cached response without hitting the API. Useful on busy servers.
