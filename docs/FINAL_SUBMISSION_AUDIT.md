# Final submission audit — 2026-11-27 (updated)

**Verdict: NOT READY for Q1 journal submission.**

## Verified in this workspace
- 32 unit tests pass on current repository state.
- Custom-weight tuning experiment and train/validation/test splits exist; exploratory split test did not show an advantage over simpler policies.
- New sensitivity experiment: 72 synthetic workload clusters × 3 seeds × 13 policies = 2,808 runs completed in the latest update. Wound-wait-style and wait-die-style policies are explicitly labelled proxies, not faithful prevention implementations. Cluster bootstrap summary generated; see `NEW_SENSITIVITY_RESULTS_2026-11-27.md`.
- Path A emergency fallback is separately tracked; a strict-cap policy is available to expose the tradeoff. Strict mode may report unresolved cycles.
- PostgreSQL deadlock-check harness and Compose configuration have been added, but **not executed** due unavailable container runtime, PostgreSQL binaries, and psycopg driver.

## Outstanding critical blockers
1. No formal progress/starvation-freedom proof. The cap is an invariant for regular victim selections when epoch rollover is disabled. Emergency selections are outside the cap. Strict-cap mode can leave a detected cycle unresolved.
2. Synthetic results are exploratory, not preregistered/confirmatory, and do not demonstrate robust superiority over adaptive-runtime/fixed-weight.
3. No policy integrated into PostgreSQL or another real engine; harness only demonstrates engine deadlock detection when executed.
4. Baselines are proxies/inspired heuristics, not faithful implementations of SQL Server/InnoDB, wound-wait/wait-die, or prior work.
5. Small-case oracle is not a general oracle; identical output to minimum-cost in the new grid calls for auditing its utility and cycle-breaking coverage.
6. A Kaplan–Meier p99 estimator is now implemented and returns null when the percentile is not identifiable. It was estimable in only 29.6%–43.1% of latest runs; no broad p99 inference is justified. The legacy censoring proxy remains descriptive only.
7. Full manuscript merge, result consistency across Abstract/Methods/Results/Discussion/Conclusion, figure/source checks, DOI/reference audit remain outstanding.
8. No external validation of claims, benchmark dataset, real DB workloads (TPC-C or skewed key-value), instrumentation overhead, CPU, or latency distribution.

## Recommendation
Do not submit or claim Q1 readiness. Next priority: audit the simulator/oracle model, freeze endpoints and workload-family split, run a separate confirmatory synthetic study only after corrections, then implement and execute an engine integration/benchmark. Align the manuscript only to evidence that is actually produced.

## Latest update
See `ADDITIONAL_FIXES_2026-11-27.md` for new KM survival quantile handling, proxy comparators, 2,808-run sensitivity grid, and the updated limitations. The verdict remains NOT READY.

## Additional bounded-cap revision (2026-11-27)
- Added `path-a-bounded`, which enforces a lifetime victimization cap by terminating and releasing a process on its C-th victimization. Formal induction proof and conditional fixed-cycle argument: `FORMAL_PATH_A_BOUNDED_TERMINATION.md`.
- Added a termination outcome for high-priority jobs and a reproducible sensitivity command (`python reproduce_sensitivity_all.py`).
- New sensitivity run: 72 clusters × 3 seeds × 14 policies = 3,024 runs. `path-a-bounded` mean wasted work 127.14, throughput 0.10873, but terminates an average 2.15 processes/run. `wait-die-proxy` has lower mean wasted work 121.57 and higher throughput 0.11235; it remains a non-faithful heuristic proxy.
- 34/34 unit tests pass; Python compilation and checksums pass.
- This does not remove the critical real-engine, faithful-baseline, confirmatory-study, and manuscript blockers. Verdict remains NOT READY for Q1 submission.
