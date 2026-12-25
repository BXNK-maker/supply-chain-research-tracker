---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper addresses the Vehicle Routing Problem with Drones (VRP-D) by proposing a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning. The selection of ALNS hyper-parameters is modeled as a reinforcement learning process governed by a Double Branching Dueling DQN utilizing truck-drone awareness features and stage-aware exponential rewards. Computational results show that this approach outperforms vanilla ALNS and baseline algorithms across various instance scales under strict time limits, supported by a case study on the London road network."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "combinatorial-optimization"
  - "routing-solver"
timestamp: "2026-12-25T11:56:56Z"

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
    description: "A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to optimize routing plans for trucks and drones."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:56:56Z"
created_at: "2026-12-25T11:56:56Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper addresses the Vehicle Routing Problem with Drones (VRP-D) by proposing a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning. The selection of ALNS hyper-parameters is modeled as a reinforcement learning process governed by a Double Branching Dueling DQN utilizing truck-drone awareness features and stage-aware exponential rewards. Computational results show that this approach outperforms vanilla ALNS and baseline algorithms across various instance scales under strict time limits, supported by a case study on the London road network.

## Key Contributions

- Proposes a hyper-metaheuristic combining Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to adaptively control search processes in the vehicle routing problem with drones.
- Introduces truck-drone awareness features into the state space of a Double Branching Dueling Deep Q-Network (DQN) with learnable branch weights and a stage-aware exponential reward function.
- Demonstrates superior performance over vanilla ALNS and baseline algorithms across different instance scales under strict time budgets, validated by a case study on the London road network.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to optimize routing plans for trucks and drones.

## Archivist Review

Applied strict standards to preserve only the overarching hyper-metaheuristic concept while rejecting internal network architectural details as subcomponents. No open questions or datasets met the strict novelty and standalone reusability criteria.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Combines ALNS with DRL using truck-drone awareness features and a double branching dueling DQN to dynamically control hyper-parameters for vehicle routing problems with drones.

### Rejected Candidates
- [concept] Double Branching Dueling Deep Q-Network (`double-branching-dueling-dqn`) - subcomponent_of_broader_mechanism: Subcomponent of the broader hyper-metaheuristic framework rather than an independently reused fundamental method proposed by this paper.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

