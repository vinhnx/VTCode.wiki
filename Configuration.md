# Configuration

VT Code is configured with TOML. Workspace files live in the project; user-global configuration, data, state, and caches live in platform directories. Run `vtcode --version` to see the resolved paths.

## Resolution order

Startup merges a layer stack from lowest to highest precedence. Tables are deep-merged; scalars and arrays are replaced by the higher layer.

1. Built-in defaults (compiled into the Rust sources)
2. System: `/etc/vtcode/vtcode.toml` plus `XDG_CONFIG_DIRS` candidates (Unix)
3. Legacy user: `VTCODE_HOME/vtcode.toml` or historical `~/.vtcode/vtcode.toml`
4. Canonical user: the platform config directory's `vtcode.toml`
5. Project profile: `<workspace>/.vtcode/projects/<project>/config/vtcode.toml`
6. Workspace fallback: `<workspace>/.vtcode/vtcode.toml`
7. Workspace root: `<workspace>/vtcode.toml`
8. Explicit file: `--config path/to/file.toml` or `VTCODE_CONFIG_PATH`
9. Runtime overrides: `-c/--config key=value` and explicit runtime flags

`--config` has two forms: `vtcode --config /path/to/vtcode.toml` selects an explicit file layer, while `vtcode --config agent.provider=ollama` applies an inline override. The resolved explicit file is captured for the whole session, so settings writes and live reloads target the same file.

## User directories

On Linux and BSD, VT Code follows the XDG Base Directory specification:

| Category | Default | Contents |
| --- | --- | --- |
| Config | `~/.config/vtcode` | `vtcode.toml`, rules, agents, MCP/tool policy, plugin manifests, auth |
| Data | `~/.local/share/vtcode` | Installed plugins/skills, downloads, catalogs |
| State | `~/.local/state/vtcode` | Sessions, memory, scheduler/pod state, logs, audits, migration backups |
| Cache | `~/.cache/vtcode` | Model/prompt/approval caches, web-fetch files, spools |
| Runtime | `$XDG_RUNTIME_DIR/vtcode` | Private sockets, locks, process coordination |
| Executable | `~/.local/bin` | Managed helper binaries |

Environment variables: `VTCODE_CONFIG`, `VTCODE_DATA`, `VTCODE_CONFIG_PATH`, `VTCODE_HOME` (legacy migration source), and the XDG variables. Workspace-local `.vtcode` state (plans, workspace sessions, IPC, tool output) stays in the project. The first startup migrates legacy `~/.vtcode` files into the new roots with a report under `<state>/migration/legacy-v1.json`; the legacy tree is preserved as a backup.

## Resetting a layer

```bash
vtcode config reset                 # active workspace file, or explicit --config path
vtcode config reset --global        # canonical user configuration
vtcode config reset --project       # current project profile
```

Reset writes an empty TOML document to that one file: lower-precedence layers and credentials are retained. `--global` and `--project` cannot be combined. Inside the TUI, `/config reset` shows the target path and asks for confirmation.

`vtcode config --validate` and `vtcode config --reset` are not current commands. Use `vtcode --version` for path diagnostics, `vtcode config reset` for layer resets, and `/doctor` for configuration checkups and repairs.

## Live reload and invalid edits

Interactive sessions watch all active configuration sources. A valid change is debounced and applied to safe runtime settings; provider/model identity for the current session stays stable until a later turn or session when switching clients would be unsafe. Malformed or invalid edits fail closed: the last valid snapshot remains active and a warning is shown. Fix the file and the next reload applies it.

## Trust boundary for repository layers

Workspace root `vtcode.toml`, `.vtcode/vtcode.toml`, and project profiles are repository-controlled. The loader rejects repository-sourced values for:

- non-empty `custom_providers`
- `provider_overrides.<name>.base_url` and `api_key_env`
- provider `auth.copilot.command` and equivalent executable auth commands
- sandbox-relaxing settings such as weakening TLS policy

Put custom providers, endpoint overrides, and credential environment variables in system/user configuration, an explicitly selected config file, or explicit runtime flags.

## Core sections

```toml
default_primary_agent = "build"     # default primary agent

[agent]
provider = "anthropic"
default_model = "claude-opus-5-6"
theme = "ciapre-dark"
max_conversation_turns = 150
reasoning_effort = "none"           # none, minimal, low, medium, high, xhigh, max
ui_surface = "inline"               # inline, auto, alternate

[security]
human_in_the_loop = true
require_write_tool_for_claims = true
auto_apply_detected_patches = false

[tools]
default_policy = "prompt"           # allow, prompt, deny
max_repeated_tool_calls = 2

[tools.policies]
exec_command = "prompt"
apply_patch = "prompt"
code_search = "allow"
write_stdin = "prompt"
request_user_input = "allow"
```

