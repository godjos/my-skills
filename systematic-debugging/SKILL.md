---
name: systematic-debugging
description: Investigate reproducible or intermittent failures in software, networks, services and HPC jobs when the cause is uncertain. Use for root-cause analysis, conflicting evidence or failed fixes.
---

# Systematic debugging

Scale the investigation to the risk. For an obvious error, a direct check and a verification may suffice. Keep read-only investigations observational. If the user sets a stage boundary, report the evidence and stop there.

## Locate the first divergence

- State the expected result, observed symptom, scope and time window. Preserve the original configuration while collecting a baseline. Record relevant versions, inputs and exact errors with credentials removed.
- Compare one failing case with a known working case. Trace the first unexpected value or event back to its source. The last error may be a consequence. For a long call stack, use [root-cause tracing](root-cause-tracing.md).
- Across components, correlate evidence using a shared request ID, packet sequence, input fingerprint or job and rank ID. Account for clock offsets and incomplete observations. Distinguish a missing observation from a confirmed absence.
- For intermittent incidents, capture a normal interval and a failing interval under the same conditions. Record frequency and exposure time. A short clean run can leave the original question open.

## Test a discriminating hypothesis

Identify the likely cause and the strongest alternative. Choose a small check with different predicted results for the two explanations. Change one variable at a time when an experiment is permitted.

| Situation | Useful comparison |
|---|---|
| Client or network failure | Trace the same request at the affected client, gateway and destination. A successful gateway request verifies only that portion of the path. |
| Service or deployment failure | Follow one request from the first failing boundary to the underlying dependency. Check effective configuration without disclosing secrets. |
| HPC regression or hang | Compare workload identity, precision, binding and the first divergent level or collective across ranks. Check job state and correctness before interpreting timings. |

If the evidence contradicts the hypothesis, revise it. When repeated fixes fail, recheck the reproducer, measurement method and shared assumptions before trying another change. Avoid treating the number of attempts as evidence of a particular cause.

## Verify within scope

When a fix is requested, use a minimal reproducer or a before/after measurement. For a code regression, add a focused test when practical. For a live system, prefer an observable check at the affected endpoint. Keep the change reversible when possible.

Repeat the original check and verify relevant side effects. Restore any temporary instrumentation or settings introduced for the investigation within the agreed scope. For timing-dependent tests, see [condition-based waiting](condition-based-waiting.md). For recurring invalid inputs, see [defense in depth](defense-in-depth.md).

Report the observed facts, supported cause or remaining uncertainty, changes made and verification result. If attribution is unresolved, identify the smallest missing observation that would distinguish the remaining causes.
