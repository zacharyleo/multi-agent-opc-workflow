# Cross-review checklist

Work produced by one agent is reviewed by a different agent (or the
human) against the original task brief — never against the author's
own summary of it.

## Reviewer checks

- [ ] Acceptance criteria from the brief, one by one: met / not met /
      cannot tell from the evidence given
- [ ] Every number recomputed independently, not copied from the result
- [ ] Sources opened and read, not trusted from the citation alone
- [ ] Unknowns still marked unknown; no gap silently filled
- [ ] Boundaries respected: no spending, sending, registering, or
      deleting happened without recorded human approval
- [ ] Failure modes named: what breaks first, and how would we notice

## Verdict format

```markdown
Verdict: accept / accept with fixes / send back
Blocking issues: <numbered, each tied to a brief criterion>
Non-blocking notes: <numbered>
Numbers re-checked: <list, with results>
```

Small fixes the reviewer may make directly. Anything that changes the
conclusion goes back to the author, at most one round, then the human
decides.
