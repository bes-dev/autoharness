---
name: autoharness
description: Build a complete Claude Code harness (CLAUDE.md, skills, rules, agents, MCP servers, settings) for any task from a description. Use when the user invokes /autoharness with a project or task description.
disable-model-invocation: true
---

# Auto-Harness Builder

Build a complete Claude Code harness in the current directory for: **$ARGUMENTS**

**GROUNDING RULE — read this before doing anything else:**
Every fact written into the harness (workflow steps, MCP server names, install commands, best practices, anti-patterns, tool flags) must come from the research phases below. Do not use training knowledge to fill gaps — if you don't have a search result that supports a claim, run another search before writing. Training data is stale and often wrong about specific tools. The harness must reflect reality, not assumptions.

---

## Phase 1: Ground Truth

Before researching anything, understand what exists.

1. **Parse the task and extract project references from `$ARGUMENTS`**:
   - Domains, tech stack, success criteria
   - Any explicit paths to existing projects (e.g. "build client for ../my-backend", "port /path/to/project")
   - Relationship type: are we building something new, extending something existing, or working against an existing system?

2. **Read referenced projects** — for each project path found (CWD and any paths from $ARGUMENTS):

   *Manifests & config* (what is it?):
   `package.json`, `Cargo.toml`, `go.mod`, `pom.xml`, `pyproject.toml`, `README`

   *API surface* (what does it expose?):
   OpenAPI/Swagger specs (`openapi.yaml`, `swagger.json`, `api-spec.*`), proto files (`**/*.proto`),
   GraphQL schemas (`**/*.graphql`, `schema.graphql`), route files (`routes.*`, `router.*`, `src/routes/**`, `src/api/**`, `src/handlers/**`)

   *Data models* (what are the shapes?):
   Schema files (`**/*.schema.*`, `prisma/schema.prisma`, `migrations/`), type definition files (`src/types/**`, `src/models/**`)

   *Auth patterns*:
   Auth middleware files, JWT/OAuth config, security headers

   Read what exists — don't force-read files that aren't there. The goal is to understand what the referenced project actually does, so research queries can be specific (e.g. "TypeScript client for Rust Axum REST API with JWT auth" instead of "REST client").

3. **List what's already in `.claude/`** in CWD — note existing CLAUDE.md, skills, rules. Merge, don't overwrite.

---

## Phase 2: Deep Research

Launch parallel Agent subagents. Each agent gets WebSearch + WebFetch. Each must return concrete findings — named tools, real URLs, actual commands — not summaries of what probably exists.

### Agent A — Domain Research
For each identified domain/technology:
- Search for canonical workflow documentation (official docs, authoritative guides)
- Search for "common mistakes", "pitfalls", "anti-patterns" in this domain
- Read actual source: official docs pages, not blog summaries
- Look for "definition of done" criteria, quality checklists, standard phases
- If a specific library/framework: read its official docs for patterns that are commonly misused

Also answer these structural questions — they drive harness shape regardless of domain:

1. **Unit of work**: Is there a natural repeating unit (one component, one endpoint, one table, one feature)? Or is this one monolithic task?
2. **Feedback loops**: Does the workflow include steps that can fail and require fixing before proceeding (compile, test, lint, deploy check, schema validate)? What are those gates?
3. **Sequential dependency**: Must units be done in a specific order (dependency graph, migration order, build phases)? How is that order determined?
4. **Verification before advance**: Is there a defined "done" check before moving to the next unit? What does it test?
5. **External documentation**: Are there external APIs, libraries, or protocols where the exact current version matters? Where is that documentation?
6. **State tracking**: Do practitioners typically track progress across sessions (migration checklist, feature board, changelog)?

Return: workflow steps with sources, anti-patterns with citations, quality criteria with sources, and explicit answers to the 6 structural questions above with evidence from what you found.

### Agent B — MCP Server Search
Find MCP servers that exist and work for this task:
- Search npm: `@modelcontextprotocol/<technology>`, `mcp-server-<technology>`, `@modelcontextprotocol/server-*`
- Search GitHub: `"mcp" "<technology>" "server"` — look for repos with recent activity
- Fetch mcp.so and glama.ai/mcp to scan curated lists
- For each candidate: verify the package exists on npm (check actual npm page), note weekly downloads, last publish date, README install command

**Always search for mcpdoc sources** — mcpdoc is an MCP server that fetches live versioned documentation into Claude's context. It's different from doc-search MCPs: it pulls the actual current docs for specific library versions, preventing hallucinated APIs.
- Search for `mcpdoc` on npm and GitHub — find its current package name and install command
- For each library/framework in the task's target stack, check if mcpdoc supports it (it uses llms.txt — search `<library> llms.txt` to verify)
- mcpdoc is especially critical for: porting tasks (target stack docs), API client tasks (API docs), any task where library version matters

Return: table of verified MCP servers with exact package names, install commands copied from their READMEs, what each one actually does.

