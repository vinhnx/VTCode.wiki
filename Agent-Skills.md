# Agent Skills

VT Code supports the open **Agent Skills** `SKILL.md` format for repository, user, admin, and bundled system skills. A skill is a directory with a required `SKILL.md` plus optional `scripts/`, `references/`, and `assets/`.

## Discovery order

1. Nearest ancestor `.agents/skills` from the current working directory up to the git repository root
2. `~/.agents/skills`
3. `/etc/codex/skills`
4. Bundled system skills (only after consent)

Secondary interoperability roots are also scanned:

- `.claude/skills/` at each ancestor and `~/.claude/skills/` (lower priority than canonical `.agents/skills`; bridged paths are deduplicated)
- `$CODEX_HOME/skills`

Name collisions resolve nearest repository skill first, then user, admin, system. VT Code also honors disabled entries from `~/.codex/config.toml`:

```toml
[[skills.config]]
path = "/path/to/skill/SKILL.md"
enabled = false
```

`.claude/skills` and `$CODEX_HOME/skills` are compatibility surfaces VT Code reads but does not own.

## SKILL.md format

```markdown
---
name: my-skill
description: Explain what this skill does and when to use it.
license: Apache-2.0
compatibility: Requires git and network access
allowed-tools: Read Write Bash
argument-hint: "[expected argument]"
metadata:
  owner: platform-team
---

Instructions and procedures the agent follows when this skill is selected.
```

Required frontmatter fields:

- `name`
- `description`

Optional spec fields: `license`, `compatibility`, `metadata`, and experimental `allowed-tools`. VT Code client extensions parsed from frontmatter: `argument-hint` and `disable-model-invocation` (hides the skill from the model-facing catalog while keeping it available for explicit activation).

Legacy VT Code fields such as `version`, `author`, `when-to-use`, `when-not-to-use`, `model`, `mode`, `context`, `agent`, `network`, `permissions`, and container flags are rejected. `agents/openai.yaml` is Codex-specific and ignored by design.

## Prompting and activation

- Explicit mention wins (`Use the my-skill skill`); implicit matching uses `description`.
- Full `SKILL.md` bodies load only when a skill is selected; referenced resources load on demand.
- Catalog modes are `lean` (default: name, description, path, scope) and `full` (adds `compatibility` and `allowed-tools`). Up to 10 skills inline; overflow links to `list_skills`.
- Activated skills render inside bounded `<untrusted_skill_instructions>` tags with a 32 KiB body cap and an activation directory for resolving relative `scripts/`/`references/`/`assets/` paths. Host tool and sandbox policy remain authoritative.
- Skill sub-conversations run under the same permission policy and loop detection as host tools. Textual `<tool_call>` markup from gateway-style models is parsed only outside fenced blocks and flows through normal approval.

## Bundled skills and consent

Three bundled skills ship inside the binary: `cmd-review`, `skill-creator`, and `skill-installer`. They are extracted to `<data-dir>/skills/.system` only after you allow it. The first-run wizard and Desktop consent card record the answer as `skills.bundled.enabled` in your user configuration.

- While the key is unset, nothing is installed.
- Declining or disabling later removes the cache; VT Code keeps working and reports how to re-enable features that need the bundled set.
- Re-enable through `/config`, user `vtcode.toml`, `/doctor`, or by re-running setup. Changes apply to new sessions.
- MCP servers are never installed automatically.

## Security and approvals

Selecting a skill that needs review is content-scoped: **Always approve** persists `load_skill:<name>@<sha256>`, covering every file in the skill directory. Editing `SKILL.md` or any bundled script changes the digest and triggers a fresh review. Name-only or tool-level legacy approvals do not grant this exemption.

## CLI

```bash
vtcode skills list
vtcode skills info my-skill
vtcode skills create my-skill          # scaffold a spec-first SKILL.md
vtcode skills validate ./.agents/skills/my-skill
vtcode skills config
```

Slash commands are themselves skill-backed (`cmd-status`, `cmd-review`, etc.) and can be inspected via `/skills info cmd-name` or `/skills use cmd-name ...`. Prompt-oriented commands ship as bundled system skills; built-in session commands support `info` and `use` but not `load`. They are excluded from the default prompt-side skill index to keep context lean.

## Authoring tips

- Scaffold includes `Gotchas`, `Output Format`, `Checklist`, and `Validation` sections.
- Keep bundled `scripts/` non-interactive: support `--help`, `--format json|text`, `--output -|FILE`, and `--dry-run`; send structured data to stdout and diagnostics to stderr; prefer idempotent behavior.
- Describe reusable procedures rather than single answers; reference long templates under `assets/`.
- Use canonical `.agents/skills/` and bridge `.claude/skills` with one relative symlink if you need Claude Code interoperability.

## Related

- [[Agent-Plugins]]
- [[Getting-Started]]
- [[Configuration]]
- [Agent Skills guide](https://github.com/vinhnx/VTCode/blob/main/docs/skills/skills_guide.md) · [Agent Skills specification](https://agentskills.io)
