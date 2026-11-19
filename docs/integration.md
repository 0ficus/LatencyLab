# Module contract for the runner

The module is connected to the external runner in `src/runner/process.cpp`.
The `MetricsCollector` API is kept: one object measures one interval of one thread.

```cpp
#include "latency_lab/metrics.hpp"
latency_lab::MetricsCollector collector; // the calling thread
collector.start();
// measured work
const auto& metrics = collector.stop();
auto json = latency_lab::metrics_json(metrics);
```

CMake linking: `target_link_libraries(runner PRIVATE latency_metrics)`.
The collector is non-copyable and non-movable; one object — one interval.
Repeated `start`, or premature or repeated `stop`, throw `logic_error`.
A single event's failure is reflected in `Metric` and does not throw an exception.
The `stop()` result belongs to the collector; copy the vector if you need it after the
collector is destroyed. Thread safety of one instance is not provided.

## External command

The constructor accepts a TID: `MetricsCollector(child_pid)`.
To measure the main thread of a child program the runner must:

1. Pin the child to the chosen CPU and block it before `exec` via a pipe.
2. In the parent, create a collector with the child's PID and call `start()`.
3. Unblock the child, execute `exec`, wait with `waitpid`.
4. Call `stop()`, serialize the metrics alongside the run result.

This scheme is implemented in `build/runner`, which the Python TUI calls via subprocess.
The runner first pins itself, then the child inherits the single-CPU affinity. After setting up
stdout/stderr the child signals readiness via a separate pipe and waits for the counters
to be opened. Therefore the Python TUI is not pinned and does not appear in the metrics.
Events are opened with
`inherit=0`, `cpu=-1`, `exclude_kernel=1`, `exclude_hv=1`, and CLOEXEC.
The FD belongs to the parent; the child's exec does not close it.
The metrics cover the given thread and include user work after
unblocking until completion, including the loader. Other threads and descendants
are not counted. You cannot open the collector with tid=0 in the parent and expect
it to measure the child. You cannot start the child before opening the events:
for a short program the measurement would be lost.

## JSON v1

`metrics_json` emits only the contents of the `metrics` field. `build/runner` adds
`command`, the exact `argv`, the actual `cpu`, `affinity_applied`, `exit_code`, `status`,
`error`, `elapsed_ns`, `resources`, stdout/stderr, and output-truncation flags.
The runner's stdout contains exactly one JSON; the target output is captured into anonymous
files and returned inside the JSON, up to 64 KiB per output stream.

Invocation: `runner [--cpu N] [--timeout-ms N] -- program [args...]`.
Python parses quotes via `shlex.split` and passes argv without a shell.
Statuses: `ok`, `target_error`, `launch_error`, `timeout`, `cancelled`.
Setup errors before the target starts give a non-zero runner exit code and a message on stderr.

The saved `results/2026-11-10-*.json` remain the historical first-day probe results.

Each metric contains:

| Field | Value |
| --- | --- |
| `status` | `available` or `unavailable` |
| `value` | Scaled value or `null` |
| `raw_value` | Raw uint64 or `null` |
| `unit` | `count` or `ns` |
| `time_enabled_ns` | Time the event was enabled |
| `time_running_ns` | Time the event actually counted |
| `errno` | Syscall error code, otherwise 0 |
| `reason` | Reason for unavailability or `null` |

Formula: `value = raw_value * time_enabled_ns / time_running_ns`.
Zero `time_running_ns`, a short read, or an ioctl failure mean unavailability.
Metrics are independent: they are enabled and disabled sequentially, so the intervals
differ slightly. Their ratios do not guarantee exact simultaneity, especially
on very short work. The start/stop itself includes a small overhead.
Do not use the first-day results for a strict IPC estimate.

The runner's `elapsed_ns` is monotonic wall time from unblocking to target completion;
`resources` come from `wait4` for the target process. This includes program startup.
For the standalone `metrics_probe` the resources still come as `getrusage(RUSAGE_THREAD)` deltas.
CPU time has microsecond units and kernel accounting granularity; on a short test
it can be zero. These fields do not replace the hardware values.

## Meaning of the basic metrics

- Cycles: CPU cycles accounted to the thread in user mode.
- Instructions: retired instructions in the same accounting domain.
- Cache misses: a generic hardware cache-miss event; the exact meaning depends on
  the CPU/PMU. It is not a universal counter of all cache levels and not a
  percentage of latency. Compare at the same CPU and settings.

Cross-checking with `perf stat` is planned for 13 November and is not yet done.

## Extended counters and diagnosis

Besides the basic ones, the runner opens `cache_references`, `branch_misses`,
`branches`, `stalled_cycles_backend`, `stalled_cycles_frontend` (hardware) and
`context_switches`, `cpu_migrations` (software). The first three
(cycles/instructions/cache_misses) remain basic — from them `metrics_probe`
computes `hardware_counters_available` in strict mode. An individual counter may
be unavailable on a specific CPU/VM; that is reflected as `unavailable` with a reason.

The derived indicators and latency-cause hypotheses are computed by `tui/analysis.py`
(`analyze(outcomes)`). Given `results/series-*.json`, they are printed by
`python3 scripts/analyze.py`. Hypotheses are formulated as assumptions with
evidence and a hint on what to check; no verdict is made from a single number.

## sample in the TUI

`sample` is the number of separate runs, from 1 to 1000. With auto-CPU the first run
picks an allowed CPU, the rest use the same number. For each run the raw JSON is
saved; the summary contains `statistics` with mean, minimum, maximum, and the number
of available measurements `n`. Errored runs and unavailable metrics are not turned
into zeros and do not take part in the mean. On error or cancellation the series stops.