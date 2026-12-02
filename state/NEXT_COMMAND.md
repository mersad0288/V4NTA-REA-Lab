# Next Command

- **Command ID**: `REA-INSTALL-ANTIGRAVITY-002`
- **Stage**: Phase 5L — Retry Authorized REA Installation on Node 26
- **Directive**: `INSTALL_REA_AND_CONFIGURE_ANTIGRAVITY_MCP_ONCE`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Base Commit**: `7a0ad1e224d0eef6930f0371d9a0d935e0e61e67`
- **Runtime**: Node `v26.14.0`, npm `11.21.3`

## Execution

1. Continue in the existing Antigravity project Conversation. Use one fresh, non-elevated PowerShell process from `C:\Users\Admin`.
2. Record `node --version`, `npm --version`, `where.exe node`, and npm cache path. Require Node `>=26.12.1`.
3. The previous failure was `ENOENT -4058` for the exact incomplete cache directory `C:\Users\Admin\AppData\Local\npm-cache\_npx\4f87c5cf25db1b49`. If and only if that exact directory still exists and is demonstrably incomplete (missing its package.json), remove only that directory. Do not clear the whole npm cache.
4. Execute the actual installation exactly once, with a hard timeout of 180 seconds:
   ```powershell
   npx -y rea-agents@7.0.0 setup --client antigravity
   ```
   Working directory: `C:\Users\Admin`. Do not use `--ignore-scripts`, dry-run, alternate package versions, retries, or parallel installers.
5. Capture complete stdout/stderr, exit code, elapsed time, relevant npm log path, and any Frida lifecycle outcome. If it times out or fails, do not retry or attempt an unapproved workaround; preserve evidence and stop.
6. If successful, verify the installed REA version and executable path; inspect `C:\Users\Admin\.gemini\antigravity\mcp_config.json`; confirm the REA MCP entry is present and existing unrelated entries are preserved. Run only a documented, non-destructive version/health check if available.
7. Do not change PATH, global npm settings, unrelated Antigravity configuration, project source, or any other repository. Do not elevate privileges.
8. Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and this `state/NEXT_COMMAND.md` with actual evidence, then commit and push to `main`.
9. After this single task, send a complete report through Antigravity's internal browser to this same ChatGPT conversation. Include repository, task ID, latest commit SHA, changed files, exact commands, test/verification results, installation and MCP status, errors/blockers, cycle status, and recommended next action. Then STOP and wait for ChatGPT to inspect GitHub and project code before issuing the next command. Do not continue into another phase or create a new conversation.

## Stop Conditions

- Any Node version mismatch, unexpected cache state, timeout, install error, MCP config conflict, or unrelated config change: preserve logs/evidence, update the four state files, report here, and stop.
- No success claim unless installation and MCP configuration are verified from the machine.
