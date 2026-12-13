---
title: Student Workbooks
---

# NTU PaCE Applied Industry Sprint — Student Workbooks

A 4-week applied sprint for DSAI learners, in squads of 2–3, at about **8 hours a week per learner**. Read the workbook here, build in your own fork.

New here? Start with the [Programme Overview](programme-overview.md): who it is for, what you build and leave with, the tracks, mentors, prerequisites, briefing, matching and FAQs, in one short read.

[**Fork the starter repo**](https://github.com/evecount/ntu-pace-sprints/fork){: .cta}

[**Register your interest**](https://docs.google.com/forms/d/e/1FAIpQLSe4jkbqf6R3HMtb8Vt8_vDh-bApLqh-nGt1Q_Hy0LnSJfIzLQ/viewform){: .cta}

The form registers interest as a learner, sponsor or mentor. It does not confirm a place or a start date; programme dates and squad matching are confirmed by the programme team.

[View the starter repository](https://github.com/evecount/ntu-pace-sprints) · [Start with onboarding](00-onboarding.md)

> Calendar dates are deliberately not printed here. Use **Week 1–4** from the start date your programme team confirms.

These workbooks do not contain solutions. They tell you what to investigate, what to build next, what evidence to show your mentor, and how to know when a piece is done.

## The four weeks

| Week | Common module | The question it answers |
|---|---|---|
| 1 | [Understand before you build](week-1.md) | What is really in the data, and what will we *not* build? |
| 2 | [A baseline that runs](week-2.md) | Can someone else run our first version end to end? |
| 3 | [Harden and explain](week-3.md) | Does it fail safely, and can we prove the result? |
| 4 | [Package and demonstrate](week-4.md) | Can a stranger run it, trust it, and see the value in five minutes? |

## Tracks

| Track | Workbook | Starter code |
|---|---|---|
| 1. Schema parsing pipeline | [Workbook](track-1-schema-parsing.md) | [Folder](https://github.com/evecount/ntu-pace-sprints/tree/main/track-1-schema-parsing) |
| 2. Anomaly triage pipeline | [Workbook](track-2-anomaly-triage.md) | [Folder](https://github.com/evecount/ntu-pace-sprints/tree/main/track-2-anomaly-triage) |
| 3. SME legacy database modernization | [Workbook](track-3-sme-db-modernization.md) | [Folder](https://github.com/evecount/ntu-pace-sprints/tree/main/track-3-sme-db-modernization) |
| 4. Bonus: grounded enterprise Q&A | [Workbook](track-4-agentic-qa.md) | [Folder](https://github.com/evecount/ntu-pace-sprints/tree/main/track-4-bonus-agentic-qa) |

[Assessment rubric and mentor checkpoints](rubric.md)

## Meet the teaching team

<div class="team-strip">
  <img src="{{ '/assets/gwen-lim.jpg' | relative_url }}" alt="Portrait of Gwen Lim" width="480" height="600" loading="lazy">
  <img src="{{ '/assets/benjamin-lim.jpg' | relative_url }}" alt="Portrait of Benjamin Lim" width="480" height="600" loading="lazy">
</div>

**Gwen Lim**, lead mentor, and **Benjamin Lim**, co-mentor and reviewer, are the Cybrdeck co-founders guiding the sprint. [Meet the teaching team](programme-overview.md#meet-the-teaching-team).

## Weekly rhythm, per learner

- **1.5 h** live standup and code review — bring running evidence, not a status speech.
- **5 h** asynchronous building — the exercises in your track workbook.
- **1.5 h** pull-request review and documentation.

Mentor time is shared across the cohort. "We are stuck" is fine; "we are stuck, here is the smallest example that shows it" gets you unstuck in the session.

## Rules for every track

- **Synthetic data only.** No real customer records, personal data, credentials or API keys anywhere.
- **A small thing that runs beats a big thing that nearly runs.** Freeze scope at the end of Week 1.
- **Tests are evidence.** When you implement a stub, remove its strict `xfail` marker in the same pull request and add a test of your own.
- **Explain every automated decision** — a quarantined record, an anomaly, a merged customer and a refused answer all need a human-readable reason.
- **Stretch means optional.** Never start one while a core acceptance check is red.
- **Disclose help**, including libraries, tutorials and AI assistance, and be able to explain every line you submit.
