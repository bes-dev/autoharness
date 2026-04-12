# autoharness

A Claude Code skill that automatically builds a project harness — CLAUDE.md, skills, rules, agents, MCP servers, and settings — from a task description, using web research rather than training data.

## Why

Claude Code works dramatically better when it has a domain-specific harness: workflows encoded as skills, quality standards as rules, external tools as MCP servers, and a focused CLAUDE.md. Building this manually takes hours. `/autoharness` does it in one command.

The key design principle: **everything in the harness comes from web research**, not from the model's training knowledge. The skill searches for real workflows, finds and verifies actual MCP servers, reads existing harness examples from GitHub, consolidates all findings into a `harness-research.md` document, and only then builds — citing sources throughout.

## How it works

```
/autoharness <task description>
```

1. **Ground Truth** — reads existing project files (package.json, Cargo.toml, OpenAPI specs, routes, schemas) to understand the actual stack, including any referenced external projects
2. **Deep Research** — three parallel agents search the web:
   - Domain workflows, canonical phases, anti-patterns, quality standards
   - Verified MCP servers (npm, GitHub, mcp.so, glama.ai)
   - Existing Claude Code harness examples for this domain
3. **Consolidation** — findings are synthesized into `harness-research.md` with explicit gaps identified; follow-up searches fill the gaps
4. **Blueprint** — harness structure drafted from research and shown for confirmation, including draft skill descriptions
5. **Build loop** — components created iteratively (CLAUDE.md → settings → MCP → skills → rules → agents → hooks), each checked against research; loop stops when no gaps remain

## Installation

Copy the skill and its permissions to your global Claude Code config:

```bash
cp -r .claude/skills/autoharness ~/.claude/skills/autoharness
```

Then add the required permissions to `~/.claude/settings.json` so the skill can search the web and spawn research agents without prompting on every request:

```json
{
  "permissions": {
    "allow": ["WebFetch", "WebSearch", "Agent", "Read", "Write", "Edit", "Glob", "Grep"]
  }
}
```

The skill is now available as `/autoharness` in any Claude Code session.

## Usage

**New project from scratch:**
```
/autoharness build a mobile app that tracks daily habits
```

**Client for an existing backend:**
```
/autoharness build a TypeScript client for the backend at ../my-api
```

**Port a project:**
```
/autoharness port /path/to/python-service to Rust
```

**Migration task:**
```
/autoharness migrate DynamoDB tables to PostgreSQL in a Java Spring service
```

## What gets created

```
<your project>/
├── CLAUDE.md                        — project scope, phases, critical rules
├── harness-research.md              — research document (gitignored)
└── .claude/
    ├── settings.json                — permissions, approved MCP servers
    ├── skills/
    │   ├── <primary-skill>/         — main workflow entrypoint
    │   └── <supporting-skills>/     — sub-skills referenced by primary
    ├── rules/
    │   └── <topic>.md               — invariants Claude applies automatically
    └── agents/                      — verifier/fixer or specialist agents
                                       (only if the domain has iterative loops)
.mcp.json                            — MCP server configurations (max 4)
```

## Skill quality

Each generated skill description is crafted to meet Claude Code's auto-invocation threshold. Anthropic research: well-crafted descriptions (≤250 chars, front-loaded, keyword-rich) improve automatic activation from ~20% to ~90%.

## License

See [LICENSE](LICENSE).
