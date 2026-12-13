---
title: Week 3
---

# Week 3 — Harden and explain

**Gate: the Cycle 2 logic works, failures are safe and explained, and you can measure quality instead of asserting it.**

| Exercise | Time | Evidence |
|---|---:|---|
| Cycle 2 implementation from your track workbook | 3.5 h | Routing, quarantine, merging or guardrails running |
| Edge cases and adversarial tests | 1.5 h | Empty, malformed, duplicate and boundary inputs covered |
| Measurement: scorecard, audit log or evaluation table | 1 h | Numbers with a method note |
| Live standup | 1.5 h | One failure you found yourselves, and what you changed |
| Review and documentation | 0.5 h | Decision log updated |

## Try to break your own work

Feed it an empty file, a missing field, a duplicate, an absurd number, a value exactly on your threshold, and the same record twice. Decide the correct behaviour *before* you run each one. A crash with a clear error can be acceptable; silently producing a confident wrong answer never is.

## Measure, then claim

Every claim in your demo needs a denominator. Not "we detect anomalies" but "of the seeded faults we can identify, we flag X, miss Y, and raise Z false alarms on clean data — here is how we counted." If a perfect score looks suspicious, it probably means leakage from a label or answer key. Say so and fix it; mentors reward that catch.

## Checkpoint evidence

- [ ] Cycle 2 acceptance checks ticked
- [ ] Audit trail a non-programmer can read
- [ ] Measurement table with method and limitations
- [ ] Feature freeze agreed: Week 4 is packaging, not new features
