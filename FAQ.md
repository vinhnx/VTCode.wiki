# FAQ

Common questions about installing, configuring, and troubleshooting VT Code.

## Installation and updates

### How do I install VT Code?

Use the native installer, Homebrew, or Cargo:

```bash
curl -fsSL https://raw.githubusercontent.com/vinhnx/vtcode/main/scripts/install.sh | bash
brew install vinhnx/tap/vtcode
cargo install vtcode
```

Building from source requires Rust 1.100.1+. On Windows, native builds are best-effort and may lag behind macOS/Linux; WSL2 is the recommended environment. See [[Getting-Started]].

### Why does macOS say the desktop app cannot be opened?

Release builds are ad-hoc signed. Open the app once from Applications, then allow it in **System Settings › Privacy & Security → Open Anyway** within about an hour of the blocked launch. If the button is gone, open the app again to show the block, then approve. You only need to do this once.

### How do I update?

Run `vtcode update` (or `vtcode update --check` to only check, `vtcode update --list` to list versions, `vtcode update --pin <version>` to pin). If you installed the desktop cask, update it with `brew upgrade --cask vinhnx/tap/vtcode-desktop` instead of mixing update paths.

## Credentials

### Where does VT Code store my API keys?

Keys are stored via the OS credential store. On macOS the default is an encrypted file whose AES-256-GCM key lives in the OS keyring; on Linux and Windows the default is `Auto` (OS keyring preferred, encrypted-file fallback). Both require an accessible OS keyring key and fail closed if none is available. Keys are never written to a workspace `.env` by VT Code.

Add or replace keys with `/secret` in the TUI or `vtcode secret add <provider>` on the CLI. Environment variables and workspace `.env` values still work and take precedence over stored keys.

### My API key isn't being picked up

Check precedence and identities:

```bash
echo "$ANTHROPIC_API_KEY"
vtcode secret status anthropic
vtcode auth status anthropic
```

Environment and `.env` values override secure storage. API keys are scoped by `(provider, environment-variable name)`, so a non-default key name must be named explicitly (`vtcode secret add mimo --key-name MIMO_TOKEN_PLAN_KEY`). For ChatGPT plans, `provider = "openai"` is API-key only; run `vtcode login openai` to use the Codex sidecar. For Copilot, sign in with `copilot login`.

### How do I restrict which providers VT Code can use?

Set `providers_whitelist = ["openai", "anthropic", "gemini"]` in user or workspace config. The model picker, first-run wizard, and startup validator enforce the list. See [[Providers]].

## Terminal and TUI

### Characters look like boxes or missing glyphs

