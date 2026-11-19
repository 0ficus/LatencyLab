# "Code hot spots" screen

Screenshots of the real Textual interface from PR #5. **All numbers are synthetic
test data to demonstrate the interface, not CPU/cache-miss measurements.**
This note is also in the header of each image.
The source snippet is read from `src/demos/matrix.cpp`.

## CPU, 120×40

Top-5 places, function, file, and five source lines with the selected line highlighted.

![CPU: interface demo on test data](cpu-120x40.png)

## Cache misses, 120×40

A separate mode with a warning about the approximate attribution of the event to a line.

![Cache misses: interface demo on test data](cache-120x40.png)

## Small terminal, 80×24

The selected line is visible; the table and the result area support scrolling.

![80×24 terminal: interface demo on test data](cpu-80x24.png)

## Reproducing

In the project root with Python dependencies installed:

```bash
PYTHONPATH=. python3 docs/screenshots/hotspots/capture.py
```

The script opens the app via Textual Pilot, substitutes an explicit test
fixture at the profiler boundary, and saves SVG. The binary and perf are not launched.
PNGs are rendered from SVG via Sharp with density=100. Readability of both terminal
sizes was checked before publishing. There are no application code changes for the capture.