### Agent C — Harness Pattern Research
Find existing Claude Code harnesses and skills for this domain:
- Search GitHub: `".claude/skills" <technology>`, `"CLAUDE.md" <technology>`  
- Search GitHub repos: karanb192/awesome-claude-skills, Mindrally/skills — look for relevant skills
- Search for `site:github.com .claude/rules <technology>`
- Fetch any found CLAUDE.md or SKILL.md files and read their actual content
- Check Claude Code plugin marketplace for relevant plugins

Return: actual file contents or direct quotes from real harnesses found, not paraphrases.

---

## Phase 2.5: Consolidation

After all three agents return, **before doing anything else**, synthesize their findings into a single research document. Write it to `harness-research.md` in the current directory.

Structure of `harness-research.md`:
```markdown
# Harness Research: <task>
Generated: <date>

## Domain Findings
### Canonical workflow steps
[list from Agent A, with sources]

### Known failure modes / anti-patterns  
[list from Agent A, with sources]

### Quality standards / definition of done
[list from Agent A, with sources]

## Structural Analysis
Answer each question with evidence from research — not assumptions:

- **Unit of work**: [what is it, or "none — monolithic task"]
- **Feedback loops**: [what gates exist and can fail, or "none found"]
- **Sequential dependency**: [how order is determined, or "none"]
- **Verification gate**: [what "done" looks like before advancing, or "none"]
- **External docs needed**: [libraries/APIs where version matters, or "none"]
- **State tracking needed**: [yes/no — evidence from how practitioners do it]

### Derived harness shape
Based only on the answers above:
- Loop skill needed? [yes/no — reason from structural analysis]
- Progress tracker needed? [yes/no — reason]
- Build/compile hook needed? [yes/no — what command]
- mcpdoc needed? [yes/no — which libraries]
- Parity/verification rules needed? [yes/no — what to verify]

## MCP Servers Found
| Server | Package | Install | What it does | Status |
|--------|---------|---------|--------------|--------|
[from Agent B — only verified ones]

## Existing Harness Patterns Found
[direct quotes / file contents from Agent C]
[URL of source for each]

## Research Gaps
- [What we searched for but didn't find]
- [What we're still uncertain about]
- [Claims that need a follow-up search before being used]
```

**Reflect on the gaps.** For each gap: is it worth a follow-up search, or is it genuinely unavailable? Run targeted follow-up searches for any gap that would significantly affect harness quality. Add findings to `harness-research.md`.

Do not proceed to Phase 3 until `harness-research.md` is written and gaps are either resolved or explicitly noted as unresolvable.

---

## Phase 3: Blueprint

Read `harness-research.md`. Based only on what's in it, design the harness structure.

Show the blueprint to the user:
```
Harness Blueprint: <task summary>
Source: harness-research.md (<N findings from research)
─────────────────────────────────────
CLAUDE.md          — <what it governs; sourced from: workflow phases found in Agent A>
.claude/
  settings.json    — <permissions + approved MCP servers>
  skills/
    <name>/        — "<description ≤250 chars>" [sourced from: <research finding>]
    <name>/        — "<description ≤250 chars>" [sourced from: <research finding>]
  rules/
    <topic>.md     — <invariant it enforces> [sourced from: <anti-pattern / quality standard found>]
  agents/          — <only if research found iterative loops in this domain>
.mcp.json          — <verified servers from research, max 4>
─────────────────────────────────────
Gaps not covered by research: <list>
```

**Let the Derived harness shape section in `harness-research.md` dictate the blueprint** — not task name pattern matching. If structural analysis says "loop skill needed: yes", it goes in. If it says "no", it doesn't. The blueprint is the direct translation of that section into a file list.

**Skill descriptions are the most important thing you'll write.**  
Each description must be ≤250 chars, front-load the key use case, include natural-language keywords. Well-crafted descriptions improve auto-invocation accuracy from ~20% to ~90%.

Get implicit confirmation before building (proceed unless the user objects).

---

## Phase 4: Build Loop

For each component, **open `harness-research.md` first**, find the relevant section, and build from what's there. If a section is missing from the research, do a targeted search before writing — don't invent.

Build in this order:

