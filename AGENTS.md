# Compiler Optimisation using AI

This BSc dissertation project searches GNU C++ compiler flags for one C++ workload at a time. It compares random search, a genetic algorithm, and Gaussian-process search using measured execution time. The checked-in workloads and run scripts are the baseline for future changes.

## Start here

- [`flag_controller.py`](flag_controller.py) is the CLI entry point. It loads the search space, chooses an optimiser, exports the winning flags, and compares them with a reference. [`helpers/cli_arguments.py`](helpers/cli_arguments.py) defines the CLI defaults.
- [Flag validation and timing](core/AGENTS.md) covers the scoring pipeline. [Flag files and readers](reader/AGENTS.md) covers the search space and O3 reference.
- [Search methods](optimisers/AGENTS.md) covers candidate selection, evaluation budgets, and how winners are tracked.
- [Experiment scripts](run/AGENTS.md) describes the dissertation recipes. [C++ workloads](test_cases/AGENTS.md) explains what each benchmark exercises.

## Local checks

Run from the repository root. The CLI resolves its default flag files relative to the working directory. The [setup file](setup/personal_project_environment.yml) targets Linux x86-64 with Python 3.12 and GCC 13.2. Use a Linux checkout or keep Bash scripts LF when running under WSL. See the [README](README.MD) for setup and CLI options.

```sh
bash setup/install.sh
conda activate PersonalProject
python flag_controller.py --help
python flag_controller.py -i test_cases/TestCountdown.cpp -m random -n 1
```

The last command exercises a fixed-budget run, writes `flags_dump.txt`, and prints a comparison. Run one CLI instance per checkout because timing uses shared executable names. For Python syntax only, run `python -m compileall -q flag_controller.py core exporter helpers optimisers reader`. There is no checked-in automated test suite.
