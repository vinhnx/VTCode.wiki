# Interactive Mode

The VT Code terminal UI combines keyboard-first navigation with quick input triggers and slash commands. Press `?` on an empty input line while running to open the in-app shortcut overlay. The authoritative shortcut list lives in the [Keyboard Shortcuts guide](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/keyboard-shortcuts.md).

## Composer and queue

| Keys | Idle | Active turn |
| --- | --- | --- |
| `Enter` | Submit draft | Steer the live turn; slash commands and attachments queue for their own turn |
| `Tab` or `Ctrl+Enter` | Submit draft; on an empty draft processes the newest queued message | Queue draft; each queued draft dispatches in FIFO order |
| `Tab` (first) | Accept a visible ghost suggestion | Same |
| `Shift+Tab` | Cycle primary agents forward (`BackTab` cycles backward) | Mode switch is locked while a turn is active |
| `Shift+Enter`, `Alt+Enter`, `Ctrl+J`, `\`+`Enter` | Insert newline | Same |
| `Esc Esc` | Clear input, or on empty input open the rewind picker | Clear current logical line; on empty input open the rewind picker |

- **Agent cycling** is `Shift+Tab` only. Plain `Tab` never cycles; it enqueues while busy.
- Queued-input edit: `Alt+Up` pops the newest queued message back into the composer.
- Busy `Enter` behavior can be set to queue instead of steer with `ui.busy_enter_behavior = "queue"`.
- `/stop`, `/pause`, and `/resume` are handled immediately. `/pause` pauses at the next model, tool, or approval boundary; `/resume` resumes a paused run, or opens archived sessions when idle. `/stop` cancels the active run.
- `Ctrl+P`/`Ctrl+N` always traverse history; `Up`/`Down` stay inside a multi-row draft.

## Line editing and history

| Keys | Action |
| --- | --- |
| `Cmd+A`, `Cmd+Backspace`, `Ctrl+U`, `Ctrl+K` | Clear input / clear current line / delete to line end |
| `Cmd+Left/Right`, `Ctrl+A`/`Ctrl+E`, `Home`/`End` | Line or buffer start/end |
| `Ctrl+W`, `Alt+D`, `Alt+F`/`Alt+B` | Delete previous/next word, move by word |
| `Ctrl+T` / `Alt+T` | Transpose characters / words (or toggle tool summaries) |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+G` | Open the external editor (composer draft, or the persisted plan from the approval overlay) |
| `Ctrl+R` or `Ctrl+S` | Open the command history picker; `Ctrl+S` also cycles scope (`Everywhere` → `Project` → `Session`) |
| `Ctrl+C` twice within 1s | Exit |

Multiline input also works via paste collapse: large multi-line pastes collapse to a one-line summary, click or paste again to expand, and `Shift+Ctrl+V` pastes raw content. Video files are sampled as frames with `ffmpeg`/`ffprobe` when read by a vision-capable model rather than uploaded directly.

## Quick input triggers

| Input | Action |
| --- | --- |
| `/` at start | Slash command (`/help` lists all) |
| `#` at start | Custom prompts picker |
| `!` at start | Bash mode (direct execution) |
| `@` | Workspace file picker (`Alt+Enter` references a folder as `@dir/`) |
| `@agent-<name>` | Delegate to a child agent (`@agent-<plugin>:<name>` for plugin agents) |
| `Alt+P` | Toggle ghost suggestion; `Tab` accepts |

## Slash commands

Slash commands are skill-backed (`cmd-status`, `cmd-review`, and so on) and the `/name` form remains the compatibility alias. Run `/help` or `/help <command>` for usage.

- **Session**: `/clear [new]`, `/new`, `/compact [edit-prompt|reset-prompt]`, `/resume`, `/fork`, `/rewind [turn] [conversation|code|both]`, `/redo`, `/transcript [stats|clear|export]`, `/share [json|markdown|html]`, `/copy`, `/history`
- **Status**: `/status`, `/splash`, `/doctor [--quick|--full|prompt-audit]`, `/explain`, `/stats`
- **Configuration**: `/config [memory|permissions|model|ide|tasks|jobs|log|subprocess|notify|checkup|<path>|reset]`, `/model` (alias `/models`), `/theme <theme-id>`, `/mode [agent-name]`, `/permissions`, `/approvals [list|clear]`, `/statusline`, `/terminal-setup`
- **Auth**: `/login [provider]`, `/logout [provider]`, `/auth [provider]`, `/refresh-oauth [provider]`, `/secret [list|status|add|delete|migrate|help]`
- **Workflow**: `/plan [task]` and `/plan off`, `/goal [<objective>|status|edit|pause|resume|clear|budget ...]`, `/review [instructions | flags]`, `/fast [on|off]`, `/agent [list|threads|inspect|close|create|edit|delete]`, `/skills`, `/plugin`, `/mcp`, `/local`, `/webmcp`
- **Updates and help**: `/update [check|install] [--force]`, `/docs`, `/feedback`, `/donate`, `/init [--force]`, `/desktop` (CLI → Desktop handoff, macOS), `/exit`

