# bluesky-rl-metrics

Code accompanying the paper *Reinforcement Learning Based Air Traffic Control: A Reproducible, Certifiable Approach*, SESAR Innovation Days 2026.

## About

The paper studies reinforcement learning (RL) as a decision-support tool for air traffic controllers (ATCOs) supervising a randomized sector. We port the graph-based approach of Dalmau and Allard (2020), a message passing neural network policy trained with Proximal Policy Optimization (PPO), to the open-source [BlueSky](https://github.com/TUDelft-CNS-ATM/bluesky) simulator: the agent supervises a sector and proposes heading and speed advisories to keep aircraft separated. We also propose a certification-aware evaluation protocol that repeats training over many seeds, reports bootstrapped confidence intervals, and adds risk-sensitive metrics (CVaR) and performance profiles to show the worst-case behaviour not visible in mean-score reporting.

## Code availability

The code (environment, policy and training, evaluation pipeline) will be made available after publication of the paper.
