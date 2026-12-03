---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs"
description: "The paper introduces the Graph Edge Attention Network (GREAT), a novel graph neural network architecture operating purely in edge space designed to solve the Electric Vehicle Routing Problem with asymmetric energy costs caused by road topology. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using real-world topological data. Evaluations across San Francisco, Vienna, and Gothenburg demonstrate that GREAT outperforms strong heuristics like HGS and ALNS in energy efficiency while offering significantly faster runtimes."
resource: "https://arxiv.org/abs/2408.16717"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "neural-routing-solver"
  - "time-series"
timestamp: "2026-12-03T04:34:27Z"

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
    description: "A graph neural network architecture operating purely in edge space to handle asymmetric, non-Euclidean costs in vehicle routing problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:34:27Z"
created_at: "2026-12-03T04:34:27Z"
---

# GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs

**Authors**: Attila Lischka, Filip Rydin, Jiaming Wu, Morteza Haghir Chehreghani, Balaźs Kulcsár
**Date**: 2026-11-26
**Paper ID**: [openalex:2408.16717](https://arxiv.org/abs/2408.16717)

## Summary

The paper introduces the Graph Edge Attention Network (GREAT), a novel graph neural network architecture operating purely in edge space designed to solve the Electric Vehicle Routing Problem with asymmetric energy costs caused by road topology. Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using real-world topological data. Evaluations across San Francisco, Vienna, and Gothenburg demonstrate that GREAT outperforms strong heuristics like HGS and ALNS in energy efficiency while offering significantly faster runtimes.

## Key Contributions

- Proposes Graph Edge Attention Network (GREAT), operating purely in edge space to naturally handle asymmetric energy costs for the Electric Vehicle Routing Problem (EVRP).
- Achieves up to 8.78% energy reductions while reducing runtime by a factor of 60 compared to a strong HGS-based EVRP heuristic.
- Demonstrates state-of-the-art performance among neural methods on standard asymmetric routing problems including TSP, CVRP, and Orienteering Problem.

## Key Concepts

- [[graph-edge-attention-network]]: A graph neural network architecture operating purely in edge space to handle asymmetric, non-Euclidean costs in vehicle routing problems.

## Archivist Review

Approved the core 'Graph Edge Attention Network' (renamed slug to graph-edge-attention-network for clean naming) as a reusable edge-space architecture for asymmetric routing. Rejected the open question as a routine future work request for applying an existing approach to larger CVRP/OP instances.

### Approved Concepts
- Graph Edge Attention Network (GREAT): It introduces a novel architecture operating purely in edge space to naturally handle asymmetric, non-Euclidean edge-based costs for routing problems.

### Rejected Candidates
- [open_question] Curriculum Learning for Large CVRP and OP Instances (`curriculum-learning-cvrp-op-scaling`) - low_impact: This is a routine request for scaling experiments on additional problem variants rather than a deep unresolved structural bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2408.16717)
- [PDF](https://arxiv.org/pdf/2408.16717)

