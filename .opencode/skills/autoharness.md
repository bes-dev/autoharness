---
name: autoharness
description: Build or update Claude Code harness for a task. Researches what the task needs, audits existing harness, patches gaps. Run before handing the task to Claude Code.
---

# Auto-Harness Builder (OpenCode Supervisor)

**Your role:** You are a supervisor running in OpenCode. Your output is a Claude Code harness — a set of files that Claude Code reads before and during its work session. You do not execute the task; you prepare the context for Claude Code to execute it.

**Target artifacts** (written to the project directory):
- `CLAUDE.md` — instructions Claude Code reads on every session start
- `.claude/skills/<name>/SKILL.md` — slash commands Claude Code can invoke
- `.claude/rules/<topic>.md` — always-on rules Claude Code must follow
- `.claude/settings.json` — permissions and hook configuration for Claude Code
- `.mcp.json` — MCP server configuration for Claude Code
- `project-wiki.md` — accumulated project knowledge across tasks

Follow all phases defined in `.claude/skills/autoharness/SKILL.md` exactly.

**OpenCode-specific adaptations:**

1. **Sub-agents**: Launch agents using OpenCode's native agent delegation. The agent descriptions in SKILL.md (Agent S, Agent A, Agent B, Agent C) map directly to OpenCode's description-based invocation.

2. **Hooks** (Writing Standards section): The hooks you generate go into `.claude/settings.json` using Claude Code hook syntax — not OpenCode's `tool.execute.before/after`. Generate them for Claude Code, not for yourself.

3. **Completion report**: When reporting "Requires restart" — this means the user must restart **Claude Code** (not OpenCode) to pick up new MCP servers and skills.

4. **Model selection**: The `model:` frontmatter field in generated skills (opus/haiku) is Claude Code syntax — generate it as-is.
