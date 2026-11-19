# Demo runs, 10 November 2026

Five demos were run through the real Python TUI, the C++ runner, and MetricsCollector.
For each, 5 successful runs were performed on logical CPU 0 — 25 runs in total.
Source code version: 0e0379d.

Environment: a Linux container inside a VM on macOS, aarch64, Python 3.12.13, Textual 8.2.8.
Details: [environment.json](environment.json).

Time and resource counters were measured for real.

Time includes process startup, initialization, the algorithm, the checksum, and output.
The CPU is not reserved exclusively for the test. This is an illustration of the prototype
working in the given environment.

## Results

| Demo and PNG | Mean, ms | Min, ms | Max, ms | Raw summary |
| --- | ---: | ---: | ---: | --- |
| [Array: sequential traversal](01-array-sequential.png) | 20.62 | 19.36 | 25.09 | [JSON](data/array-sequential/series-2026-11-10-211316-d7d8a2.json) |
| [Array: large-stride traversal](02-array-strided.png) | 84.62 | 78.09 | 89.25 | [JSON](data/array-strided/series-2026-11-10-211317-fb771d.json) |
| [Binary search](03-binary-search.png) | 39.20 | 37.14 | 45.73 | [JSON](data/binary-search/series-2026-11-10-211318-6436b3.json) |
| [Matrix multiplication: by rows (ikj)](04-matrix-rows.png) | 23.55 | 21.85 | 29.91 | [JSON](data/matrix-rows/series-2026-11-10-211318-160995.json) |
| [Matrix multiplication: by columns (ijk)](05-matrix-columns.png) | 40.62 | 39.52 | 44.64 | [JSON](data/matrix-columns/series-2026-11-10-211319-3c4cfa.json) |

The checksums of the two array traversals matched. The checksums of the two matrix
multiplications also matched.

[Combined results](results.json), [report captions](captions.txt). The PNGs are 3550 × 2247;
SVG versions are alongside. All raw runs and summaries are saved under data/.

Screenshots were exported from the real Textual screen after the processes completed.
PNGs were produced by rendering the SVG; the values were not edited.

## Screenshots

### Array: sequential traversal

Command: `/workspace/build/demo_array 32 8 sequential`.

![Array: sequential traversal](01-array-sequential.png)

[SVG](01-array-sequential.svg) · [Summary JSON](data/array-sequential/series-2026-11-10-211316-d7d8a2.json)

### Array: large-stride traversal

Command: `/workspace/build/demo_array 32 8 strided`.

![Array: large-stride traversal](02-array-strided.png)

[SVG](02-array-strided.svg) · [Summary JSON](data/array-strided/series-2026-11-10-211317-fb771d.json)

### Binary search

Command: `/workspace/build/demo_binary_search 1048576 200000`.

![Binary search](03-binary-search.png)

[SVG](03-binary-search.svg) · [Summary JSON](data/binary-search/series-2026-11-10-211318-6436b3.json)

### Matrix multiplication: by rows (ikj)

Command: `/workspace/build/demo_matrix 256 3 rows`.

![Matrix multiplication: by rows (ikj)](04-matrix-rows.png)

[SVG](04-matrix-rows.svg) · [Summary JSON](data/matrix-rows/series-2026-11-10-211318-160995.json)

### Matrix multiplication: by columns (ijk)

Command: `/workspace/build/demo_matrix 256 3 columns`.

![Matrix multiplication: by columns (ijk)](05-matrix-columns.png)

[SVG](05-matrix-columns.svg) · [Summary JSON](data/matrix-columns/series-2026-11-10-211319-3c4cfa.json)