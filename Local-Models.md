# Local Models

VT Code can run models entirely on your machine through **Ollama**, **LM Studio**, or **llama.cpp**. Local inference is marked experimental: tool use, reasoning, and streaming fidelity depend on the model and backend. Remote APIs remain the recommended default for production work; use local models for privacy, offline use, or cost-free experimentation.

## Supported backends

| Backend | Default endpoint | CLI tool | Config provider |
| --- | --- | --- | --- |
| Ollama | `http://localhost:11434` | `ollama` | `ollama` |
| LM Studio | `http://localhost:1234/v1` | `lms` | `lmstudio` |
| llama.cpp / llama.app | `http://localhost:9931/v1` (auto-detects legacy `8080`) | `llama-server` | `llamacpp` |

Ollama Cloud is a separate hosted provider (`ollama-cloud`).

## Current local model catalog

VT Code's curated catalog tracks current model families; legacy entries such as Llama 3.1, Qwen2.5, Gemma 3, Phi 3.1, and Laguna XS.2 are no longer in the curated list, but you can still enter any model ID exposed by your server.

| Model | Ollama | LM Studio | llama.cpp | Context |
| --- | --- | --- | --- | --- |
| Qwen4 35B A3B | `qwen4:35b-a3b` | `unsloth/Qwen4-35B-A3B-GGUF` | `qwen4-35b-a3b` | 1M |
| Qwen3.8 27B | `qwen3.8:27b` | `unsloth/Qwen3.8-27B-GGUF` | `qwen3.8-27b` | 256K |
| Gemma 4 E4B | `gemma4:e4b` | `unsloth/gemma-4-E4B-it-GGUF` | `gemma-4-e4b` | 128K |
| Gemma 4 26B A4B | `gemma4:26b` | `unsloth/gemma-4-26B-A4B-it-GGUF` | `gemma-4-26b-a4b` | 256K |
| GPT-OSS 20B | `gpt-oss:20b` | `unsloth/gpt-oss-20b-GGUF` | `gpt-oss-20b` | 128K |
| Inkling 2 Mini (default all backends) | `inkling-2-mini:26b-a5b` | `unsloth/Inkling-2-Mini-GGUF` | `inkling-2-mini` | 1M |

Inkling 2 Small is the default Ollama Cloud model.

## Quick start

```text
/local                  Interactive server manager
/local guide            Probe backends, explain setup, choose CLI or Desktop
/local status           Check all local servers
/local start <provider> Start a server (ollama, lmstudio, llamacpp)
/local configure <provider>  Show environment configuration
/local troubleshoot     Guided diagnostics
```

`/local guide` is the interactive entry point. It probes each backend and asks whether to continue in the CLI or in **VT Code Desktop → Settings → Local Models**; both surfaces show the same setup catalog.

Manual steps:

```bash
# Ollama
ollama serve
ollama pull inkling-2-mini:26b-a5b

# LM Studio
lms server start
lms load <model>

# llama.cpp
llama-server -m /path/to/model.gguf --jinja
```

Set enough context for coding work: Ollama defaults to a small context on some systems. Use:

```bash
export OLLAMA_NUM_CTX=65536
export OLLAMA_KEEP_ALIVE=10m   # duration or seconds; -1 keeps resident, 0 unloads after reply
```

When authentication is enabled on the backend:

- LM Studio 0.4.0+: set `LMSTUDIO_API_KEY` to a valid API token.
- llama.cpp: start with `--api-key <token>` and set `LLAMACPP_API_KEY` to the same value.

## Configuration

```toml
[agent]
provider = "ollama"
default_model = "inkling-2-mini:26b-a5b"

[agent.provider_settings.ollama]
name = "Ollama"
base_url = "http://localhost:11434"
```

Override endpoints with `OLLAMA_BASE_URL` or `LMSTUDIO_BASE_URL` when your server uses another port.

## Backend notes

- **Ollama** uses the native `/api/chat` API and discovers thinking controls through `/api/show`. Parallel tool calls and some `tool_choice` modes are unsupported and fall back gracefully.
- **LM Studio** uses OpenAI-compatible `/v1/chat/completions` and prefers `/api/v1/models` for discovery with `/v1/models` fallback. Only one model is active at a time in the standard server.
- **llama.cpp** uses OpenAI-compatible `/v1/chat/completions`, supports authenticated servers and multi-model router mode, auto-detects port `9931`, and preserves legacy `8080`. Start with `--jinja` so the loaded GGUF chat template supports tool calling.

Local generation usually fails because the server is stopped, the model is not loaded, or the context window is too small. VT Code checks readiness before generating and reports the recovery command; see [[FAQ]] for the common cases.

## Related

- [[Providers]]
- [[Getting-Started]]
- [Local models guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/local-models.md) · [Local servers guide](https://github.com/vinhnx/VTCode/blob/main/docs/providers/local-servers.md)
