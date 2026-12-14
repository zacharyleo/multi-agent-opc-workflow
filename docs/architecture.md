# Architecture

```
                ┌──────────────────────────────┐
                │  Human decision-maker (Leo)  │
                │  approval gates: money,      │
                │  registration, external msgs │
                └──────────────┬───────────────┘
                               │ instructions / decisions
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
┌───────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ Assistant A   │◄──►│  Shared files    │◄──►│ Grok Bot         │
│ planning,     │    │  Markdown, dated │    │ specialists:     │
│ verification, │    │  versioned       │    │ sourcing,        │
│ cross-review  │    │                  │    │ cross-border     │
└───────────────┘    └──────────────────┘    └────────▲─────────┘
                                                      │ webhook knock
                                               (signal only,
                                                content in files)
```

## Daily loop
1. Daytime: tasks execute; instructions and results are written as dated Markdown.
2. Nightly routine: each specialist bot reads the day's files, writes back its
   own judgement — agree / disagree with reasons / new ideas / numbers to verify /
   decisions needed.
3. Next cycle: the other side reads that record first; adopted points cite their
   source, disagreements state reasons, every number is re-checked independently.
4. Instant iteration: a webhook wakes a bot immediately when step-by-step work
   is needed instead of waiting for the nightly run.

## Guardrails
- Waking an agent is never authorisation. Spending, registering accounts, and
  messaging third parties always stop for explicit human approval.
- Operational data (suppliers, prices, clients) stays private; this repo only
  documents architecture and lessons.
