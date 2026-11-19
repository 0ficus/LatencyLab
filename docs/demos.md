# Ready-made demos

After the CMake build, pick a demo from the list above the command line in the TUI.
Selecting only fills the command: the size and repetition count can be changed manually.
CPU and sample are kept.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 2
python3 -m tui --demo matrix-rows --sample 3
```

## Commands for the TUI field

From the repository root:

| Demo | Command |
| --- | --- |
| Array sequential | `./build/demo_array 32 8 sequential` |
| Array with stride 64 elements | `./build/demo_array 32 8 strided` |
| Binary search | `./build/demo_binary_search 1048576 200000` |
| Matrix multiplication by rows | `./build/demo_matrix 256 3 rows` |
| Matrix multiplication by columns | `./build/demo_matrix 256 3 columns` |

You can select a demo when starting the TUI: `--demo array-sequential`, `--demo array-strided`, `--demo binary-search`, `--demo matrix-rows`, or `--demo matrix-columns`. The old flag `--demo` without a name keeps opening the previous `demo_target`.

## Array

```text
demo_array [size_MB=32] [passes=8] [sequential|strided]
```

`size_MB` is given in MiB (1024 × 1024 bytes), elements are `uint64_t`. The sequential variant reads the array left to right. The large-stride variant first reads elements 0, 64, 128 and so on, then 1, 65, 129, and so on. Both traverse the whole array once per pass.

Parameters: size 1–512 MiB, passes 1–10000. One element changes between passes so repetitions depend on new inputs. With equal size and pass count, both orders give the same checksum.

## Binary search

```text
demo_binary_search [elements=1048576] [queries=200000]
```

A sorted array of even numbers is created. The program runs queries with a fixed seed=42; some values are present, some are absent. The number of found values `hits` and the checksum of found indices are printed to stdout. The result is reproducible between identical runs.

Parameters: 1–67108864 elements and 1–100000000 queries. This is an in-memory search, not file work.

## Matrix multiplication

```text
demo_matrix [size=256] [passes=3] [rows|columns]
```

Both variants compute the product `C = A × B` for square integer matrices stored by rows:

- `rows`: loop order `i → k → j`. The inner loop reads a row of B and updates a row of C.
- `columns`: order `i → j → k`. The inner loop reads a column of B with stride equal to the row length.

Parameters: matrix side 1–1024 and multiplications 1–100. At the start of each pass C is zeroed, and one element of A changes identically in both variants. With equal parameters, the final checksums match.

For a larger task you can set, for example, `512 3 rows` or `512 3 columns`. Increase the TUI timeout via `--timeout 30` if needed.

## How to read the results

`passes` is the number of passes or multiplications inside one process. `sample` is the number of separate runs of this process from the TUI. For binary search the work amount is set by `queries`.

The runner measures the whole run: memory allocation and initialization, the algorithm, checksum computation, and output. A time change can depend on caches, vectorization, and other CPU and compiler specifics. A specific speedup is not promised.

Each demo runs separately. There is no automatic A/B comparison. If the PMU is unavailable, time and resource metrics are visible and hardware metrics stay unavailable.

Every binary has `--help`. Checksums and found-value counts are checked by the `demos_correctness` test: for search it uses Python bisect, for matrices an independent product computation on small inputs.