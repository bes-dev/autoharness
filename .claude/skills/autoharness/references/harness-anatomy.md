# Harness Anatomy Reference

Quick reference for what each harness component does and when it's worth creating.

---

## CLAUDE.md

**Purpose**: Top-level operating instructions. Sets context for every conversation in this project.

**Create when**: Always — it's the anchor for everything else.

**What belongs here**:
- Project purpose (one sentence)
- Workflow phases with brief descriptions
- Directory layout
- Critical MUST/MUST NOT rules (not detailed steps — those go in skills)

**What doesn't belong here**: Implementation details, code patterns, tool-specific guidance — put those in skills and rules.

**Modular imports** — keep CLAUDE.md ≤200 lines by importing other files on demand:
```markdown
For code style rules, see @.claude/rules/conventions.md
For build commands, see @docs/dev-setup.md
```
Claude fetches imported files only when needed — content stays out of base context.

**Complementary system — Auto Memory**: Claude automatically writes learnings to `~/.claude/projects/<hash>/memory/MEMORY.md`. This accumulates build commands, debugging insights, architecture notes across sessions. It's not a substitute for CLAUDE.md (which you write) — they work together.

---

## Skills (`.claude/skills/<name>/SKILL.md`)

**Purpose**: Encode a complete workflow. When a user invokes `/skill-name`, Claude follows the skill step-by-step.

**Create when**: There's a multi-step workflow the user will repeat, or that Claude needs to get exactly right every time.

**Good skill candidates**:
- `migrate-<x>-to-<y>` — migration workflow
- `build-<thing>` — build pipeline
- `review-<thing>` — QA/review process
- `deploy-<thing>` — deployment steps
- `analyze-<thing>` — analysis methodology
- `<verb>-loop` — iterative cycle (build→test→fix)

**Invocation control**:
- Default: both user (`/skill-name`) and Claude (automatic) can invoke
- `disable-model-invocation: true`: only user can invoke (for side-effect-heavy skills)
- `user-invocable: false`: only Claude invokes (for background reference knowledge)

**Full frontmatter options**:
```yaml
allowed-tools: "Read Grep Bash(git:*)"  # restrict tools → cheaper + safer
model: haiku                             # override model per skill
effort: low | medium | high | max
context: fork                            # isolated subagent (heavy analysis skills)
paths: "src/**/*.ts"                     # auto-activate on matching files only
```

**Description quality** — the single most impactful thing:
- Truncated at 250 chars; front-load the key use case
- Good: `"Migrate a DynamoDB table to PostgreSQL. Use when given a table name or Java DAO class to convert."`
- Bad: `"Helps with database migration tasks"`
- Activation rate: 20% (generic) → 50% (specific) → 90% (specific + examples in description)

**Dynamic context injection** — inject live data before skill runs:
```markdown
## Current state
- Branch: !`git branch --show-current`
- Pending: !`git status --short`
```

**References**: Skills can include a `references/` directory with supporting docs, templates, examples, checklists. Keep SKILL.md ≤500 lines; detailed reference material goes in `references/`.

---

## Rules (`.claude/rules/<topic>.md`)

**Purpose**: Encode invariants Claude applies automatically to every action in this project.

**Create when**: There are quality standards, architectural constraints, or conventions that must be followed consistently — things you'd mention in every PR review.

**Good rule topics**:
- `architecture.md` — layer ordering, module boundaries, dependency direction
- `code-quality.md` — test coverage, linting, no stubs, no dead code
- `security.md` — input validation, auth requirements, what must never be logged
- `conventions.md` — naming, file structure, commit message format
- `compatibility.md` — known breaking combinations, required versions

---

## Agents (`.claude/agents/`)

**Purpose**: Specialized subagents with their own context window, tools, and system prompt.

**Create when**: A task would flood the main context with files/logs/output, needs specialized tool access, or benefits from independent judgment.

