# Next Command

- **Command ID**: `REA-RUNTIME-003`
- **Directive**: `USER_APPROVED_INTERACTIVE_NODE_MSI_UPGRADE_AND_VERIFY`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5C — Interactive MSI Elevation and Runtime Verification
- **Status**: QUEUED
- **Previous Evidence Commit**: `6b8bd35fb143a301a65b4c129597cb5c8369b9d5`

## Decision and scope

The previous worker report records MSI exit code `1603` and labels it UAC/Administrator elevation required. Note: `1603` is a generic Windows Installer fatal-error code and does not, by itself, prove UAC was the cause. Verify the cause from the MSI log; do not state UAC as confirmed until evidence supports it.

The user must personally approve any Windows UAC prompt. Antigravity must not bypass elevation, change security settings, or silently retry elevated execution.

## Required actions

1. Confirm the downloaded installer still exists at `C:\Users\Admin\AppData\Local\Temp\node-v24.23.0-x64.msi` and re-check its SHA-256 against the already recorded official digest:
   `5E6C7258BAB9DDD24238A9382BAEFC29367AA08ED95667E5221A0436F30489AD`.
   If missing or mismatched, stop and report; do not execute it.
2. Create a verbose MSI log in the user's temp directory, e.g. `node-v24.23.0-install.log`. Explain to the user that they must manually launch the verified MSI using **Run as administrator** (or approve the Windows UAC prompt if Windows displays it). Do not enter credentials, approve prompts, or elevate on the user's behalf.
3. Wait for the user to complete or cancel the installer. If they decline, cancel, or cannot approve elevation, stop safely and report. Do not repeatedly prompt.
4. If installation completes, open a fresh non-elevated PowerShell and record:
   - `where.exe node`
   - `node --version`
   - `npm --version`
   - `npm view rea-agents@7.0.0 engines --json`
   - `npm view rea-agents dist-tags.latest`
   Confirm PATH resolves to the intended Node 24 installation and the version satisfies `^24.22.1`. Do not change npm prefix or unrelated PATH entries.
5. If installation fails, inspect the verbose MSI log and relevant Windows Installer event details. Report the actual failure code and actionable cause; do not assume every `1603` is UAC.
6. Only if Node runtime verification succeeds, run the bounded read-only dry-run from `C:\Users\Admin`:
   `npx -y rea-agents@latest setup --client antigravity --dry-run --json`
   Set a 180-second maximum timeout, capture exit code/stdout/stderr/log path, and stop if it hangs. Do not run real setup.
7. Do not install REA, modify Antigravity MCP configuration, install skills, install auxiliary tools/providers, or inspect/modify/execute anything in Vantora.
8. Update all four state files (`STATUS.md`, `CURRENT_TASK.md`, `WORKER_REPORT.md`, `NEXT_COMMAND.md`) with verified outcomes, redact secrets, then commit and push evidence.

## Mandatory ChatGPT handoff

After this stage, send a complete report through Antigravity's internal browser to this same ChatGPT conversation. Include Task ID, commit SHA, installer existence and SHA-256, whether the user approved/cancelled UAC, verbose MSI log path and actual failure/success evidence, Node/npm versions, PATH results, npm engine/latest results, dry-run output and exit code, changed files, tests, blockers, and exact next action.

**After sending the report, STOP. Do not execute another stage. ChatGPT must inspect the latest GitHub commit, all project code/state changes, and then issue the next command.** Keep using this same Antigravity conversation; do not open a new one.
