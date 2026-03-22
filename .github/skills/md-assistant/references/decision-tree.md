# Classification Decision Tree

Use this tree to determine which Copilot customization file type a piece of text belongs to.

## Step 1: Is it deterministic enforcement?

Does the text describe behavior that **must be guaranteed** at runtime (block commands, force validation, auto-format)?

- **Yes** → **Hooks** (`.github/hooks/*.json`). Out of scope for MD files — redirect user to hooks documentation.
- **No** → Continue to Step 2.

## Step 2: What is the scope?

| Question | If Yes → |
|----------|----------|
| Does it apply to **every task** across the whole project? | → Step 3: Workspace Instructions |
| Does it apply to **specific file types or folders**? | → Step 4: File Instructions |
| Is it a **reusable task** triggered on demand? | → Step 5: Prompt vs Skill vs Agent |

## Step 3: Workspace Instructions

The text describes project-wide standards, conventions, or architecture that **every interaction** should follow.

**Signals**:
- "Always use...", "Our project uses...", "Never do..."
- Code style, architecture decisions, build/test commands
- Team conventions that differ from defaults

**Result** → `copilot-instructions.md` in `.github/` (or `AGENTS.md` at root for monorepos)

**Not this if**: The text only matters for certain file types or tasks.

## Step 4: File Instructions

The text describes rules tied to **specific file patterns** or **specific task domains** that should load contextually.

**Signals**:
- "When working on Python files...", "For migration files..."
- "When writing tests...", "For API endpoints..."
- Rules that apply to a subset of the codebase

**Two discovery modes**:
- **Pattern-matched** (`applyTo`): Relevant when touching specific files → use glob pattern
- **On-demand** (`description` only): Relevant for specific tasks regardless of file type → use keyword-rich description

**Result** → `.github/instructions/*.instructions.md`

**Not this if**: It's a step-by-step task the user triggers manually → that's a Prompt or Skill.

## Step 5: Prompt vs Skill vs Agent

The text describes something **triggered on demand** — a task, workflow, or persona.

### 5a: Is it a persona with tool restrictions?

Does the text define a **role** with specific tools, constraints, or delegation behavior?

- "Act as a security reviewer — only read files, never edit"
- "You are a database specialist with access to the SQL MCP server"
- Needs different tool access than the default agent

**Result** → `.github/agents/*.agent.md`

### 5b: Is it a multi-step workflow with bundled assets?

Does the text describe a **procedure** that needs scripts, templates, or reference docs?

- "Run this test script, then check screenshots, then report"
- Requires files beyond the instruction text itself
- Repeatable workflow with 3+ steps

**Result** → `.github/skills/<name>/SKILL.md` with supporting files in the skill folder

### 5c: Is it a single focused task?

Does the text describe **one task** that can be run with a simple invocation?

- "Generate test cases for this code"
- "Create a README from this spec"
- "Summarize these metrics"

**Result** → `.github/prompts/*.prompt.md`

## Ambiguous Cases

| Situation | Resolution |
|-----------|------------|
| Could be workspace instructions OR file instructions | If it applies to >80% of interactions → workspace. Otherwise → file instructions with `applyTo`. |
| Could be a prompt OR a skill | Does it need bundled files (scripts, templates, references)? Yes → skill. No → prompt. |
| Could be a prompt OR an agent | Does it need tool restrictions or a persistent persona? Yes → agent. Just a one-shot task? → prompt. |
| Could be file instructions OR a prompt | Is it guidance (how to do things)? → instructions. Is it a task (do this thing)? → prompt. |
| Text covers multiple types | Split into separate files — one concern per file. |

## Quick Classification Table

| Text Pattern | File Type |
|---|---|
| "Always/never do X in this project" | Workspace instructions |
| "When editing *.py files, follow..." | File instructions (`applyTo`) |
| "When doing migrations, remember..." | File instructions (on-demand) |
| "Generate X from Y" | Prompt |
| "Run steps A, B, C using script Z" | Skill |
| "Act as X with only Y tools" | Agent |
| "Block command Z before execution" | Hooks (out of scope) |
