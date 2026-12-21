# Autonomous Rocket Landing AI

Reinforcement learning agents that learn to land a simulated rocket upright on a pad, built by Manish Kumar Singh.

A custom Gymnasium environment models a 12 m rocket with main engine throttle, gimbal steering and RCS thrusters, wind and gusts, fuel limits and strict landing criteria for position, velocity, tilt and angular rate. Agents observe position, velocity, orientation and remaining fuel, and act through throttle, gimbal and RCS controls.

## Experiments

| Experiment | Method | Result |
|---|---|---|
| A | Random agent | 0.0% success on 200 test episodes |
| B | PPO, baseline reward, 3 seeds, 800k steps each | 55.2% success |
| C | PPO, improved reward shaping, 3 seeds, 800k steps each | 100.0% success |
| S | SAC, improved reward, 1 seed, 150k steps | 99.0% success |
| Reference | Hand tuned PD controller | 97.5% success |

## Final agent

The selected final agent is C_ppo_improved_seed1, chosen by highest validation success rate. On 200 unseen test episodes it achieved 100.0% landing success, mean landing error 0.74 m, mean touchdown vertical speed 0.61 m/s and mean fuel use 36.0% of capacity.

Reward engineering was the decisive factor. The improved reward reached 90% validation success in a median of 200,000 steps across all 3 seeds, while the baseline reward needed 600,000 steps and only 1 of 3 runs reached that level.

## Repository contents

- `rocket-simulation-ai.ipynb` full simulation, training, evaluation and robustness notebook
- `project_configuration.json` environment physics, scenarios, landing criteria and training configuration
- `results/` training, evaluation, robustness and validation data with the full results summary
- `checkpoints/` per run training logs, evaluation logs and best scores for every seed

## Tech stack

Python, PyTorch, Gymnasium, Stable Baselines3, NumPy, Pandas, Matplotlib.

## Run it

Install the dependencies in `requirements.txt`, then open `rocket-simulation-ai.ipynb` and run the cells in order. Training configuration, seeds and evaluation protocol are defined inside the notebook and in `project_configuration.json`.
