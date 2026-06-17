## Donts

- _One size fits all models_ approach doesn't work at all. Understand model behaviour and tailor prompts per model.
- Avoid blindly prompting. Don't ask the model what it can do, tell the model what it should do.
- MCPs rot the context. Do not use them without looking at their token budget. Be mindful and create separate empty projects with project scoped MCPs for MCP tasks. Claude's lazy invocation doesn't count because it's not spec.
