# Next Command

- **Command ID**: `REA-RUNTIME-002`
- **Directive**: `CONTROLLED_NODE_LTS_UPGRADE_AND_REPREFLIGHT`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Stage**: Phase 5B — Compatible Node.js Runtime
- **Status**: QUEUED
- **Previous Task**: `REA-INSTALL-001`
- **Previous Evidence Commit**: `a4c7c58b465be92cf838384c0594e6c38d71fae6`

## Decision

The reported Node.js `v24.18.0` does not satisfy REA 7.0.0's reported engine range `^22.23.4 || ^24.22.1 || >=26.12.1`. Do not bypass engine checks and do not attempt REA setup with the current runtime.

Use the official Node.js 24 LTS line, which remains compatible with the required `^24.22.1` range. The official Node.js download page currently lists Node.js `v24.23.0` LTS; verify the exact currently published 24.x LTS release and official Windows installer URL immediately before downloading. Prefer the newest stable 24.x LTS patch (not Current/Alpha and not Node 25).

Official source: https://nodejs.org/en/download/

## Required actions

1. Confirm Windows architecture (x64 or ARM64), installed Node/npm executable paths, current PATH resolution, and whether Node was installed by MSI, winget, Chocolatey, or another manager. Record this read-only.
2. Before changing anything, preserve a rollback path:
   - Identify the exact installed Node.js version and installation method.
   - Obtain the official matching Node.js `v24.18.0` Windows installer/archive if available, and record its official source and SHA-256.
   - Do not delete the existing installation directory or npm user data/cache.
3. Download the newest stable Node.js 24.x LTS Windows installer matching the confirmed architecture from the official `nodejs.org` domain only. Verify its SHA-256 against the official signed SHASUMS before execution. Record installer version, URL, architecture, and verification result.
4. Upgrade the existing system Node installation in place using the official installer. Do not install Node 26, Node 25, an unofficial build, or a version manager. Do not change unrelated environment variables or project files. If elevation/UAC or an interactive decision is required, pause and report rather than bypassing it.
5. Verify in a fresh PowerShell process:
   - `where.exe node`
   - `node --version` (must be the selected 24.x LTS patch and satisfy `^24.22.1`)
   - `npm --version`
   - `npm view rea-agents@7.0.0 engines --json`
   - `npm view rea-agents dist-tags.latest`
   Check for conflicting Node installations or PATH shadowing. Do not alter npm global prefix unless necessary; if it is necessary, stop and report first.
6. Re-run the official read-only REA plan from `C:\Users\Admin` (outside all projects and REA source checkouts):
   `npx -y rea-agents@latest setup --client antigravity --dry-run --json`
   Use a bounded timeout of up to 180 seconds. Capture exit code, stdout/stderr, and npm debug-log path. Do not expose credentials or private environment values.
7. If the dry-run still hangs, do not retry indefinitely and do not apply setup. Run only safe diagnostics (DNS/connectivity to registry.npmjs.org, npm cache verify, and inspect the relevant npm debug log with secrets redacted); report findings.
8. Do not install REA, write MCP configuration, install skills, or install Hopper/Ghidra/IDA/Kuna/Java/Python/providers in this stage. Do not inspect, modify, or execute anything in Vantora.
9. Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md`; commit and push evidence with secrets redacted.
10. **Mandatory handoff:** after this stage, send a report through Antigravity's internal browser to this same ChatGPT conversation. Include task ID, commit SHA, architecture, install method, previous and new Node/npm versions, installer URL and SHA-256 verification, commands/results, dry-run exit code and full proposed-change summary, errors, and exact next action. Do not continue to another stage before that report.

## Safety and stop conditions

- This command authorizes only the controlled Node.js 24.x LTS upgrade and read-only REA re-preflight described above.
- Never bypass Node engine checks, use `--force`/unsupported-engine overrides, or run the non-dry-run REA setup.
- Preserve a rollback route and all existing Antigravity settings. The reported MCP config does not exist yet; re-check before any future setup.
- If architecture, installation method, installer integrity, permissions, or rollback path is uncertain, stop and report without changing the machine.
- After reporting, STOP and wait for ChatGPT to inspect the code/state and issue the next GitHub command.
