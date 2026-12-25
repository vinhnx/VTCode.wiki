# Providers

VT Code supports built-in model providers alongside custom OpenAI-compatible endpoints and external agent routes. One run builds a client from the `[agent]` table in `vtcode.toml`, merges provider overrides, and validates credentials and model identifiers at startup.

## Built-in providers

| Provider | `agent.provider` | Typical credential |
| --- | --- | --- |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` |
| OpenAI (API key) | `openai` | `OPENAI_API_KEY` |
| OpenAI (ChatGPT plan) | `codex` | Codex CLI sign-in (`vtcode login openai`) |
| Google Gemini | `gemini` (alias `google`) | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| xAI (Grok) | `xai` | `XAI_API_KEY` |
| DeepSeek | `deepseek` | `DEEPSEEK_API_KEY` |
| Meta AI | `meta` (alias `meta-ai`) | `MODEL_API_KEY` or `META_API_KEY` |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` or OAuth |
| Z.AI | `zai` | `ZAI_API_KEY` |
| Moonshot (Kimi) | `moonshot` | `MOONSHOT_API_KEY` |
| StepFun | `stepfun` | `STEPFUN_API_KEY` |
| MiniMax | `minimax` | `MINIMAX_API_KEY` |
| Xiaomi MiMo | `mimo` | `MIMO_API_KEY` (named keys supported) |
| Mistral | `mistral` | `MISTRAL_API_KEY` |
| Hugging Face | `huggingface` | `HF_TOKEN` |
| Alibaba Qwen | `qwen` | `QWEN_API_KEY` |
| NVIDIA NIM | `nvidia` (alias `nvidia-nim`) | `NVIDIA_API_KEY` |
| Merge Gateway | `merge-gateway` | `MERGE_GATEWAY_API_KEY` |
| Vercel AI Gateway | `vercel` | `AI_GATEWAY_API_KEY` |
| GitHub Copilot | `copilot` | `copilot login` (official CLI) |
| Ollama / Ollama Cloud | `ollama`, `ollama-cloud` | local, or `OLLAMA_API_KEY` for cloud |
| LM Studio / llama.cpp | `lmstudio`, `llamacpp` | local (optional server API key) |

Exact environment variable names and curated model IDs are documented in the provider guides. Model catalogs evolve quickly; use `/model` or `vtcode models list` to inspect what your build supports.

## Authentication routes

- **API keys**: `vtcode secret add <provider>` stores a key securely; `/secret` opens **Settings → Secrets** in the TUI. Environment variables and workspace `.env` values take precedence over stored keys.
- **ChatGPT plans**: install the Codex CLI and run `vtcode login openai`. This signs in through `codex app-server`, owns tokens in Codex, and saves `provider = "codex"`. Earlier built-in ChatGPT login paths were removed; old stored sessions are reported as unused and cleaned up by `vtcode logout openai`.
- **GitHub Copilot**: install the official `copilot` CLI and run `copilot login`. VT Code shells out to it and never manages Copilot tokens itself. Set `[auth.copilot] command = "/path/to/copilot"` or `VTCODE_COPILOT_COMMAND` when it is not on `PATH`.
- **External ACP agents**: `antigravity`, `copilot-cli`, and `codex-acp` drive the vendor's agent binary over the Agent Client Protocol. You sign in with the vendor's own CLI; VT Code does not read their credential stores.
- **OpenRouter OAuth**: configure `[llm.openrouter]` (`use_oauth`, `auto_refresh`, `flow_timeout_secs`) and `[auth.openrouter]` (`callback_port`, `credentials_store_mode`). Tokens refresh automatically and legacy `openrouter.json` files migrate on load.

API-key credential identities are scoped by `(provider, environment-variable name)`, so one provider can hold separate keys for distinct endpoints or plans:

```toml
[agent]
provider = "mimo"
default_model = "mimo-v2.5"

[[custom_providers]]
name = "mimo-plan"
# ...
```

## Basic configuration

