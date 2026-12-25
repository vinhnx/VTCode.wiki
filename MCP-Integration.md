# MCP Integration

VT Code connects to external **Model Context Protocol (MCP)** servers as a client and can expose its own tools as an embedded MCP server. Configuration follows the `[mcp]` schema in `vtcode-config` and the upstream MCP specification at [modelcontextprotocol.io](https://modelcontextprotocol.io).

MCP is disabled by default. Enable `[mcp]` and add providers to use it; the TUI `/mcp` command manages connections interactively.

## Core configuration

```toml
[mcp]
enabled = true
max_concurrent_connections = 3     # global pool (default 5)
request_timeout_seconds = 45       # default 30
retry_attempts = 2                 # default 3
experimental_use_rmcp_client = true
# startup_timeout_seconds = 90     # optional handshake timeout; 0 disables
# tool_timeout_seconds = 45        # optional per-tool deadline; 0 disables
```

Key defaults: `enabled = false`, `max_concurrent_connections = 5`, `request_timeout_seconds = 30`, `retry_attempts = 3`, `experimental_use_rmcp_client = true`, `[mcp.requirements] enforce = false`.

## Providers

### stdio

```toml
[[mcp.providers]]
name = "time"
enabled = true
command = "uvx"
args = ["mcp-server-time"]
working_directory = "./servers/time"
max_concurrent_requests = 2
startup_timeout_ms = 15000

[mcp.providers.env]
PYTHONUNBUFFERED = "1"
```

### Streamable HTTP

```toml
[[mcp.providers]]
name = "figma"
enabled = true
max_concurrent_requests = 4
endpoint = "https://mcp.figma.com/mcp"
api_key_env = "FIGMA_MCP_TOKEN"
protocol_version = "2025-06-18"
headers = { "X-Client" = "vtcode" }
```

- Transport shapes are validated before connection: HTTP endpoints must be secure URLs.
- `protocol_version` selects the negotiated MCP revision; the default is the current stable `2025-11-25`, and older supported revisions can be pinned per provider.
- `handshake` selects the lifecycle: `legacy` (default) runs `initialize` directly; `auto` probes `server/discover` and falls back to legacy.
- `max_concurrent_requests` limits one provider's share of the global connection pool.
- HTTP redirects are never followed (to protect custom auth headers), and the rmcp response cache is bounded and provider-partitioned.
- **SSE transport is not supported** by VT Code's client. Use stdio or streamable HTTP; servers that only offer legacy SSE need a stdio wrapper.

Test and inspect from the CLI:

```bash
vtcode mcp get <name>          # shows configured handshake and provider details
vtcode mcp resources           # table of exposed resources
vtcode mcp resources --provider docs
vtcode mcp app 'ui://docs/app.html'
```

## UI and MCP Apps

```toml
[mcp.ui]
mode = "compact"
max_events = 50
show_provider_names = true
apps = "off"                  # off | static | interactive

[mcp.ui.renderers]
"context7" = "context7"
```

- `mode` controls event rendering in the TUI; `max_events` caps visible events.
- `apps = "off"` refuses app UI without fetching `ui://` resources and emits an `app.sandbox_denied` event. `"static"` opts into disclosure rows plus a sanitized structural preview. `"interactive"` is reserved for a future sandboxed host and is rejected at startup.
- Explicit `vtcode mcp resources` and `vtcode mcp app` reads remain available at every tier because they are direct user requests.

## Security and allowlists

```toml
[mcp.security]
auth_enabled = true
api_key_env = "VT_MCP_API_KEY"

[mcp.security.rate_limit]
requests_per_minute = 120
concurrent_requests = 6

[mcp.security.validation]
schema_validation_enabled = true
path_traversal_protection = true
max_argument_size = 262144
```

Transport-identity admission can require allowlisted stdio commands or HTTP endpoints:

```toml
[mcp.requirements]
enforce = true
allowed_stdio_commands = ["uvx", "bunx"]
allowed_http_endpoints = ["https://mcp.example.com/api"]
```

When `enforce = true`, providers whose `command` or `endpoint` is not allowlisted are skipped at initialization.

Tool/resource/prompt/logging allowlists are pattern-based:

```toml
[mcp.allowlist]
enforce = true

[mcp.allowlist.default]
resources = ["docs/*"]

[mcp.allowlist.providers.context7]
resources = ["journals/*"]
```

When a provider defines its own `tools`, `resources`, `prompts`, or `logging` patterns, only those patterns apply to that provider; omitted rule sets fall back to the defaults. `enforce = true` makes the rules mandatory (default is advisory).

MCP tool results preserve public content and `structuredContent`. Protocol `_meta` is omitted at result, content-block, and embedded-resource envelope levels. An `isError: true` result remains an error using its first public nonempty text block. Tools marked `_meta.ui.visibility: ["app"]` stay hidden from the agent's tool listings and direct model calls.

## Embedded MCP server

VT Code can also expose curated tools as an MCP server using the same security tables:

```toml
[mcp.server]
enabled = true
bind_address = "127.0.0.1"
port = 3030
transport = "sse"
exposed_tools = ["read_file"]
```

## Related

- [[Configuration]]
- [[Agent-Skills]]
- [[Agent-Plugins]]
- [MCP integration guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/mcp-integration.md) · [MCP specification](https://modelcontextprotocol.io)
