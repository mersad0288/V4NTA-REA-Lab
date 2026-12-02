# Next Command

- **Command ID**: `REA-FRIDA-INSPECT-001`
- **Stage**: Phase 5J — Inspect Frida Lifecycle Script Safely
- **Directive**: `INSPECT_PACKAGE_ARCHIVE_WITHOUT_EXECUTING_SCRIPTS`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Branch**: `main`
- **Priority**: Determine why the pinned `rea-agents@7.0.0` dry-run stalls while npm runs the optional `frida@17.23.2` install lifecycle script.

## Context
Phase 5I diagnostics confirmed that the previous `npx` invocation stalled at:
`info run frida@17.23.2 install node_modules/rea-agents/node_modules/frida node scripts/install.js`.
The npm registry/cache and metadata queries completed successfully. No orphan npm processes remain. REA is NOT installed and Antigravity MCP config is absent.

## Authorized Actions — Narrow, Non-Executing Inspection Only
Run from a fresh, non-elevated PowerShell process. Do not run any REA command or package lifecycle script.

1. Capture exact package metadata:
   - `npm view rea-agents@7.0.0 dependencies optionalDependencies scripts --json`
   - `npm view frida@17.23.2 version engines scripts optionalDependencies dist.tarball dist.integrity --json`
   Record exit codes and elapsed times.

2. Download the exact Frida archive for inspection only:
   - Create a uniquely named temporary directory under the system temp directory.
   - Run `npm pack frida@17.23.2 --ignore-scripts --pack-destination <that-temp-directory>` with a 90-second timeout.
   - Confirm the downloaded archive corresponds to the exact `17.23.2` package and compare its SHA-512 integrity with the published `dist.integrity` value.
   - List archive entries and extract ONLY into that temporary directory.
   - Read and report `package/package.json` and `package/scripts/install.js` as text. Do NOT execute, import, require, or otherwise evaluate any extracted JavaScript.
   - If `npm pack --ignore-scripts` is unsupported or times out, stop and report; do not fall back to `npm install`, `npx`, or another executable package flow.

3. From the source text only, identify each external download, binary selection, platform/architecture check, child process, build fallback, and potential wait/timeout behavior in `scripts/install.js`. Do not infer the exact hang substep unless source or captured evidence supports it.

4. Report whether the Frida dependency is optional in the REA package metadata and whether the dry-run command's package-preparation path necessarily triggers the lifecycle script. If that cannot be established from metadata/source, state the uncertainty.

## Strict Prohibitions
- Do NOT rerun `npx rea-agents setup`, with or without `--dry-run`.
- Do NOT use `--ignore-scripts` on the REA setup command as a workaround.
- Do NOT run `npm install`, `npm exec`, `npx`, `node scripts/install.js`, or any extracted package executable.
- Do NOT install REA, Frida, or any dependency.
- Do NOT change PATH, npm config/cache, Antigravity settings, MCP config, global/user config, or project source files.
- Do NOT edit files outside the dedicated temporary inspection directory.
- Do NOT delete diagnostic logs or previous evidence.
- No retry loops or concurrent package operations.

## Mandatory Handoff
Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with findings and evidence. Commit and push to `main`. Then send a complete report through Antigravity's internal browser to this same ChatGPT conversation, including:
- Task ID and latest commit SHA
- Exact commands, exit codes, elapsed times
- Package metadata and integrity verification
- Relevant redacted source excerpts and a concise control-flow explanation
- Whether Frida is optional and what is/isn't proven about lifecycle invocation
- Confirmation REA remains uninstalled and MCP config remains absent
- Scheduler state, blockers, and recommended next action

After sending the report, STOP and wait for ChatGPT to inspect the repository and issue the next command. Do not start another phase autonomously.
