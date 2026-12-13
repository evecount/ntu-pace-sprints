---
title: Track 2 — Anomaly Triage
---

# Track 2 — Anomaly Triage Pipeline

**The job:** monitor workflow telemetry, spot operational faults, score severity, and route each incident to Auto-Resolve, Human Review or Immediate Escalation — without drowning operators in false alarms.

**Your starting point, in `track-2-anomaly-triage/`**

- `data/synthetic/baseline_telemetry.csv` — 1,000 normal records
- `data/synthetic/fault_injected_stream.csv` — 300 records with seeded faults
- `src/detector.py` — `detect_anomalies(stream_csv, baseline_csv)`, a stub whose docstring names duplicate transaction IDs, sequence gaps, p99 latency spikes and stalled states
- `src/router.py` — `route_incident(anomaly)`, a stub, with **no provided test**
- `tests/test_triage_engine.py` — fixture counts, plus a strict-`xfail` test that the detector returns at least 40 anomalies
- Columns: `seq_id`, `tx_id`, `department`, `event_type`, `latency_ms`, `http_status`, `state`, `timestamp`

> Read that provided test critically. "At least 40" can be passed by flagging everything. Your real bar is catching faults *and* staying quiet on clean data.

## Week 1 — Learn what normal looks like

1. **Baseline profile (2 h).** Latency distribution overall and by `department` / `event_type` (median, p90, p99, max), status codes, states, sequence and timestamp spacing, transaction ID uniqueness.
2. **Stream comparison (1.5 h).** The same profile for the fault stream. List every difference you can count.
3. **Leakage check (45 min).** Some fields may describe the fault rather than merely accompany it. Decide which columns a production detector would honestly have at detection time, and write that decision down. If a state value gives the answer away, say so and design so your detector does not depend on it.
4. **Define an anomaly record (45 min).** Which row, which detector fired, observed value, threshold or expectation, human-readable reason.

**Acceptance:** baseline numbers a teammate reproduced; detector list with a threshold rationale each; leakage decision committed.

## Week 2 — Detectors that run

1. **Implement `detect_anomalies` (3 h).** One small function per detector: duplicates, sequence gaps, latency against a baseline-derived threshold, error statuses, stalled or unexpected states. Derive thresholds from the baseline file passed in — do not hard-code a magic latency number you eyeballed from the fault stream.
2. **De-duplicate findings (1 h).** One row can trip three detectors. Decide whether that is one incident with three reasons or three incidents, and be consistent.
3. **Tests (1 h).** Remove the strict `xfail` marker in the same PR. Add the test the starter lacks: run the detector on clean baseline data and assert false alarms stay under a bound your squad defends.

**Acceptance:** at least 40 anomalies on the fault stream, a measured and low false-alarm count on clean data, every finding explained, deterministic output.

## Week 3 — Severity and routing

1. **Implement `route_incident` (2 h).** A transparent scoring rule using factors such as fault type, department, status and how far beyond threshold the value sits. A table a mentor can read beats a formula nobody can.
2. **Routing matrix (1 h).** Score bands to Auto-Resolve, Human Review, Immediate Escalation. State what auto-resolve is allowed to do, and what must never be auto-resolved.
3. **Audit log (1 h).** One structured line per incident: row, detectors, score, route, reason.
4. **Your own router tests (1 h).** Boundary scores exactly on each band edge, an unknown fault type, a missing field.

**Acceptance:** every anomaly routed exactly once, routing reproducible from the audit log, and you can explain any single decision in one sentence.

## Week 4 — Demo

Run baseline first (quiet), then the fault stream (loud, but sorted). Show one auto-resolved incident, one escalation, your false-alarm number, and one fault type you probably miss.

## Pitfalls

- Thresholds tuned on the fault stream, then "validated" on the same stream.
- Depending on a label-like field that production would not give you.
- Treating latency as one global distribution when departments differ.
- Alert volume as a success metric. Operators disable noisy systems.
- Severity scores with no audit trail.

## Stretch, only if core is green

Rolling windows; per-department baselines; incident grouping over time; a simple precision/recall estimate with clearly stated assumptions.
