# goal-creator

Generate one complete, copyable Codex `/goal` contract from a user's request.

The skill returns the goal text only. It never sets the goal, executes it, saves it, or maintains it.

## Output

The generated block keeps the official `/goal <objective>` entry point and includes the contract Codex needs for long-running work:

- objective and read-first context;
- scope and hard boundaries;
- ordered checkpoints;
- verification evidence;
- stop and pause conditions;
- compact progress reporting.

The complete text after `/goal ` stays at or below 4,000 characters. The headings below are human-readable content inside one objective, not extra native commands.

```text
/goal Complete the migration and continue until the stop condition below is verified.

Read first:
- migration plan and current migration tests

Scope:
- Allowed: migration code and its tests
- Do not change: public API behavior or rollback support

Checkpoints:
1. Inspect the current path and plan.
2. Implement the migration.
3. Run the migration tests.

Verification:
- `pytest tests/test_migration.py`

Stop when:
- the migration tests pass and rollback support remains intact

Pause when:
- the plan requires a public API change or an external decision

Progress:
- Report the current checkpoint, evidence, remaining work, and blocker.
```

Use: `Generate one complete Codex goal for this task: <task>`

Official references: [Follow a goal](https://developers.openai.com/codex/use-cases/follow-goals) and [Codex developer commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli).
