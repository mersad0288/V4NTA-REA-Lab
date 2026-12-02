# Next Command

- **Command ID**: `REA-RUNTIME-006`
- **Directive**: `BREAK_STAGNATION_AND_WAIT_FOR_USER_INPUT`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5F — Recover Interactive Installer Handoff
- **Status**: QUEUED
- **Supersedes**: Repeated wait notifications under `REA-RUNTIME-005`
- **Previous Command**: `REA-RUNTIME-005`
- **Evidence Commit**: `95bd0c9c4fedb64cf26ff89ae74fa26908b072c4`

## Objective
Stop the no-progress loop. The latest user-provided Antigravity log shows 51 one-minute scheduler iterations repeatedly waiting for the same interactive MSI wizard (`task-529`). GitHub still has no completion evidence for `REA-RUNTIME-005`; do not claim Node.js was upgraded.

## Required actions
1. Do not launch another MSI installer and do not create another installer task.
2. Perform one read-only check of the existing installer process/window and current Node/npm versions. Do not click, automate, close, kill, or otherwise manipulate the user's installer UI.
3. If the wizard is open, send exactly one concise user-facing instruction through the internal browser to this same ChatGPT conversation: the user must switch to the Windows desktop and personally complete Next → Install → approve UAC if shown. Then mark the task as `BLOCKED — WAITING_FOR_USER` in the worker state and stop this execution. Do not repeat the same notification on subsequent one-minute ticks.
4. If the wizard is not open, do not relaunch it. Report the observed process state and current Node/npm versions, then stop with `BLOCKED — USER_DECISION_REQUIRED`.
5. Do not run npm view, npx dry-run, install REA, install providers, or modify MCP configuration until a completed MSI installation and Node `v24.23.0` are independently verified.
6. Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with evidence and the blocked/waiting state; commit and push. The next command file must remain `WAIT_USER_ACTION` after this diagnostic; do not auto-retry.
7. Send one complete report through Antigravity's internal browser to this same ChatGPT conversation. Include task ID, commit SHA, process/window observation, Node/npm versions, changed files, commands, test results, blocker, and next action.
8. STOP after reporting. ChatGPT will inspect the repository, state files, and code before issuing another command. Continue in this same Antigravity Conversation; never create a new conversation.

## Scheduler behavior
- Preserve the existing one-minute scheduler; do not create a duplicate.
- On later ticks while state is `WAIT_USER_ACTION`, perform only a lightweight check for a new GitHub command or an explicit user-completion signal. Do not re-send notifications, relaunch installers, or repeat completed diagnostics.
- Do not claim scheduler health unless the scheduler's current state is actually verified.

## Safety boundaries
- Work only in `mersad0288/V4NTA-REA-Lab`.
- Do not touch Vantora or unrelated projects.
- No UI automation, credential entry, UAC bypass, security-setting changes, REA installation, or MCP configuration changes.