VT Code assumes a **Nerd Font** for box-drawing and icon support. Install one from [nerdfonts.com](https://www.nerdfonts.com/). Glyph rendering is controlled by your terminal emulator.

### Can I change the font size?

No. Font size is a terminal emulator setting. VT Code adapts to the terminal size via resize events.

### How do I pipe output to other tools?

The TUI renders to stderr, leaving stdout for data. Use:

```bash
vtcode ask "code for a fibonacci function" > fib.py
vtcode exec --json            # stream of structured events
```

VT Code detects when stdout is a pipe or non-TTY and switches to text output mode.

### Why don't I see duplicated key events on Windows?

VT Code only processes `KeyEventKind::Press` events, filtering release/repeat noise consistently across platforms.

### What should I configure for tmux?

Enable mouse support for wheel scrolling and click actions inside fullscreen rendering:

```tmux
set -g mouse on
```

Avoid alternate-screen fullscreen mode with iTerm2 control mode (`tmux -CC`).

### How do I open the full transcript or use accessibility settings?

`Ctrl+T` or `Alt+O` opens Transcript Review; press `?` on an empty composer for all shortcuts. Reduced motion (`ui.reduce_motion_mode = true` or `VTCODE_REDUCE_MOTION=1`), high contrast (`ui.high_contrast_mode = true` or `VTCODE_HIGH_CONTRAST=1`), and screen-reader mode (`ui.screen_reader_mode = true` or `VTCODE_SCREEN_READER=1`) adapt rendering. See [[Interactive-Mode]]. Report accessibility barriers through the [accessibility issue form](https://github.com/vinhnx/VTCode/issues/new?template=accessibility_report.yml).

## Configuration and debugging

### How do I validate or reset my config?

There is no `vtcode config --validate` or `vtcode config --reset` command. Use:

```bash
vtcode --version               # show resolved paths and migration report location
vtcode config reset            # clear the active workspace file (or explicit --config file)
vtcode config reset --global   # clear the canonical user config
vtcode config reset --project  # clear the current project profile
/doctor                        # inside the TUI: check installation, config, credentials, repairs
```

Invalid configuration edits fail closed during live reload: the last valid snapshot stays active and a warning is displayed. See [[Configuration]].

### How do I enable debug logging?

```bash
RUST_LOG=vtcode_core=debug,vtcode=debug vtcode
```

Or in `vtcode.toml`:

```toml
[debug]
enable_tracing = true
trace_level = "debug"
trace_targets = ["vtcode_core", "vtcode"]
```

### How do I control session cost?

Set `agent.harness.max_budget_usd` to cap estimated API spend; VT Code stops the session when the cap is reached and warns once at `agent.harness.budget_warning_threshold` (default `0.75`). Add `/goal budget <tokens>` to cap automatic goal turns.

### Where are VT Code's user files?

Run `vtcode --version` to print the resolved config, data, state, cache, runtime, executable, and legacy roots. On Linux/BSD these follow XDG (`~/.config/vtcode`, `~/.local/share/vtcode`, `~/.local/state/vtcode`, `~/.cache/vtcode`). Workspace state stays under `.vtcode/` in the project. Legacy `~/.vtcode` data migrates once at startup with backups under the state directory.

### What is the TUI frame and tick rate?

By default 60 FPS rendering ticks and 4 Hz event-processing ticks.

## Behavior and scheduling

### Is VT Code a library or a framework?

VT Code is a tool/agent. The binary uses the reusable `vtcode-core` library crate, and [vtcode-battery-pack](https://github.com/vinhnx/vtcode-battery-pack) provides crates for embedding in other projects. Editor integration is available through ACP (`vtcode acp`, Zed, etc.).

### How do scheduled reminders and tasks work?

Session reminders recognize narrow phrases such as `remind me at 3pm to push the release branch` and `in 45 minutes, check whether tests passed`. They live in memory, are checked about once per second, fire only at idle boundaries, and are capped at 50 per session. Durable tasks use `vtcode schedule create --prompt ... --every 10m` / `--cron ...` with `list`, `delete`, `serve`, and `install-service`. Scheduling is disabled by default (`[automation.scheduled_tasks] enabled = true`) and `VTCODE_DISABLE_CRON=1` disables all entry points. Raw `crontab`/`at` commands remain blocked from the agent. On macOS and Linux, an installed user service keeps durable tasks running; Windows service management is not yet supported.

### Why won't my local model generate?

Usually the server is stopped, the model is not loaded, or the context window is too small. Run `/local status`, then `/local start <provider>`, and `/local troubleshoot` for guided diagnostics. For Ollama coding sessions set `OLLAMA_NUM_CTX=65536` and `OLLAMA_KEEP_ALIVE=10m`. For llama.cpp, start with `--jinja` so tool calling works. See [[Local-Models]].

## Getting help

- [Report a bug](https://github.com/vinhnx/VTCode/issues/new?template=bug_report.yml), [request a feature](https://github.com/vinhnx/VTCode/issues/new?template=feature_request.yml), [report an accessibility barrier](https://github.com/vinhnx/VTCode/issues/new?template=accessibility_report.yml), or [open another issue](https://github.com/vinhnx/VTCode/issues/new?template=general_issue.yml)
- Report vulnerabilities privately through [GitHub Security Advisories](https://github.com/vinhnx/VTCode/security/advisories/new), not a public issue
- Use [GitHub Discussions](https://github.com/vinhnx/VTCode/discussions) for questions and community support
- Read the [documentation](https://github.com/vinhnx/VTCode/tree/main/docs)

## Related

- [[Getting-Started]]
- [[Interactive-Mode]]
- [[Configuration]]
- [[Security]]
