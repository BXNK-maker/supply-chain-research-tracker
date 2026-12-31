---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Minimax-Optimal Average-Reward RL via $\\lambda$-Targeted Q-Learning"
description: "This paper studies finite-sample guarantees for Q-learning in average-reward Markov decision processes by introducing $\\lambda$-targeting, an approach that iteratively adjusts the rewards of an auxiliary discounted MDP. The authors establish sample complexity upper bounds for both synchronous and asynchronous settings under the unichain assumption. Furthermore, by incorporating variance reduction, they propose an algorithm that achieves the minimax lower bound for estimating the optimal relative Q-function."
resource: "https://arxiv.org/abs/2612.46828"
tags:
  - "reinforcement-learning"
  - "inventory-management"
timestamp: "2026-12-31T12:53:56Z"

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
    description: "An algorithmic technique for average-reward reinforcement learning that iteratively adjusts rewards of an auxiliary discounted MDP to achieve minimax-optimal sample complexity."
datasets:
  []
open_questions:
  - name: "lambda-targeting-weakly-communicating-and-function-approximation"
    description: "Extend the lambda-targeting framework to average-reward reinforcement learning under weaker assumptions, such as the weakly communicating assumption where the optimal relative Q-function may no longer be unique up to a constant shift, and develop lambda-targeted Q-learning with function approximation to accommodate large or continuous state spaces while addressing the instability associated with bootstrapping, off-policy learning, and function approximation."
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:53:56Z"
created_at: "2026-12-31T12:53:56Z"
---

# Minimax-Optimal Average-Reward RL via $\lambda$-Targeted Q-Learning

**Authors**: Zijun Chen, Shengbo Wang, Zaiwei Chen, Nian Si
**Date**: 2026-12-29
**Paper ID**: [openalex:2612.46828](https://arxiv.org/abs/2612.46828)

## Summary

This paper studies finite-sample guarantees for Q-learning in average-reward Markov decision processes by introducing $\lambda$-targeting, an approach that iteratively adjusts the rewards of an auxiliary discounted MDP. The authors establish sample complexity upper bounds for both synchronous and asynchronous settings under the unichain assumption. Furthermore, by incorporating variance reduction, they propose an algorithm that achieves the minimax lower bound for estimating the optimal relative Q-function.

## Key Contributions

- Established finite-sample guarantees for Q-learning in average-reward MDPs using $\lambda$-targeting under the unichain assumption.
- Derived sample complexity upper bounds of $\widetilde{O}(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^4\varepsilon^{-2})$ and $\widetilde{O}(t_{\mathrm{avg}}^4\mu_\wedge^{-1}\varepsilon^{-2}+t_{\mathrm{avg}}t_{\mathrm{mix}}(P_{\pi_b})\mu_{\wedge}^{-1})$ for synchronous and asynchronous settings respectively.
- Proposed a variance-reduced algorithm that matches the minimax lower bound of $\widetilde{\Theta}(|\mathcal{S}||\mathcal{A}|t_{\mathrm{avg}}^{3}\varepsilon^{-2})$ in estimating the optimal relative $Q$-function.

## Limitations

Evaluated under the unichain assumption and validated primarily through a stylized inventory management setting.

## Open Questions & Future Work

- [[lambda-targeting-weakly-communicating-and-function-approximation]]

## Key Concepts

- [[lambda-targeted-q-learning]]: An algorithmic technique for average-reward reinforcement learning that iteratively adjusts rewards of an auxiliary discounted MDP to achieve minimax-optimal sample complexity.

## Archivist Review

Approved lambda-targeted q-learning as a core conceptual method for average-reward reinforcement learning and its extension to weakly communicating and function approximation regimes as an open question. Strict limits were maintained on candidate approvals.

### Approved Concepts
- λ-Targeted Q-Learning: Introduces a novel mechanism to avoid approximation bias in average-reward Q-learning while maintaining contraction properties.

### Approved Open Questions
- Lambda-Targeting for Weakly Communicating MDPs: Extending average-reward reinforcement learning guarantees beyond unichain assumptions and incorporating function approximation are critical open frontiers for scaling model-free algorithms to complex, real-world operational and control tasks.

## Links

- [Abstract](https://arxiv.org/abs/2612.46828)
- [PDF](https://arxiv.org/pdf/2612.46828)

