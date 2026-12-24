---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic that integrates deep reinforcement learning into Adaptive Large Neighborhood Search (ALNS) to solve the Vehicle Routing Problem with Drones (VRP-D). The framework uses a Double Branching Dueling DQN agent with truck-drone awareness features and a stage-aware exponential reward function to adaptively control multi-discrete search actions. Computational results and a case study on the London road network demonstrate that the RL-enhanced approach outperforms vanilla ALNS and baseline algorithms under strict time budgets."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-24T12:08:11Z"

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
    description: "A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning for vehicle routing problems with drones."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:08:11Z"
created_at: "2026-12-24T12:08:11Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic that integrates deep reinforcement learning into Adaptive Large Neighborhood Search (ALNS) to solve the Vehicle Routing Problem with Drones (VRP-D). The framework uses a Double Branching Dueling DQN agent with truck-drone awareness features and a stage-aware exponential reward function to adaptively control multi-discrete search actions. Computational results and a case study on the London road network demonstrate that the RL-enhanced approach outperforms vanilla ALNS and baseline algorithms under strict time budgets.

## Key Contributions

- Proposes a hyper-metaheuristic combining Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to control the search process for Vehicle Routing Problems with Drones (VRP-D).
- Introduces a Double Branching Dueling DQN agent with learnable branch weights and a stage-aware exponential reward function to select multi-discrete ALNS hyper-parameters.
- Demonstrates superior performance over vanilla ALNS and baseline algorithms, with truck-drone awareness features producing the largest cost reductions under strict time budgets.
- Validates algorithmic efficiency and sensitivity trends regarding drone speed and endurance using a case study on the London road network.

## Limitations

Not explicitly discussed in the abstract, but scope is limited to heuristic-based truck-drone routing under tight time budgets.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning for vehicle routing problems with drones.

## Archivist Review

Applied strict selection criteria. The core concept of hyper-metaheuristic reinforcement learning integration for vehicle routing with drones is retained as it is central to the paper's contribution. The open question is rejected because it amounts to routine future extensions and sensitivity testing.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Provides a novel integration of DRL with ALNS tailored specifically to the strongly coupled search space of truck-drone routing.

### Rejected Candidates
- [open_question] VRP-D Physics-Informed Energy and Operator Portfolios (`vrp-d-physics-informed-energy-and-operator-portfolios`) - other: Routine request for future extensions involving energy models and larger customer populations rather than a critical foundational bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

