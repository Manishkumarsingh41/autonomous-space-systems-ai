# Autonomous Space Systems AI

Manish Kumar Singh

This repo brings two of my projects together. One designs a satellite network. The other teaches a rocket to land on its own.

The idea is simple. First, place satellites so most of the Earth stays covered. Then use that coverage to help a rocket know where it is while it lands.

## Part 1. Satellite constellation

Folder: `satellite-constellation`

I simulate satellites in circular orbits and measure how much of the ground they cover. A genetic algorithm then searches for a design with better coverage and fewer satellites.

Result on Kaggle: the starting design used 60 satellites and covered 72 percent. The optimized design covered 99.96 percent with 49 satellites.

Kaggle notebook: https://www.kaggle.com/code/msrajputt4102/satellite-constellation-optimizer

## Part 2. Rocket landing

Folder: `rocket-landing`

I built a small rocket simulator and trained reinforcement learning agents to land upright on a pad. I compared PPO and SAC, and also a hand tuned PD controller.

Result: the best PPO agent landed in all 200 test episodes, with a mean landing error of 0.74 metres.

## How they connect

Notebook: `connection.ipynb`

A landing rocket needs a good position estimate. Satellites overhead can give that. In the connection notebook, I check how many satellites can see the landing site during a descent, and how the position error changes when those updates are available or missing.

It is a small simulation, not a full guidance system. It shows the link between the two parts in a simple way.

## Run it

The satellite notebook only needs numpy and matplotlib. The connection notebook needs the same. The rocket notebook needs the packages in `rocket-landing/requirements.txt`.

Run each notebook from top to bottom.

## Next

Add Earth rotation to the constellation model. Feed real coverage timing into the landing simulation. Then compare a learned guidance policy with and without satellite updates.
