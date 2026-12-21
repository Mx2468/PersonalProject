# C++ benchmark workloads

The [batch scripts](../run/AGENTS.md) pick up every top-level `.cpp` here. Each has its own `main`, compiles on its own, and runs without arguments in the harness. Keep the checked-in workloads and embedded inputs as the experiment baseline.

| Workload | What it measures |
| --- | --- |
| [Fannkuch](BenchmarksGame-fannkuchredux5.cpp) | Permutations and prefix reversals. Prints a checksum and maximum flip count. Used for the budget sweeps. |
| [N-body](BenchmarksGame-nbody3.cpp) | Five-body simulation with x86 SSE intrinsics. Prints start and end energy. |
| [Sudoku](BreadthFSSudoku.cpp) and [Countdown](TestCountdown.cpp) | Breadth-first board search and recursive arithmetic search. Each has built-in cases with a failure exit code. |
| [Donut](donut.cpp) | ASCII rendering with trigonometry. Its legacy `main` relies on the harness's `-fpermissive`. |
| [Prime sieves](primes.cpp) and [parallel variant](primes2.cpp) | Roughly five seconds of sieve throughput. The parallel variant uses hardware concurrency by default. |

[`include/`](include/) holds workload-local search and puzzle code. Sudoku uses `Sudoku.h` and `BreadthFirstSearch.h`. Countdown uses `Countdown.h`.

The [benchmarker](../core/AGENTS.md) hides stdout and scores process elapsed time. For workload changes, compile and run the affected workload directly to check its output and exit status. Elapsed time alone can miss throughput gains in the prime sieves, and `primes2.cpp` returns the prime count on success.

With the pinned GCC 13.2 environment, `primes2.cpp` needs `-pthread` to link. The harness does not supply it.
