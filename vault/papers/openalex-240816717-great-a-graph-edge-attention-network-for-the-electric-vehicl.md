---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs"
description: "The paper introduces the Graph Edge Attention Network (GREAT), a novel neural architecture operating purely in edge space to handle asymmetric, non-Euclidean energy costs in the Electric Vehicle Routing Problem (EVRP). Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using topological road network features. Evaluated on real-world data from San Francisco, Vienna, and Gothenburg, GREAT outperforms strong heuristic baselines in energy efficiency while offering substantial speedups. Furthermore, it achieves state-of-the-art performance among neural methods on standard non-Euclidean routing problems."
resource: "https://arxiv.org/abs/2408.16717"
tags:
  - "machine-learning"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
  - "time-series"
timestamp: "2026-12-06T14:11:02Z"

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
    description: "A graph neural network architecture operating purely in edge space to naturally handle asymmetric edge costs in routing problems."
datasets:
  []
open_questions:
  - name: "scalable-edge-based-routing-cvrp-op"
    description: "Extend scalable architectures, divide-and-conquer frameworks, and curriculum learning pipelines to large-scale routing formulations such as the Capacitated Vehicle Routing Problem (CVRP) and the Orienteering Problem (OP) beyond the Traveling Salesman Problem (TSP)."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:11:02Z"
created_at: "2026-12-06T14:11:02Z"
---

# GREAT: A graph edge attention network for the electric vehicle routing problem with asymmetric costs

**Authors**: Attila Lischka, Filip Rydin, Jiaming Wu, Morteza Haghir Chehreghani, Balaźs Kulcsár
**Date**: 2026-11-26
**Paper ID**: [openalex:2408.16717](https://arxiv.org/abs/2408.16717)

## Summary

The paper introduces the Graph Edge Attention Network (GREAT), a novel neural architecture operating purely in edge space to handle asymmetric, non-Euclidean energy costs in the Electric Vehicle Routing Problem (EVRP). Integrated into an end-to-end reinforcement learning framework, GREAT jointly optimizes routing and charging decisions using topological road network features. Evaluated on real-world data from San Francisco, Vienna, and Gothenburg, GREAT outperforms strong heuristic baselines in energy efficiency while offering substantial speedups. Furthermore, it achieves state-of-the-art performance among neural methods on standard non-Euclidean routing problems.

## Key Contributions

- Proposes the Graph Edge Attention Network (GREAT), an architecture operating purely in edge space to naturally handle asymmetric routing costs.
- Integrates GREAT into an end-to-end reinforcement learning framework that jointly optimizes routing and charging decisions for the Electric Vehicle Routing Problem.
- Achieves energy reductions of up to 8.78% while reducing runtime by a factor of 60 compared to strong heuristic baselines across San Francisco, Vienna, and Gothenburg road networks.
- Demonstrates state-of-the-art performance among neural methods for non-Euclidean routing problems such as TSP, CVRP, and Orienteering Problem.

## Open Questions & Future Work

- [[scalable-edge-based-routing-cvrp-op]]

## Key Concepts

- [[graph-edge-attention-network]]: A graph neural network architecture operating purely in edge space to naturally handle asymmetric edge costs in routing problems.

## Archivist Review

Approved the core edge-based neural architecture (reused standard slug format) and the open question regarding scaling edge-based routing to larger variants. Rejected the geographic datasets as they are not standardized machine learning benchmarks.

### Approved Concepts
- Graph Edge Attention Network (GREAT): Introduces a novel architecture operating purely in edge space rather than node space to handle asymmetric routing costs effectively.

### Approved Open Questions
- Scaling Edge-Based Models to CVRP and OP: As real-world routing instances span thousands of nodes, overcoming the quadratic memory complexity of edge-centric models across diverse problem variants is critical for practical deployment.

### Rejected Candidates
- [dataset] San Francisco-Vienna-Gothenburg road networks (`san-francisco-vienna-gothenburg-road-networks`) - not_novel: Geographic city road networks are not standardized, shared ML benchmarks with public canonical URLs suitable as vault-level datasets.

## Links

- [Abstract](https://arxiv.org/abs/2408.16717)
- [PDF](https://arxiv.org/pdf/2408.16717)

