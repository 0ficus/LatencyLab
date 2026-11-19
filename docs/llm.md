# AI diagnosis: LLM setup

The **"AI diagnosis"** button on the "Code hot spots" screen sends an external model
the hot code (top-5 places with source snippets) and, if a regular series already
ran, its metrics and the `analyze` conclusions. The model returns a short verdict,
a probable latency cause, and 2–3 experiments to verify. This is an addition to the
regular `analysis.py` diagnosis, not a replacement: without a network/key the regular
diagnosis works as before.

Two provider types are supported:

- **OpenAI-compatible** — DeepSeek (default), a local Ollama, or any other server with a `/v1/chat/completions` endpoint.
- **Anthropic Claude** — via the official SDK (`anthropic`).

The key is read only from environment variables, never stored, and does not
reach `results/` or logs.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `LATENCYLAB_LLM_PROVIDER` | `auto` | `anthropic` or `openai`. With `auto` Claude is chosen if `ANTHROPIC_API_KEY` is set, otherwise OpenAI-compatible |
| `LATENCYLAB_LLM_MODEL` | `deepseek-chat` (openai) / `claude-opus-4-8` (anthropic) | model name |
| `LATENCYLAB_LLM_BASE_URL` | `https://api.deepseek.com` | base of an OpenAI-compatible API (ignored for Claude) |
| `LATENCYLAB_LLM_API_KEY` / `DEEPSEEK_API_KEY` | — | OpenAI-compatible API key; the first takes priority |
| `ANTHROPIC_API_KEY` | — | Claude key |

Variables are read once per request; after a change, restart the TUI.

## 1. DeepSeek (default)

```bash
export DEEPSEEK_API_KEY="sk-..."
.venv/bin/python -m tui --demo matrix-columns
```

Where to get a key: [platform.deepseek.com](https://platform.deepseek.com) → API Keys.

## 2. Local Ollama (no key, code does not leave the machine)

```bash
ollama pull qwen2.5-coder:7b
ollama serve &                      # if the server isn't running yet
export LATENCYLAB_LLM_BASE_URL=http://localhost:11434/v1
export LATENCYLAB_LLM_MODEL=qwen2.5-coder:7b
```

With no key and `LATENCYLAB_LLM_BASE_URL` set, the provider is considered
configured — no key is needed. Inference runs on the CPU, so speed depends on the
hardware; on weak/oversubscribed hosts the answer can take long (the standard OpenAI-path
timeout is 60 s, see `REQUEST_TIMEOUT_S` in `tui/llm.py`).

## 3. Claude (Anthropic)

The `anthropic` package is required (it is not in the core dependencies):

```bash
.venv/bin/pip install anthropic
export ANTHROPIC_API_KEY="sk-ant-..."
export LATENCYLAB_LLM_PROVIDER=anthropic        # optional: auto-detected from the key
export LATENCYLAB_LLM_MODEL=claude-opus-4-8     # default
```

The default model is `claude-opus-4-8`. Available IDs (see the Anthropic model catalog):

| Model | Purpose |
| --- | --- |
| `claude-opus-4-8` | default, the strongest |
| `claude-sonnet-5` | cheaper, near-Opus quality on code |
| `claude-haiku-4-5` | the fastest and cheapest |

Claude uses the native Messages API and `ANTHROPIC_API_KEY`; the parameters
`LATENCYLAB_LLM_BASE_URL` / `DEEPSEEK_API_KEY` are not used.

## Provider auto-detection

If `LATENCYLAB_LLM_PROVIDER` is not set:

- `ANTHROPIC_API_KEY` is set → **Claude**;
- otherwise → **OpenAI-compatible** (DeepSeek by default, Ollama when a base_url is set).

An explicit `LATENCYLAB_LLM_PROVIDER=openai` or `=anthropic` always takes priority.

## Security

- The key is read only from env: `os.environ`, without files, without logging.
- The code and metrics are sent to the chosen provider. If sending code outside is
  not acceptable — use a local Ollama.
- With no key or an unavailable network, the "AI diagnosis" button shows a clear
  error and does not block the application.