# Next Command

- **Command ID**: `REA-RUNTIME-007`
- **Directive**: `VERIFY_AND_ADOPT_NODE_26`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5G — Node.js 26 Runtime Verification & Project Alignment
- **Status**: QUEUED
- **Previous Command**: `REA-RUNTIME-006`
- **Authorization**: User confirms Node.js 26 has been manually installed and authorizes configuring this project to use Node.js 26.

## Objective
Verify the actual Windows runtime, then align all applicable V4NTA-REA-Lab project/runtime declarations with Node.js 26. Do not assume installation succeeded solely from the user's message; collect command output first.

## Required actions
1. Read the current GitHub state and confirm this exact command ID has not already executed. Work only in this repository and continue in the existing Antigravity Conversation.
2. Perform read-only runtime verification in the user's normal (non-elevated) shell:
   - `where.exe node`
   - `Get-Command node -All | Format-List Source,CommandType`
   - `node --version`
   - `npm --version`
   - `where.exe npm`
   - `npm config get prefix`
   - Record PATH resolution and whether multiple Node installations/shims exist. Do not change PATH or uninstall anything.
3. Inspect the complete repository file tree and relevant configuration before editing. Search for `package.json`, lockfiles, `.nvmrc`, `.node-version`, Volta settings, CI workflow Node versions, scripts, and documented runtime constraints. Also inspect the official REA prerequisites/source for supported Node versions.
4. Decide which files actually need Node 26 alignment. If the lab repository has no Node application/package manifest, do not invent one merely to pin a runtime. Add/update only justified runtime declarations (for example `.nvmrc` / `.node-version`, package `engines`, CI setup-node version, or docs) that match the real project structure and official REA compatibility evidence.
5. Make the smallest coherent changes to configure the applicable project surfaces for Node 26. Preserve existing lockfiles and package-manager choice; do not regenerate lockfiles unless required and justified.
6. Run appropriate non-destructive verification: runtime version, configuration consistency, syntax/static checks, and existing repository tests. Report skipped checks and reasons.
7. Do NOT install REA, install npm packages/providers, run REA, or modify Antigravity MCP configuration in this command. Do not change scheduler cadence, create another scheduler, or manipulate unrelated processes.
8. Update `state/CURRENT_TASK.md`, `state/STATUS.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with evidence. Commit and push all approved project changes to `main`.
9. After completion, send one complete report through Antigravity's internal browser to this same ChatGPT conversation. Include command ID, commit SHA, exact Node/npm versions, resolved executable paths, files changed, commands, checks/tests and results, compatibility evidence, blockers, and the exact next action.
10. STOP after reporting. ChatGPT will inspect the updated repository and code before issuing the next command. Do not start another stage automatically.

## Reporting and loop requirements
- Antigravity MUST send a message to ChatGPT through its internal browser after this stage, even if blocked or failed.
- After every subsequent stage, repeat the same report-to-ChatGPT requirement.
- Check the latest GitHub project state and code before executing each next stage.
- Keep using this existing Antigravity Conversation; never create a new one for a phase or task.
