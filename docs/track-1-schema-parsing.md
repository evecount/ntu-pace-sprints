---
title: Track 1 — Schema Parsing
---

# Track 1 — Schema Parsing Pipeline

**The job:** an ingestion boundary that accepts messy workflow payloads, lets clean records through, and quarantines the rest with reasons a human can act on. Availability matters: one bad record must never kill the batch.

**Your starting point, in `track-1-schema-parsing/`**

- `data/synthetic/raw_workflow_payloads.jsonl` — 250 records, seeded with malformed ones
- `data/synthetic/expected_schema_contract.json` — required fields, types, and allowed values for `source` and `priority`
- `src/models.py` — a starter `WorkflowPayload` model
- `src/pipeline.py` — `parse_and_quarantine(input_jsonl)`, currently a stub, returning `(valid_records, quarantined_records_with_reasons)`
- `tests/test_schema_pipeline.py` — a fixture-count test, plus a strict-`xfail` test expecting 200 valid and 50 quarantined
- `notebooks/01_explore.ipynb` — a thin starting exploration

Fields include `event_id`, `client_id`, `source`, `timestamp`, `service_type`, `amount_sgd`, optional `priority`, and sometimes an extra `client_name`.

## Week 1 — Find every way a record can be wrong

1. **Profile (2 h).** Count records, missing fields per field, distinct `source` / `priority` / `service_type` values, amount ranges, timestamp formats, extra fields, and lines that are not valid JSON at all, if any.
2. **Compare the three contracts (1 h).** The brief, `expected_schema_contract.json`, and `WorkflowPayload` are not identical. In particular, check what the starter model does with a nonsense timestamp, an unknown `source`, an unknown `priority`, and an extra field. Write a table: rule, contract says, model currently does, our decision.
3. **Define quarantine (1 h).** Decide the shape of a quarantined item: original record or raw line, line number, error category, human-readable reason. Decide your error categories now; "invalid" alone is not a diagnosis.
4. **Non-goals (30 min).** Repairing records by guessing is a good non-goal. So is a database.

**Acceptance:** profile counts reproduced by a teammate; contract-comparison table committed; you can predict, before coding, roughly why a naive model-only check will *not* produce 200/50.

## Week 2 — The pipeline runs

1. **Strengthen the contract (1.5 h).** Make the model, or a validation layer beside it, enforce the contract you documented: required fields, non-negative amount, a real ISO-8601 timestamp, allowed `source` and `priority` values. Decide explicitly whether extra fields pass, are dropped, or quarantine the record — and test that decision.
2. **Implement `parse_and_quarantine` (2.5 h).** Read line by line. A malformed line becomes a quarantine entry, never an exception that ends the run. Preserve enough context to find the record again.
3. **Tests (1 h).** Remove the strict `xfail` marker in the same PR. Add tests for a bad timestamp, a missing required field, a negative amount, and an empty file.

**Acceptance:** 250 in, 200 valid, 50 quarantined, every quarantined item has a category and reason, and valid plus quarantined always equals input. If your split differs, do not fudge it — list the records you classify differently and defend the rule at the standup. That conversation is worth more than a silent tweak.

## Week 3 — Diagnostics an operator would thank you for

1. **Error summary (1.5 h).** Counts by category and by `source`, so an operator can see whether one upstream system is misbehaving.
2. **Dead-letter output (1.5 h).** Write valid and quarantined outputs to clearly named files, separate from the fixtures. Make re-running safe: same input, same output, no silent appending.
3. **Adversarial tests (1.5 h).** Blank lines, duplicate `event_id` (decide: allow, flag or quarantine?), amount exactly zero, timestamps with and without timezone, unicode, a record that is a JSON list instead of an object.
4. **Contract versioning note (30 min).** The contract has a `schema_version`. Half a page: what happens when a field is added next quarter?

**Acceptance:** an operator can answer "how many failed, why, and from where?" without reading code.

## Week 4 — Demo

A small CLI or documented call, README per the [Week 4 template](week-4.md), and a demo that shows one clean record, one quarantined record with its reason, the error summary, and one thing your pipeline deliberately refuses to guess.

## Pitfalls

- Crashing on the first bad line; swallowing errors with a bare `except` and no reason.
- Validating timestamps as "is a string".
- Coercing bad data into plausible data, for example turning a missing amount into zero.
- Printing whole records in logs when an ID and a reason would do.
- Editing the fixture to make the counts work.

## Stretch, only if core is green

Schema-version negotiation; a second input format; duplicate detection across batches; a quarantine replay tool for corrected records.
