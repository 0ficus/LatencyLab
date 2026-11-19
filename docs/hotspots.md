# Code hot spots: a small profiling mode

Regular measurements are still done by the C++ runner with `MetricsCollector`.
The **"Code hot spots"** button opens a separate screen: one program run,
top-5 places by samples, and five source lines around the selected line.
The arrow keys in the table switch the location. There are no other perf settings in the interface.

[Screenshots of the screen on test data](screenshots/hotspots/README.md).

## Setup on Linux

You need `perf` with DWARF/source-line support and `taskset` from util-linux.
On Ubuntu the perf packages are usually `linux-tools-common` and
`linux-tools-$(uname -r)`, on Debian — `linux-perf`.
Install the package that fits your system; `perf version` should work.
In a virtual machine hardware events may be unavailable.

Rebuild the demos with debug symbols and keep the sources:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j 2
python3 -m tui --demo matrix-columns --timeout 30
```

Short demos may finish before enough samples accumulate.
For example, increase the load in the command field to `./build/demo_matrix 512 10 columns`.
Then press **"Code hot spots"**, then **CPU** or **Cache misses**.
`sample` applies only to the regular measurement series: the profile runs once.
The CPU field is used here too; empty means the first CPU from the allowed affinity.
The "Stop" button, closing the screen, and the timeout stop the profiling process and the target.

## Two modes

| Mode | What is collected | How to read the result |
| --- | --- | --- |
| CPU | `cpu-clock:u`, frequency 99 Hz | Places where the main thread executed on the CPU |
| Cache misses | `cache-misses:u`, period 1000 events | Places near which cache-miss samples were recorded |

Only the main thread of the target process is collected, in user space, including the loader.
Child processes and additional threads do not inherit the counters.
Affinity is set via `taskset`; the TUI stays on its own CPUs.
The command is parsed with `shlex.split` and passed without a shell.
First `perf record` collects the profile, then `perf report` resolves functions and
`file:line`. Lines with the same function, place, and binary are merged;
the table keeps the five places with the highest sample count.

**The share is: samples for the place / all samples received**, including libraries
and unresolved addresses. The five lines are not normalized to 100%.
This is not a percentage of wall-clock latency and not an exact miss count.
The CPU profile does not show lock or I/O waits.
For cache misses there can be skid: the IP may point to a neighboring instruction.
Optimization and inlining also affect line attribution.
With fewer than 20 samples the screen asks to increase the workload — this is a hint,
not a threshold of statistical validity.

If there are no symbols or the source is missing at the recorded path, the function/address
stays in the table and an explanation is shown instead of code.
Unknown places are not hidden. For Python, the native interpreter code is shown;
attribution to `.py` lines is not implemented.

When perf is forbidden, the event is unsupported, or the program errors, the screen shows
an error and diagnostics, without substituting an event or a synthetic result.
Regular metric collection keeps working independently of this feature.

## AI diagnosis (optional)

> Full configuration instructions (DeepSeek / Ollama / Claude): [docs/llm.md](llm.md).

The **"AI diagnosis"** button on the profile screen sends the hot code to an external LLM
(top-5 places with source snippets) and, if a regular series already ran, its
metrics and the conclusions of `analyze`. The model returns a short verdict, a probable
cause, and 2–3 experiments to verify. This is an addition to the `analysis.py` rules,
not a replacement; the regular diagnosis works without a network too.

DeepSeek (an OpenAI-compatible API) is used by default:

```bash
export DEEPSEEK_API_KEY=...
```

Configured via environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `LATENCYLAB_LLM_BASE_URL` | `https://api.deepseek.com` | base of an OpenAI-compatible API |
| `LATENCYLAB_LLM_API_KEY` / `DEEPSEEK_API_KEY` | — | key; `LATENCYLAB_LLM_API_KEY` takes priority |
| `LATENCYLAB_LLM_MODEL` | `deepseek-chat` | model name |

**Locally without a key and without sending code outside** — Ollama:

```bash
ollama pull qwen2.5-coder:7b
export LATENCYLAB_LLM_BASE_URL=http://localhost:11434/v1
export LATENCYLAB_LLM_MODEL=qwen2.5-coder:7b
```

The key is read only from environment variables, never stored, and never reaches
`results/`. The code and metrics are sent to the configured provider; if that is
not acceptable, use a local Ollama. With no key or network, the button shows a clear
error and does not block the application.

## Files

In `results/profile-<date>-<id>/` the following are saved:

- `perf.data` — the raw profile, if recording succeeded;
- `hotspots.json` — command, CPU, event, perf parameters, status, top-5, and sample count;
- `report.txt`, `report.stderr.txt` — the result and symbol-resolution diagnostics;
- `target.stdout.txt` and `record.stderr.txt` — the target's stdout and the combined target/perf stderr.

Profiles are not included in the regular series averages and do not change the saved comparison baseline.
On Linux with perf allowed, the full cycle is also checked by the
`test_real_cpu_profile` test; in a restricted environment it is skipped with a reason.

Formats and parameters: [perf record](https://man7.org/linux/man-pages/man1/perf-record.1.html),
[perf report](https://man7.org/linux/man-pages/man1/perf-report.1.html).