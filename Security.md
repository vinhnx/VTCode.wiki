# Security

VT Code uses a defense-in-depth security model for tool execution, repository configuration, and approvals. The [security guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/security.md) is the user-facing reference; the [security model](https://github.com/vinhnx/VTCode/blob/main/docs/security/security_model.md) documents the internal layers.

Report vulnerabilities privately through [GitHub Security Advisories](https://github.com/vinhnx/VTCode/security/advisories/new), not public issues.

## Workspace instructions are context, not policy

`AGENTS.md`, `CLAUDE.md`, and `.vtcode/rules/` are workspace context loaded for the model. They help explain project conventions but are not a security boundary: they cannot grant permissions, bypass the sandbox, or replace executable validation. Review instruction files from untrusted repositories like any other repository content.

## Execution layers

1. **Command allowlist**: only nine safe commands are directly allowed in restricted execution: `ls`, `cat`, `cp`, `head`, `printenv`, `pwd`, `rg`, `sed`, and `which`. Destructive commands (`rm`, `dd`, `shred`), privilege escalation (`sudo`, `su`), system modification (`chmod`, `chown`, `systemctl`), container tools (`docker`, `kubectl`), network commands (`curl`, `wget`, `ssh`), and OS schedulers (`crontab`, `at`) are blocked by default.
2. **Per-command argument validation**: each allowed command has its own validator. Unknown flags and execution flags (`rg --pre`, `sed -e`, `find -exec`) are rejected.
3. **Workspace isolation**: paths are normalized and checked against the workspace root. Path traversal (`../`), symlink escapes, and absolute paths outside the workspace are rejected. `apply_patch` preflights target containment before editing.
4. **Sandbox integration**: platform sandboxes constrain filesystem and network access. `vtcode debug capabilities` shows supported mechanisms; `vtcode debug seatbelt --cmd ...` (macOS) and `vtcode debug landlock --cmd ...` (Linux) run a command under the workspace sandbox policy.
5. **Human-in-the-loop approvals**: see below.
6. **Shell shape validation and approval learning**: commands are checked using raw shell text at preflight, read-only classification, and approval learning. Read-only learned families (`sed -n`, write-free `awk`, safe `find`) can reuse persistent approvals; mutating shapes (`awk print > file`, `find -delete`, `sed -i`) stay exact-only and never inherit a family approval. `find` with dynamic shell syntax is rejected.
7. **Workspace hook approval**: repository-controlled lifecycle hooks are gated by an explicit approval of the exact command set (see below).
8. **Repository provider trust boundary**: repository-controlled layers cannot define `custom_providers`, provider `base_url`/`api_key_env` overrides, executable provider auth commands, or relax the TLS policy.
9. **Durable workspace protection**: common agent and VCS directories are pinned as write-protected unless explicitly allowed, including `.git`, `.vtcode`, `.codex`, `.agents`, `.claude`, `.cursor`, `.gemini`, `.windsurf`, `.opencode`, `.devin`, `.vscode`, and `.idea`.

## Approvals and persistence

When a tool call needs review, the approval dialog offers three choices:

- **Approve Once**: no persistence.
- **Allow for Session**: remembered in memory for the current session only.
- **Always approve**: saved for the current workspace. Saved approvals expire after **30 days**; re-approving refreshes the timestamp.

Saved and session approvals pin the content they reviewed. For `load_skill`, approvals are content-scoped (`load_skill:<name>@<sha256>`) across every file in the skill directory, so editing `SKILL.md` or a bundled script prompts again. For `web_fetch`, **Allow for Session** remembers the exact host, while **Always approve** remembers the parent domain (never a bare TLD or public suffix). Explicit denies and policy gates always win over saved approvals.

```text
/approvals            list remembered approvals and ages
/approvals clear      forget all remembered approvals
```

Interactive approval records live in `tool-policy.json` in the canonical config directory; they are not edited manually.

## Workspace lifecycle hook gate

If a workspace defines lifecycle hook commands in repository-controlled files (`vtcode.toml`, `.vtcode/`, project profiles, agent specs), VT Code gates the entire lifecycle engine. No hook runs until you approve the exact command set, bound to a SHA-256 digest:

- Interactive sessions show every `sh -c` command, the workspace, and the working directory. Approval persists per workspace + digest.
- Auto and non-interactive sessions skip hooks unless a persisted approval matches the current digest.
- Any change to hook commands invalidates the approval and requires a new review.

User-level hooks in the canonical user `vtcode.toml` run without approval when the workspace defines no hook content of its own.

## Full access mode

Full access is an explicit, session-only opt-in:

- Start with `vtcode --full-access`, choose **Full access** in `/permissions`, or pick it in the Desktop permission control.
- It disables the process sandbox for shell execution and automatically approves promptable calls after a confirmation that discloses files, terminal, and network access.
- Explicit tool/command denies, hook denials, planning restrictions, and hard command-safety checks still apply. Direct file tools may retain workspace boundaries.
- The mode is never persisted or inherited by new sessions; configuration reloads and agent switches do not silently change the selected mode.
- It cannot be combined with full-auto, and selecting it does not grant workspace trust or persist full-auto settings.

`--dangerously-skip-permissions` is a separate CLI flag: it auto-approves promptable actions while respecting explicit denies and policy blocks.

## Transport cryptography

VT Code pins Rustls 0.23.48+ with `aws-lc-rs`. The default `security.post_quantum_tls = "prefer"` prefers the hybrid `X25519MLKEM768` key exchange and falls back to classical X25519 when needed. To reject classical key exchange and AES-128-only suites:

```toml
[security]
post_quantum_tls = "require"   # restrict to X25519MLKEM768 + TLS 1.3 AES-256-GCM
```

Set this only in user-level configuration or an explicitly selected config file; repository layers cannot set process-wide TLS policy. Changing it requires a restart.

## Tool policy configuration

```toml
[tools]
default_policy = "prompt"          # allow, prompt, deny

[tools.policies]
exec_command = "prompt"
apply_patch = "prompt"
code_search = "allow"
write_stdin = "prompt"
some_tool = "deny"
```

```toml
[commands]
# allow_list = ["ls", "pwd", "git status"]
# deny_list = ["rm -rf /", ":(){ :|:& };:"]
# allow_glob = ["git *"]
# deny_glob = ["rm *", "sudo *"]
# approval_prefixes = ["cargo test"]
```

Leaving these lists unset keeps the curated defaults plus 57 deny rules; writing a list replaces that default list for that key. Configure narrow lists deliberately.

## Best practices

- Review `/approvals` periodically; they expire after 30 days and `/approvals clear` forgets them.
- Use **Approve Once** for unfamiliar operations and **Always approve** only for trusted tools or hosts.
- Treat repository instruction files, hooks, and skill/plugin content as untrusted until reviewed.
- Keep custom providers and endpoint overrides in user configuration, never in a committed workspace file.
- During `--full-auto`, keep the allow-list narrow and review the acknowledgement profile; see [[Full-Automation]].

## Related

- [[Configuration]]
- [[Full-Automation]]
- [[Providers]]
- [Security guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/security.md) · [Security policy](https://github.com/vinhnx/VTCode/security/policy)
