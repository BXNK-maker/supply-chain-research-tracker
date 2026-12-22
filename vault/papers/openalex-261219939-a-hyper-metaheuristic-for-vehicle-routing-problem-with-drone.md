---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter and operator selection as a reinforcement learning task using a Double Branching Dueling DQN with truck-drone awareness features, the method achieves superior cost reduction and convergence compared to vanilla ALNS and baseline algorithms under strict time budgets. A case study on the London road network further demonstrates its robustness and sensitivity to drone speed and endurance parameters."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-22T12:29:21Z"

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
  - name: "hyper-metaheuristic-vrp-d"
    description: "A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to solve vehicle routing problems with drones."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:29:21Z"
created_at: "2026-12-22T12:29:21Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter and operator selection as a reinforcement learning task using a Double Branching Dueling DQN with truck-drone awareness features, the method achieves superior cost reduction and convergence compared to vanilla ALNS and baseline algorithms under strict time budgets. A case study on the London road network further demonstrates its robustness and sensitivity to drone speed and endurance parameters.

## Key Contributions

- Proposes a hyper-metaheuristic augmenting Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to control the search process for Vehicle Routing Problems with Drones (VRP-D).
- Introduces a Double Branching Dueling Deep Q-Network agent with truck-drone awareness features and a stage-aware exponential reward function for multi-discrete action selection.
- Demonstrates through computational analysis that RL-enhanced ALNS outperforms vanilla ALNS and baseline algorithms under strict time budgets.
- Validates algorithmic performance and sensitivity to drone speed and endurance through a case study on the London road network.

## Limitations

Evaluated specifically on VRP-D under strict time budgets; generalization to broader combinatorial optimization problems remains to be explored.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to solve vehicle routing problems with drones.

## Archivist Review

The hyper-metaheuristic concept is approved as it captures the core methodological integration of RL with ALNS for vehicle routing problems with drones, aligning with existing vault entries in routing solvers. The open question is rejected because it bundles several boilerplate future work suggestions into a single broad bucket.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Combines ALNS with DRL using a Double Branching Dueling Deep Q-Network for truck-drone routing synchronization.

### Rejected Candidates
- [open_question] VRP-D Operator Portfolios and Energy Models (`vrp-d-operator-portfolios-and-physics-energy-models`) - generic: Bundles multiple standard future work extensions (operator portfolios, energy models, larger simulations) rather than formulating a single precise conceptual bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

