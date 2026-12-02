# Next Command

- **Command ID**: `REA-INSTALL-001`
- **Directive**: `EXECUTE_PREFLIGHT_ONLY`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5A — REA Installation Preflight
- **Status**: QUEUED

## Scope

Prepare to install the official REA package and connect it to Antigravity. This is a preflight and dry-run stage only. Do not apply any configuration changes yet.

Official sources:
- https://github.com/morluto/rea
- https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md
- https://github.com/morluto/rea/blob/main/docs/getting-started/client-configuration.md

## Required actions

1. Confirm the active Windows user and Antigravity installation/version.
2. Inspect the current Node.js and npm versions and executable paths. Do not upgrade or replace either runtime.
3. Check the current npm-published REA version with `npm view rea-agents dist-tags.latest`.
4. Compare the installed Node.js version with the exact runtime requirements in the current official REA installation documentation. Current docs specify supported Node.js lines; verify the latest requirements rather than relying on cached notes.
5. Inspect the Antigravity MCP configuration location and current contents read-only. Do not print or commit secrets. Identify any existing `rea` registration and preserve all unrelated MCP servers/settings.
6. Check whether REA is already installed globally or registered through another package runner. Do not uninstall or overwrite anything.
7. From a trusted working directory outside every project and outside any REA source checkout, run the official setup in read-only planning mode, explicitly scoped to Antigravity:
   `npx -y rea-agents@latest setup --client antigravity --dry-run --json`
   If the current official documentation changes the syntax, follow the current documented equivalent and record the exact command.
8. Capture the complete dry-run plan, including exact configuration paths, skill destination, runtime/entrypoint, package version, external downloads, provider offers, and any manual steps.
9. Do not install Hopper, Ghidra, IDA, Kuna, Java, Python, or any other analysis provider during this stage.
10. Do not change Antigravity configuration, install the skill, or apply the MCP registration in this stage.

## Safety

- Do not inspect, modify, or execute anything in Vantora.
- Do not change Node.js/npm versions or global environment variables.
- Do not overwrite an existing MCP configuration.
- Do not expose tokens, credentials, or private environment values in logs or GitHub.
- A package download needed for the dry-run is permitted, but the dry-run must not apply setup changes.
- If the runtime is unsupported, the configuration is malformed, or the plan proposes unexpected changes, stop and report; do not attempt an automatic repair.

## Mandatory ChatGPT handoff

After completing this preflight, update:
- `state/STATUS.md`
- `state/CURRENT_TASK.md`
- `state/WORKER_REPORT.md`
- `state/NEXT_COMMAND.md`

Commit and push the evidence (redacting secrets), then send ChatGPT a report through Antigravity's internal browser in this existing conversation.

Include the latest commit SHA, exact runtime versions, official REA version, dry-run command and exit code, full proposed-change summary, config/backup paths, and blockers.

**STOP after the report. Wait for ChatGPT to inspect the dry-run plan and issue the apply/install command. Do not install or configure REA yet.**
