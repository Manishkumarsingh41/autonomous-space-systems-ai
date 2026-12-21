# Satellite Constellation Optimizer

Manish Kumar Singh

I wanted to see how few satellites are needed to cover most of the Earth. This notebook simulates a simple constellation, measures its coverage, then uses a genetic algorithm to find a better design with fewer satellites.

It only uses numpy and matplotlib.

Kaggle notebook: https://www.kaggle.com/code/msrajputt4102/satellite-constellation-optimizer

## How it works

Satellites are spread evenly across a few orbital planes and move in circular orbits. The ground is split into a grid of points. A point is covered when at least one satellite is high enough above it.

The genetic algorithm searches over altitude, inclination, number of planes and satellites per plane. The score rewards coverage and gives a small penalty for every extra satellite.

## Result

On Kaggle, the starting design had 60 satellites and covered 72 percent. The optimized design covered 99.96 percent with 49 satellites.

| Design | Altitude km | Inclination | Planes | Sats per plane | Total sats | Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | 550 | 53.0 | 6 | 10 | 60 | 72.00 % |
| Optimized | 1381 | 59.8 | 7 | 7 | 49 | 99.96 % |

## Run it

Upload the notebook on Kaggle or run it locally with numpy and matplotlib installed. Run all cells in order. It finishes in under a minute.

## Next

Add Earth rotation. Check the worst case gap, not just the average. Later, try reinforcement learning for the same search and compare it with the genetic algorithm, similar to my rocket landing project.
