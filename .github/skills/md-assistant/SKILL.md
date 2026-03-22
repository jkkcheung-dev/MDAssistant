---
name: md-assistant
description: 'Classify text into Copilot customization files. Use when deciding which MD file type to create (.instructions.md, .prompt.md, .agent.md, SKILL.md, copilot-instructions.md). Use when organizing text requests, creating instructions, splitting brain dumps, auditing .github structure, or choosing between instructions vs prompt vs agent vs skill.'
argument-hint: 'Paste text to classify, or describe what you need help with'
---
# MD Assistant

Helps classify, create, and organize Copilot customization files following best practices.

## Capabilities

1. **Classify & Route** — Analyze text and determine which MD file type it belongs to
2. **Interactive Interview** — Ask clarifying questions to recommend the right file type
3. **Bulk Organize** — Split a large brain dump into multiple properly-typed files
4. **Audit** — Scan existing `.github/` structure for issues and anti-patterns

## Classification Procedure

When given text to classify:

1. Read the [decision tree](./references/decision-tree.md) to determine the file type
2. Check the [file types reference](./references/file-types.md) for required frontmatter and location
3. Review [anti-patterns](./references/anti-patterns.md) to avoid common mistakes
4. Use the [templates](./references/templates.md) to structure the output

## Output Rules

**Always plan first.** Before creating or modifying any file:

1. State which file type the text maps to and why
2. Show the proposed file path
3. Show the proposed file content (with frontmatter)
4. Wait for user approval before writing

For ambiguous cases, present the top 2 options with pros/cons and let the user choose.

## Bulk Organize Procedure

When given a large text block:

1. Identify distinct concerns (project standards, file rules, tasks, workflows, personas)
2. Group related sentences/paragraphs by concern
3. Classify each group using the decision tree
4. Present a plan: one proposed file per group, with path + content
5. Wait for approval, then create all files

## Audit Procedure

When asked to audit existing files:

1. Scan `.github/` for customization files
2. Check for anti-patterns from the [anti-patterns reference](./references/anti-patterns.md)
3. Report issues grouped by severity (errors, warnings, suggestions)
4. Propose fixes with before/after content

## References

- [Decision Tree](./references/decision-tree.md) — Classification logic
- [File Types](./references/file-types.md) — Quick reference for all types
- [Anti-Patterns](./references/anti-patterns.md) — Common mistakes
- [Templates](./references/templates.md) — Ready-to-use templates
