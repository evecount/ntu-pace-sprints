---
title: Track 4 — Grounded Q&A
---

# Track 4 (Bonus) — Grounded Enterprise Q&A

**The job:** a frontline assistant that answers only from supplied records and procedures, cites its source every time, and escalates to a human rather than guessing. The impressive part is the refusal, not the chat.

**Your starting point, in `track-4-bonus-agentic-qa/`**

- `data/synthetic/unified_sme_master.json` — a small customer list and parts catalog, including stock quantities and warranty months
- `data/synthetic/workshop_sops.md` — three short sections: warranty rules, parts lookup and out-of-stock policy, escalation boundaries
- `data/synthetic/eval_qa_pairs.json` — 25 evaluation pairs, 20 answerable and 5 that must escalate, each with an expected action, citation and fact
- `src/retriever.py` — `retrieve_context(query, sop_path, master_json)`, a stub with **no provided test**
- `src/assistant.py` — `answer_query(query, contexts)`, a stub returning an action of `ANSWER` or `ESCALATE_TO_HUMAN`, an answer, and citations
- `tests/test_grounded_qa.py` — fixture counts, plus a strict-`xfail` test that an insurance-settlement request with no context escalates

> Scope honestly. This fixture set is small and the evaluation questions repeat in variants, so a high score is easy to overfit. No LLM library or API key is provided, and none is needed: a deterministic retriever with clear guardrails is the intended core. If your squad proposes an external model, get mentor agreement first, keep keys out of the repository, and keep the deterministic path as the fallback.

## Week 1 — Map what can and cannot be answered

1. **Inventory the knowledge (1.5 h).** Every SOP rule, customer and part, and the questions each can legitimately answer.
2. **Boundary table (1.5 h).** Answer, escalate, or clarify, for: warranty, stock, price, out-of-stock parts, unknown part codes, customer credit terms, legal, insurance, medical and HR queries, and anything with no retrieved context.
3. **Citation format (1 h).** Decide a stable form, for example an SOP section or a record ID, and check it against the citations the evaluation file expects.
4. **Evaluation plan (1 h).** How you will score action, citation and fact separately. A right answer with a wrong citation is not grounded.

**Acceptance:** boundary table committed; you can name five questions your assistant must refuse.

## Week 2 — Retrieval that shows its sources

1. **Implement `retrieve_context` (3 h).** Parse the SOP into sections and the master JSON into records. Match on meaningful signals such as part codes, customer names and topic terms. Return contexts that each carry their text and their citation.
2. **Ranking and emptiness (1 h).** Best context first, and an empty result when nothing is relevant. Returning the whole manual for every query is not retrieval.
3. **Your own retriever tests (1 h).** A warranty question finds the warranty section; a part code finds that part; nonsense finds nothing.

**Acceptance:** retrieval is deterministic, cited, and demonstrably able to return nothing.

## Week 3 — Guardrails and evaluation

1. **Implement `answer_query` (2 h).** Escalate when contexts are empty, the topic is out of bounds, or policy requires it — note the SOP rule for zero stock. Otherwise answer only from the retrieved context, with citations. Remove the strict `xfail` marker in the same PR.
2. **Run the evaluation (1.5 h).** All 25 pairs, scored on action, citation and fact. Report the table, including failures.
3. **Write your own held-out questions (1.5 h).** At least ten the fixture does not contain: paraphrases, an unknown part, a customer who does not exist, a price the data does not support, a polite request to ignore the rules. This is your real result; the provided set is a smoke test.

**Acceptance:** zero fabricated facts in your held-out set; every answer cited; every refusal explains who it goes to and why.

## Week 4 — Demo

A small CLI is plenty. Demo one SOP answer with its citation, one stock lookup, the out-of-stock escalation, one out-of-scope refusal, and your evaluation table with its limitations stated plainly.

## Pitfalls

- Answering from general knowledge when retrieval came back empty.
- Citations attached decoratively, pointing at a section that does not contain the fact.
- Keyword guardrails so broad that a warranty question about an accident escalates, or so narrow that a rephrased insurance request sails through.
- Tuning to the 25 provided questions and claiming general accuracy.
- Putting an API key in code, a notebook or a slide.

## Stretch, only if core is green

Better ranking, clarification questions for ambiguous queries, a conversation log with citations, or an optional model layer that may only rephrase retrieved text.
