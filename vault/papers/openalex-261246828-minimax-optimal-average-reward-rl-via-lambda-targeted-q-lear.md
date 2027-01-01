---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Minimax-Optimal Average-Reward RL via $\\lambda$-Targeted Q-Learning"
description: "This paper investigates finite-sample guarantees for Q-learning in average-reward Markov decision processes (AMDPs) by addressing the lack of contraction of the average-reward Bellman operator in the span seminorm. The authors propose $\\lambda$-targeted Q-learning, which iteratively adjusts the rewards of an auxiliary discounted MDP while fixing the discount factor, thereby bypassing approximation bias. Under the unichain assumption, they establish sample complexity upper bounds for both synchronous and asynchronous settings and introduce a variance-reduced algorithm matching the minimax lower bound for estimating the optimal relative Q-function."
resource: "https://arxiv.org/abs/2612.46828"
tags:
  - "reinforcement-learning"
  - "inventory-management"
timestamp: "2027-01-01T13:23:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zijun Chen"
  - literal: "Shengbo Wang"
  - literal: "Zaiwei Chen"
  - literal: "Nian Si"
issued:
  date-parts:
    - [2026, 12, 29]

# Domain-specific custom fields
paper_id: "2612.46828"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "lambda-targeted-q-learning"
    description: "A reinforcement learning algorithm that iteratively adjusts the rewards of an auxiliary discounted MDP with a fixed discount factor to solve average-reward Markov decision processes."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:23:25Z"
created_at: "2027-01-01T13:23:25Z"
---

# Minimax-Optimal Average-Reward RL via $\lambda$-Targeted Q-Learning

**Authors**: Zijun Chen, Shengbo Wang, Zaiwei Chen, Nian Si
**Date**: 2026-12-29
**Paper ID**: [openalex:2612.46828](https://arxiv.org/abs/2612.46828)

## Summary

This paper investigates finite-sample guarantees for Q-learning in average-reward Markov decision processes (AMDPs) by addressing the lack of contraction of the average-reward Bellman operator in the span seminorm. The authors propose $\lambda$-targeted Q-learning, which iteratively adjusts the rewards of an auxiliary discounted MDP while fixing the discount factor, thereby bypassing approximation bias. Under the unichain assumption, they establish sample complexity upper bounds for both synchronous and asynchronous settings and introduce a variance-reduced algorithm matching the minimax lower bound for estimating the optimal relative Q-function.

## Key Contributions

- Introduces $\lambda$-targeted Q-learning, which iteratively adjusts rewards in an auxiliary discounted MDP to eliminate approximation bias while maintaining contraction.
- Establishes sample complexity upper bounds of $\widetilde{O}(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^4\varepsilon^{-2})$ and $\widetilde{O}(t_{\mathrm{avg}}^4μ_\wedge^{-1}\varepsilon^{-2}+t_{\mathrm{avg}}t_{\mathrm{mix}}(P_{π_b})μ_{\wedge}^{-1})$ for synchronous and asynchronous settings under the unichain assumption.
- Proposes a variance-reduced algorithm that matches the minimax lower bound of $\widetilde{\Theta}(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^{3}\varepsilon^{-2})$ for estimating the relative $Q$-function in average-reward MDPs.

## Key Concepts

- [[lambda-targeted-q-learning]]: A reinforcement learning algorithm that iteratively adjusts the rewards of an auxiliary discounted MDP with a fixed discount factor to solve average-reward Markov decision processes.

## Archivist Review

Approved the central methodological contribution 'lambda-targeted-q-learning', which is already represented in the existing vault list and serves as the core algorithmic technique for minimax-optimal average-reward RL. No new datasets met the strict criteria for standalone archival.

### Approved Concepts
- $\lambda$-Targeted Q-Learning: Core methodological mechanism proposed to establish sharp finite-sample guarantees and minimax-optimal sample complexity for average-reward reinforcement learning without incurring approximation bias.

## Links

- [Abstract](https://arxiv.org/abs/2612.46828)
- [PDF](https://arxiv.org/pdf/2612.46828)

