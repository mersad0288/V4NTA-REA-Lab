# Next Command

- **Command ID**: `REA-RUNTIME-005`
- **Directive**: `USER_COMPLETED_INTERACTIVE_NODE_MSI_INSTALL`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5E — Complete Interactive Node.js MSI Wizard
- **Status**: QUEUED
- **Previous Command**: `REA-RUNTIME-004`
- **Evidence Commit**: `08fbd227d3ac0fc43095380b98f238c5ffdbed46`

## Objective
Complete the already verified official Node.js 24.23.0 MSI installation interactively. The prior log ended at WelcomeDlg; it did not prove an installation failure.

## Required actions
1. Reconfirm installer exists at `$env:LOCALAPPDATA\Temp\node-v24.23.0-x64.msi` and SHA-256 equals `5E6C7258BAB9DDD24238A9382BAEFC29367AA08ED95667E5221A0436F30489AD`. Stop if missing or mismatched.
2. Launch the verified installer interactively with verbose logging:
   `Start-Process msiexec.exe -ArgumentList '/i "<MSI_PATH>" /norestart /L*v "<TEMP>\node-v24.23.0-install.log"' -Wait -PassThru`
   Substitute only the verified paths. Do not use `/qn` or `/quiet`.
3. The user must personally interact with the Windows Installer wizard: review the screens, click Next, accept only the normal Node.js installation options, click Install, and approve the Windows UAC prompt if shown. Do not automate UI clicks, enter credentials, bypass UAC, or alter security settings. If the user declines or cannot approve, stop safely.
4. After the wizard closes, capture its exit code and MSI log path. In a fresh, non-elevated PowerShell session, run `where.exe node`, `node --version`, and `npm --version`. Confirm the intended Node path and version is `v24.23.0`. If not, stop and report; do not retry or repair.
5. Only after successful version verification, run:
   `npm view rea-agents@7.0.0 engines --json`
   `npm view rea-agents dist-tags.latest`
   Then run the bounded read-only dry run:
   `npx -y rea-agents@latest setup --client antigravity --dry-run --json`
   Timeout 180 seconds; capture stdout, stderr, exit code, and log path. Do not install REA or change MCP configuration.
6. Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md`; commit and push verified evidence.
7. Send a complete report through Antigravity's internal browser to this same ChatGPT conversation, including task ID, commit SHA, installer hash, user's wizard/UAC outcome, exit code, Node/npm versions, npm engine/latest output, dry-run output/exit code, changed files, tests, blockers, and next action.
8. STOP after reporting. ChatGPT will inspect the code and GitHub evidence and issue the next command. Continue in this same Antigravity Conversation.

## Safety boundaries
- Work only in `mersad0288/V4NTA-REA-Lab`.
- Do not touch Vantora or unrelated projects.
- Do not install REA, install optional providers/tools, or modify MCP settings until ChatGPT reviews the dry-run plan and explicitly authorizes the next step.
- Do not claim the one-minute scheduler is active unless independently verified; preserve the existing scheduler without creating duplicates.
