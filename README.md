# Hierarchical Reinforcement Learning in Taxi

A coursework experiment on temporal abstraction in Gymnasium’s Taxi-v3. The notebook compares a hand-selected sequence of learned options, semi-Markov Q-learning over options, and intra-option Q-learning with and without state compression.

![Saved notebook plot comparing reward in the options baseline and SMDP runs](assets/readme/taxi-options-reward.png)

## Problem and methods

Taxi-v3 has 500 discrete states encoding taxi position, passenger location, and destination. Its six primitive actions are four moves, pickup, and drop-off. Options learn navigation toward designated locations, while the higher-level policy chooses which option to execute. The notebook uses epsilon-greedy tabular updates and shapes option-level rewards on reaching a subgoal. The SMDP update discounts the continuation value by the number of primitive steps elapsed. The intra-option updates compare a compressed high-level representation against the full environment state.

## Saved training results

| Notebook experiment | Successful training episodes |
|---|---:|
| Deterministic choice of learned options | 1,482 / 1,500 (98.80%) |
| SMDP option selection | 1,484 / 1,500 (98.93%) |
| Intra-option Q-learning, compressed state | 1,479 / 1,500 (98.60%) |
| Intra-option Q-learning, full state | 1,447 / 1,500 (96.47%) |

These counts describe saved training runs. A held-out, multi-seed evaluation would be needed to compare generalization and sample efficiency. Taxi is a discrete benchmark for studying control structure.

## Files and usage

- [Experiment notebook](ae23b102_GPA4/GPA_4.ipynb) — environment setup, training, policy visualizations, and rollout export.
- [Course report](ae23b102_GPA4/ae23b102_GPA4_report.pdf) — accompanying report.
- [Evaluation recording](ae23b102_GPA4/taxi_eval.mp4) · [Taxi rollout](ae23b102_GPA4/taxi_run.mp4)

Open the notebook in Jupyter and run cells in order. The code imports Gymnasium, NumPy, Matplotlib, Seaborn, and IPython. Rendering and MP4 export additionally use ImageIO and a working video backend. Use a Gymnasium release that exposes Taxi-v3. Package versions and an end-to-end rerun remain unverified.
