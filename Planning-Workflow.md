# Planning Workflow

The planning workflow lets you research and agree on a plan before any code changes. It is driven by the built-in read-only `plan` primary agent and the `/plan` slash command. Planning is discussion-first: the agent investigates the repository, cites evidence, applies reasonable defaults, and asks only when a material choice remains.

## Starting and exiting planning

- Pick the `plan` agent (`/plan`, the agent picker, `Shift+Tab` cycling, or `default_primary_agent = "plan"`), or run `/plan [task]`.
- `/plan off` cancels an active planning workflow without implementing its draft and restores the previous execution agent (`build`/`auto`).
- Execution agents may suggest entering planning via `start_planning` when a request is demanding or multi-phase. Under an interactive policy a confirmation prompt appears (`Enter Planning workflow` / `Continue without Planning workflow`); full-auto and skip-confirmations policies accept the suggestion directly.
- Mode switches are locked while a turn is actively processing; `/plan` typed mid-turn is dropped with a notice.

The `plan` agent has read-only access: file reads, search, web fetch/search, safe inspection/validation commands when policy allows, and `request_user_input`. The planning dispatch gate hard-blocks mutating tools and non-allow-listed shell commands before execution, so posting those tools in its catalog does not weaken plan safety. The `plan` agent is excluded from approved-plan execution routing.

## Intent phrases

When a plan is ready for review:

- **Present/approve for implementation**: `implement`, `approve`, `lgtm`, `ship it`, `yes`, `continue`, `go`, `start`, or select **Execute** in the review gate.
- **Stay in planning**: `stay in planning` or revise the `<proposed_plan>` block. This overrides any exit phrase.
- **Cancel without implementation**: `no`, `cancel`, `abandon plan`, `/plan off`, or switch away from the `plan` agent.

The agent cannot self-approve by editing the plan file and remaining in plan mode.

## Plan draft and validation

The planning agent emits exactly one `<proposed_plan>` block when ready. The runtime — not the agent — validates and persists the draft to `.vtcode/plans/<plan>.md`, then exposes approval controls.

Canonical required sections (case-insensitive; optional sections are tolerated):

- `Summary`
- `Implementation Steps`
- `Test Cases and Validation`
- `Assumptions and Defaults`

Short aliases `Steps`, `Validation`, and `Assumptions` are accepted. Optional sections include `Expected Outcomes` and `Dependencies and Prerequisites`. Each numbered implementation step must name a concrete file, symbol, behavior, or other target and include a non-empty `verify:`/`verification:` command or check.

Invalid candidates (missing sections, placeholders, unresolved open questions/decisions, missing verification) are rejected before persistence and cannot overwrite an existing valid draft. VT Code gives the model up to two repair requests; if still invalid, planning remains active with the validator reasons visible, then ends blocked and waits for revised input. Draft artifacts on disk are the single source of truth, not chat history.

## Approval gate

Approval is accepted only for a persisted, validated plan with a persisted `task_tracker` checklist distilled from the plan's numbered/checkbox steps. If the tracker cannot be created or persisted, the workflow stays in planning and no execution turn starts.

The approval overlay offers:

- **Implement in current context** (targets `build`)
- **Clear transient context and implement** in a fresh thread (targets `build`; preserves the plan and task tracker while resetting transcript and turn budgets)
- **Stay in Plan mode**

`auto` is selected only by an explicit **Switch to Auto** choice or an explicitly configured full-auto policy. `build` and `auto` share the same tool catalog and runtime safety gates; the only intended difference is confirmation policy. An explicit Plan-mode request or `/plan` always requires separate plan approval, even with full-auto or command auto-approval enabled. Without an interactive approval surface, the plan waits for input.

On the TUI, the approval overlay shows a compact synopsis; the complete plan markdown is appended to the scrollable transcript and available from the plan file. On the desktop app, the approval panel offers **Show full plan** and **Open in inspector**, and **Edit plan** opens the configured external editor before re-showing approval. Approval schedules one implementation turn through the validated handoff sequence: validate plan, persist/verify tracker, resolve telemetry, leave planning, select destination, refresh permissions and tool catalogs, then enqueue the implementation turn.

## Mid-execution replans

While executing an approved plan, the agent may emit a `<proposed_plan>` revision if the repository no longer matches the plan (for example, renamed paths or materially changed scope). The runtime validates and persists it as a new draft and publishes normal approval events. While the approved execution turn is in flight, the revision continues automatically without a second confirmation gate, up to two times in a row; further revisions go through ordinary approval routes. Changes that materially expand scope require review.

## Clarification interviews

When a material choice blocks planning, the agent calls `request_user_input`. The inline interview wizard presents selectable answers and resumes planning with the chosen answer. Questions stay pending until you answer; resumed sessions always wait for fresh input rather than self-driving.

## Budgets and limits

Planning and execution turns are bounded by wall-clock and tool-output budgets. Tool previews share a per-turn budget (~96 KiB in planning, ~64 KiB in execution; plan-mode inspections default to a smaller per-result preview) and exhausted reads become metadata stubs, scheduling a tool-free synthesis pass so the turn converges with the evidence already gathered. Verification commands, interviews, and plan-draft re-reads stay open after exhaustion.

## Best practices

1. Specify the goal, files, functions, constraints, and desired behavior.
2. Ask the agent to record trade-offs and open decisions before implementation.
3. Keep the planning agent read-only; switch to `build`, `auto`, or `review` when you are ready to implement.
4. Review the plan file at `.vtcode/plans/<plan>.md` and the approval overlay before executing.

## Related

- [[Full-Automation]]
- [[Interactive-Mode]]
- [[Configuration]]
- [Planning workflow guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/planning-workflow.md) · [Command reference](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/commands.md)