1. **CLAUDE.md** — phases from Agent A's workflow findings; rules from Agent A's anti-patterns
2. **.claude/settings.json** — permissions for the tools research showed are needed; MCP servers from Agent B's verified list. **Check existing `.claude/` first** — if settings.local.json or other configs exist, read them and merge, don't create conflicts.
3. **.mcp.json** — exact install commands from Agent B (copy-paste from research, don't reconstruct from memory)
4. **Loop skill** — if "Loop skill needed: YES" in Derived harness shape, build this first before other skills; it orchestrates them. Use the loop skill template from Writing Standards below. The loop skill must reference the verify skill and use the exact build commands from ci-gates rule.
5. **Primary skill** — workflow steps from Agent A's canonical workflow; failure handling from Agent A's failure modes
6. **Supporting skills** — sub-workflows identified in research
7. **Rules** — one rule per anti-pattern or quality standard found in research. **When a rule defines a command sequence (e.g. CI gates), the loop skill must use that same sequence verbatim — not reconstruct it independently.**
8. **Agents** — only if Agent A found that this domain has standard verify-fix cycles (e.g., compilers, test suites, deployment pipelines)
9. **Hooks** — if "Build/compile hook needed: YES" in Derived harness shape, this is **mandatory, not optional**. Create the PostToolUse hook in `.claude/settings.json`. Use the exact build command from the rules (not a reconstruction).

### Reflection check (after each component)

Ask:
- Does what I just wrote reflect what `harness-research.md` actually says?
- Did I invent any workflow step, tool name, or command that wasn't in the research?
- Is there a finding in the research I haven't yet encoded anywhere?

If you invented something: replace it with a search result or remove it.  
If there's an unencoded finding: create the component that encodes it.

### Loop condition

After reflection, ask:
- Is there a critical workflow in the research with no skill?
- Is there a verified MCP server in the research not yet in .mcp.json?
- Is there an anti-pattern or quality standard in the research not yet in rules?
- Is there a known failure mode nothing guards against?

If yes → create the missing component, then check again.  
If no → harness is complete.

Hard stop at 12 components. If still incomplete, report remaining gaps.

---

## Writing Standards

### CLAUDE.md
- Purpose in one sentence (from Agent A's domain description)
- Phases with brief descriptions (from Agent A's canonical workflow)
- Critical MUST/MUST NOT rules (from Agent A's anti-patterns)
- Under 200 lines — use `@path/to/file` imports to reference rules and skills without bloating it

### Skills (`.claude/skills/<name>/SKILL.md`)
```yaml
---
name: skill-name
description: ≤250 chars. Front-load use case. Include natural-language keywords. Specific > generic.
disable-model-invocation: true  # side-effect skills: deploy, commit, migrate
user-invocable: false           # background knowledge, always-on patterns
allowed-tools: "Read Grep Glob Bash(git:*)"  # restrict for safety + cost
model: opus                     # haiku=fast exploration, opus=critical decisions
context: fork                   # isolated subagent for heavy research/analysis skills
paths: "src/**/*.ts"            # auto-activate only on matching files
---
```
Use only fields you need. Content: numbered phases from research, failure handling from research, shell injection syntax for live context (e.g. current git branch, package.json contents).

### Loop skill pattern (mandatory for porting / migration / iterative build)

The loop skill orchestrates the full cycle for one unit of work. Template:

```markdown
---
name: <verb>-loop
description: Run full <verb> cycle for one <unit>: analyze → implement → build → test → verify. Repeat until green. Use when porting/migrating a single component end-to-end.
disable-model-invocation: true
model: opus
---

Run the full cycle for: $ARGUMENTS

## Pre-flight
- Read migration-status.md — confirm $ARGUMENTS is not already complete
- Read the source component to understand its contract

## Cycle (repeat until all gates pass, max 5 iterations)

### Step 1 — Implement
Follow `.claude/skills/<implement-skill>/SKILL.md` for $ARGUMENTS

### Step 2 — Build gate
<build command> 2>&1
If fails: fix errors, go back to Step 1. Count this as one iteration.

### Step 3 — Test gate  
<test command> 2>&1
If fails: fix, go back to Step 2.

### Step 4 — Verify
Follow `.claude/skills/<verify-skill>/SKILL.md` for $ARGUMENTS
If BLOCKED: fix the specific failure, go back to Step 2.
If READY: continue.

## Done
Update migration-status.md: mark $ARGUMENTS complete.
Report to user: what was ported, iteration count, any caveats.

## If max iterations reached
Stop. Report to user: what failed, what was tried, what needs manual attention.
```

Track progress in `migration-status.md` at project root:
```markdown
# Migration Status
| Component | Status | Notes |
|-----------|--------|-------|
| ComponentA | ✅ done | |
| ComponentB | 🔄 in progress | |
| ComponentC | ⬜ todo | depends on B |
```

### Rules (`.claude/rules/<topic>.md`)
One anti-pattern or quality standard per file. Write as invariants: "Always X", "Never Y, because [reason from research]".

### settings.json + .mcp.json
Minimal permissions. MCP install commands copy-pasted from research, not reconstructed from memory.

### Hooks
Add only if research showed immediate feedback is standard in this domain.
`asyncRewake: true` for background checks; exit 2 to block; `if:` for fine-grained filtering.

---

## Completion Report

```
Harness complete.

Research: harness-research.md (<N> domain findings, <N> verified MCP servers, <N> harness patterns)

Files created:
  CLAUDE.md
  .claude/settings.json
  .mcp.json              — <servers>
  .claude/skills/        — <skills with descriptions>
  .claude/rules/         — <rule topics>
  .claude/agents/        — <if any>

Research gaps not covered: <list any unresolved gaps>
Primary entry point: /<main-skill> <what to pass it>
```
