# File Types Reference Card

Quick-reference for all Copilot customization file types.

## Workspace Instructions

| Property | Value |
|----------|-------|
| **Files** | `copilot-instructions.md` OR `AGENTS.md` (pick one) |
| **Location** | `.github/` or repo root (AGENTS.md supports subfolder hierarchy) |
| **Frontmatter** | None |
| **Loaded** | Always — every chat interaction |
| **Purpose** | Project-wide standards, code style, architecture, build commands |

**Key rules**:
- Use only ONE type — never both `copilot-instructions.md` and `AGENTS.md`
- Keep minimal — only what's relevant to every task
- Link to docs instead of embedding ("See docs/TESTING.md")
- Don't duplicate linter-enforced rules

---

## File Instructions

| Property | Value |
|----------|-------|
| **Files** | `*.instructions.md` |
| **Location** | `.github/instructions/` |
| **Frontmatter** | `description` (required), `applyTo` (optional), `name` (optional) |
| **Loaded** | On-demand (description match) or explicit (applyTo glob match) |
| **Purpose** | Task-specific or file-specific rules loaded contextually |

**Key rules**:
- `description` is mandatory — use "Use when..." pattern with specific keywords
- One concern per file (don't mix testing + API design + styling)
- `applyTo: "**"` burns context — use specific globs (`**/*.py`, `src/api/**`)
- Use on-demand (description only) for task-based rules, explicit (applyTo) for file-based rules

---

## Prompts

| Property | Value |
|----------|-------|
| **Files** | `*.prompt.md` |
| **Location** | `.github/prompts/` |
| **Frontmatter** | All optional: `description`, `agent`, `model`, `tools`, `argument-hint` |
| **Loaded** | On-demand via `/` slash command or `Chat: Run Prompt...` |
| **Purpose** | Single focused task with parameterized inputs |

**Key rules**:
- One prompt = one task (not "create and test and deploy")
- Include output examples when format matters
- `description` recommended for discoverability
- Reference instruction files instead of duplicating content

---

## Custom Agents

| Property | Value |
|----------|-------|
| **Files** | `*.agent.md` |
| **Location** | `.github/agents/` |
| **Frontmatter** | `description` (required), `tools` (optional), `model` (optional), `user-invocable` (optional), `agents` (optional) |
| **Loaded** | Manual selection or subagent delegation via description match |
| **Purpose** | Specialized persona with role-specific tools and constraints |

**Key rules**:
- `description` is mandatory — include trigger phrases for subagent discovery
- Minimal tools — only what the role needs
- Define what the agent should NOT do (clear boundaries)
- Use `user-invocable: false` for subagents only invoked by other agents

**Tool aliases**: `execute`, `read`, `edit`, `search`, `agent`, `web`, `todo`

---

## Skills

| Property | Value |
|----------|-------|
| **Files** | `SKILL.md` (required) + supporting files |
| **Location** | `.github/skills/<name>/` |
| **Frontmatter** | `name` (required, must match folder), `description` (required) |
| **Loaded** | Progressive: name/description → SKILL.md body → referenced files |
| **Purpose** | Multi-step workflow with bundled scripts, templates, references |

**Key rules**:
- Folder name MUST match `name` field (lowercase alphanumeric + hyphens, 1-64 chars)
- Keep SKILL.md under 500 lines — use `references/` for detailed docs
- Include step-by-step procedures, not just descriptions
- Use relative paths (`./scripts/`, `./references/`) for skill resources

**Structure**:
```
.github/skills/<name>/
├── SKILL.md
├── scripts/
├── references/
└── assets/
```

---

## Hooks (JSON — not MD)

| Property | Value |
|----------|-------|
| **Files** | `*.json` |
| **Location** | `.github/hooks/` |
| **Format** | JSON with `type: "command"` |
| **Loaded** | Automatically at lifecycle events |
| **Purpose** | Deterministic runtime enforcement (block tools, auto-format, inject context) |

Hooks are **not Markdown files** — they enforce behavior via shell commands. Mentioned here only for completeness. If user text describes deterministic enforcement, redirect to hooks.
