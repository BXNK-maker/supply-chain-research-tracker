---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Minimax-Optimal Average-Reward RL via $\\lambda$-Targeted Q-Learning"
description: "This paper studies finite-sample reinforcement learning in average-reward Markov decision processes (AMDPs) and proposes $\\lambda$-targeted Q-learning to overcome the non-contractiveness of the average-reward Bellman operator. By iteratively adjusting the rewards of an auxiliary discounted MDP, the method avoids approximation bias while achieving sharp sample complexity bounds for both synchronous and asynchronous settings. Furthermore, by incorporating variance reduction, the authors develop an algorithm that matches the minimax lower bound in estimating the optimal relative Q-function."
resource: "https://arxiv.org/abs/2612.46828"
tags:
  - "reinforcement-learning"
  - "inventory-management"
timestamp: "2027-01-02T11:55:51Z"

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
    description: "An algorithmic framework for average-reward reinforcement learning that iteratively adjusts rewards of an auxiliary discounted MDP to achieve sharp finite-sample guarantees."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:55:51Z"
created_at: "2027-01-02T11:55:51Z"
---

# Minimax-Optimal Average-Reward RL via $\lambda$-Targeted Q-Learning

**Authors**: Zijun Chen, Shengbo Wang, Zaiwei Chen, Nian Si
**Date**: 2026-12-29
**Paper ID**: [openalex:2612.46828](https://arxiv.org/abs/2612.46828)

## Summary

This paper studies finite-sample reinforcement learning in average-reward Markov decision processes (AMDPs) and proposes $\lambda$-targeted Q-learning to overcome the non-contractiveness of the average-reward Bellman operator. By iteratively adjusting the rewards of an auxiliary discounted MDP, the method avoids approximation bias while achieving sharp sample complexity bounds for both synchronous and asynchronous settings. Furthermore, by incorporating variance reduction, the authors develop an algorithm that matches the minimax lower bound in estimating the optimal relative Q-function.

## Key Contributions

- Established sample complexity upper bounds of $\widetilde{O}(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^4\varepsilon^{-2})$ and $\widetilde{O}(t_{\mathrm{avg}}^4μ_\wedge^{-1}\varepsilon^{-2}+t_{\mathrm{avg}}t_{\mathrm{mix}}(P_{π_b})μ_{\wedge}^{-1})$ for synchronous and asynchronous $\lambda$-targeted Q-learning under the unichain assumption.
- Proposed a variance-reduced variant of $\lambda$-targeted Q-learning that matches the minimax lower bound of $\widetildeΘ(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^{3}\varepsilon^{-2})$ in estimating the optimal relative Q-function $Q^*$.
- Addressed the non-contractiveness of the average-reward Bellman operator in the span seminorm via $\lambda$-targeting, eliminating approximation bias while restoring contraction.
- Validated theoretical findings through numerical experiments in an inventory management setting.

## Key Concepts

- [[lambda-targeted-q-learning]]: An algorithmic framework for average-reward reinforcement learning that iteratively adjusts rewards of an auxiliary discounted MDP to achieve sharp finite-sample guarantees.

## Archivist Review

Approved lambda-targeted-q-learning as a highly novel and reusable algorithmic mechanism for average-reward reinforcement learning. No datasets or open questions met the stringent threshold for standalone vault notes.

### Approved Concepts
- λ-Targeted Q-Learning: Introduces a novel targeting technique for average-reward MDPs to overcome the lack of contraction of the average-reward Bellman operator without introducing approximation bias.

## Links

- [Abstract](https://arxiv.org/abs/2612.46828)
- [PDF](https://arxiv.org/pdf/2612.46828)

