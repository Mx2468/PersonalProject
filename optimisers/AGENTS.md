# Search methods

[`FlagOptimiser`](optimiser.py) defines fixed-budget and interruptible search. Each method scores flag choices in seconds through the [same benchmarker](../core/AGENTS.md). The CLI can supply the checked-in O3 configuration as a starting choice.

| Method | How it searches |
| --- | --- |
| [Random](random_search.py) | The baseline. Draws and scores one fresh sample per step, after scoring the seed if supplied. |
| [Genetic](genetic_algoritm.py) | Scores a population, retains elite candidates, adds fresh samples, and fills the next generation by selecting, crossing, and mutating parents. See [population and mutation settings](config/genetic_algorithm_config.py). |
| [Gaussian](gaussian_process.py) | Converts flag choices to ordered `skopt` dimensions, feeds back measured times, and uses them to propose new choices. See [initial sampling and acquisition settings](config/gaussian_process_config.py). |

## Pitfalls

- Step counts are method-specific. Initial evaluations fall outside the reported state counts. Genetic search scores the initial population again in the first generation and leaves the final offspring unscored.
- The inherited `get_fastest_flags()` returns the current flags. Genetic overrides it. The CLI uses that accessor for Ctrl-C export, so the flags can differ from the best measured choice.
- Genetic crossover slices dictionary order and the final parent overwrites shared keys. Gaussian setup mutates the caller's domain map, and its winning vector can be validated differently from the candidate that was timed.

For search changes, use a benchmark stand-in with known scores to check evaluation counts and the returned winner. Follow with a small fixed-budget CLI run for the affected method.
