# Next Command

- **Command ID**: `REA-PHASE6-BUILTIN-PROVIDER-VALIDATION-001`
- **Directive**: `EXECUTE_ONCE_MANUALLY`
- **Target Repo**: `mersad0288/V4NTA-REA-Lab`
- **GitHub Issue**: https://github.com/mersad0288/V4NTA-REA-Lab/issues/1
- **Scope**: Bounded, read-only smoke validation of the already-installed REA 7.0.0 built-in providers `rea-artifact-graph` and `rea-dotnet-static`, plus catalog/settings inspection.
- **Safety**: Scheduler MUST remain DISABLED. Do not start or recreate any worker/scheduler. Do not install/configure optional providers or modify MCP/runtime settings. Use only safe temporary synthetic fixtures outside the repository. Follow the full acceptance criteria in Issue #1.
- **Reporting**: After this one task, update state/report files, commit and push to `main`, send the complete report through Antigravity's internal browser to this same existing ChatGPT conversation, then STOP. Do not create a new conversation.