Other frequently used sections:

- `[ui]`: `tool_output_mode`, `tool_display_mode`, `communication_style`, `show_message_timestamps`, `show_turn_timer`, accessibility flags (`reduce_motion_mode`, `high_contrast_mode`, `screen_reader_mode`), `status_line`, `keybindings`, and `[ui.notifications]`.
- `[commands]`: `allow_list`, `deny_list`, `allow_glob`, `deny_glob`, `allow_regex`, `deny_regex`, `approval_prefixes`. Leaving these unset keeps the curated defaults plus 57 deny rules; setting a list replaces that default list.
- `[pty]`: `enabled = true`, `default_rows = 24`, `default_cols = 80`, `max_sessions = 10`, `command_timeout_seconds = 300` (deprecated compatibility key; enforced deadline is `[timeouts] pty_ceiling_seconds`), `stdout_tail_lines = 20`, `scrollback_lines = 400`, optional `preferred_shell`.
- `[context]`: `max_context_tokens = 0` (derive from model capacity), `preserve_recent_turns`, ledger settings under `[context.ledger]`.
- `[syntax_highlighting]` and `[prompt_cache]` for rendering and caching.
- `[agent.harness]`: orchestration, budgets, continuation limits. See [[Full-Automation]].
- `[automation.full_auto]` and `[automation.scheduled_tasks]` (`enabled = false` by default).
- `[mcp]` and `[mcp.ui]`. See [[MCP-Integration]].
- `[debug]`: `enable_tracing = false`, `trace_level = "info"`, `trace_targets = []`.
- `[workspace]`: `use_root_config = false`, `include_context = true`, `max_context_size`, extra `allowed_paths`.

## Lifecycle hooks

Hooks execute shell commands in response to agent events. A matcher can be empty/`*`, an exact string, or a regular expression (validated at load time). Commands run via `sh -c` in the project root with the event JSON on stdin and a 60-second default timeout.

```toml
[hooks.lifecycle]
session_start = [
  { hooks = [{ command = "./scripts/setup.sh" }] }
]
pre_tool_use = [
  { matcher = "Bash", hooks = [{ command = "./scripts/check-bash-syntax.sh", timeout_seconds = 10 }] }
]
```

Supported events include `session_start`, `session_end`, `subagent_start`, `subagent_stop`, `user_prompt_submit`, `pre_tool_use`, `post_tool_use`, `permission_request`, `pre_compact`, `stop`, `task_completion`, `task_completed`, and `notification`. Environment variables include `VT_PROJECT_DIR` / `CLAUDE_PROJECT_DIR`, `VT_SESSION_ID`, `VT_HOOK_EVENT`, and `VT_TRANSCRIPT_PATH`.

Workspace-controlled hooks require an explicit approval of the exact command set before any hook runs; any change to the commands invalidates that approval and asks again. See [[Security]].

## Environment variables and overrides

Environment variables such as `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` participate in API-key selection but do not bypass validation. `VTCODE_CONFIG_PATH` selects the explicit file layer; `VTCODE_CONFIG`/`VTCODE_DATA` override user roots. `VTCODE_DISABLE_CRON=1` disables all scheduling, and `VTCODE_REDUCE_MOTION`, `VTCODE_HIGH_CONTRAST`, `VTCODE_SCREEN_READER` set accessibility presentation.

## Precedence edge cases and compatibility

- Bare top-level `default_provider` / `default_model` aliases are promoted per layer into `[agent] provider` / `default_model` before merging.
- Legacy `config.toml` `[preferences]` model choices migrate once into the canonical user `vtcode.toml`; they are no longer an active layer.
- `[features]` is a Codex-compatible table; `human_in_the_loop` belongs under `[security]`, not `[features]`.
- `vtcode init` scaffolds `vtcode.toml`, `.vtcodegitignore`, `.vtcode/README.md`, and `AGENTS.md`; existing files are preserved unless `--force` is passed.

## Related

- [[Providers]] — provider setup and custom providers
- [[Security]] — tool policies and approvals
- [[Full-Automation]] — automation-only config keys
- [Configuration precedence](https://github.com/vinhnx/VTCode/blob/main/docs/config/configuration_precedence.md) · [User data directories](https://github.com/vinhnx/VTCode/blob/main/docs/guides/user-data-directories.md) · [Lifecycle hooks](https://github.com/vinhnx/VTCode/blob/main/docs/guides/lifecycle-hooks.md)
