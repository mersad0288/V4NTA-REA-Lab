# Next Command

- **Command ID**: `REA-INSTALL-ANTIGRAVITY-001`
- **Stage**: Phase 5K — Authorized REA Installation
- **Directive**: `INSTALL_REA_AND_CONFIGURE_ANTIGRAVITY_MCP_ONCE`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Branch**: `main`
- **Authorization**: The user explicitly authorized actual installation in the current ChatGPT conversation. This supersedes the earlier dry-run-only restriction for this one bounded installation task.

## Execution

Use one fresh, non-elevated PowerShell process from `C:\Users\Admin`.

1. Reconfirm `node --version`, `npm --version`, and `where.exe node`. Expected Node is `v26.14.0`; stop if Node is below the package engine requirement `>=26.12.1`.
2. Capture a pre-install snapshot of:
   - `C:\Users\Admin\.gemini\antigravity\mcp_config.json` (existence and content/hash if present).
   - REA package presence in the current user/global npm locations.
3. Execute exactly once with a hard timeout of 180 seconds:
   `npx -y rea-agents@7.0.0 setup --client antigravity`
   Working directory: `C:\Users\Admin`.
   Do not use `--dry-run`; this is the explicitly authorized real installation and Antigravity MCP setup.
4. Capture exact command, stdout, stderr, exit code, elapsed time, and npm debug-log path. Do not retry if it fails or times out.
5. If setup succeeds, verify the installed REA version and executable, inspect the resulting Antigravity MCP configuration, and run only a documented, non-destructive REA version/health check if the installed CLI exposes one. Do not invent a health-check command.
6. Confirm whether Frida installed successfully. If its lifecycle stalls or fails, do not bypass scripts, disable optional dependencies, or run another package command; record the exact failure and stop.
7. Verify the MCP config contains only the REA entry added by this setup and preserve any pre-existing entries. If setup overwrote unrelated entries, do not attempt an unreviewed repair; capture evidence and stop.
8. Do not modify PATH, npm configuration, unrelated Antigravity settings, project source, or other repositories. No elevation, parallel installers, cleanup, retries, or unrelated package operations.

## Mandatory Handoff

Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with the exact outcome and evidence; commit and push to `main`.

Then use Antigravity's internal browser to send the full report to THIS SAME ChatGPT conversation. Include:
- Task ID and latest commit SHA.
- Node/npm versions and resolved executable path.
- Exact install command, working directory, timeout, exit code, elapsed time, stdout/stderr, and npm log path.
- REA installed version/path and Frida outcome.
- Before/after MCP config existence, content summary, and hash; confirm no unrelated entries were lost or changed.
- Verification/health-check evidence, remaining blockers, scheduler/worker state, and recommended next action.

After sending the report, STOP. Do not start another task autonomously. ChatGPT will inspect the GitHub state and code/evidence before issuing the next command.
