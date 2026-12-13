---
title: Onboarding
---

# 00 — Onboarding, setup, Git and data ethics

**Time box: 2 hours, before or at the start of Week 1. Do this individually, then compare screens with your squad.**

## 1. Fork once per squad (20 min)

One squad member forks the starter repository; the others are added as collaborators on that fork. Two forks means two diverging truths by Week 2.

[**Fork the starter repo**](https://github.com/evecount/ntu-pace-sprints/fork){: .cta}

Then each person clones **the squad fork** (not the upstream original), creates a branch named for the work, and never commits directly to `main` after setup.

Useful habits:

- One branch per exercise or fix, for example `week2-detector-baseline`.
- Small commits with messages that say why, not just what.
- Open a draft pull request early. A draft PR is a conversation; a giant PR in Week 4 is an ambush.
- The author never merges their own PR without a teammate's review.

## 2. Environment (30 min)

You need Python 3.11 or newer. From the repository root, create a virtual environment, activate it, and install the project in editable mode using your platform's usual commands. The declared dependencies are deliberately small: Pydantic, DuckDB, RapidFuzz and pytest.

Notice what is **not** declared: no pandas, no Jupyter, no LLM SDK. That is a design hint, not an oversight to fix silently. The standard library (`csv`, `json`, `statistics`, `pathlib`, `re`) covers the core of every track. If your squad wants an extra library, add it deliberately, say why in the PR, and check the demo still installs cleanly. To run `notebooks/01_explore.ipynb` you may use an editor's notebook support or simply read the cells and reproduce them in a scratch script — exploration is the goal, the notebook is only a container.

**Checkpoint:** everyone can state their Python version and show the test suite collecting from the repository root.

## 3. Read the tests before the brief, again (30 min)

Open your track's `tests/` file. For each test, write one sentence in your squad notes:

1. What fixture does it load, and what count does it assert?
2. Which function is still a stub?
3. What exactly will make it pass — and what would make it pass *dishonestly*?

That third question matters. Several provided tests are smoke tests: they check a count or a key exists. Passing them is necessary, not sufficient. Your workbook's acceptance checks are the real bar.

### The strict `xfail` trap

Stub tests are marked expected-to-fail, strictly. Once your implementation works, that test will *pass* — and strict mode reports an unexpected pass as a failure. So in the same PR that implements a stub: remove that test's `xfail` marker, keep its assertions, and add at least one test of your own. If your suite goes red the moment your code starts working, this is almost certainly why.

## 4. Data ethics and PII (20 min)

All fixtures are synthetic. Keep them that way.

- Never add real names, phone numbers, emails, addresses, customer records, screenshots of real systems, credentials or API keys — including in notebooks, issues, slides and chat.
- Treat synthetic phone numbers and emails as if they were real in your design: mask them in logs, do not print whole records when an ID and a reason will do.
- Do not "enrich" the data by looking anything up externally.
- If you use an AI assistant, do not paste credentials or anything you would not put in a public repository, and disclose the assistance in your README.
- Ground-truth and evaluation files, where provided, are for **measuring** your work after it runs. Reading the answer key into your algorithm is not a solution; mentors will ask how your method would behave on data it has never seen.

**Exercise:** add a short `DATA_AND_ETHICS` paragraph to your track README now, while it is fresh. Three sentences is enough.

## 5. Squad working agreement (20 min)

Write half a page, in the repo, covering: who reviews what, your async check-in day, what "blocked for more than a day" triggers, and how you will split the demo. Rotate roles weekly — builder, reviewer, documenter. The person who only ever writes slides learns the least and the squad carries the risk.

## Done when

- [ ] One squad fork, everyone can clone, branch and push
- [ ] Environment works on every member's machine
- [ ] Test inventory written, including the dishonest-pass risk for your track
- [ ] Ethics paragraph and working agreement committed

Next: [Week 1](week-1.md)
