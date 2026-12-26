---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Hyper-Metaheuristic for Vehicle Routing Problem with Drones"
description: "This paper proposes a hyper-metaheuristic for the Vehicle Routing Problem with Drones (VRP-D) that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning. By modeling hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN and a stage-aware exponential reward function, the proposed method adaptively controls the search process across a coupled truck-drone decision space. Computational experiments and a case study on the London road network demonstrate that the RL-enhanced ALNS significantly outperforms vanilla ALNS and baseline algorithms under strict time budgets."
resource: "https://arxiv.org/abs/2612.19939"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "routing-solver"
timestamp: "2026-12-26T11:25:58Z"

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
processed_at: "2026-12-26T11:25:58Z"
created_at: "2026-12-26T11:25:58Z"
---

# A Hyper-Metaheuristic for Vehicle Routing Problem with Drones

**Authors**: Shuo He, Jose Escribano, Panagiotis Angeloudis
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19939](https://arxiv.org/abs/2612.19939)

## Summary

This paper proposes a hyper-metaheuristic for the Vehicle Routing Problem with Drones (VRP-D) that integrates Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning. By modeling hyper-parameter selection as a reinforcement learning process using a Double Branching Dueling DQN and a stage-aware exponential reward function, the proposed method adaptively controls the search process across a coupled truck-drone decision space. Computational experiments and a case study on the London road network demonstrate that the RL-enhanced ALNS significantly outperforms vanilla ALNS and baseline algorithms under strict time budgets.

## Key Contributions

- Proposes a hyper-metaheuristic augmenting Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning (DRL) to adaptively control the search process for Vehicle Routing Problems with Drones (VRP-D).
- Introduces a Double Branching Dueling DQN with learnable branch weights to select multi-discrete actions governed by a stage-aware exponential reward function.
- Demonstrates through computational analysis that RL-enhanced ALNS outperforms vanilla ALNS and baseline algorithms, with truck-drone awareness features yielding the largest cost reductions under strict time budgets.
- Provides a case study and sensitivity analysis on the London road network examining algorithmic improvements across drone speed and endurance variations.

## Limitations

Limited to vehicle routing problems with trucks and drones under specific time budgets and drone operating parameters as evaluated on instance benchmarks and the London road network case study.

## Key Concepts

- [[hyper-metaheuristic-vrp-d]]: A hyper-metaheuristic combining Adaptive Large Neighborhood Search with deep reinforcement learning to solve vehicle routing problems with drones.

## Archivist Review

The hyper-metaheuristic concept is approved as it captures a distinct DRL-guided combinatorial optimization framework already present in the vault. The open questions are rejected because they represent paper-local operator tuning and standard domain extensions.

### Approved Concepts
- Hyper-Metaheuristic for VRP-D: Combines adaptive large neighborhood search with deep reinforcement learning via a double branching dueling DQN and stage-aware exponential reward function for vehicle routing problems with drones.

### Rejected Candidates
- [open_question] ALNS Operator Portfolio Dynamics (`alns-operator-portfolio-dynamics`) - paper_local: Too paper-local and specific to ALNS operator tuning details.
- [open_question] Physics-Informed Energy Models in VRP-D (`physics-informed-energy-models-vrp-d`) - low_impact: Standard domain-specific extension request rather than a universal ML bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19939)
- [PDF](https://arxiv.org/pdf/2612.19939)

