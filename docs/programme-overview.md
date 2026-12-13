---
title: Programme Overview
---

# NTU PaCE Applied Industry Sprint: Programme Overview

A short, practical sprint where a small squad takes one messy industry data problem, builds a working solution in a real repository, and demonstrates it live. This page is the overview to read before you register interest. The [workbooks](index.md) are the detailed week by week guides.

[**Register your interest**](https://docs.google.com/forms/d/e/1FAIpQLSe4jkbqf6R3HMtb8Vt8_vDh-bApLqh-nGt1Q_Hy0LnSJfIzLQ/viewform){: .cta}

[**Fork the starter repo**](https://github.com/evecount/ntu-pace-sprints/fork){: .cta}

## At a glance

| | |
|---|---|
| Format | 4 weeks, in two 2-week cycles |
| Squad size | 2 to 3 learners per project |
| Time | About 8 hours a week per learner |
| Live time | 1.5 hours a week for standup and code review |
| Building time | 5 hours asynchronous building, plus 1.5 hours pull-request review and documentation |
| Mentors | Gwen Lim and Benjamin Lim, Cybrdeck, with mentor time shared across the cohort |
| Data | Synthetic data only, with no real personal data |
| Final output | A working fork, tests and evidence, a clear README, and a live demonstration |
| Briefing | A virtual learner briefing is proposed for Friday 15 January 2027, 3:00 to 3:45pm SGT |
| Still to confirm | Sprint start date, weekly standup day and time, demo date, eligibility and squad matching |

Registering interest does not confirm a place. The programme team confirms eligibility, dates and matching.

## Who this is for

The learner sprint is intended for invited NTU PaCE DSAI learners and alumni who want applied building experience beyond coursework: reading messy data, agreeing a scope, working through GitHub pull requests, testing honestly, and explaining decisions to a mentor.

Places are limited. The original shape is a small cohort across three core projects, with 2 to 3 people per project and a bonus fourth track, so the programme team will confirm the final cohort and squads.

Sponsors and mentors can also use the interest form. That registers interest only; it does not promise a sponsorship, credits, a mentor role or a place in the sprint.

## What you build, and what you leave with

Your squad chooses or is matched to one track, forks the starter repository, and turns starter code and synthetic fixtures into something another person can install, run and trust.

You should leave with:

- a working repository in your squad fork, built through branches and pull requests
- tests and evidence that show what works, what fails safely, and what the tests do not cover
- a README a stranger can follow, including setup, inputs, outputs, results, limitations and data ethics
- a five-minute live demonstration: one messy input, the output and its reason, one failure handled safely, your numbers, and the next step
- practice explaining every automated decision, not just showing a happy path

This is applied project experience. It does not promise a grade, academic credit, certification, a job, sponsor credits or acceptance into the sprint.

## The tracks

| Track | What your squad delivers |
|---|---|
| [1. Schema parsing pipeline](track-1-schema-parsing.md) | An ingestion boundary that lets clean workflow records through and quarantines the rest with human-readable reasons. |
| [2. Anomaly triage pipeline](track-2-anomaly-triage.md) | A detector and routing system that spots operational faults, scores severity, and stays quiet on clean data. |
| [3. SME legacy database modernization](track-3-sme-db-modernization.md) | A unified customer master from messy legacy records, with a data-quality scorecard and honest uncertainty. |
| [4. Bonus: grounded enterprise Q&A](track-4-agentic-qa.md) | An assistant that answers only from supplied records and procedures, cites sources, and escalates rather than guesses. |

## How the four weeks feel

| Week | Focus |
|---|---|
| [1. Understand before you build](week-1.md) | Profile the data, compare the contracts, freeze a small scope and name your non-goals. |
| [2. A baseline that runs](week-2.md) | Build the first end to end version someone else can run. |
| [3. Harden and explain](week-3.md) | Handle failures safely, add evidence, and make every decision explainable. |
| [4. Package and demonstrate](week-4.md) | Clean the repository, rewrite the README, rehearse, and demo live. |

Mentor time is shared across the cohort, at about 3 to 4 hours a week in total. Bring running evidence and the smallest example that shows where you are stuck. That is how a short live session becomes useful.

## Meet the workshop team

The sprint is led by Cybrdeck co-founders and industry mentors Gwen Lim and Benjamin Lim. Expect code review, scope questions, and a steady push toward a small thing that runs over a big thing that nearly runs.

<div class="team-grid">
  <section class="team-card">
    <img class="team-photo" src="{{ '/assets/gwen-lim.jpg' | relative_url }}" alt="Portrait of Gwen Lim" width="480" height="600" loading="lazy">
    <h3>Gwen Lim</h3>
    <p class="team-role">Lead mentor, Cybrdeck co-founder</p>
    <p>Gwen leads the sprint sessions and helps squads turn a messy brief into a small, testable scope, then keep the evidence honest all the way to demo day.</p>
  </section>
  <section class="team-card">
    <img class="team-photo" src="{{ '/assets/benjamin-lim.jpg' | relative_url }}" alt="Portrait of Benjamin Lim" width="480" height="600" loading="lazy">
    <h3>Benjamin Lim</h3>
    <p class="team-role">Co-mentor and reviewer, Cybrdeck co-founder</p>
    <p>Benjamin joins the reviews and helps squads pressure-test their builds, pull requests and explanations before they present.</p>
  </section>
</div>

## Prerequisites

You do not need to arrive as an expert, but you do need to be ready to build.

- basic Python, and a laptop that can run Python 3.11 or newer
- a GitHub account, or willingness to create one during onboarding
- comfort learning Git branches, commits and pull requests with your squad
- about 8 hours a week for four weeks, including the weekly live session once its time is confirmed
- willingness to review teammates' work, document limitations, and explain any line you submit

[Onboarding](00-onboarding.md) covers the fork, environment, tests, data ethics and squad working agreement. The starter dependencies are deliberately small, and no API key is needed for the core work.

## Selection, matching and next steps

1. Read this programme overview and skim the track that interests you.
2. [Register your interest](https://docs.google.com/forms/d/e/1FAIpQLSe4jkbqf6R3HMtb8Vt8_vDh-bApLqh-nGt1Q_Hy0LnSJfIzLQ/viewform) as a learner, sponsor or mentor.
3. Attend the proposed virtual learner briefing on Friday 15 January 2027, 3:00 to 3:45pm SGT, if the programme team confirms your invitation.
4. The programme team confirms eligibility, places, tracks and squad matching. Track preference is useful information, not a guarantee.
5. Once matched, one person forks the starter repository for the squad and everyone completes onboarding.

Please do not treat the proposed briefing time or this page as a confirmed calendar. The sprint start, standup schedule and demo date will be confirmed by the programme team.

## Rules that protect the work

- Synthetic data only. Never add real customer records, personal data, credentials or API keys.
- Tests are evidence, not decoration. Passing a smoke test is necessary, not sufficient.
- Ground-truth and evaluation files are for measuring finished work, not for teaching the algorithm the answer.
- Disclose libraries, tutorials and AI assistance, and be able to explain your submission.
- Stretch work is optional. Finish the core acceptance checks first.

See the [assessment rubric and mentor checkpoints](rubric.md) for how feedback is structured.

## FAQs

**Is registering interest the same as being accepted?**
No. It tells the programme team you are interested. Eligibility, places and squads are confirmed separately.

**When does the sprint start?**
The learner briefing is proposed for 15 January 2027. The start date, weekly standup time and demo date are not confirmed on this page.

**How much time should I set aside?**
About 8 hours a week for four weeks: 1.5 hours live, 5 hours building, and 1.5 hours reviewing and documenting.

**Can I choose my track and teammates?**
You can state a preference. Final tracks and squad matching are confirmed by the programme team, because places are limited and squads need a workable mix.

**Do I need advanced AI or a paid model?**
No. The core tracks use Python, small declared dependencies and synthetic fixtures. Even the bonus Q&A track is designed around deterministic retrieval, citations and escalation, with no API key needed.

**What does it cost?**
Fees, if any, and final eligibility are confirmed by the NTU PaCE programme team. This programme overview does not state a fee.

**Will I receive a certificate, credit or job?**
None of those is promised here. The tangible outcome is the working repository, evidence, README, demonstration and feedback.

**Can sponsors or mentors register?**
Yes, through the same interest form. Registration does not confirm a sponsorship, credits or a mentor role.

[**Register your interest**](https://docs.google.com/forms/d/e/1FAIpQLSe4jkbqf6R3HMtb8Vt8_vDh-bApLqh-nGt1Q_Hy0LnSJfIzLQ/viewform){: .cta}

[**Explore the workbooks**](index.md) · [**Fork the starter repo**](https://github.com/evecount/ntu-pace-sprints/fork)
