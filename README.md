# RL Assignment 2: Warehouse Robot (MDP and Dynamic Programming)

Course: GOOP 3210, Reinforcement Learning for Big Data  
Student ID: 240800

## About
A robot works in a 6x6 warehouse with a slippery floor. It has to pick up a package and deliver it without entering hazard cells. The problem is solved as a Markov Decision Process.

## What is inside
- Transition model of the environment
- Iterative policy evaluation, policy iteration and value iteration (from scratch)
- Gamma experiments and Monte Carlo verification
- Validation on FrozenLake 8x8
- Pygame demo of the robot

## My configuration
N = 6, obstacles = 7, hazards = 2, SLIP = 0.2, gamma = 0.95, hazard reward = -30

## How to run
```
pip install numpy matplotlib pandas gymnasium pygame
```
Open `RL_Assignment2.ipynb` in VS Code and press **Run All**.

## Main results
| Method | Sweeps | V(start) |
|---|---|---|
| Random policy evaluation | 276 | -56.70 |
| Policy iteration | 1057 | -12.23 |
| Value iteration | 59 | -12.23 |

With the optimal policy the success rate is about 64%. On FrozenLake it is 86.7%.

## AI tools
Claude was used for help with code and text.