**Pattern 1 — Verifier/Fixer (quality loop)**:
- `verifier.md`: Independent QA agent — reads output, doesn't trust the builder, reports pass/fail
- `fixer.md`: Minimal-fix agent — fixes only what verifier reported, doesn't refactor or improve
- Use for: build-test-fix cycles, compiler errors, schema validation, deployment pipelines

**Pattern 2 — Specialist agents (peer team)**:
- Multiple agents working in parallel on independent parts of a task
- Example: `java-migrator.md`, `schema-designer.md`, `test-writer.md` each own their domain
- Use for: large tasks with clearly separable concerns, parallel feature development

**Agent frontmatter**:
```yaml
---
name: agent-name
description: When Claude should delegate to this agent
tools: Read, Grep, Glob, Bash(docker:*)
model: haiku   # use cheaper model for exploration agents
---
```

**Cost strategy**: Haiku for search/exploration, Sonnet for implementation, Opus only for architectural decisions.

---

## MCP Servers (`.mcp.json`)

**Purpose**: Give Claude live access to external systems — databases, APIs, documentation, cloud services.

**Create when**: Claude needs to read/write external state (not just files), or needs up-to-date documentation for libraries it will use.

**Hard limit: 3–4 servers maximum.** Loading more burns context before work begins. Enable selectively; disable the rest.

**High-value patterns**:
- `mcpdoc` — fetch documentation for specific library versions on demand
- `context7` — live docs for popular npm/pip packages (auto-searches by library name)
- Database MCPs — direct query access during development
- GitHub/GitLab MCP — PR and issue integration
- Docker MCP — container management during build-test cycles

**MCP Tool Search** (automatic): When tool definitions exceed 10% of context, Claude Code automatically switches to lazy-loading — fetching only the tool definitions it needs. This provides ~85% context reduction for large MCP toolsets. Requires Sonnet 4 or Opus 4.

---

## Settings (`.claude/settings.json`)

**Purpose**: Permissions (what Claude can do without asking) and feature flags.

**Create when**: Always — at minimum to approve MCP servers and set a sensible permission baseline.

**Minimal structure**:
```json
{
  "permissions": {
    "allow": ["Bash(git:*)", "Bash(npm run:*)"],
    "deny": ["Bash(rm -rf:*)"]
  },
  "enabledMcpjsonServers": ["server1"]
}
```

**Extended** (`.claude/settings.local.json`): Personal overrides, tokens, paths specific to the developer's machine. Gitignore this.

---

## Hooks (in `.claude/settings.json`)

**Purpose**: Deterministic automation at lifecycle events — runs regardless of what Claude decides. Use hooks for rules that must be enforced 100% of the time; use rules/skills for guidance where Claude's judgment is acceptable.

**Create when**: There's a deterministic check worth running automatically (linter, compiler, safety validation), or a dangerous operation to block unconditionally.

**Most valuable events**:

| Event | Use for |
|-------|---------|
| `PostToolUse` (Edit\|Write) | Auto-format, type-check, lint after every edit |
| `PreToolUse` (Bash) | Block dangerous commands (`rm -rf`, `DROP TABLE`) |
| `SessionStart` | Inject reminder context, load env vars |
| `Stop` | Desktop notification when Claude needs input |
| `FileChanged` | React to external file changes |

**Hook types**:
- `type: command` — shell script (most common)
- `type: agent` — spawn subagent to verify (for complex checks)
- `type: prompt` — single LLM evaluation for conditional decisions
- `type: http` — POST event data to external endpoint

**Key options**:
- `if: "Bash(git *)"` — extra filter using permission rule syntax
- `asyncRewake: true` — runs in background, wakes Claude if exit code 2 (blocking error)
- Exit 0 = proceed normally, exit 2 = block the operation

**Most common**: Post-edit type-check — `tsc --noEmit` or equivalent so Claude gets compile errors in the same turn, not after running the app.
