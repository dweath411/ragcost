# ADR-0005: Cost controls for running the benchmark itself


## Context
The benchmark makes roughly (queries × experiments) generation calls plus the same number of judge calls. Gemini 3.5 Flash bills thinking tokens as output at a rate several times the input rate, so an uncontrolled run is the most likely way to overspend.

## Decision
- Default thinking level `minimal` (`RAGCOST_THINKING`), with automatic fallback if the API rejects the setting; thinking tokens are counted in output cost.
- Judge and (optionally) router tier use the Flash-Lite model; generator and golden-set creation use Flash.
- Judge and golden-set calls are content-addressed and cached on disk, so re-runs and identical answers across experiments are free. Pipeline generation is never cached because it would invalidate latency measurements.
- Hard budget guard (`--max-usd`) raises before the next call; finished experiments are persisted and skipped on re-run.
- `--limit N` runs a smoke test on N questions, written to `results/smoke/`.

## Consequences
- (+) The full benchmark is bounded and resumable.
- (−) A lite-tier judge is noisier than a strong one; documented under *Threats to validity* with a recommended spot-check.
