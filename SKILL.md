---
name: goal-creator
description: Generate one concise, copyable Codex goal from a user's request. Use when the user asks for a goal, `/goal` text, or 创建目标. This skill only generates goal text; it never saves, reviews, lints, maintains, or executes goals.
---

# Goal Creator

Generate one Codex goal. Do not execute it, save it, or modify files.

- State one concrete outcome.
- Preserve the user's explicit constraints and material safety boundaries.
- Add only observable success evidence when the request provides or needs it.
- Do not invent agents, models, providers, paths, commands, or implementation details.
- Ask one short question only when the missing answer changes the goal's outcome or boundary; otherwise use the smallest reasonable assumption.

Return only this copyable format:

```text
/goal <concrete outcome>

Success:
- <observable result, when needed>

Boundaries:
- <explicit hard limit, when needed>

Pause:
- <blocker requiring user input, when needed>
```

Omit empty sections. Do not add explanations, save paths, maintenance steps, or execution instructions.
