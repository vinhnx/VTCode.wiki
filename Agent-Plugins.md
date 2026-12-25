# Agent Plugins

VT Code supports the **Agent Plugins 1.0.0** portable package format. A plugin is a directory containing a root `plugin.json` manifest, optional `skills/*/SKILL.md` Agent Skills, and optional `mcp.json` MCP server configuration. Once installed, its skills and MCP servers become available to VT Code.

## Layout

```text
my-plugin/
├── plugin.json
├── skills/
│   └── my-skill/
│       ├── SKILL.md
│       ├── scripts/
│       └── references/
└── mcp.json
```

`plugin.json` requires two fields:

- `$schema`: must be `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`
- `name`: 1–64 characters of `a-z`, `0-9`, `-`, `.`; must start and end alphanumeric; must not contain `--` or `..`

Recognized optional fields include `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`, and `extensions`. Unknown top-level fields are non-fatal and reported.

## Discovery roots

- **Project plugin root**: `<workspace>/.agents/plugins/`
- **User plugin root**: `~/.agents/plugins/`

Each immediate child directory containing a valid root `plugin.json` is loaded as a plugin. Skills are discovered from both roots with the project root taking precedence; MCP servers are discovered from both roots at session startup. `vtcode plugins list` and `info` scan both roots.

General skill discovery also uses `.agents/skills` ancestors, `~/.agents/skills`, `$CODEX_HOME/skills`, and the `.claude/skills` interop roots; canonical `.agents/skills` wins on name collisions and bridged paths deduplicate. See [[Agent-Skills]].

## Skills

Plugin skills come from `skills/*/SKILL.md` (immediate children of `skills/` only). A missing `skills/` directory is valid. A `skills` path that is not a directory, or escapes the plugin root, disables only skills for that plugin.

Each `SKILL.md` must resolve inside the plugin root (symlink escapes are skipped) and pass Agent Skills validation. A directory-name mismatch warns but still loads by manifest name; other broken skills are skipped with a warning.

## MCP servers

Plugin MCP servers live in `mcp.json` (`$schema` plus `mcpServers`; unknown top-level fields disable MCP for that plugin). Each entry is validated independently:

- **stdio**: `type`, `command` (single token or `./`-relative; no shell strings), optional `args`, `env`, and `cwd` (`./...`, `${PLUGIN_ROOT}[/...]`, or `${PLUGIN_DATA}[/...]`).
- **streamable-http**: `type`, `url` (absolute http/https, no userinfo/fragment; non-loopback requires TLS), optional literal `headers`.
- **sse**: parsed but skipped (VT Code's MCP client does not support SSE). For the same reason, streamable-http servers must support the spec's streaming behavior.

If `mcp.json` uses a different schema version than `plugin.json`, MCP is disabled for that plugin; other components still load. At startup each server is exposed as a provider named `<plugin-name>.<server-name>` (for example `my-plugin.local`), available through `/mcp` like any configured server.

`PLUGIN_ROOT` (canonical plugin root) and `PLUGIN_DATA` (client-managed `data-dir/plugin-data/<plugin>`, preserved across updates) are injected for stdio servers and expanded once in `args`, `env` values, and `cwd` only. Unrecognized placeholders stay literal.

## Path containment

Every package file read or executed must resolve within the plugin root. `plugin.json` escapes reject the plugin; `skills/` or `mcp.json` escapes disable that component type; `SKILL.md` escapes skip only that skill; stdio `command`/`cwd` escapes skip only that server. Names passed to `plugins add --name` and `plugins remove` satisfy the same rules as manifest names.

## CLI

```bash
vtcode plugins list
vtcode plugins info <name>
vtcode plugins validate <path>
vtcode plugins add <git-url-or-local-path> --name <id>
vtcode plugins remove <name>
```

`plugins add` installs into `~/.agents/plugins/<name>`: git URLs are shallow-cloned, local directories are copied after verifying a valid `plugin.json`. `plugins remove` uninstalls from the user plugin root. To install project-locally instead, clone into `.agents/plugins/<name>` yourself.

Example: the community plugin [vinhnx/vtcode-plugins](https://github.com/vinhnx/vtcode-plugins) bundles general-purpose Agent Skills and is a conformant package to inspect.

```bash
vtcode plugins add https://github.com/vinhnx/vtcode-plugins.git
vtcode plugins info vtcode-plugins
```

## Configuration

```toml
[tools.plugins]
enabled = true
default_trust = "sandbox"    # sandbox (default), trusted, untrusted
allow = ["my-plugin"]
deny = []
auto_reload = true
```

Plugin-provided tools and skills remain subject to host tool and sandbox policy. See [[Security]].

## Related

- [[Agent-Skills]]
- [[MCP-Integration]]
- [[Configuration]]
- [Agent Plugins guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/agent-plugins.md) · [Agent Plugins specification](https://agent-plugins.org/specification)
