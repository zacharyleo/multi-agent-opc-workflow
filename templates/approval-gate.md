# Approval gate template

The gate exists so agents can move fast everywhere except the few
actions that are hard to undo. When a task hits the gate, the agent
stops and writes this file instead of asking in chat.

```markdown
# Approval request — YYYY-MM-DD — <short title>

## Action proposed
<Exactly what would happen, in one or two sentences.>

## Why
<What it unblocks, and what happens if we do nothing.>

## Cost and reversibility
- Money: <amount, or none>
- Reversible: yes / no — <how, if yes>
- Who else sees it: <nobody / named recipients / public>

## Alternatives considered
- <Cheaper or safer option, and why it was not chosen.>

## Decision
- [ ] Approved as proposed
- [ ] Approved with changes: <human writes them here>
- [ ] Rejected: <reason, so agents do not re-propose it>
```

Standing rules:

1. Waking an agent (webhook, schedule, relayed message) is never
   approval. Only the human's own recorded decision counts.
2. Approval covers the action as written. If the action changes,
   ask again.
3. A rejection is permanent until the human reopens the topic.
