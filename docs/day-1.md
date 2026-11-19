# Egor Znatnov — 10 November 2026

## Result

The `latency_metrics` library and the `metrics_probe` test were built for standalone
counter verification on Linux. The code compiles with GCC 11.4 in Release, both CTest
checks pass. There is an API to pass the module to the runner and a diagnostic JSON.

## What was verified on the machine

- CPU: Intel Core i5-1340P, 16 logical CPUs.
- Kernel: 6.8.0-138-generic, Ubuntu.
- PMU in sysfs: `cpu_core` (CPU 0–7), `cpu_atom` (CPU 8–15).
- `perf_event_paranoid=4`, a regular user without effective capabilities.
- Outside the sandbox seccomp is off; `perf_event_open` still returns `EACCES` (errno 13) for cycles, instructions, cache misses, and task-clock.
- Inside the sandbox the result is the same.
- The `perf` utility is not found in PATH. It is not required for our own syscall.
- One-off sudo is unavailable without the user's interactive password.

The syscall exists and answers with an access error; hardware events
on this machine are not yet confirmed by a successful open/read.
The presence of a PMU and CPU flags does not prove support for every event.

## First actual test

Outside the sandbox: CPU 0, 20 000 000 iterations of an integer loop.

| Indicator | Actual value |
| --- | --- |
| Wall time | 41 098 946 ns |
| User CPU time (`getrusage`) | 40 896 µs |
| System CPU time (`getrusage`) | 101 µs |
| Minor page faults | 2 |
| Major page faults | 0 |
| Checksum | 1646570607531689071 |
| Cycles / instructions / cache misses | Unavailable, `EACCES` |

Raw results: `results/2026-11-10-host.json` and `results/2026-11-10-sandbox.json`.
These are single observations, not a performance benchmark and not a confirmation
of hardware-counter correctness.

## First-day task status

- [x] The current Linux machine was chosen and described.
- [x] Direct access to the mandatory events was verified.
- [x] A module scaffold was built: RAII, start/stop, independent errors, JSON.
- [x] Real wall/CPU time and resource counters were obtained on a simple test.
- [ ] First hardware values for cycles/instructions/cache misses were obtained.
- [ ] The machine was confirmed as suitable for a hardware demo.
- [ ] The interface was agreed and jointly checked with Sergey's runner.

To close the hardware part, the user runs from the repository root:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 2
ctest --test-dir build --output-on-failure
sudo ./build/metrics_probe --cpu 0 --iterations 20000000 --require-hardware > results/2026-11-10-privileged.json
```

Then checks the return code and the result JSON. If the refusal persists, a machine/setup
with perf allowed is needed; changing the global sysctl for all users automatically
is not required. After access, positive cycles/instructions must be checked separately,
along with event run time, and the measurement repeated with a larger workload.
Matching against `perf stat` remains the day-4 task.