---
title: Track 3 — SME Database Modernization
---

# Track 3 — SME Legacy Database Modernization

**The job:** turn a messy legacy CRM and its order history into a unified customer master a small business could trust, with a data-quality scorecard that proves what improved and what is still uncertain.

**Your starting point, in `track-3-sme-db-modernization/`**

- `data/synthetic/legacy_crm_customers.csv` — 500 profiles: `legacy_id`, `entity_name`, `phone`, `email`, `postal_code`, `last_active_year`, `status_note`
- `data/synthetic/legacy_workshop_orders.csv` — 1,200 orders: `order_id`, `legacy_customer_id`, `service_item`, `amount_sgd`, `order_date`, including orphans
- `data/synthetic/ground_truth_clusters.json` — 320 canonical clusters, **for evaluation only**
- `src/normalizer.py` — `normalize_sg_phone` already implemented as a worked example; `normalize_sg_postal` is a stub
- `src/deduplicator.py` — `deduplicate_customers(crm_csv)`, a stub
- `tests/test_db_modernization.py` — fixture counts, a phone-normalizer test, and a strict-`xfail` test that the result contains `master_records`

> Two honesty notes. The provided deduplication test only checks a key exists, so your scorecard is the real evidence. And the ground truth must never be read by your matching code — only by a separate evaluation step, after clustering. Mentors will check.

## Week 1 — Audit the mess

1. **Profile both tables (2.5 h).** Missing values per field, phone and postal formats, name variations (spacing, suffixes such as PTE. LTD. or Co., case, punctuation), duplicate phones and emails, year ranges, status values, orders per customer, and how many orders point at a customer who does not exist.
2. **Target schema (1.5 h).** Design the unified customer record: master ID, chosen name, normalized phone and postal, source legacy IDs, and a confidence or review flag. Decide how orders link to it and what happens to orphans — quarantined and reported, never silently dropped or invented.
3. **Matching plan (1 h).** Which signals, in which order? Exact normalized phone is strong; a similar name alone is weak. Write the plan before coding it.

**Acceptance:** before-picture numbers; target schema; orphan count; a written rule for what counts as the same customer.

## Week 2 — Normalize first

1. **Implement `normalize_sg_postal` (1 h).** A valid six-digit Singapore postal code, or an empty string. Look at the fixture first: some values are short or malformed. Decide whether a four-digit value is recoverable or simply invalid, and defend it. Never pad a guess into a real-looking code without flagging it.
2. **Name normalization (1.5 h).** Case, whitespace, punctuation and company suffixes, as a tested helper. Keep the original name too — normalization is for matching, not for erasing evidence.
3. **Exact-match baseline (2 h).** Cluster on strong exact signals only. Count clusters, singletons and records needing review.
4. **Tests (30 min).** Postal edge cases, phone variants beyond the two provided, names that should and should not normalize together.

**Acceptance:** every record normalized or explicitly flagged; a baseline cluster count you can compare Week 3 against.

## Week 3 — Fuzzy matching and the scorecard

1. **Fuzzy layer (2 h).** RapidFuzz is available. Compare only plausible candidates rather than every pair if you can, choose a threshold, and inspect the pairs just above and just below it. Threshold choice is a business decision: merging two real customers is usually worse than leaving a duplicate.
2. **Implement `deduplicate_customers` (1.5 h).** Return `master_records` plus a scorecard, each master record carrying its source legacy IDs and why they were merged. Remove the strict `xfail` marker in the same PR.
3. **Evaluate separately (1 h).** In a distinct evaluation script or test, compare clusters with the ground truth and report, in plain terms: correct merges, missed merges, wrong merges. State your counting method.
4. **Orders and scorecard (1 h).** Link orders to master records, report orphans, and produce before/after quality numbers: records, duplicates removed, valid phones and postals, unresolved items.

**Acceptance:** 500 profiles accounted for exactly once across master records and review items; wrong merges reported, not hidden; orphans listed.

## Week 4 — Demo

Show one customer who existed three times, the evidence that merged them, one pair you deliberately did *not* merge, the scorecard, and the orphan orders. DuckDB is available if a SQL unified model helps your demo, but a clean, documented table output is equally acceptable.

## Pitfalls

- Reading the ground truth into the matcher, or tuning until the cluster count matches and calling that accuracy.
- One global fuzzy threshold with no inspection of borderline pairs.
- Transitive merging: A matches B, B matches C, and suddenly a whole street is one customer.
- Discarding orphans or original values.
- Printing full synthetic phone numbers and emails in logs; mask them as you would real ones.

## Stretch, only if core is green

A human review queue for borderline pairs; survivorship rules for conflicting fields; incremental matching for new records; a SQL model with constraints.
