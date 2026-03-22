# Templates

Ready-to-use templates for each Copilot customization file type.

## Workspace Instructions

**File**: `.github/copilot-instructions.md`

```markdown
# Project Guidelines

## Code Style
{Language and formatting preferences — reference key files that exemplify patterns}

## Architecture
{Major components, service boundaries, the "why" behind structural decisions}

## Build and Test
{Commands to install, build, test — agents will attempt to run these}

## Conventions
{Patterns that differ from common practices — include specific examples}
```

No frontmatter needed. Only include sections the workspace benefits from.

---

## File Instructions

**File**: `.github/instructions/{name}.instructions.md`

```markdown
---
description: "Use when {specific task or context}. Covers {what this instruction addresses}."
applyTo: "{glob pattern, e.g., **/*.py — omit if on-demand only}"
---
# {Instruction Title}

- {Concise, actionable rule 1}
- {Rule 2}
- {Rule 3 — show brief code example if helpful}
```

**Checklist**:
- [ ] `description` uses "Use when..." pattern with specific keywords
- [ ] One concern per file
- [ ] `applyTo` is specific (not `"**"` unless truly universal)

---

## Prompt

**File**: `.github/prompts/{name}.prompt.md`

```markdown
---
description: "{What this prompt does — for discoverability}"
agent: "agent"
---
{Clear single-task instruction to the agent.}

{Constraints or requirements.}

{Expected output format, if structure matters.}
```

**Checklist**:
- [ ] Single focused task
- [ ] Output format specified if quality depends on structure
- [ ] References instruction files instead of duplicating content

---

## Custom Agent

**File**: `.github/agents/{name}.agent.md`

```markdown
---
description: "Use when {trigger phrases for delegation and discovery}."
tools: [{minimal set of tool aliases}]
---
You are a specialist at {specific task}. Your job is to {clear purpose}.

## Constraints
- DO NOT {thing this agent should never do}
- DO NOT {another restriction}
- ONLY {the one thing this agent does}

## Approach
1. {Step one}
2. {Step two}
3. {Step three}

## Output Format
{Exactly what this agent should return}
```

**Checklist**:
- [ ] `description` includes trigger phrases for subagent discovery
- [ ] `tools` is minimal — only what the role needs
- [ ] Body defines what the agent should NOT do
- [ ] Single role, not a swiss-army agent

---

## Skill

**File**: `.github/skills/{name}/SKILL.md`

```markdown
---
name: {skill-name}
description: '{What this skill does. Use when {triggers}. Covers {scope}. Max 1024 chars.}'
---
# {Skill Title}

## When to Use
- {Trigger situation 1}
- {Trigger situation 2}

## Procedure
1. {Step one — link to resources: [script](./scripts/example.sh)}
2. {Step two}
3. {Step three}

## Output
{What the skill produces}
```

**Checklist**:
- [ ] `name` matches folder name exactly (lowercase, hyphens, 1-64 chars)
- [ ] `description` includes trigger keywords
- [ ] SKILL.md is under 500 lines — detailed content in `references/`
- [ ] Uses relative paths for bundled resources
- [ ] Includes step-by-step procedures

**Folder structure**:
```
.github/skills/{name}/
├── SKILL.md
├── references/    # Detailed docs loaded on demand
├── scripts/       # Executable code
└── assets/        # Templates, boilerplate
```

---

## AGENTS.md (Alternative Workspace Instructions)

**File**: `AGENTS.md` at repo root (or subfolders for monorepos)

```markdown
# Project Guidelines

## Code Style
{Language and formatting preferences}

## Architecture
{Components and boundaries}

## Build and Test
{Install, build, test commands}

## Conventions
{Non-obvious patterns with examples}
```

Use for monorepos with per-directory overrides. Otherwise prefer `copilot-instructions.md`.
