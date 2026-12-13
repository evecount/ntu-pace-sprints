---
title: Rubric and Mentor Checkpoints
---

# Assessment Rubric and Mentor Checkpoint Sheet

A working rubric for feedback during the sprint. It does not by itself confer any grade, credit or certification; programme decisions sit with NTU PaCE and the mentors.

Score each dimension 0–3: **0** absent, **1** attempted, **2** sound, **3** production-minded. Evidence beats presentation at every level.

| Dimension | 1 — Attempted | 2 — Sound | 3 — Production-minded |
|---|---|---|---|
| Problem and scope | Restates the brief | User, job, contract and non-goals are specific | Trade-offs and failure costs are reasoned about |
| Data understanding | Looked at samples | Counts, quirks and assumptions documented and reproduced | Leakage, bias or label risks identified unprompted |
| Core implementation | Partial or fragile | Cycle 1 and 2 functions run deterministically on the fixtures | Clean structure, sensible boundaries, safe re-runs |
| Failure handling | Crashes or silent wrong answers | Bad input handled with reasons | Adversarial cases tested; nothing confident and wrong |
| Tests | Provided tests only | Own happy, ugly and boundary tests; `xfail` handled correctly | Tests would catch the bugs the squad actually had |
| Measurement | Claims without numbers | Numbers with denominators and method | Limitations, false alarms or wrong merges reported plainly |
| Auditability | Output only | Every decision carries a reason or citation | A non-programmer can reconstruct any decision |
| Documentation and demo | Author-only instructions | Stranger test passed; live demo with an ugly case | Timed, honest, with a fallback and clear next step |
| Teamwork and ethics | One person carried it | Reviews, roles rotated, synthetic data only, help disclosed | Everyone can explain the whole submission |

**Automatic concerns, whatever the score:** real personal data or credentials committed; fixtures edited to pass; ground truth or evaluation answers used inside the algorithm; undisclosed work the squad cannot explain.

## Mentor checkpoints, 10 minutes per squad

**Week 1** — Show me three counts and one surprise. What are your non-goals? Which field could leak the answer? What will sink Week 2?

**Week 2** — Run it live, from a fresh clone if possible. Which test did you write, and what bug would it catch? What does the provided test *not* prove?

**Week 3** — Show me a failure you found yourselves. What is your denominator? What happens exactly on your threshold? What are you refusing to automate?

**Week 4** — Stranger test time? One ugly case, live. What would break first in production, and what would you do with two more weeks?

## Checkpoint record, copy per squad per week

- Squad, track, week, mentor:
- Evidence seen (PR link, run, numbers):
- Gate: met / met with concerns / not yet
- One strength, specifically:
- One required fix before next week:
- One optional suggestion:
- Risk or blocker needing programme help:
