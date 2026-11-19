Source: https://gist.github.com/ssstepin/90a74c1f0b39e67e9e39be9623aa37df

# Latency Lab — MVP plan for 5 days

**Deadline:** 10–14 November 2026. Dates are taken from your 10.11 plan.

**Team:** Sergey Stepin, Egor Znatnov, Alexander Bilyy.

## What we want to get

A simple Linux tool: the user enters a command to run a program, the tool runs it,
collects a few metrics, and shows the result in a terminal interface with short explanations.

**Main objective:** by the end of the fifth day have a working program that can be
launched and shown at the defense.

Readiness criteria:

- [ ] A prepared test program can be launched from the TUI.
- [ ] After the run, execution time and available metrics are shown.
- [ ] Metric explanations and hints on what to check in the code appear next to the metrics.
- [ ] The result is saved to JSON.
- [ ] The project runs by the README.
- [ ] There is one prepared demo and a short presentation.

## What is in the MVP

- Python TUI: command entry, run, running state, result screen.
- Python glue via `subprocess` to call the C++ runner.
- C++ runner: launching the target program and collecting metrics via `perf_event_open`.
- The option to name one logical CPU for the run — affinity.
- One program run per button press.
- Simple textual explanations of results.
- Saving the result to JSON.

Initial metrics:

| Metric | What we show |
| --- | --- |
| Execution time | How long the program run took |
| CPU cycles | The number of CPU cycles |
| Instructions | The number of executed instructions |
| Cache misses | The number of cache misses |

If time remains, we add context switches, minor/major page faults, and branch misses.
Allocations and locks stay for the next version: they need separate work.

An unavailable metric is shown as "unavailable", with a reason if known.

**Not done in five days:** A/B comparison, experimental series, complex statistics,
flame graphs, neural analysis, automatic code fixing, and support for other OSes.

Cache flushing is not in the mandatory plan. First we get working measurements.
We return to cache-state control once the main scenario is ready.

## Who does what

| Member | Responsibility |
| --- | --- |
| Sergey | Program launch, Python glue, run logic in the C++ runner, affinity, result saving |
| Egor | C++ metric-collection module, `perf_event_open`, value verification, metric explanations |
| Alexander | Python TUI, joining the parts, the overall task list, the presentation |

We divide files right away: Sergey works on launch and glue, Egor on the metrics module,
Alexander on the interface. Egor hands the module to Sergey through agreed-on functions.

## Day 1 — 10 November

**Objective: run a program through our glue and agree on how the parts connect.**

| Who | Tasks for the day |
| --- | --- |
| Sergey | Make a minimal C++ runner that launches an external command and waits for completion. Measure launch time. Call the runner from Python via `subprocess`. |
| Egor | Verify that `perf_event_open` and the needed counters are available on the chosen Linux machine. Get first real values on a simple test. Make a scaffold of the metric-collection module. |
| Alexander | Create the TUI skeleton: command field, run button, result area. Agree with the team on the runner arguments and the JSON format. Connect a test result for now. |

**Key results by the evening:**

- [ ] A Linux machine for development and demo was chosen; counter availability verified.
- [ ] Python calls the C++ runner, which runs a real program.
- [ ] Execution time was obtained.
- [ ] One JSON example that all three understand was agreed on.
- [ ] The TUI opens and can show this example.

## Day 2 — 11 November

**Objective: show real metrics in the TUI.**

| Who | Tasks for the day |
| --- | --- |
| Sergey | Add CPU selection via affinity. Connect program launch with Egor's module. Write the result to JSON and keep the target output separate. |
| Egor | Connect cycles, instructions, and cache misses to the target program. Verify the start and end of measurement. Pass values and errors to the runner. |
| Alexander | Replace the test result with real JSON. Show a "running" state, then the metric table. Handle a launch error without crashing the TUI. |

**Key results by the evening:**

- [ ] The program launches from the TUI without manually calling the runner.
- [ ] The screen shows time and available real metrics.
- [ ] Valid CPU selection works; a wrong number gives a clear error.
- [ ] Metrics refer to the target program, not to the TUI.
- [ ] The program output is not mixed with the result JSON.

## Day 3 — 12 November

**Objective: make results understandable and prepare one demo.**

