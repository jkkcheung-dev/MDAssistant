---
description: "Audit .github/ directory for Copilot customization file issues. Checks for anti-patterns, missing descriptions, wrong file types, YAML errors, and context waste."
agent: "md-assistant"
---
Audit the current project's `.github/` directory for Copilot customization file issues.

Scan all customization files (instructions, prompts, agents, skills, workspace instructions) and report:
- **Errors**: Must-fix issues (missing required fields, YAML syntax, naming mismatches)
- **Warnings**: Should-fix issues (vague descriptions, broad applyTo, mixed concerns)
- **Suggestions**: Nice-to-have improvements

Present a structured report with specific fixes for each issue found.
