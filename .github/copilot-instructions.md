# MDAssistant Development Guidelines

## Project Purpose
MDAssistant is a Copilot skill + agents + prompts package. It contains NO code — only Markdown and YAML files.

## Structure
- `.github/skills/md-assistant/` — Core skill with reference docs
- `.github/agents/` — Interactive agent and audit sub-agent
- `.github/prompts/` — Quick-use prompt files

## Conventions
- All `description` fields use "Use when..." pattern with specific trigger keywords
- YAML values containing colons are wrapped in quotes
- One concern per file — never mix unrelated topics
- Skill `name` field must match folder name exactly
- Reference docs are concise — tables and lists over prose
- Templates include checklists for validation

## When editing
- Keep SKILL.md under 500 lines — use `references/` for detailed content
- Test changes by invoking `/md-assistant` in a fresh chat
- Verify YAML frontmatter parses correctly (spaces not tabs, `---` delimiters)
