---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper introduces a hyper-metaheuristic that combines Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By modeling ALNS hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN agent, the method efficiently navigates the strongly coupled truck-drone decision space. Computational experiments demonstrate that the RL-enhanced ALNS outperforms vanilla ALNS and baseline heuristics, achieving notable cost reductions under strict time budgets."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "reinforcement-learning"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "last-mile-delivery"
timestamp: "2026-12-20T10:34:00Z"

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
processed_at: "2026-12-20T10:34:00Z"
created_at: "2026-12-20T10:34:00Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper introduces a hyper-metaheuristic that combines Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning to solve the Vehicle Routing Problem with Drones (VRP-D). By modeling ALNS hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN agent, the method efficiently navigates the strongly coupled truck-drone decision space. Computational experiments demonstrate that the RL-enhanced ALNS outperforms vanilla ALNS and baseline heuristics, achieving notable cost reductions under strict time budgets.

## Key Contributions

- Proposes a hyper-metaheuristic augmenting Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning (DRL) to adaptively control the search process for the Vehicle Routing Problem with Drones (VRP-D).
- Designs a Double Branching Dueling DQN agent with learnable branch weights to select multi-discrete actions based on search progress, solution quality, and truck-drone awareness features.
- Employs a stage-aware exponential reward function to shape cost reduction feedback and improve convergence under strict time budgets.
- Demonstrates superior performance over vanilla ALNS and baseline algorithms across different instance scales, with truck-drone awareness features producing significant cost reductions.

## Limitations

Limits and sensitivities are tested specifically on the London road network with respect to drone speed and endurance, but broader generalization across varied urban morphologies remains a topic for future evaluation.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning for vehicle routing problems with drones.

## Archivist Review

Approved the core concept of the reinforcement learning-augmented hyper-metaheuristic for vehicle routing with drones because it represents a reusable methodological pattern in combinatorial optimization. Rejected both open questions as they represent paper-local extensions and domain-specific modeling enhancements rather than general foundational research questions.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Introduces a novel reinforcement learning-enhanced hyper-metaheuristic specifically tailored to control search parameters in synchronized truck-drone vehicle routing problems.

### Rejected Candidates
- [open_question] ALNS Operator Portfolio Dynamics (`alns-operator-portfolio-dynamics`) - paper_local: Paper-local future work on expanding a specific algorithm's operator portfolio rather than a broadly generalizable structural research bottleneck.
- [open_question] Physics-Informed Energy Modeling for VRP-D (`physics-informed-energy-modeling-vrpd`) - low_impact: Standard domain-specific incremental extension (incorporating detailed physics models) rather than a foundational ML research question.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

