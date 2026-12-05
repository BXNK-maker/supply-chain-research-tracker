---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs"
description: "The paper introduces the Graph Edge Attention Network (GREAT), a neural architecture operating purely in edge space to effectively handle asymmetric, non-Euclidean energy costs in the Electric Vehicle Routing Problem (EVRP). Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using real-world topological road data. Experiments across San Francisco, Vienna, and Gothenburg demonstrate that GREAT outperforms traditional heuristics and achieves substantial energy reductions with orders-of-magnitude faster runtimes."
resource: "https://arxiv.org/abs/2408.16717"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "demand-forecasting"
timestamp: "2026-12-05T13:59:15Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Attila Lischka"
  - literal: "Filip Rydin"
  - literal: "Jiaming Wu"
  - literal: "Morteza Haghir Chehreghani"
  - literal: "Balaźs Kulcsár"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2408.16717"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "graph-edge-attention-network"
    description: "A graph neural network architecture that operates purely in edge space rather than on node coordinates to naturally handle asymmetric routing costs."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:59:15Z"
created_at: "2026-12-05T13:59:15Z"
---

# GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs

**Authors**: Attila Lischka, Filip Rydin, Jiaming Wu, Morteza Haghir Chehreghani, Balaźs Kulcsár
**Date**: 2026-11-26
**Paper ID**: [openalex:2408.16717](https://arxiv.org/abs/2408.16717)

## Summary

The paper introduces the Graph Edge Attention Network (GREAT), a neural architecture operating purely in edge space to effectively handle asymmetric, non-Euclidean energy costs in the Electric Vehicle Routing Problem (EVRP). Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using real-world topological road data. Experiments across San Francisco, Vienna, and Gothenburg demonstrate that GREAT outperforms traditional heuristics and achieves substantial energy reductions with orders-of-magnitude faster runtimes.

## Key Contributions

- Proposes Graph Edge Attention Network (GREAT), an architecture operating purely in edge space to handle asymmetric, non-Euclidean energy costs in routing problems.
- Integrates GREAT into an end-to-end reinforcement learning framework that jointly optimizes routing and charging decisions for the Electric Vehicle Routing Problem (EVRP).
- Achieves energy reductions of up to 8.78% while reducing runtime by a factor of 60 compared to a strong HGS-based EVRP heuristic.
- Demonstrates state-of-the-art performance among neural methods on standard asymmetric routing problems including TSP, CVRP, and Orienteering Problem.

## Key Concepts

- [[graph-edge-attention-network]]: A graph neural network architecture that operates purely in edge space rather than on node coordinates to naturally handle asymmetric routing costs.

## Archivist Review

Approved the core architectural concept 'Graph Edge Attention Network (GREAT)' which already exists in the vault under graph-edge-attention-network. The open question was rejected as routine future work requesting scaling, stochasticity, and additional constraints. No datasets met the strict novelty and standalone criteria.

### Approved Concepts
- Graph Edge Attention Network (GREAT): Introduces a novel architecture operating purely in edge space to handle asymmetric non-Euclidean edge metrics for routing problems.

### Rejected Candidates
- [open_question] Fleet-Scale and Stochastic EVRP (`fleet-scale-stochastic-evrp`) - not_novel: Standard future work involving scaling, stochasticity, and multi-vehicle extensions without a sharply defined core bottleneck mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2408.16717)
- [PDF](https://arxiv.org/pdf/2408.16717)

