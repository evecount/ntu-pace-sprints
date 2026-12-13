---
title: Week 4
---

# Week 4 — Package and demonstrate

**Gate: a stranger can install, run, test and understand it; your squad can demo it live and answer "what would break in production?"**

| Exercise | Time | Evidence |
|---|---:|---|
| Entry point: a small CLI or clearly documented function call | 1.5 h | One command or call from the README works |
| README rewrite (template below) | 1.5 h | Stranger test passed again, timed |
| Final test pass and repository clean-up | 1 h | Green suite, no secrets, no dead experiments in the path |
| Demo rehearsal, twice, with a fallback | 1.5 h | Five-minute script and recorded or screenshot fallback |
| Live demo and review | 1.5 h | Demo delivered |
| Retrospective | 1 h | Half a page: keep, drop, do differently |

## README template

1. Problem in three sentences, and who it is for
2. What it does, and explicit non-goals
3. Setup and run, exact commands, expected output
4. Input and output shapes, with one small example each
5. How decisions are explained (reasons, audit log, citations)
6. Results table with method, denominators and limitations
7. Tests: how to run them and what they do not cover
8. Data and ethics; synthetic data statement
9. Assistance and libraries disclosed; squad members and roles

## Demo script that works

Problem (30 seconds) → one messy input → run it live → the output and its reason → one failure handled safely → your numbers → limitations and next step. Show the ugly case on purpose. A demo with only happy paths convinces nobody who has run production systems.

## Final checks

- [ ] Fresh clone, README only, works on a machine that is not the author's
- [ ] No real personal data, credentials or API keys in history, notebooks or slides
- [ ] Fixtures unchanged; generated outputs clearly separated from source data
- [ ] Everyone can explain any part of the submission, not only their own file