```toml
[agent]
provider = "anthropic"
default_model = "claude-opus-5-6"

# Optional per-provider settings
[agent.provider_settings.openai]
name = "OpenAI"
base_url = "https://api.openai.com/v1"
env_key = "OPENAI_API_KEY"

[agent.provider_settings.vercel]
name = "Vercel AI Gateway"
base_url = "https://ai-gateway.vercel.sh/v1"
env_key = "AI_GATEWAY_API_KEY"
```

`provider_settings` accepts `name`, `base_url`, `env_key`, `query_params`, `http_headers`, and `env_http_headers` (values read from environment variables when non-empty).

### Extending a built-in provider

```toml
[providers.openai]
models = ["ft:gpt-5.4:my-org:custom-model:v1"]
# base_url = "https://my-proxy.example.com/v1"   # optional
# api_key_env = "OPENAI_API_KEY"                 # optional
```

`models` adds identifiers to the picker. Endpoint and credential overrides are only accepted from system/user configuration, an explicitly selected config file, or explicit runtime flags; repository-controlled files may only extend the model list.

## Custom providers

Use `[[custom_providers]]` for OpenAI-compatible endpoints that are not built in:

```toml
[[custom_providers]]
name = "mycorp"
display_name = "My Corporate Gateway"
base_url = "https://llm.corp.example/v1"
api_key_env = "MYCORP_API_KEY"
model = "corp-coder-1"
# context_window = 256000
# api_format = "auto"   # auto | openai-chat | openai-responses | anthropic-messages
# models = ["corp-coder-1", "corp-coder-mini"]
```

- `name` is the stable key; `display_name` is shown in the picker. `model` or `models` defines availability; a profile never adds models to the picker.
- `context_window` declares provider capability in tokens (the separate `context.max_context_tokens` still caps a session).
- `api_format` hints the wire format. Omitting it preserves autodetection.
- Per-model sparse overrides live under `[custom_providers.profiles."<model-id>"]` and can change capabilities, context window, sampling defaults, and `api_format` for an already-available model.
- Custom provider definitions are trusted configuration: a non-empty `custom_providers` value is rejected when it comes from repository-controlled workspace or project files. Put them in user configuration, an explicit config file, or runtime flags.

## Whitelisting providers

```toml
providers_whitelist = ["openai", "anthropic", "gemini"]
```

When non-empty, the model picker shows only listed providers, the first-run wizard offers only those, the startup validator rejects disallowed `agent.provider` values, and saving an outside selection is blocked. Entries may be built-in provider keys or `[[custom_providers]]` names; matching is case-insensitive. Empty (default) allows everything.

## Codex sidecar

```toml
[agent]
provider = "codex"
default_model = "gpt-5-codex"

[agent.codex_app_server]
command = "codex"
args = ["app-server"]
startup_timeout_secs = 10
experimental_features = false
```

`command = "codex"` requires the Codex CLI on `PATH` (or set an absolute path). If the sidecar is missing, VT Code disables that path early and falls back to another authenticated provider when available. `--codex-experimental` enables experimental features for one run. Open the section in the TUI with `/config codex`.

## Managing providers from the CLI

```bash
vtcode models list
vtcode models set-provider anthropic
vtcode models set-model claude-opus-5-6
vtcode models config <provider> [--api-key KEY] [--base-url URL] [--model MODEL]
vtcode models test <provider>
vtcode models info <model>
vtcode auth status [provider]
vtcode login [provider]
vtcode logout [provider]
vtcode secret list
vtcode secret status [provider] [key-name]
```

The `/model` picker persists the choice to the current workspace only; `vtcode models set-provider` / `set-model` and `vtcode setup` write the canonical user `vtcode.toml`. `/fast [on|off]` toggles native OpenAI ultrafast or Anthropic fast mode on eligible models.

## Related

- [[Getting-Started]]
- [[Local-Models]]
- [[Configuration]]
- [Model selection docs](https://github.com/vinhnx/VTCode/blob/main/docs/config/models.md) · [OAuth guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/oauth-authentication.md) · [Provider guides](https://github.com/vinhnx/VTCode/blob/main/docs/providers/provider_guides.md)
