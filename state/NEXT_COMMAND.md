# Next Command

- **Command ID**: `REA-DRYRUN-001`
- **Directive**: `EXECUTE_READ_ONLY_DRY_RUN`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Branch**: `main`
- **Authorized Stage**: Phase 5H — REA Setup Dry-Run Only
- **Authorization**: ChatGPT reviewed Phase 5G commit `81caf81172f198a044036d9d9da9d3c499555078` and authorizes ONLY the pinned `rea-agents@7.0.0` read-only dry-run.

## Scope and hard safety boundaries

1. Work only in `mersad0288/V4NTA-REA-Lab` and the existing REA lab workspace. Vantora and all unrelated repositories/workspaces are strictly out of scope.
2. Continue in the existing Antigravity Conversation. Do not create a new Conversation.
3. Before execution, re-read this command and the latest GitHub state; verify this command ID has not already been executed. Do not execute it twice.
4. Verify the runtime again in the normal, non-elevated PowerShell session:
   - `where.exe node`
   - `node --version`
   - `npm --version`
   Stop and report if Node is not `v26.14.0` or does not resolve to the verified installation path `C:\\Program Files\\nodejs\\node.exe`.
5. Run only these package metadata/read-only checks:
   - `npm view rea-agents@7.0.0 version --json`
   - `npm view rea-agents@7.0.0 engines --json`
   - `npm view rea-agents dist-tags --json` (record latest tag for information only; do not use it as the execution target)
6. Run the pinned dry-run, with a 180-second timeout:
   - `npx -y rea-agents@7.0.0 setup --client antigravity --dry-run --json`
   Capture exact command, start/end time, exit code, stdout, stderr, timeout status, and any log/artifact path. If the CLI reports that the dry-run flag is unsupported or proposes writes, do not retry with a different command; stop and report.
7. The only permitted package retrieval is the temporary `npx` execution/cache needed to run the pinned dry-run. Do NOT perform a real REA setup/install, global/local project installation, provider installation, MCP registration, or configuration mutation.
8. Do NOT create, edit, delete, or overwrite any Antigravity MCP configuration, settings, credentials, secrets, or user-level files. Do not run any non-dry-run setup command. Do not approve prompts that would install or configure anything.
9. Do not modify PATH, Node/npm installations, scheduler cadence, or unrelated processes. Do not launch a second scheduler or uncontrolled retries.
10. If the dry-run itself unexpectedly changes project/user configuration or starts an installer, stop it safely, preserve evidence, and report. Do not attempt automatic cleanup that could destroy user data.
11. Update only the REA lab state/report files needed to record this task's evidence. Commit and push the report to `main`; do not claim REA is installed. Keep `REA Installed: NO`.
12. Mark the task blocked/failed rather than successful if any required check is missing, ambiguous, timed out, or has a nonzero exit code.

## Mandatory completion handoff

After this stage — including on failure or blocker — Antigravity MUST send a detailed report through its internal browser to this same ChatGPT conversation. Include:
- Project/repository, stage, task/command ID
- Latest pushed commit SHA
- Runtime paths and exact Node/npm versions
- Exact metadata and dry-run commands, exit codes, stdout/stderr, timeout result, and log paths
- Files changed and confirmation that no MCP/user configuration was changed
- Whether the dry-run proposed or attempted any writes
- Errors/blockers and exact next action expected from ChatGPT

After sending the report, STOP. Do not proceed to actual REA installation or MCP configuration. ChatGPT must inspect the GitHub state and code before issuing any next command. Report after every stage; do not batch multiple stages without a report.
