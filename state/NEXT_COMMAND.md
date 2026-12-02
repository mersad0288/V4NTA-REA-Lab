# Next Command

- **Command ID**: `REA-DIAG-001`
- **Stage**: Phase 5I — Diagnose Pinned Dry-Run Timeout (Read-Only)
- **Directive**: `EXECUTE_READ_ONLY_DIAGNOSTICS`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Branch**: `main`

## Purpose

Investigate why the Phase 5H pinned dry-run produced no output and timed out after 180 seconds. This command is diagnostic only. Do not rerun REA setup yet.

## Authorized read-only checks

Run in a fresh, non-elevated PowerShell session, from `C:\Users\Admin` (outside all project repositories):

1. Capture the previous task log:
   - Read the exact log path recorded for `task-733`:
     `C:\Users\Admin\.gemini\antigravity\brain\15268d2a-f0e8-464a-8551-2df32f99030d\.system_generated\tasks\task-733.log`
   - If it no longer exists, report that; do not search unrelated user data.

2. Inspect npm diagnostics without clearing or changing anything:
   - `npm config get registry`
   - `npm config get cache`
   - `npm cache verify` (timeout 120 seconds; if it times out, stop this check and report)
   - List the newest 10 npm debug logs under the configured npm cache's `_logs` folder. Read only the newest log(s) whose timestamps overlap the Phase 5H run; redact tokens, credentials, and signed URLs from the report.

3. Inspect exact package metadata:
   - `npm view rea-agents@7.0.0 version bin --json`
   - `npm view rea-agents@7.0.0 dist.tarball dist.integrity scripts --json`
   - `npm view rea-agents@7.0.0 engines --json`
   - Record exit codes and elapsed time for each.

4. Inspect only relevant live processes:
   - List `node.exe`, `npm.exe`, and `npx.exe` processes with PID, start time, and command line.
   - Do not kill any process unless it is clearly an orphan from task-733; if uncertain, leave it untouched and report it.

5. Confirm the MCP config path remains absent and that no REA installation/configuration was performed. Do not create the file.

## Strict prohibitions

- DO NOT run `npx`, `npm exec`, `npm install`, `npm cache clean`, REA setup, or any package executable in this diagnostic stage.
- DO NOT delete, repair, prune, or modify npm cache/logs.
- DO NOT modify PATH, npm config, Antigravity settings, MCP config, or project files outside this repository.
- DO NOT install REA or change any MCP/client configuration.
- Do not retry the timed-out command.

## Mandatory handoff

Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with the diagnostic evidence. Commit and push to `main`. Then send a detailed report through Antigravity's internal browser to this same ChatGPT conversation, including task ID, latest commit SHA, exact commands, timings/exit codes, relevant log excerpts (secrets redacted), process findings, config/install status, blockers, scheduler state, and exact next action expected from ChatGPT. STOP after sending the report.
