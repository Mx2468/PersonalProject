# Flag validation and benchmarking

[`Flags`](flags.py) holds the catalogue of flag names, domains, and defaults. Search methods pass candidates around as dictionaries from flag names to boolean, integer, or string choices. See the [reader guide](../reader/AGENTS.md) for the input files.

[`validation.py`](validation.py) applies GCC compatibility rules before [`create_flag_string`](../helpers/helpers.py) renders a candidate. Boolean choices render as `-f…` or `-fno-…` (disabled live patching is omitted). Other choices render as `name=value`. The [exporter](../exporter/flag_choices.py) overwrites its output with the same command-line string.

[`Benchmarker.parallel_benchmark_flags`](benchmarking.py) compiles one executable per repetition using `g++ -w -fpermissive`, then runs those copies concurrently and averages their elapsed execution time. Compilation happens outside the timer. Comparisons use the same path and report percentage improvement, with positive values meaning faster than the reference.

## Pitfalls

- Validation edits its input, assumes several catalogue keys exist, and randomly replaces out-of-range LTO compression levels. Revalidating a proposal can score a different command. Keep the exact measured flags with their time.
- The benchmarker suppresses workload stdout and ignores process exit codes. A failed compile or run can look fast. Check workload-specific success signals before trusting a timing.
- The CLI assigns `--num-code-runs` after the benchmark defaults have captured three repetitions. The normal CLI timing path still uses three. Numbered executables are shared within the checkout and concurrent runs can collide.
