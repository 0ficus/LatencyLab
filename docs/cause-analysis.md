# Testable latency hypotheses

The analysis separates observations, data quality, and hypotheses. It does not emit a
probability for a cause and does not replace profiling. The project README is unchanged.

## From the TUI

1. Run a baseline variant, preferably at least 5 repetitions.
2. Press **"Remember baseline"**. The base series stays in memory until the baseline is replaced.
3. Pick another variant. If you verified the same task, work amount, and inputs yourself, mark "Same task and data" before running.
4. Run the series. The analysis panel shows quality, hypotheses, and a median comparison. The baseline command is shown under the buttons.

Equal work must be verified separately: equality of checksums is useful for
result control, but does not guarantee equal inputs and work amount.
The "Clear" button clears the current result while keeping the baseline. "Remember baseline"
replaces it and resets the equivalence flag. Changing the command also resets the
flag: a new variant needs a new confirmation.

The `results/series-*.json` summary has an added `analysis` field. When a baseline is selected,
`baseline_runs`, `equivalent_work_declared`, and `comparison` are saved.
The raw measurements and the runner JSON format are unchanged.

## From the CLI

```bash
python3 scripts/analyze.py results/series-candidate.json
python3 scripts/analyze.py results/series-candidate.json --baseline results/series-base.json --equivalent-work
python3 scripts/analyze.py results/series-candidate.json --baseline results/series-base.json --json
```

The regular analysis groups files by command, CPU, kernel, scope, and mock: a wildcard
does not merge different demos into one cause. A comparison needs one variant and
one baseline series. Do not pass a series and its individual run files at the same time:
they are the same observations.

## What is checked

- Errored and cancelled runs are excluded.
- Within a series the command and measurement conditions must match.
- Minimum for repeatability: 3 successful runs, each at least 10 ms, wall-time
  coefficient of variation at most 10%. These are heuristic limits,
  not a statistical-significance test and not universal performance norms.
- For each perf event a known timing is required and
  `time_running / time_enabled >= 0.8`. Strong multiplexing stays in the raw
  data, but that event is not used as evidence of a cause.
- Ratios are computed within one run, then averaged. You cannot divide means from different sets of available events.
- For a rule to fire, the signal must exceed the threshold in at least 80% of
  available measurements; the observation count is shown alongside.
- Cache events are called generic cache events: their meaning depends on the CPU/PMU.
  A backend stall by itself does not prove a memory wait. Low CPI by itself
  does not prove the absence of a problem.
- `task_clock / wall time` refers to the main thread. The `wait4` CPU time is not
  substituted for task-clock: for a multithreaded target the accounting domains differ.

A hypothesis contains observations, alternative explanations, missing indicators,
and the next experiment. Sorting accounts for the number of supporting signals,
not the magnitude of incomparable percentages. The "several consistent signals" status
requires at least two signals, full series coverage, and repeatability.
When perf is unavailable, observations about system CPU time and page faults remain.

## Comparison

The variants must match on CPU, kernel, and accounting domain. Missing
metadata, a mock, or a heterogeneous series stop the comparison.
Time medians and available indicators are shown separately from the hypotheses.

A memory or branch hypothesis is supported only if:

- the user confirmed work equivalence;
- both series are repeatable;
- the relative median-time change is greater than `max(10%, 2*(CV_A+CV_B))`;
- the instruction count is available in all runs and the medians differ by at most
  20% (an extra check, not a proof of equivalence);
- the change in cache misses per instruction or branch miss rate is more than 20% and
  points the same way as the time change; the events are available in all runs.

A ratio to a zero baseline is not computed. No threshold is a probability or a proof
of causality. Individual series do not control CPU frequency, background, or run order.
Even matching CPU and kernel does not prove the same physical machine: the CPU/PMU model
is not yet saved. Use one machine and repeat the experiment with A/B interleaving.
An automatic interleaved runner, scheduler/I/O trace collection, and threshold
calibration remain the next steps.

## Checks

`tests/test_analysis.py` uses explicitly synthetic data to check the
rules, the refusal of unjustified conclusions, the comparison, and the CLI. They are not
presented as measurement results. A TUI test checks baseline selection and comparison
saving on actually launched processes.

```bash
ctest --test-dir build --output-on-failure
python3 -m unittest discover -s tests -p 'test_*.py' -v
```