Notes:

- `/review` runs as a read-only agent turn and accepts free-form focus instructions or legacy flags (`--last-diff`, `--target <expr>`, `--file <path>`, `--style`). Instructions describe focus only and never become shell arguments.
- `/goal` keeps working across turns toward a persistent objective. Automatic continuations are bounded by `agent.harness.continuation.goal_turns` (default 12; `0` disables) and pause on stalls (`goal_stall_turns`, default 3), blocked status, token budget, or user input.
- `/fast` toggles native OpenAI ultrafast or Anthropic fast mode on eligible models; `/fast on` persists the selection.
- `/explain` summarizes the latest task without a model call; add `--details`, `--scope session`, `--web`, or `--export html`.
- `/local` manages Ollama, LM Studio, and llama.cpp server readiness. See [[Local-Models]].
- Headless/desktop-service sessions degrade interactive modals to plain text so a turn never wedges on a missing picker.

## Transcript Review and fullscreen

`Ctrl+T` (or `Alt+O`) opens Transcript Review, where you can toggle rich/raw (`r`), search (`/`), scroll with `j`/`k` or paging keys, open the content in an editor (`v`), hand it to native scrollback (`[`), or close (`q`). Screen-reader mode always opens review in raw mode.

Fullscreen alternate-screen mode adds `PgUp`/`PgDn` scrolling, `Ctrl+Home`/`Ctrl+End`, mouse-wheel scrolling, and a sticky prompt preview. `ui.alternate_screen` selects `"always"` or `"never"`; `agent.ui_surface = "alternate"` switches the inline surface.

## Background commands and local agents

- `Ctrl+B` hands an active foreground command to the background without killing it and returns a stable `session_id`. With no foreground command, it opens the Local Agents panel.
- Background tasks are waited on, polled, written to, inspected, terminated, or closed with `write_stdin` session actions. A runtime retains at most three live background processes and never evicts one for a fourth.
- `Alt+S` focuses the Local Agents inline view; `Down` on an empty composer opens it when local agents exist. `Ctrl+E` expands it to about 75% height. The input status line shows `Running N background task(s)...` while work is active.
- Foreground `!` commands keep their status in the input area; `Esc` collapses verbose output without killing the job.

## Accessibility and display

- `ui.reduce_motion_mode = true` or `VTCODE_REDUCE_MOTION=1` keeps progress labels visible while stopping shimmer and spinner animation. When unset, supported OS reduce-motion preferences are honored. Set `ui.reduce_motion_keep_progress_animation = true` to keep progress animation despite reduced motion.
- `ui.high_contrast_mode = true` or `VTCODE_HIGH_CONTRAST=1` raises the effective contrast floor to WCAG AAA 7.0:1.
- `ui.screen_reader_mode = true` or `VTCODE_SCREEN_READER=1` opens Transcript Review in raw mode and forces the inline surface.
- Completed turns carry one wall-clock footer (`· 3:12 PM · 42s`); disable footers with `ui.show_message_timestamps = false`.
- Rebindable actions such as `open_transcript_review`, `toggle_task_panel`, `scroll_page_up/down`, `interrupt`, and history/queue actions live under `ui.keybindings`. Composer editing keys (`Tab`, `Esc`, `Cmd+A`, arrows, readline) are intentionally fixed.

The macOS desktop app ports the same surface with native adaptations (`Cmd+.` interrupts, `Cmd+Enter` queues, `?` opens Settings→Shortcuts). CLI `interrupt`, `open_model_picker`, and `edit_queue` rebindings import into the desktop Shortcuts page.

## Related

- [[Getting-Started]]
- [[Planning-Workflow]]
- [[Configuration]]
- [Keyboard shortcuts reference](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/keyboard-shortcuts.md) · [Command reference](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/commands.md) · [Interactive mode details](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/interactive-mode.md)
