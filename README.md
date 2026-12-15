# DRL-CartPole-Project

**The Curious CartPole: Mastering Balance with Q-Learning**
Deep Reinforcement Learning using a Deep Q-Network (DQN) on Gymnasium's `CartPole-v1`.

Course: Computational Cognitive Science – Fall 2026 – Prof. Alaa E. Abdel-Hakim

## Overview

An agent must keep a pole balanced on a moving cart for up to 500 time steps by pushing the cart left (0) or right (1).
The state is 4 continuous variables (cart position, cart velocity, pole angle, pole angular velocity).
We implement a DQN with **experience replay**, a **target network** and **ε-greedy exploration**, then analyse the learning curves,
the learned policy, and the effect of hyperparameters and architectures. We also relate the method to cognitive science
(dopamine = TD error, replay = memory consolidation, exploration vs. habit).

## Repository structure

```
DRL-CartPole-Project/
├── README.md
├── requirements.txt
├── notebooks/
│   └── DRL_CartPole_Project.ipynb   # full project notebook
├── src/                             # Python modules (ReplayBuffer, DQN, training)
├── results/                         # plots, GIFs, saved models
└── report/                          # report sections and final report (PDF)
```

## Installation

```bash
git clone https://github.com/salmayasserali51/DRL-CartPole-Project.git
cd DRL-CartPole-Project
pip install -r requirements.txt
jupyter notebook notebooks/DRL_CartPole_Project.ipynb
```

The notebook also runs on Google Colab (the first cell installs the dependencies).

## Project stages

- [x] Stage 1 – Environment setup and random-agent baseline
- [ ] Stage 2 – Replay buffer and Q-network
- [ ] Stage 3 – Complete DQN (Bellman update, target network, validation)
- [ ] Stage 4 – Visualisation and analysis
- [ ] Stage 5 – Hyperparameter and architecture experiments
- [ ] Final report

## Stage 1 results (random agent, 100 episodes, seed 42)

| Metric | Value |
|---|---|
| Mean reward | 22.99 |
| Median reward | 19 |
| Min / Max | 8 / 73 |

A random policy keeps the pole up for only ~23 of the 500 possible steps. This is the baseline the trained DQN must beat.

## Team

| Member | Responsibility |
|---|---|
| Person 1 (Salma) | Environment, introduction, exploration-vs-exploitation analysis, repository and README |
| Person 2 | _to be filled_ |
| Person 3 | _to be filled_ |
| Person 4 | _to be filled_ |

## Requirements

Python 3.10+, Gymnasium, NumPy, Matplotlib, PyTorch.
