---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as an RL process controlled by a Double Branching Dueling DQN agent with truck-drone awareness features, the method achieves superior cost reduction and convergence compared to vanilla ALNS and baseline algorithms. Computational experiments and a London road network case study demonstrate the effectiveness of the approach across varying instance scales and drone operational parameters."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "routing-solver"
  - "reinforcement-learning"
  - "last-mile-delivery"
timestamp: "2026-12-18T11:06:39Z"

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
  - name: "rl-enhanced-alns"
    description: "A hyper-metaheuristic that augments Adaptive Large Neighborhood Search with deep reinforcement learning to adaptively control the routing search process for vehicle routing problems with drones."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-18T11:06:39Z"
created_at: "2026-12-18T11:06:39Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By formulating hyper-parameter selection as an RL process controlled by a Double Branching Dueling DQN agent with truck-drone awareness features, the method achieves superior cost reduction and convergence compared to vanilla ALNS and baseline algorithms. Computational experiments and a London road network case study demonstrate the effectiveness of the approach across varying instance scales and drone operational parameters.

## Key Contributions

- Proposes a hyper-metaheuristic combining Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning (DRL) for the Vehicle Routing Problem with Drones (VRP-D).
- Employs a Double Branching Dueling DQN agent with learnable branch weights to select multi-discrete actions based on search progress, solution quality, and truck-drone awareness features.
- Introduces a stage-aware exponential reward function to shape cost reduction feedback and improve convergence.
- Demonstrates superior performance over vanilla ALNS and baseline algorithms on benchmark instances and a London road network case study.

## Limitations

Evaluated under strict time budgets and specific drone parameters (speed and endurance) for VRP-D, with future applicability depending on scalability to larger real-world delivery networks.

## Key Concepts

- [[rl-enhanced-alns]]: A hyper-metaheuristic that augments Adaptive Large Neighborhood Search with deep reinforcement learning to adaptively control the routing search process for vehicle routing problems with drones.

## Archivist Review

Applied strict novelty and reusability standards, approving the core RL-enhanced metaheuristic integration while rejecting standard problem domains.

### Approved Concepts
- RL-Enhanced ALNS: Central novelty of the paper combining adaptive large neighborhood search with a double branching dueling DQN for vehicle routing problems with drones.

### Rejected Candidates
- [concept] Vehicle Routing Problem with Drones (`vehicle-routing-problem-with-drones`) - not_novel: Standard problem formulation rather than a novel method or reusable technique.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

