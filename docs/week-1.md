---
title: Week 1
---

# Week 1 — Understand before you build

**Gate: a data profile your mentor can check, and a frozen scope. No production code required yet.**

| Exercise | Time | Evidence |
|---|---:|---|
| [Onboarding](00-onboarding.md), if not done | 2 h | Fork, environment, working agreement |
| Profile the fixtures using your track workbook's Week 1 table | 2.5 h | Committed profile notes with counts, not impressions |
| Write the contract: inputs, outputs, reasons, non-goals | 1.5 h | One page in your track README |
| Live standup | 1.5 h | Three surprises from the data, one decision you need |
| Review and tidy | 0.5 h | A teammate has reproduced your counts |

## How to profile properly

Count things. Rows, missing values per field, distinct values, ranges, duplicates, malformed examples. Quote two or three real fixture examples per problem type (synthetic IDs are fine). Separate three lists:

1. **Observed** — I counted this.
2. **Inferred** — I believe this because…
3. **Assumed** — we are choosing this; a mentor may overrule it.

Most Week 3 arguments are Week 1 assumptions that were never labelled.

## Freeze scope

Write, in plain language: the user, the one job, the input files, the output shape, how a failure is explained, and at least three explicit **non-goals**. A dashboard, a login system and a second data source are classic non-goals. Anything not on the page is stretch.

## Checkpoint evidence

- [ ] Profile counts a teammate reproduced independently
- [ ] Contract and non-goals committed
- [ ] Risks list: the two things most likely to sink Week 2
- [ ] No fixture files modified

**Pitfall:** starting the algorithm because profiling feels slow. In these tracks the data's quirks *are* the assignment.
