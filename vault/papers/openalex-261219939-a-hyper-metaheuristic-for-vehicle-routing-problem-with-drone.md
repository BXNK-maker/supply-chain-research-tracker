---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic framework that integrates deep reinforcement learning with Adaptive Large Neighborhood Search (ALNS) to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as a reinforcement learning task using a Double Branching Dueling DQN and truck-drone awareness features, the method efficiently navigates complex, coupled search spaces under strict time budgets. Computational results and a case study on the London road network show that the proposed approach outperforms vanilla ALNS and baseline algorithms in cost reduction and convergence."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "reinforcement-learning"
  - "routing-solver"
  - "vehicle-routing-problem"
timestamp: "2026-12-23T12:06:58Z"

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
processed_at: "2026-12-23T12:06:58Z"
created_at: "2026-12-23T12:06:58Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic framework that integrates deep reinforcement learning with Adaptive Large Neighborhood Search (ALNS) to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as a reinforcement learning task using a Double Branching Dueling DQN and truck-drone awareness features, the method efficiently navigates complex, coupled search spaces under strict time budgets. Computational results and a case study on the London road network show that the proposed approach outperforms vanilla ALNS and baseline algorithms in cost reduction and convergence.

## Key Contributions

- Proposes a hyper-metaheuristic combining Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to dynamically control search parameters for the Vehicle Routing Problem with Drones (VRP-D).
- Employs a Double Branching Dueling Deep Q-Network (DQN) with learnable branch weights to select multi-discrete actions based on search progress, solution quality, and truck-drone awareness features.
- Utilizes a stage-aware exponential reward function to shape cost reduction feedback and improve optimization convergence.
- Demonstrates through computational analysis and a London road network case study that RL-enhanced ALNS outperforms vanilla ALNS and baseline algorithms, particularly under strict time budgets.

## Limitations

Evaluated specifically on VRP-D instances and the London road network; generalizability to other complex routing variants outside of truck-drone synchronization remains to be explored.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to solve vehicle routing problems with drones.

## Archivist Review

Approved the overarching hyper-metaheuristic concept because it represents a distinct methodological pattern for combining deep reinforcement learning with heuristic search in combinatorial optimization. No datasets or open questions met the strict standalone criteria.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Introduces a novel integration of deep reinforcement learning with Adaptive Large Neighborhood Search to dynamically control hyper-parameters for routing problems involving trucks and drones.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

