# Roadmap

This repository documents a workflow that runs daily in a personal
deployment. The roadmap below is about making the documented parts
reusable by other solo operators, in the order I expect to do them.

## Now

- [x] Architecture overview (`docs/architecture.md`)
- [x] Contribution guide and MIT license
- [x] Reusable templates: task brief, daily routine, cross-review
      checklist, approval gate (`templates/`)
- [ ] Worked example: one full day of the daily loop with sanitised
      sample files, so readers can see the file formats end to end

## Next

- [ ] Safety checklist for webhook wake-up channels: authentication,
      replay protection, and why a wake-up must never carry authority
- [ ] Model-routing notes: which tiers of models do exploration,
      review, and execution, and what each tier is trusted with
- [ ] Failure log format: how blocked or failed agent runs are recorded
      so the human sees them without asking

## Later

- [ ] Minimal reference implementation of the file-based handoff
      (instruction file in, result file out, dated versions)
- [ ] Evaluation notes: how to tell whether cross-review actually
      catches errors, with before/after examples

Items move when the underlying practice has run long enough in the real
deployment to be worth writing down. Nothing here is promised on a date.
