# Dissertation experiment scripts

Run these Bash scripts from the repository root with the `PersonalProject` Conda environment installed. The [root guide](../AGENTS.md) covers setup. The three batch scripts run each [workload](../test_cases/AGENTS.md) with all three search methods. The varied-step scripts run one method against Fannkuch.

| Recipe | Search seed → comparison reference | Requested steps (random / genetic / Gaussian) |
| --- | --- | --- |
| [1000-step batch](1000StepO0startO3finish.sh) | No seed → O3 snapshot | 1000 / 100 / 1000 |
| [200-step O0 batch](200StepO0startO0finish.sh) | No seed → `-O0` | 200 / 20 / 200 |
| [200-step O3 batch](200StepO3startO3finish.sh) | O3 snapshot → O3 snapshot | 200 / 20 / 200 |
| Fannkuch sweeps ([random](VariedStepsO3startO3finishRandom.sh), [genetic](VariedStepsO3startO3finishGenetic.sh), [Gaussian](VariedStepsO3startO3finishGaussian.sh)) | O3 snapshot → O3 snapshot | 250–1000 / 25–100 / 250–1000 in four increments |

## Reading results

- These are requested steps. Genetic steps score a whole population, while random and Gaussian steps score one candidate. Initial evaluations add work outside those budgets.
- Scripts request five timing repetitions, but the CLI currently uses three. The O3 reference is reconstructed from the [checked-in flag files](../reader/AGENTS.md). An “O0 start” in a script name means no seed.
- Each invocation overwrites `flags_dump.txt` and appends method, steps, and percentage to `runlog.log`. The log omits workload and reference, and the batch loops can continue after a failed invocation. Keep workload and command context when collecting results.

For script edits, run `bash -n run/<script>.sh` and try one small fixed-budget CLI run before launching a batch.
