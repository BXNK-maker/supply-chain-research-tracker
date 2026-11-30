---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs"
description: "The paper introduces the Graph Edge Attention Network (GREAT), a novel neural architecture operating purely in edge space to tackle the Electric Vehicle Routing Problem (EVRP) with asymmetric energy costs caused by road topology and elevation. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions, outperforming traditional heuristics in energy efficiency and runtime speedups. Evaluations on real-world city networks and standard non-Euclidean routing problems demonstrate state-of-the-art performance among neural methods."
resource: "https://arxiv.org/abs/2408.16717"
tags:
  - "reinforcement-learning"
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-11-30T16:30:23Z"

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
    description: "A graph neural network architecture that operates purely in edge space rather than on node coordinates to handle asymmetric routing costs."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:30:23Z"
created_at: "2026-11-30T16:30:23Z"
---

# GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs

**Authors**: Attila Lischka, Filip Rydin, Jiaming Wu, Morteza Haghir Chehreghani, Balaźs Kulcsár
**Date**: 2026-11-26
**Paper ID**: [openalex:2408.16717](https://arxiv.org/abs/2408.16717)

## Summary

The paper introduces the Graph Edge Attention Network (GREAT), a novel neural architecture operating purely in edge space to tackle the Electric Vehicle Routing Problem (EVRP) with asymmetric energy costs caused by road topology and elevation. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions, outperforming traditional heuristics in energy efficiency and runtime speedups. Evaluations on real-world city networks and standard non-Euclidean routing problems demonstrate state-of-the-art performance among neural methods.

## Key Contributions

- Proposes the Graph Edge Attention Network (GREAT), a GNN architecture operating purely in edge space to naturally handle asymmetric energy costs in routing problems.
- Integrates GREAT into an end-to-end reinforcement learning framework for jointly optimizing routing and charging decisions in the Electric Vehicle Routing Problem (EVRP).
- Achieves energy reductions of up to 8.78% while reducing runtime by a factor of 60 compared to a strong HGS-based EVRP heuristic.
- Demonstrates state-of-the-art performance among neural methods for non-Euclidean standard routing problems including TSP, CVRP, and Orienteering Problem.

## Key Concepts

- [[graph-edge-attention-network]]: A graph neural network architecture that operates purely in edge space rather than on node coordinates to handle asymmetric routing costs.

## Archivist Review

Approved the core architecture concept 'Graph Edge Attention Network' as a reusable edge-space GNN design for asymmetric graph problems. Rejected the open question because it primarily asks for scaling and curriculum tuning on additional routing variants.

### Approved Concepts
- Graph Edge Attention Network: GREAT operates purely in edge space rather than on node coordinates to solve asymmetric routing problems like the EVRP.

### Rejected Candidates
- [open_question] Scaling Edge-Input GNNs to CVRP and OP (`edge-input-gnn-scaling-cvrp-op`) - not_novel: Requests scaling experiments and curriculum extensions rather than addressing a standalone foundational bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2408.16717)
- [PDF](https://arxiv.org/pdf/2408.16717)

