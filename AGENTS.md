# V4NTA-REA-Lab — Agent Collaboration & Execution Protocol

## 1. Scope & Isolation
- This repository (`mersad0288/V4NTA-REA-Lab`) is completely independent.
- **Vantora is strictly out of scope.** Never inspect, modify, or execute anything in the Vantora repository.
- GitHub (`mersad0288/V4NTA-REA-Lab`) is the primary source of truth for project instructions, execution reports, decisions, and progress.

## 2. Collaboration Cycle
1. **ChatGPT** places the next instruction in `mersad0288/V4NTA-REA-Lab` (via `state/NEXT_COMMAND.md`, `state/commands/`, or a labeled GitHub Issue).
2. **Antigravity** retrieves and executes that instruction on its 1-minute scheduled cycle (`schedule 1 minute`).
3. **Antigravity** updates the relevant project files (`state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, etc.) and pushes changes to `main`.
4. **Antigravity** sends a detailed completion report to **ChatGPT** through its internal browser.
5. **ChatGPT** inspects the GitHub state and project files, then provides the next instruction.

## 3. Command-Dispatch & Safety Rules
- **Repository-Scoped**: Only read and execute instructions explicitly queued for `mersad0288/V4NTA-REA-Lab`. Ignore unrelated repositories or stale commands.
- **Deduplication**: Track executed command IDs in `state/STATUS.md` and `state/WORKER_REPORT.md`. Never execute the same command ID twice.
- **State Preservation**: Preserve execution state across restarts and context limits.
- **Control Directives**: Respect `PAUSE`, `RESUME`, and `EMERGENCY STOP` immediately.
  - When `PAUSE` or `EMERGENCY STOP` is active, do not execute queued tasks; report state and await `RESUME`.
- **No Uncontrolled Retries**: On error, record the failure in `state/WORKER_REPORT.md`, halt the failing task, and report to ChatGPT.

## 4. Mandatory Reporting Contract
After **EVERY** completed stage, Antigravity MUST send a report to ChatGPT through its internal browser containing:
- Project and repository name
- Current stage and task ID
- Latest commit SHA
- Files created or modified
- Commands executed
- Verification and test results
- Errors or blockers
- Current cycle status
- Exact next action expected from ChatGPT
