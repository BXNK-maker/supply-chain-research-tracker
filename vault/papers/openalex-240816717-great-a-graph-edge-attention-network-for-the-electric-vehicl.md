---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs"
description: "The paper introduces the Graph Edge Attention Network (GREAT), a novel graph neural network architecture that operates purely in edge space to naturally handle asymmetric, non-Euclidean costs like elevation-based energy consumption in electric vehicle routing. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions and outperforms strong traditional heuristics in energy efficiency while offering orders-of-magnitude speedups. Furthermore, GREAT achieves state-of-the-art performance among neural methods on standard non-Euclidean routing problems such as TSP, CVRP, and the Orienteering Problem."
resource: "https://arxiv.org/abs/2408.16717"
tags:
  - "machine-learning"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "stochastic-demands"
timestamp: "2026-12-01T23:24:00Z"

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
    description: "A graph neural network architecture operating purely in edge space for routing problems with asymmetric costs."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:24:00Z"
created_at: "2026-12-01T23:24:00Z"
---

# GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs

**Authors**: Attila Lischka, Filip Rydin, Jiaming Wu, Morteza Haghir Chehreghani, Balaźs Kulcsár
**Date**: 2026-11-26
**Paper ID**: [openalex:2408.16717](https://arxiv.org/abs/2408.16717)

## Summary

The paper introduces the Graph Edge Attention Network (GREAT), a novel graph neural network architecture that operates purely in edge space to naturally handle asymmetric, non-Euclidean costs like elevation-based energy consumption in electric vehicle routing. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions and outperforms strong traditional heuristics in energy efficiency while offering orders-of-magnitude speedups. Furthermore, GREAT achieves state-of-the-art performance among neural methods on standard non-Euclidean routing problems such as TSP, CVRP, and the Orienteering Problem.

## Key Contributions

- Proposes the Graph Edge Attention Network (GREAT), a novel architecture operating purely in edge space to handle asymmetric, non-Euclidean routing costs such as elevation-dependent energy consumption.
- Integrates GREAT into an end-to-end reinforcement learning framework to jointly optimize routing and charging decisions for the Electric Vehicle Routing Problem (EVRP).
- Achieves energy reductions of up to 8.78% while reducing runtime by a factor of 60 compared to a strong HGS-based EVRP heuristic across diverse battery sizes and demand distributions.
- Demonstrates state-of-the-art performance among neural methods for non-Euclidean standard routing problems including TSP, CVRP, and Orienteering Problem.

## Key Concepts

- [[graph-edge-attention-network]]: A graph neural network architecture operating purely in edge space for routing problems with asymmetric costs.

## Archivist Review

Approved the core concept 'graph-edge-attention-network' as it already exists in the vault and is central to the paper's contribution. Rejected the open question because scalability challenges in specific network topologies are too paper-local and incremental.

### Approved Concepts
- Graph Edge Attention Network (GREAT): It introduces a novel architecture that operates purely in edge space rather than on node coordinates, specifically designed for asymmetric, non-Euclidean routing costs.

### Rejected Candidates
- [open_question] Scalability of Edge GNNs (`scaling-edge-gnns-large-vulnerability`) - low_impact: The open question is too specific to the scaling limitations of a single architecture on specific routing problems and duplicates typical scaling bottlenecks.

## Links

- [Abstract](https://arxiv.org/abs/2408.16717)
- [PDF](https://arxiv.org/pdf/2408.16717)

