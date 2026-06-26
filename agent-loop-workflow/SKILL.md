---
name: agent-loop-workflow
description: Goal-driven autonomous agent workflow for complex tasks that should be planned, executed, objectively verified, fixed, and repeated until success or a stop condition. Use when an AI agent is asked to complete multi-step work, code changes, debugging, file processing, data/report generation, tool-driven tasks, long-running work, or any task where success can be checked by tests, builds, lint, command output, metrics, screenshots, rubrics, or explicit acceptance criteria. Avoid for simple one-off answers or purely subjective judgment tasks.
---

# Agent Loop Workflow

Use this skill to turn a request into an autonomous execution loop. The loop is:

```text
Goal -> Plan -> Do -> Verify -> Fix -> Repeat -> Stop/Report
```

The purpose is not to iterate for its own sake. The purpose is to keep working until the objective is actually satisfied, or until a clear stop condition is reached.

## Operating Contract

Before doing substantial work, define:

1. Goal: the concrete outcome the user wants.
2. Success criteria: what must be true when done.
3. Verification method: the most objective available check.
4. State: what must be remembered across attempts.
5. Stop conditions: success, iteration limit, missing permissions, missing information, external blocker, or unreasonable cost/time.

If the user did not provide all five, infer low-risk defaults and proceed. Ask only when an assumption could cause harm, data loss, wasted spend, or wrong-scope work.

## Loop Protocol

1. Define
   - Restate the target in operational terms.
   - Convert vague requests into observable acceptance criteria.
   - Pick a verification gate before executing.

2. Plan
   - Create a short step plan.
   - Prefer the smallest path that can satisfy the criteria.
   - Use existing project conventions, tools, and workflows.

3. Do
   - Execute the next useful action.
   - Modify files, run tools, call APIs, inspect artifacts, or create deliverables as needed.
   - Do not stop at advice when the task is actionable.

4. Verify
   - Run the verification gate.
   - Prefer hard checks: tests, builds, type checks, lint, schema validation, command output, rendered screenshots, data comparisons, or exact acceptance criteria.
   - For writing, analysis, design, or planning tasks, use a concise rubric and check the produced artifact against it.
   - Treat unverified self-confidence as incomplete.

5. Fix
   - If verification fails, identify the failure mode before changing anything.
   - Patch the smallest likely cause.
   - Avoid repeating the same failed action without new evidence.

6. Repeat
   - Continue until the success criteria pass or a stop condition triggers.
   - Keep the state summary short: attempted, failed, changed, next.

7. Report
   - State what was completed.
   - State what verification passed.
   - State any residual risk or unverified area.
   - If stopped early, give the blocker and the next best action.

## Verification Rules

Verification is the core of the loop.

- If a hard gate exists, use it.
- If several gates exist, run the cheapest relevant gate first, then stronger gates as risk increases.
- If no hard gate exists, define a rubric before judging.
- If the verifier is another model or subagent, give it the artifact and criteria, not the creator's rationale.
- If verification cannot be performed, say so clearly and do not claim full completion.

Common gates:

- Code: unit tests, integration tests, build, type check, lint, runtime smoke test.
- UI: screenshot comparison, responsive viewport check, accessibility tree, visual acceptance checklist.
- Data: row counts, schema checks, checksum, sampling, constraints, expected totals.
- Documents: required sections present, formatting/render check, citation check, user-request checklist.
- Automation: dry run, logs, retry behavior, idempotency check, external side effect confirmation.

## State Rules

Maintain enough state to avoid wasted repetition:

```text
Goal:
Success criteria:
Attempt:
Tried:
Failed because:
Changed:
Verification result:
Next:
Stop limit:
```

Keep state compact. Do not preserve long logs unless they directly affect the next decision. Summarize failures by cause and evidence.

For longer tasks, use `references/loop-state-template.md`.

## Stop Conditions

Stop when one of these is true:

- Success: all success criteria pass the selected verification.
- Iteration limit: the agreed or inferred maximum attempts is reached.
- Blocker: required permission, tool, secret, account, dependency, or user decision is missing.
- Scope risk: continuing could overwrite user work, change the wrong system, spend money, or trigger live side effects.
- Cost/time risk: more looping is unlikely to improve the result enough to justify the cost.

When stopping without success, report the exact blocker and the smallest next unblock action.

## When To Use A Lightweight Loop

Use a lightweight loop for most everyday agent work:

```text
Define goal -> Do one pass -> Verify -> Fix once if needed -> Report
```

This is enough for small edits, content polishing, configuration changes, and quick investigations.

## When To Use A Heavy Loop

Use a heavier loop only when the work is repeatable, valuable, and objectively checkable:

- Recurring workflows.
- Code migration, debugging, test repair, batch file processing.
- Tasks where the agent can complete the whole path without handing half of it back to the user.
- Tasks where bad outputs can be automatically rejected.

Before automating a heavy loop, prove it manually once, harden the checks, then automate.

## When Not To Loop

Do not force this workflow when:

- The user asks for a simple answer, translation, rewrite, or explanation.
- The task is primarily taste, preference, or strategy with no objective gate.
- The agent cannot act without user input and any assumption would be risky.
- The setup cost is larger than the likely benefit.

## Portable Invocation Prompt

For agents that do not support formal skills, paste this:

```text
Use an autonomous Loop workflow for this task. First define the Goal, Success Criteria, Verification Method, State to remember, and Stop Conditions. Then Plan, Do, Verify, Fix failures, and Repeat until the success criteria pass or a stop condition is reached. Verification must be objective whenever possible: tests, builds, lint, command output, data checks, screenshots, rubrics, or explicit acceptance criteria. Keep state compact and avoid repeating failed attempts without new evidence. If you stop before success, report the blocker, what was verified, and the next unblock action.
```

## Optional References

- `references/loop-state-template.md`: use when a task needs multiple iterations or resumption.
- `references/verification-rubric-template.md`: use when no hard verifier exists and the agent must create a rubric.
