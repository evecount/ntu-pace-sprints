---
title: Week 2
---

# Week 2 — A baseline that runs

**Gate (end of Cycle 1): your Cycle 1 function works end to end on the real fixtures, in a draft pull request, with the strict `xfail` marker removed where you implemented the stub.**

| Exercise | Time | Evidence |
|---|---:|---|
| Implement the Cycle 1 stub in your track workbook | 4 h | Function returns the documented shape |
| Your own tests: one happy path, one ugly input | 1 h | Tests fail if you break the logic on purpose |
| Draft PR with a short description and sample output | 0.5 h | PR link for the standup |
| Live standup / code review | 1.5 h | Live run, not slides |
| Review a teammate, fix review comments | 1 h | Review thread resolved or consciously deferred |

## Baseline rules

- **Deterministic first.** Same input, same output, every run. No randomness without a seed, no network calls in the core path.
- **Boring beats clever.** Rules and statistics you can explain in one sentence each. You can be clever in Week 3, with a baseline to compare against.
- **Return reasons, not just verdicts.** Every rejected, flagged or merged item carries why.
- **Do not tune to the answer key.** Use provided counts to sanity-check, not as a target to hit by construction.

## The stranger test

A teammate who did not write the code clones fresh, follows only your README, and runs it. Time them. Every question they ask is a README bug — fix the README, not the teammate.

## Checkpoint evidence

- [ ] Cycle 1 acceptance checks in your track workbook, ticked with numbers
- [ ] Provided tests plus your own, green
- [ ] Draft PR open before the standup
- [ ] Known limitations written down honestly
