---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic that augments Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to efficiently solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN and truck-drone awareness features, the agent dynamically controls multi-discrete actions to improve search convergence. Computational experiments and a case study on the London road network demonstrate that the proposed RL-enhanced ALNS significantly outperforms vanilla ALNS and traditional baselines under strict time budgets."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "machine-learning"
  - "reinforcement-learning"
  - "routing-solver"
  - "vehicle-routing-problem"
timestamp: "2026-12-17T11:33:42Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shuo He"
  - literal: "Jose Escribano"
  - literal: "Panagiotis Angeloudis"
issued:
  date-parts:
    - [2026, 12, 12]

# Domain-specific custom fields
paper_id: "2612.19939"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:33:42Z"
created_at: "2026-12-17T11:33:42Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic that augments Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to efficiently solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN and truck-drone awareness features, the agent dynamically controls multi-discrete actions to improve search convergence. Computational experiments and a case study on the London road network demonstrate that the proposed RL-enhanced ALNS significantly outperforms vanilla ALNS and traditional baselines under strict time budgets.

## Key Contributions

- Proposes a hyper-metaheuristic combining Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to adaptively control the search process for the Vehicle Routing Problem with Drones (VRP-D).
- Employs a Double Branching Dueling Deep Q-Network (DQN) with learnable branch weights to handle multi-discrete action selection based on search progress, solution quality, and truck-drone awareness features.
- Utilizes a stage-aware exponential reward function to shape cost reduction feedback and improve convergence rates under strict time budgets.
- Demonstrates through computational analysis and a London road network case study that RL-enhanced ALNS outperforms vanilla ALNS and baseline algorithms, with truck-drone awareness features providing substantial cost reductions.

## Limitations

Evaluated specifically on VRP-D instances and London road network; potential sensitivity to hyperparameter scaling and DRL training overhead under extremely tight real-time constraints requires further study.

## Archivist Review

Both candidate items were rejected because they are highly paper-local instantiations of reinforcement learning applied to a specific vehicle routing variant (VRP-D) rather than broadly reusable vault-grade concepts or fundamental open research questions.

### Rejected Candidates
- [concept] Hyper-Metaheuristic for VRP-D (`hyper-metaheuristic-vrp-d`) - not_reusable: The proposed hyper-metaheuristic combining ALNS with DRL for vehicle routing is a domain-specific combination of existing techniques rather than a broadly reusable standalone concept.
- [open_question] Operator Portfolios and Physics-Informed VRP-D (`vrp-d-hyper-metaheuristic-future-work`) - weak_evidence: The open question largely restates standard future work directions such as expanding operator portfolios and incorporating physics-informed models without defining a distinct, universal research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