| Who | Tasks for the day |
| --- | --- |
| Sergey | Add handling of a missing file and a non-zero exit code. Save the launch command with the result. Prepare a small program with a large-matrix traversal. |
| Egor | Write short metric explanations and hints for checking possible causes. Verify the values on the demo. If the basic metrics are ready, add context switches and page faults. |
| Alexander | Add explanations to the result screen. Make clear labels and units. Add opening of the last run result. |

**Key results by the evening:**

- [ ] The user sees not just numbers but an explanation of their meaning.
- [ ] There is a ready test program and a clear demo command.
- [ ] The result is saved with the launch command.
- [ ] Launch errors are explained to the user.

The explanatory format can be simple:

> Cache misses — accesses where the needed data was not found in the measured cache. Such misses can increase run time. For a matrix program, check the data traversal order.

There is no need to compute the "percentage of latency caused by cache". For the MVP it is enough to explain the observation and propose the next check. We do not declare a cause proven from a single number.

## Day 4 — 13 November

**Objective: verify the overall scenario and fix what hinders using the program.**

| Who | Tasks for the day |
| --- | --- |
| Sergey | Verify argument passing, a wrong path, and program termination with an error. Add a simple timeout for a hung test. Write runner build instructions. |
| Egor | Match the metrics against `perf stat` on the same test and settings. Sort out large discrepancies. Check the unavailable-counter case. |
| Alexander | Walk the whole path through the TUI, fix hangs and unreadable output. Assemble the README from the team's instructions. Start the presentation. |

**Key results by the evening:**

- [ ] The project can be built and run by the README.
- [ ] Correct handling of: no file, program ended with an error, counter unavailable, test hung.
- [ ] The demo was verified several times on the defense machine.
- [ ] There is a working build to return to.

**After midday no new features are added.** We finish what we started and fix bugs.

## Day 5 — 14 November

**Objective: prepare the submission and confidently show a working MVP.**

| Who | Tasks for the day |
| --- | --- |
| Sergey | Verify the run by the README from a clean directory. Verify demo paths and commands. Record a working project version. |
| Egor | Run the final demo and save its result. Prepare the explanation of the tool's metrics and limitations. |
| Alexander | Finish the presentation, record a short backup video, and run the general rehearsal. Verify links and submission materials. |

**Key results for submission:**

- [ ] The repository contains working code and a README.
- [ ] The TUI launch command and the demo launch command are known.
- [ ] A real result JSON from the demo machine is saved.
- [ ] A 4–5 slide presentation is ready.
- [ ] There is a backup video in case of live-demo problems.
- [ ] All three understand their part and can explain it to the jury.

## How we work each day

- At the start of the day: 10 minutes, everyone says what they are doing today.
- If stuck for about an hour: call a second participant instead of spending the whole day alone.
- At the end of the day: together we run the current build. We verify the parts connect daily.
- For a big task, first make a minimal working version, then improve it.
- A task is done when it works in the overall project and another participant checked it.
- We plan about 4–5 hours of concrete tasks per person per day. The rest is left for discussions and fixes.

## If we don't make it

| Problem | What we do |
| --- | --- |
| Not all counters available | Show the available ones and explicitly label the missing. Don't substitute invented values. |
| No hardware counters at all | First look for an available Linux machine. In the meantime keep the launch, the TUI, and execution time. Without hardware data we don't promise cache diagnosis. |
| We don't make extra metrics | Keep time, cycles, instructions, and cache misses. |
| We don't make the explanations | Keep short metric descriptions and one hint for the matrix demo. |
| We don't improve the interface | Keep one launch screen and one result screen. |
| The demo breaks before the defense | Show the saved result with a caption and the backup video. |

## What we show at the defense

1. Problem: a program is slow, a developer needs data to find the cause.
2. Architecture: the Python TUI calls the C++ runner, which runs the program and collects metrics.
3. Demo: we launch a prepared program from the TUI.
4. Result: we show time, metrics, explanations, and the saved JSON.
5. Limitations and evolution: currently a simple Linux scenario is supported; next we can add more metrics and analysis of locks and allocations.

## Development links

- [perf_event_open — Linux man-pages](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
- [sched_setaffinity — Linux man-pages](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html)