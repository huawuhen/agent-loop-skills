# Agent Loop Skills

Reusable AI agent skill for autonomous Loop-style work:

```text
Goal -> Plan -> Do -> Verify -> Fix -> Repeat -> Stop/Report
```

The core idea is simple: an agent should not merely answer once when a task can be completed. It should define the goal, do the work, verify objectively, fix failures, and repeat until the success criteria pass or a stop condition is reached.

## Included Skill

- `agent-loop-workflow/`: a portable skill for Codex, Claude, Cursor, ChatGPT custom instructions, and other AI agents.

## Use With Skill-Aware Agents

Copy `agent-loop-workflow/` into the agent's skill directory, then invoke:

```text
Use $agent-loop-workflow to complete this task through a goal, objective verification, fixes, and clear stop conditions.
```

## Use With Any Agent

If the agent does not support formal skills, copy the portable prompt from:

```text
agent-loop-workflow/SKILL.md
```

Look for the section named `Portable Invocation Prompt`.

## What The Skill Enforces

- Define the goal and success criteria before substantial work.
- Use objective verification whenever possible: tests, builds, lint, command output, data checks, screenshots, rubrics, or explicit acceptance criteria.
- Keep compact state across attempts.
- Fix based on failure evidence instead of blind retries.
- Stop cleanly on success, blockers, iteration limits, or unreasonable cost/time.
