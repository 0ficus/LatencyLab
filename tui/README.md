# Latency Lab TUI

The Textual TUI calls the real C++ runner via `subprocess`, receives JSON with metrics, and saves the result.

## Install and run on Linux

From the repository root:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j 2
python3 -m tui --demo --sample 5
```

With a regular Linux build, `--demo` substitutes `build/demo_target`. You can enter
your own binary with arguments in the command field, e.g. `./my_program "argument with spaces"`.

Ready demos can be selected from the list above the command or at startup:

```bash
python3 -m tui --demo array-sequential
python3 -m tui --demo array-strided
python3 -m tui --demo binary-search
python3 -m tui --demo matrix-rows
python3 -m tui --demo matrix-columns
```

Sizes and pass counts are edited in the command field. [Demo description and parameters](../docs/demos.md).

By default `build/runner` is used relative to the project root. For another build:

```bash
python3 -m tui --runner ./build-debug/runner
```

You can also set `LATENCYLAB_RUNNER`. The mock is not selected automatically.

## Fields and result

| Field | Value |
| --- | --- |
| Demo list | Fills the command; "Custom binary" lets you enter your own |
| Command | Binary with arguments; quotes are supported |
| CPU | One logical CPU; empty — the first allowed |
| sample | Number of separate sequential runs, 1–1000 |

All runs in a series use the same actual CPU. The Python TUI is not pinned. While running,
the fields are locked and the status shows the run number. The "Stop" button terminates the
current program and stops the series. Closing the app also stops the measurement.

The table shows the mean, minimum, maximum, and the number of available measurements `n`
for wall time and four `MetricsCollector` events: cycles, instructions, cache misses,
and task-clock. Errored runs do not take part in the mean. An unavailable metric is shown
as "—", not as zero. Output and resource counters are shown for the last run.

By default one run is limited to 10 seconds. It can be changed:

```bash
python3 -m tui --timeout 30 --sample 3
```

Saved:

- `results/run-*.json` — the raw JSON of each run;
- `results/series-*.json` — command, requested sample, completed runs, statistics, and the raw results of the series.

The **"Code hot spots"** button opens the CPU/cache-miss profile of a single run:
top-5 places, line selection, and a source snippet. You need Linux, perf, and a binary
built with `-g`. The profile is saved under `results/profile-*/` and is not included in
the `sample` statistics. [How to set up and run](../docs/hotspots.md).

There, the **"AI diagnosis"** button sends the hot code and series metrics to an external
LLM (DeepSeek by default or a local Ollama; you need a key in env or a local
`LATENCYLAB_LLM_BASE_URL`). [Configuration](../docs/hotspots.md#ai-diagnosis-optional).

## Contract with the runner

```text
runner [--cpu N] [--timeout-ms N] -- program [args...]
```

Python parses the string via `shlex.split` and passes the arguments directly to `execvp`,
without a shell. `|`, `>`, `&&`, and `$()` are not executed by the shell. For measuring a
simple binary this removes an extra shell process.

The runner prints one JSON v1 to stdout. The target output is in the `stdout` and `stderr`
fields, up to 64 KiB each, with truncation flags. The `metrics` field matches `metrics_json`
from Egor's library. `scope` explicitly states that hardware events refer to the target's
main thread in user mode, including startup and the loader.

If `perf_event_open` is forbidden, the runner still returns real time and `wait4` resources.
Hardware events stay `unavailable` with a reason. Details: [integration contract](../docs/integration.md).

## Mock for viewing the interface

On macOS or for interface development without Linux you can explicitly pick a mock:

```bash
python3 -m tui --runner "python3 tui/mock_runner.py --mock-metrics" --demo
```

Only the `--mock-metrics` flag enables synthetic hardware data, which is marked in the UI.
Without it the mock runs the program but returns hardware metrics as unavailable. In the mock
CPU is accepted for compatibility but affinity is not applied.

If there is no built Linux demo, `--demo` substitutes a short Python command for viewing
the interface. This does not switch the real runner to the mock.

## Tests

```bash
ctest --test-dir build --output-on-failure
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

For TUI tests with a runner from another directory, set `LATENCYLAB_TEST_RUNNER=/absolute/path/to/runner`.