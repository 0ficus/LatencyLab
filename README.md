# LatencyLab

LatencyLab runs your program, collects CPU metrics, and helps you find the places that make it slow. Everything happens in the terminal: you enter a command, pick the number of runs, and look at the result.

You can start from the ready-made examples — for example, compare sequential array traversal with a large-stride traversal, or change the loop order in matrix multiplication.

## What you can see

- Execution time: mean, minimum, and maximum across a series of runs.
- CPU cycles, instructions, cache misses, branch misses, and other available counters.
- Program output and resource metrics, including page faults.
- Hypotheses about the cause of a slowdown and hints on what to check.
- Top-5 hot spots with function, file, line number, and a code snippet.

You can optionally connect a model to the **"AI diagnosis"** button and get extra explanations and experiment ideas.

## Running

You need **Linux**, a compiler with **C++17** support, and **Python**. For the first run we recommend Python 3.11 or newer — this version is used in CI. CMake 3.16+ can be installed via `requirements.txt` together with the other dependencies.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j2

python3 -m tui --demo --sample 5
```

The interface already contains a demo command. Press **"Run"** or replace it with your own binary and arguments, for example `./my_program --size 1024`.

- **CPU** — one logical CPU for all runs. An empty field means the first allowed CPU. The interface itself is not pinned to it.
- **sample** — the number of separate program runs. Only successful runs are included in the statistics.
- **Stop** — terminate the current program and stop the series.

By default one run is limited to 10 seconds. For a long task add `--timeout 30` when starting the TUI.

Results are saved in `results/`: `run-*.json` for individual runs and `series-*.json` for the series summary.

## Ready-made experiments

Pick an example from the list above the command line or via the `--demo` flag:

| Example | Name for `--demo` | What you can change |
| --- | --- | --- |
| Array sequential | `array-sequential` | Array size and number of passes |
| Array with stride 64 elements | `array-strided` | Same parameters for a different read order |
| Binary search | `binary-search` | Number of elements and queries |
| Matrices by rows | `matrix-rows` | Matrix size and number of multiplications |
| Matrices by columns | `matrix-columns` | Same parameters for a different loop order |

For example:

```bash
python3 -m tui --demo matrix-columns --sample 5 --timeout 30
```

The task size is edited directly in the command line. The number of passes inside the program defines the work of one process; `sample` defines how many times this process is restarted.

[All demo commands and parameters](docs/demos.md).

## Where exactly time is spent

The **"Code hot spots"** button opens a separate profiling screen. Choose **CPU** or **Cache misses** — you'll see the five places with the highest number of samples. Selecting a line shows its source code below.

This mode additionally requires `perf` and `taskset`. The binary must be built with debug symbols, and the sources must be available at the recorded paths. The `RelWithDebInfo` build from the instructions above already includes symbols.

This is a single run: the `sample` field does not apply to it. If there are too few samples, increase the program's workload. The percentage in the table is the share of samples for the event; it cannot be read as an exact percentage of latency. For cache misses the line attribution is approximate.

[Profiling setup and limitations](docs/hotspots.md).

## AI diagnosis

After getting a profile you can press **"AI diagnosis"**. The model receives the hot code fragments and, if you already ran a regular series, its metrics. In response it proposes a probable cause of the slowdown and a few experiments to verify.

DeepSeek, Claude, and a local Ollama server are supported. For an external service you'll need configuration and an API key; the selected provider receives the code and metrics. The regular metrics analysis works without a model.

[How to configure a provider](docs/llm.md).

## If counters show dashes

Some events may be unavailable because of permissions, VM settings, or CPU specifics. LatencyLab shows the reason and keeps the available time and resource metrics.

If access is limited by the `perf_event_paranoid` setting, you can use `scripts/enable_perf.sh`. The script explains the change and asks for confirmation. It needs root or sudo; the setting changes for the whole machine until reboot. In a container or VM this may not be enough.

## What to consider when measuring

Counters are collected for the main thread of the program in user mode, including startup and the loader. Additional threads and child processes are not included. Caches are not flushed before the run.

A difference in time and a hypothesis in the interface do not yet prove a cause. Compare equal amounts of work and verify assumptions with separate changes. To compare series in the TUI there is a **"Remember baseline"** button.

On macOS you can view the interface with an explicitly chosen mock. Real measurements require Linux. [Running with the mock](tui/README.md#mock-for-viewing-the-interface).

## Screenshots

- [Demo: screens and run results](docs/reports/2026-11-10/README.md).
- [Code hot spots screen](docs/screenshots/hotspots/README.md). The numbers here are test data, for demonstrating the interface.

## Documentation and development

Python handles the TUI and result processing; the C++ runner handles running the program and collecting counters via `MetricsCollector`. Code hot spot profiling uses a separate run via perf.

- [Working with the interface](tui/README.md)
- [C++ runner contract](docs/integration.md)
- [How metric analysis works](docs/cause-analysis.md)

Checks after building:

```bash
ctest --test-dir build --output-on-failure
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

Tests that need unavailable counters or perf may be skipped with a reason.