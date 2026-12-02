# V4NTA-REA-Lab — Architecture

## Overview
`V4NTA-REA-Lab` operates as a state-machine-driven collaboration loop:
- **Source of Truth**: `mersad0288/V4NTA-REA-Lab` (`main` branch + GitHub Issues).
- **Command Queue**: `state/NEXT_COMMAND.md` and `state/commands/` (plus repo-scoped GitHub Issues).
- **State Tracking**: `state/STATUS.md`, `state/CURRENT_TASK.md`, `state/WORKER_REPORT.md`.
- **Scheduler**: Antigravity 1-minute cron (`* * * * *`) checking for new, unexecuted commands scoped strictly to `mersad0288/V4NTA-REA-Lab`.
- **Reporting Channel**: Antigravity internal browser -> active ChatGPT conversation.
