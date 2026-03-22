# Anti-Patterns

Common mistakes when creating Copilot customization files.

## Per-Type Anti-Patterns

### Workspace Instructions
- **Using both file types**: Having both `copilot-instructions.md` and `AGENTS.md` in the same project
- **Kitchen sink**: Dumping everything into workspace instructions instead of what matters for every task
- **Duplicating docs**: Copying README content instead of linking to it
- **Obvious rules**: Including conventions already enforced by linters or formatters

### File Instructions
- **Vague descriptions**: "Helpful coding tips" — the agent can't discover this. Use "Use when writing database migrations, schema changes, or data transformations"
- **Overly broad applyTo**: `applyTo: "**"` with content only relevant to specific files wastes context on every interaction
- **Mixing concerns**: Testing + API design + styling in one file. Split into one concern per file
- **Missing description**: Without `description`, the instruction is only loadable manually

### Prompts
- **Multi-task prompts**: "Create and test and deploy" — should be three separate prompts or a skill
- **Over-tooling**: Specifying many tools when the task only needs `search` or file access
- **Vague descriptions**: "A useful prompt" — describe the specific task it performs

### Custom Agents
- **Swiss-army agents**: Too many tools, tries to do everything. Restrict to what the role needs
- **Vague descriptions**: "A helpful agent" — include specific trigger phrases for delegation
- **Role confusion**: Description promises one thing, body instructions do another
- **Circular handoffs**: Agent A → Agent B → Agent A without progress criteria

### Skills
- **Vague descriptions**: "A helpful skill" — include trigger keywords for discovery
- **Monolithic SKILL.md**: Everything in one file instead of using `references/` for detailed content
- **Name mismatch**: Folder name `my-skill` but `name: mySkill` in frontmatter — causes silent failure
- **Missing procedures**: Descriptions without step-by-step instructions

## Cross-Type Anti-Patterns

### Wrong file type chosen
| Mistake | Problem | Fix |
|---------|---------|-----|
| Project standards in `.instructions.md` | Loaded only sometimes, not always | Move to `copilot-instructions.md` |
| Per-file rules in `copilot-instructions.md` | Bloats context for every interaction | Move to `.instructions.md` with `applyTo` |
| Multi-step workflow in `.prompt.md` | Prompts are single-task | Convert to skill with `SKILL.md` |
| Single task in `SKILL.md` | Over-engineered, no bundled assets needed | Simplify to `.prompt.md` |
| Guidance rules in hooks | Hooks are deterministic, not guiding | Move to instructions |
| Tool restrictions in `.instructions.md` | Instructions can't restrict tools | Use `.agent.md` with `tools` field |

### Description quality
The `description` field is the **discovery surface** — if trigger phrases aren't in the description, the agent won't find the file. This is the #1 cause of "my instruction/skill/agent isn't being used."

**Bad**: `description: "Code guidelines"`
**Good**: `description: "Use when writing Python unit tests, pytest fixtures, or test assertions. Covers naming conventions and mock patterns."`

### YAML frontmatter silent failures
- Unescaped colons in values → wrap in quotes: `description: "Use when: doing X"`
- Tabs instead of spaces → YAML requires spaces only
- Missing `---` delimiters → frontmatter not parsed
- `name` doesn't match folder name (skills) → skill not discovered

### Context window waste
- `applyTo: "**"` on file instructions that only matter for specific files
- Workspace instructions with 500+ lines of content that should be in linked docs
- Duplicate content across multiple files (instructions + prompts saying the same thing)
