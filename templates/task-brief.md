# Task brief template

One file per task, handed to an agent as the complete instruction.
The agent should not need the chat history to do the work.

```markdown
# Task: <short title>
Date: YYYY-MM-DD
Owner agent: <which specialist agent runs this>
Reviewer: <a different agent, or the human>

## Goal
<One or two sentences: the outcome, not the steps.>

## Done when
- <Checkable acceptance criteria, one per line.>
- <Numbers that must be re-verified, with their source.>

## Inputs
- <Files, links, or data the agent may use. Nothing else.>

## Boundaries
- Spending, sending messages, registering accounts, deleting files:
  stop and ask the human first. A wake-up is not authorisation.
- Unknowns stay marked as unknown. Do not fill gaps with guesses.

## Output
- Result file: <path, dated, e.g. results/2026-12-28-<slug>.md>
- Report blockers immediately instead of waiting for the daily run.
```
