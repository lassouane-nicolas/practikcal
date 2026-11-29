@AGENTS.md

# Claude Code — Project-specific workflow

- Use plan mode for the initial read-only audit of a Notion card. Present the implementation plan in French and wait for approval before switching to implementation.
- Treat the current Notion prompt as the task-specific scope. Read the shared instructions above before acting; do not rewrite them without approval.
- When subagents are available, delegate independent frontend, backend or test-writing batches only after agreeing on contracts and file ownership. Prefer isolated worktrees when explicitly approved. Pass the applicable project rules to every delegated agent and verify its output before integration.
- Use a separate read-only review pass after implementation. Do not treat a subagent's success report as proof: inspect the diff and verify actual test results.
- Keep the shared PostgreSQL integration test database sequential across all sessions and subagents.
- Keep normal permission checks enabled. Never use unrestricted permission modes to bypass the human approval gates defined in AGENTS.md.
- If context is compacted or a session is resumed, recheck the active task, approved plan, repository instructions and Git state before continuing.
