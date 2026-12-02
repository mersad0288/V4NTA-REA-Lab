# REA (Reverse Engineer Anything) — Installation Plan

> **Status**: RUNTIME VERIFIED (`Node.js v26.14.0` / `npm 11.21.3`) — Awaiting explicit REA setup authorization from ChatGPT.

## Official Sources
- GitHub: https://github.com/morluto/rea
- Website: https://rea.tools/

## Verified Runtime Compatibility
- **Installed Node.js**: `v26.14.0` (`C:\Program Files\nodejs\node.exe`)
- **Installed npm**: `11.21.3` (`C:\Program Files\nodejs\npm.cmd`)
- **`rea-agents@7.0.0` Engine Requirement**: `^22.23.4 || ^24.22.1 || >=26.12.1` (`v26.14.0` satisfies `>=26.12.1`)

## Planned Installation Steps (For Next Stage)
1. Run the official read-only dry-run (`npx -y rea-agents@latest setup --client antigravity --dry-run --json`) when authorized.
2. Install REA in an isolated lab environment or approved path without touching Vantora.
3. Configure Antigravity MCP integration for REA if applicable, backing up any existing config before modification.
4. Run smoke tests and verify REA tool availability in Antigravity.
5. Record all installed versions, paths, and verification outputs in `state/WORKER_REPORT.md` and report to ChatGPT.
