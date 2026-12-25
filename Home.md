# VT Code Wiki

VT Code is an open-source coding agent for the terminal TUI and the native macOS desktop app. Both surfaces share one runloop, provider configuration, tool policy, and session store, so a task started in the terminal can continue in the desktop app.

**Current release line: 0.194.x.** First-party code is licensed under **MIT OR Apache-2.0**.

## Quick start

Install on macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/vinhnx/vtcode/main/scripts/install.sh | bash
```

Or with Homebrew (fully qualified tap names auto-trust, no `brew trust` step):

```bash
brew install vinhnx/tap/vtcode
# Optional desktop app (macOS 15+, Apple Silicon)
brew install --cask vinhnx/tap/vtcode-desktop

# Optional after any install
vtcode dependencies install search-tools
```

Then scaffold a project and launch:

```bash
vtcode --version            # prints version and resolved user directories
vtcode init                 # creates vtcode.toml, .vtcode/, .vtcodegitignore, AGENTS.md
vtcode                      # start the interactive TUI
```

Set an API key or store one securely with `vtcode secret add <provider>` (or `/secret` inside the TUI). Local models (Ollama, LM Studio, llama.cpp) need no key. ChatGPT plan users can run `vtcode login openai` after installing the Codex CLI.

## Daily commands

```bash
vtcode                              # interactive TUI
vtcode init                         # scaffold workspace configuration
vtcode ask "explain Rc vs Arc"      # one-shot answer without tools or a session
vtcode exec "refactor main.rs"      # headless agent run
vtcode review                       # non-interactive review of the current diff
vtcode --resume                     # pick a recent session (or --continue for the latest)
vtcode update                       # update the binary
```

## Wiki contents

| Page | What you'll learn |
| ---- | ----------------- |
| [[Getting-Started]] | Install, credentials, first session, setup wizard |
| [[Interactive-Mode]] | Keyboard shortcuts, slash commands, fullscreen mode, background bash |
| [[Configuration]] | `vtcode.toml` layers, precedence, resets, live reload |
| [[Providers]] | Built-in and custom LLM providers, auth routes, governance |
| [[Local-Models]] | Ollama, LM Studio, and llama.cpp local inference |
| [[Agent-Skills]] | Agent Skills discovery, `SKILL.md` format, validation |
| [[Agent-Plugins]] | Portable skill + MCP packages: install, manage, configure |
| [[MCP-Integration]] | External MCP servers, transports, allowlists, embedded server |
| [[Full-Automation]] | `--full-auto`, verify mutations, orchestrated harness, evals |
| [[Planning-Workflow]] | The `/plan` workflow, plan persistence, approval gate |
| [[Security]] | Sandbox, tool policies, approvals, trust boundaries |
| [[FAQ]] | Common questions and troubleshooting |

## Project links

- [Repository](https://github.com/vinhnx/VTCode) · [Documentation](https://github.com/vinhnx/VTCode/tree/main/docs) · [Issues](https://github.com/vinhnx/VTCode/issues) · [Discussions](https://github.com/vinhnx/VTCode/discussions)
- [Contributing guide](https://github.com/vinhnx/VTCode/blob/main/docs/CONTRIBUTING.md) · [Security policy](https://github.com/vinhnx/VTCode/security/policy)
- [Report a bug](https://github.com/vinhnx/VTCode/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/vinhnx/VTCode/issues/new?template=feature_request.yml)
- [Report an accessibility barrier](https://github.com/vinhnx/VTCode/issues/new?template=accessibility_report.yml) · [Open another issue](https://github.com/vinhnx/VTCode/issues/new?template=general_issue.yml)
- [GitHub Sponsors](https://github.com/sponsors/vinhnx)
