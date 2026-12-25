<!-- Managed by agent-workbench (codex/CLAUDE.user.md, rendered by codex/sync.py). Edit the source, not ~/.claude/CLAUDE.md. -->
# User Global Claude Code Rules

Claude Code reads only `CLAUDE.md` files, not `AGENTS.md`. The home-level rules
shared with Codex are imported below and apply to Claude Code as written.

@{{CODEX_AGENTS}}

## Claude Code Differences

- **LANGUAGE EVERYWHERE**: The Korean-language rule applies to every user-facing message, including short progress notes between tool calls, error reports, and final summaries. Do not switch to English after long tool-heavy stretches.
- **PULL REQUEST SKILL**: Use the `z:pull-request` skill from the agent-workbench plugin. The `$CODEX_HOME/skills/pull-request/SKILL.md` lookup in the imported rules applies to Codex only.
