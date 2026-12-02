# Next Command

- **Command ID**: `REA-DRYRUN-IGNORE-SCRIPTS-001`
- **Stage**: Phase 5K — Bounded CLI Dry-Run Without Lifecycle Scripts
- **Directive**: `RUN_ONE_BOUNDED_READ_ONLY_DRY_RUN`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **Branch**: `main`
- **Priority**: Determine whether the REA CLI dry-run can complete when npm lifecycle scripts are suppressed, avoiding the previously stalled optional Frida install hook.

## Verified Context
- Node.js: `v26.14.0`; npm: `11.21.3`.
- Package: `rea-agents@7.0.0`; Frida `17.23.2` is listed under `optionalDependencies`.
- Previous attempt stalled while npm ran `frida/scripts/install.js`, which invokes `prebuild-install` and falls back to `make`.
- REA is currently NOT installed; `C:\Users\Admin\.gemini\antigravity\mcp_config.json` was absent at the last check.
- Phase 5J report supplied the published SHA-512 integrity string but did not include the computed archive digest. Do not claim archive integrity was verified unless the actual digest is now captured and matches.

## Authorized Actions — One Controlled Test Only
Run from a fresh, non-elevated PowerShell process. Before the test:
1. Reconfirm `node --version`, `npm --version`, and `where.exe node`.
2. If the exact archive from Phase 5J still exists at `C:\Users\Admin\AppData\Local\Temp\frida-inspect-9290ed94`, calculate its SHA-512 using `Get-FileHash -Algorithm SHA512`, convert the digest to npm's `sha512-...` base64 integrity form, and compare it byte-for-byte with:
   `sha512-gRCmmTUFdEILyHRN1b66erRoXafwsfWTqXyoBBqkSCFX0Ue7Jhvs/KhA3JO0XrgITNlPd91QAGsFvWzh0mhVgg==`
   If the archive is missing, report `NOT_VERIFIED_ARCHIVE_MISSING`; do not redownload it.
3. Execute exactly ONE command, with a hard timeout of 120 seconds:
   `npx --ignore-scripts -y rea-agents@7.0.0 setup --client antigravity --dry-run --json`
   Run from `C:\Users\Admin`. Capture stdout, stderr, exit code, elapsed time, and the full npm debug-log path. Do not retry.
4. If the command completes, inspect only its emitted JSON and read-only filesystem evidence. Determine whether the result is a valid dry-run plan (expected status `planned`, exit code `0`) and whether it indicates any proposed MCP changes. Do not apply them.
5. After the command, verify:
   - REA was not globally or locally installed as a persistent package.
   - `C:\Users\Admin\.gemini\antigravity\mcp_config.json` remains absent/unchanged.
   - No Antigravity settings, PATH, npm configuration, project source, or user configuration were modified.
   - No lingering `npx`/REA process remains. If timeout occurs, capture evidence and stop; do not launch a second attempt.

## Strict Prohibitions
- Do NOT run setup without `--dry-run`.
- Do NOT remove `--ignore-scripts` or run any Frida lifecycle script.
- Do NOT run `npm install`, `npm exec`, `npm pack`, another `npx` command, or any manual package installer.
- Do NOT install REA, Frida, or dependencies persistently.
- Do NOT edit MCP config, Antigravity settings, PATH, npm config/cache, global/user config, or project source.
- Do NOT delete logs, caches, or prior evidence.
- No retries, parallel package operations, or additional setup steps.

## Mandatory GitHub + ChatGPT Handoff
Update `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`, and `state/NEXT_COMMAND.md` with the exact outcome and evidence. Commit and push to `main`.

Then, using Antigravity's internal browser, send a complete report to THIS SAME ChatGPT conversation. Include:
- Task ID and latest commit SHA.
- Exact command, working directory, timeout, exit code, elapsed time, stdout/stderr, and npm log path.
- Archive SHA-512 comparison result, or explicit reason it could not be verified.
- Whether the dry-run JSON is valid and its plan/status.
- Any proposed MCP changes as proposals only; confirm none were applied.
- Confirmation REA remains uninstalled and MCP config/settings remain unchanged.
- Process/scheduler state, blockers, and recommended next action.

After sending the report, STOP. Do not begin another phase or issue another command autonomously. ChatGPT will independently inspect the repository and code/evidence before issuing the next GitHub command.
