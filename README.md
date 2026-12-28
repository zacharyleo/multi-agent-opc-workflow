# Multi-Agent OPC Workflow

A one-person-company (OPC) workflow built around AI agents as parallel collaborators.

## What this is

Instead of using AI as a chat box, I run specialised agents with defined roles,
shared written records, and human approval gates:

- **Specialist bots** — separate agents for overseas sourcing / price comparison
  and for cross-border e-commerce research, each with its own skills.
- **Daily routines** — every night each agent reads the day's work files, writes
  its own judgement, corrections and open questions back as Markdown, so the
  record is shared, dated and verifiable.
- **Instant wake-up** — a webhook channel wakes an agent immediately for
  step-by-step iteration instead of waiting for the nightly run. The webhook
  only knocks; instructions travel as files, results come back as files.
- **Cross-review** — work produced by one agent is reviewed by another against
  the original requirements, with numbers re-checked independently.
- **Human gates** — anything involving money, account registration, or
  messages to third parties stops for explicit human approval. Waking an
  agent is never authorisation.

## Principles

1. One human decision-maker; agents propose, execute and verify.
2. Files are the interface: instructions, results and alignment records are
   plain Markdown, versioned by date.
3. Adopt with attribution, disagree with reasons, re-check every number.
4. Build compounding assets — demand data, supplier knowledge, reusable
   skills — not one-off output.

## Status

Running daily in a personal deployment since late 2026. This repository
documents the architecture and lessons; operational data stays private.

## Docs
- [Architecture](docs/architecture.md) — system diagram, daily loop, guardrails.
- [Roadmap](ROADMAP.md) — what gets documented next, and in what order.
  - [Templates](templates/) — task brief, daily routine, cross-review checklist, approval gate.


## License

MIT — see [LICENSE](LICENSE).
