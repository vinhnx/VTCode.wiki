# Full Automation

`--full-auto` and `vtcode exec` let VT Code run non-interactively using an explicitly allow-listed set of tools. Full-auto is an execution and permission layer on top of the active primary agent, not a separate primary agent. Use it only when you trust the workspace configuration and have reviewed the safeguards below.

## How full-auto is gated

- `[automation.full_auto].allowed_tools` is a **hard gate**: tools outside the list are denied before execution, and attempts are logged.
- Promptable outcomes inside the list still pass explicit deny checks and tool/command policy, then go through automatic permission review instead of asking.
- Workflow-coordination tools (`task_tracker`, `start_planning`, `request_user_input`) stay available in every mode even if omitted from the list.
- Primary-agent selection still works normally. If no primary agent is explicitly selected or configured, full-auto uses the effective `auto` agent; startup fails fast if no effective `auto` exists.
- `--dangerously-skip-permissions` auto-approves promptable actions while still respecting explicit denies and policy blocks.
- **Full access is not full-auto**: `--full-access` disables the sandbox for an interactive session, is never persisted, and cannot be combined with full-auto. See [[Security]].

`build` and `auto` expose the same write-capable tools and safety gates. The intended difference is confirmation policy; Auto does not bypass command/path policy, verification, budgets, blocked-call fuses, or recovery limits.

## Configure and launch

```toml
[automation.full_auto]
enabled = true
max_turns = 100
require_profile_ack = true
profile_path = "automation/full_auto_profile.toml"
allowed_tools = [
    "exec_command",
    "write_stdin",
    "apply_patch",
    "code_search",
    "task_tracker",
    "start_planning",
    "request_user_input",
    "agent",
]
```

Activation checklist:

1. Enable `automation.full_auto.enabled` and set an allow-list matching your risk tolerance.
2. Keep `require_profile_ack = true` and create the file at `profile_path`. The profile is an acknowledgement document: operator name and timestamp, workspace limitations, escalation contacts, and rollback/monitoring steps. The CLI aborts before launching if it is missing while required.
3. Review tool policies; explicit denies remain enforced.
4. Launch:

```bash
vtcode --full-auto
vtcode exec "refactor the parser module"
```

Read-only or informational requests (summarize, explain, compare, explore with no imperative action clause) end the run once answered instead of triggering autonomous continuation.

## Exec mode

```bash
vtcode exec "run the full test suite and fix failures"   # progress and outcome to stderr
vtcode exec --json "..."                                  # JSONL event stream on stdout
vtcode exec --dry-run "plan the migration"                # force read-only planning
vtcode exec "..." --events events.jsonl --last-message-file summary.md
```

- Progress, summaries, and RPC-style events go to **stderr**; `stdout` stays silent unless `--json` is requested, so pipelines stay clean.
- Exec enforces the same workspace trust checks as the interactive UI. Grant trust via a previous full-auto run, `VTCODE_TRUST_WORKSPACE=full-auto`, or an interactive TTY prompt; otherwise the run aborts with the options listed (`VTCODE_TRUST_WORKSPACE=deny` refuses explicitly).
- Exec uses a harness-managed continuation loop. Completion is accepted only when all `task_tracker` steps are completed and every step-level `verify` command has passed. The first non-zero verification stops and schedules a fresh continuation with the failure summary.
- If no tracker exists yet, exec creates an internal three-step scaffold (`analyze`, `change`, `verify`) persisted under `.vtcode/`.
- `--dry-run` forces plan/read-only enforcement and stays single-pass.

## Propose/verify sub-agent

```toml
[automation.full_auto]
verify_mutations = true
```

When enabled, every mutating call spawns a fresh read-only verifier sub-agent that re-reads the affected files and approves or rejects the change before it is committed. It runs without shared proposer context to avoid confirmation bias and roughly doubles token cost on mutating calls. Default: `false`.

## Orchestrated harness

For longer unattended builds, enable the planner/evaluator harness:

```toml
[agent.harness]
orchestration_mode = "plan_build_evaluate"   # default
max_revision_rounds = 2
# continuation_policy = "all"    # all | exec_only | off
# max_budget_usd = 5.0
# max_tool_wall_clock_secs = 600
# auto_compaction_threshold_tokens = 50000
```

`vtcode exec --full-auto` writes resumable artifacts under `.vtcode/tasks/`:

- `current_spec.md`: high-level execution spec
- `current_contract.md`: observable done criteria and verification contract
- `current_task.md`: tracker state
- `current_evaluation.md`: evaluator output after a completion attempt

Each revision round follows a fixed lifecycle: planner expands the task into spec/contract/feature list/tracker (deterministic fallbacks on planner failure); build executes the tracker until it signals completion; evaluator judges the candidate and returns a verdict; on rejection a replanner rewrites artifacts from evaluator feedback and build re-runs. After `max_revision_rounds` replans the run writes a blocked-handoff artifact rather than silently accepting the candidate.

`agent.harness.max_budget_usd` caps estimated API spend (enforced in both interactive and exec runs); `budget_warning_threshold` defaults to `0.75`. `agent.harness.continuation.goal_turns` (default `12`) and `goal_stall_turns` (default `3`) bound `/goal` continuations.

## Regression evals

```bash
vtcode exec eval --suite my-suite.json --output report.md
# or
vtcode eval --suite my-suite.json
```

A suite JSON describes tasks with prompts, setup/verify commands, and category. The runner uses bounded default concurrency of two, verifies outcomes with environment probes such as command exit codes, and reports per-task `pass@k` and `pass^k` metrics in a deterministic markdown report. Known per-attempt cost is aggregated; unknown pricing is reported separately.

## Durable scheduling

```bash
vtcode schedule create --prompt "review the nightly build" --cron "0 9 * * 1-5"
vtcode schedule create --reminder "push the release branch" --at "15:00"
vtcode schedule list
vtcode schedule delete <id>
vtcode schedule serve
vtcode schedule install-service
```

Scheduling is disabled by default (`[automation.scheduled_tasks] enabled = true`). An installed user service (macOS LaunchAgent, Linux `systemd --user`) keeps durable tasks running when VT Code is not open; Windows service management is not yet supported. `VTCODE_DISABLE_CRON=1` disables every scheduler entry point. Raw `crontab` and `at` commands remain blocked from agent shell execution.

## Related

- [[Planning-Workflow]]
- [[Security]]
- [[Configuration]]
- [Full automation guide](https://github.com/vinhnx/VTCode/blob/main/docs/guides/full-automation.md) · [Exec mode](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/exec-mode.md) · [Scheduled tasks](https://github.com/vinhnx/VTCode/blob/main/docs/user-guide/scheduled-tasks.md)
