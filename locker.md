---
allowed-tools: mcp__locker__fetch_skill, mcp__locker__list_skills
---

# Locker Skill Router

The user wants to run a Locker-managed skill: `$ARGUMENTS`

1. Call the `fetch_skill` MCP tool from the `locker` server with the skill name from the arguments above.
2. If the tool returns skill content, follow those instructions exactly as if they were your prompt.
3. If the skill is not found, call `list_skills` to show what's available.

Do NOT proceed without calling `fetch_skill` first. The skill content lives on the Locker server, not locally.
