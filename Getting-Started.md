# Getting Started

This guide covers installation, provider credentials, and the first interactive session.

## Requirements

- **Supported OS**: macOS, Linux, and Windows (WSL2 recommended; native Windows build support is best-effort).
- **Rust 1.100.1+** only when building from source or installing with Cargo.
- **Git** for source builds and GitHub-backed features.
- **Desktop app**: macOS 15+ on Apple Silicon (cask ships Apple Silicon builds; source builds can run on Intel).

## Install

### Native installer (macOS, Linux, WSL)

```bash
curl -fsSL https://raw.githubusercontent.com/vinhnx/vtcode/main/scripts/install.sh | bash
```

The installer is self-contained: it ships its own search engine and needs no external search binaries. On Windows PowerShell, the release build path is best-effort and may lag behind macOS/Linux:

```powershell
irm https://raw.githubusercontent.com/vinhnx/vtcode/main/scripts/install.ps1 | iex
```

### Homebrew and Cargo

```bash
brew install vinhnx/tap/vtcode
brew install --cask vinhnx/tap/vtcode-desktop   # macOS 15+ desktop app, Apple Silicon

cargo install vtcode                            # build from source

# Optional additional search tools
vtcode dependencies install search-tools
```

Installing with the fully-qualified `vinhnx/tap/...` name automatically trusts just that formula or cask, so no separate `brew trust` step is needed.

### Desktop app first launch

Release builds are ad-hoc signed, so macOS blocks the first launch. Open the app once from Applications, then go to **System Settings › Privacy & Security** and click **Open Anyway** within about an hour of the blocked launch. If the button is gone, open the app again to re-trigger the block. This is a one-time step.

Other desktop install paths: `vtcode desktop --install`, `vtcode update --with-desktop`, or the installer's desktop prompt. Use one update path per machine: cask installs should be updated with `brew upgrade --cask vinhnx/tap/vtcode-desktop`.

### Verify the install

```bash
vtcode --version
```

The extended version output prints the resolved config, data, state, cache, runtime, executable, and legacy directories, plus migration report paths.

## Credentials

### API keys

Export the provider's environment variable, or store a key securely:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export GEMINI_API_KEY="..."
```

In the TUI, `/secret` or `/config secrets` opens **Settings → Secrets**. From a shell:

```bash
vtcode secret add openai
vtcode secret add mimo --key-name MIMO_TOKEN_PLAN_KEY
```

Keys are stored through the OS credential store: macOS defaults to an encrypted file whose AES-256-GCM key lives in the OS keyring; Linux and Windows default to `Auto` (OS keyring preferred, encrypted file fallback). Both fail closed when no OS keyring key is available. Environment variables and workspace `.env` values still take precedence.

### Subscription and vendor sign-in

- **ChatGPT plans**: install the Codex CLI, then run `vtcode login openai`. This signs in through the Codex sidecar and saves `provider = "codex"`. `vtcode login codex` signs in without changing the saved provider. `provider = "openai"` is API-key only.
- **GitHub Copilot**: install the official `copilot` CLI and run `copilot login` (or `/login copilot` in the TUI). VT Code delegates authentication to that CLI.
- **External ACP agents**: `antigravity`, `copilot-cli`, and `codex-acp` use the vendor's own CLI sign-in. VT Code never stores their credentials.
- **Local models**: Ollama, LM Studio, and llama.cpp need no API key. See [[Local-Models]].

### Restrict providers

Set `providers_whitelist` in `vtcode.toml` to allow only approved providers:

```toml
providers_whitelist = ["openai", "anthropic", "gemini"]
```

When non-empty, the model picker, first-run wizard, and startup validator all respect the list.

## First session

```bash
cd your-project
vtcode init     # scaffolds vtcode.toml, .vtcode/, .vtcodegitignore, AGENTS.md
vtcode          # launch the interactive TUI
```

`vtcode init` preserves existing files unless `--force` is passed. In a fresh workspace with no workspace `vtcode.toml` or `.vtcode/`, the first launch runs the setup wizard: it probes environment variables and the OS keyring, offers a masked key paste when needed, and asks for provider, model, trust, permissions, and agent choice. Run `vtcode setup` to reopen it.

- `vtcode init` never persists one-shot flags such as `--full-auto` or `--skip-confirmations`; they apply to that run only.
- `/model` saves the selection to the current workspace only. The remembered home default changes through `vtcode setup` or `vtcode models set-provider` / `set-model`, which write the canonical user `vtcode.toml`.
- With no recorded choice anywhere, the default route is the newest Anthropic Opus flagship from the compiled catalog, never a local provider.
- `WORKSPACE_DIR` selects the project root; override it for one run with `vtcode chat --workspace-dir /path/to/project` or `vtcode /path/to/project`.

## Resume and continue

```bash
vtcode --resume                 # picker of recent sessions
vtcode --resume <SESSION_ID>    # jump to a known session
vtcode --continue               # resume the most recent session
```

These flags are global; do not append a subcommand (`vtcode chat --resume` is rejected). Inside a session, `/resume` lists archived sessions when idle, `/fork` creates a new archived session from an existing one, and `/rewind` rolls back conversation and code.

## Next steps

- [[Interactive-Mode]] — shortcuts, slash commands, background commands
- [[Configuration]] — `vtcode.toml` and precedence
- [[Providers]] — provider setup and custom endpoints
- [[Security]] — approval and sandbox model
- [Installation guide](https://github.com/vinhnx/VTCode/blob/main/docs/installation/README.md) · [Getting started docs](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/getting-started.md)
