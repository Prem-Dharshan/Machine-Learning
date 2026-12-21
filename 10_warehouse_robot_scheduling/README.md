# Warehouse robot scheduling (RMFS)

A study package on robotic mobile fulfilment systems: ant colony optimisation finds a short route through the shelves, and a PPO agent (Stable-Baselines3) is trained per robot in a small Gym environment, on toy order, shelf and robot tables. It follows the approach of the paper included here.

## Notes

- `RMFS.py` is a Colab export: its first line is `!pip install deap stable-baselines3[extra] gym`, which is notebook syntax. Run it in Colab or Jupyter, or remove that line and install the packages first.
- `AntColony.pick_move` multiplies by `alpha` and `beta` instead of raising pheromone and inverse distance to those powers, so with the defaults (1, 1) they have no effect.
- The Gym environment never sets `done = True`, and each test run stops after 100 steps. Orders are assigned to robots at random, and the per-order route plots pick shelves at random (marked in the code as a placeholder).
- It uses the old `gym` API; current Stable-Baselines3 (2.x) expects `gymnasium`, so an older Stable-Baselines3 (1.x) may be needed.
- The abstract, notes and references for the package were Google Docs and are not included.

## Files

- [`RMFS.py`](RMFS.py): Colab export: ant colony optimisation, a Gym warehouse environment, PPO training per robot, route plots

## Data

- [`orders.csv`](orders.csv): orders: item count, priority, time
- [`Shelves.csv`](Shelves.csv): shelves: location and items
- [`robots.csv`](robots.csv): robots: location, status, speed, task

## Documents

- [`paper.pdf`](paper.pdf): Zhu, Wang and Wang, *Optimizing Robotic Mobile Fulfillment Systems for Order Picking Based on Deep Reinforcement Learning*, Sensors 24(14):4713, 2024, [doi:10.3390/s24144713](https://doi.org/10.3390/s24144713) (CC BY 4.0)

## Run

- `python RMFS.py` from this folder after removing the `!pip` line, or upload it with the CSVs to Colab. Not run here (no Python ML packages on this machine).
