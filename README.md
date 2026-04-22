# autoharness

A set of Claude Code skills that build and improve a project harness automatically — CLAUDE.md, skills, rules, MCP servers, and a project wiki — using web research rather than training data.

## The idea

Claude Code works dramatically better with a domain-specific harness: workflows as skills, quality standards as rules, external docs as MCP servers, and a focused CLAUDE.md. Building this manually takes hours. Keeping it up to date across tasks is a maintenance burden. This repo automates both.

The workflow has three phases per task:

1. **Before the session** — `/autoharness` researches the task and builds or extends the harness
2. **Work session** — Claude Code runs normally using the prepared harness
3. **After the session** — `/post-session` analyzes the session log, patches gaps, and updates the project wiki

Between tasks the harness never resets — it accumulates. A `project-wiki.md` file grows with project-specific knowledge (existing implementations to reuse, anti-patterns found, gotchas) that Claude Code reads before every task and every loop iteration.

## Skills

### `/autoharness <task description>`

Builds or extends the harness for a specific task. Every decision is grounded in web research, not training knowledge.

**Phases:**
1. Read project files (manifests, schemas, API surface, existing harness, project wiki)
2. Agent S answers 6 structural questions with evidence: repeating units, feedback loops, ordering constraints, verification gates, version-sensitive libraries, progress tracking
3. Audit existing harness against findings — ✅ covered / ⚠️ partial / ❌ missing
4. Show gap report, get implicit confirmation
5. Targeted research for gaps only:
   - Agent A — domain workflows, anti-patterns, quality standards (official docs)
   - Agent B — MCP server search and verification (npm, GitHub, mcp.so, glama.ai)
   - Agent C — existing CLAUDE.md and SKILL.md examples from GitHub
6. Consolidate findings into `harness-research.md`, then patch only what's missing

### `/post-session [path/to/session.jsonl]`

Analyzes the last Claude Code session transcript and improves the harness.

Reads the JSONL log (auto-located from CWD if no path given) and extracts four signal types:
- Tool results with `is_error: true`
- User corrections ("no", "wrong", "instead")
- Retry patterns — same tool, near-identical arguments, multiple times
- Rule violations — assistant actions that contradict existing `.claude/rules/`

Single incidents → documented as inherent complexity. Repeating patterns (×2+) → harness patch or wiki entry. After patching, updates `project-wiki.md` and lints existing Reuse Map entries.

### `/harness-refine <errors or file path>`

Alternative to post-session when you want to refine the harness from a manual error description or a specific log file. Classifies each error and patches accordingly.

## Project wiki

`project-wiki.md` is a living document maintained by `/post-session`. Four sections:

| Section | What goes here |
|---------|---------------|
| **Reuse Map** | Existing implementations — checked before any new code is written |
| **Anti-Patterns** | Project-specific patterns that fail in this codebase (generic ones go to `.claude/rules/`) |
| **Tips** | Approaches confirmed to work well in this project |
| **Gotchas** | Non-obvious constraints, initialization order, hidden contracts |

Append-only — entries are never deleted, only marked `⚠️ stale` if the referenced path no longer exists.

## What gets created

```
<your project>/
├── CLAUDE.md                     — scope, phases, critical rules (≤200 lines)
├── harness-research.md           — research findings with sources (gitignored)
├── project-wiki.md               — accumulated project knowledge (committed)
└── .claude/
    ├── settings.json             — permissions, hooks, enabled MCP servers
    ├── skills/
    │   ├── <verb>-loop/          — iterate → build → test → verify cycle
    │   ├── <primary-skill>/      — main workflow
    │   └── <supporting-skills>/
    ├── rules/
    │   └── <topic>.md            — one anti-pattern or standard per file
    └── agents/                   — verifier/fixer agents (only if domain warrants)
.mcp.json                         — MCP server config (max 4 verified servers)
```

## OpenCode support

If you use OpenCode as a supervisor agent (with a non-Anthropic model) and Claude Code for the actual work sessions:

```
.opencode/
├── AGENTS.md                     — supervisor role and workflow
└── skills/
    ├── autoharness.md            — OpenCode wrapper → delegates to .claude/skills/autoharness/
    └── post-session.md           — OpenCode wrapper → delegates to .claude/skills/post-session/
```

The OpenCode supervisor runs `/autoharness` before handing the task to Claude Code, and `/post-session` after. All artifacts (CLAUDE.md, .claude/, project-wiki.md) are shared between both agents.

## Installation

Copy skills to your global Claude Code config:

```bash
cp -r .claude/skills/autoharness ~/.claude/skills/autoharness
cp -r .claude/skills/post-session ~/.claude/skills/post-session
cp -r .claude/skills/harness-refine ~/.claude/skills/harness-refine
```

Add permissions to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["WebFetch", "WebSearch", "Agent", "Read", "Write", "Edit", "Glob", "Grep"]
  }
}
```

For OpenCode, also copy:

```bash
cp -r .opencode ~/.config/opencode/  # or project-local
```

## Usage

```
/autoharness port a Python service to Rust
/autoharness build a TypeScript client for the backend at ../my-api
/autoharness migrate DynamoDB tables to PostgreSQL in a Java Spring service
```

After a session:

```
/post-session
/post-session ~/.claude/projects/-Users-me-myproject/abc123.jsonl
```

## License

See [LICENSE](LICENSE).
