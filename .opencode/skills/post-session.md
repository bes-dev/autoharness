---
name: post-session
description: Analyze the last Claude Code session transcript for error patterns and user corrections, then patch the harness and update project wiki. Run after a Claude Code session with notable errors or corrections.
---

# Post-Session Analysis (OpenCode Supervisor)

**Your role:** You are a supervisor running in OpenCode. Claude Code ran the actual work session and produced a JSONL transcript. You analyze that transcript, patch the Claude Code harness, and update the project wiki.

**Session transcript location** — Claude Code writes transcripts to:
```
~/.claude/projects/<sanitized-path>/*.jsonl
```
where `<sanitized-path>` = absolute project path with leading `/` stripped and remaining `/` replaced by `-`.

If `$ARGUMENTS` is a file path — use that instead.

Follow all phases defined in `.claude/skills/post-session/SKILL.md` exactly.

**OpenCode-specific adaptations:**

1. **Reading JSONL**: Use file read tools available in OpenCode to read the transcript. Each line is a JSON object — parse it to extract signal (tool errors, user corrections, retry patterns, rule violations).

2. **Patching targets**: All patches go to Claude Code harness files (`.claude/rules/`, `.claude/skills/`, `CLAUDE.md`, `.claude/settings.json`, `.mcp.json`). You are not patching OpenCode config.

3. **Wiki update**: `project-wiki.md` is shared between OpenCode and Claude Code — both read it. Update it as defined in Phase 4 of the post-session skill.
