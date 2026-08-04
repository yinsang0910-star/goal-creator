# goal-creator

A Codex skill that turns a user's request into one concise, copyable goal.

## Use

Ask Codex:

```text
Generate one Codex goal for this task: <task>
```

The skill returns:

```text
/goal <concrete outcome>

Success:
- <observable result, when needed>

Boundaries:
- <explicit hard limit, when needed>

Pause:
- <blocker requiring user input, when needed>
```

Empty sections are omitted.

## Boundaries

- Generates goal text only.
- Does not execute, save, review, lint, install, or maintain goals.
- Preserves the user's explicit outcome, constraints, and material safety boundaries.
- Does not invent agents, models, providers, paths, commands, or implementation details.

中文：只生成可复制的 Codex goal，不保存、不维护、不自动执行。
