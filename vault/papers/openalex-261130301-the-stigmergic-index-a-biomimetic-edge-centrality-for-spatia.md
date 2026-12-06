---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Stigmergic Index: A Biomimetic Edge Centrality for Spatial Network Analysis"
description: "This paper introduces the Stigmergic Index, a novel topological and behavioural edge centrality metric for spatial network analysis inspired by the decentralized pheromone dynamics of Ant Colony Optimization. Rather than using swarm intelligence solely for optimization tasks like vehicle routing, the authors leverage stigmergic exploration to gather diagnostic information about network structure. The proposed index aligns with traditional betweenness centrality on simple grids while capturing path polarization effects that diverge from standard shortest-path assumptions."
resource: "https://arxiv.org/abs/2611.30301"
tags:
  - "machine-learning"
  - "time-series"
timestamp: "2026-12-06T14:12:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sofiane Madmar"
  - literal: "Didier Josselin"
  - literal: "Vincent Labatut"
  - literal: "Muhammad Zaly Shah"
  - literal: "Olivier Blight"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2611.30301"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "stigmergic-index"
    description: "A novel topological and behavioural edge centrality metric based on decentralized stigmergic dynamics from Ant Colony Optimization."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:12:30Z"
created_at: "2026-12-06T14:12:30Z"
---

# The Stigmergic Index: A Biomimetic Edge Centrality for Spatial Network Analysis

**Authors**: Sofiane Madmar, Didier Josselin, Vincent Labatut, Muhammad Zaly Shah, Olivier Blight
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30301](https://arxiv.org/abs/2611.30301)

## Summary

This paper introduces the Stigmergic Index, a novel topological and behavioural edge centrality metric for spatial network analysis inspired by the decentralized pheromone dynamics of Ant Colony Optimization. Rather than using swarm intelligence solely for optimization tasks like vehicle routing, the authors leverage stigmergic exploration to gather diagnostic information about network structure. The proposed index aligns with traditional betweenness centrality on simple grids while capturing path polarization effects that diverge from standard shortest-path assumptions.

## Key Contributions

- Introduced the Stigmergic Index, a novel biomimetic edge centrality metric derived from decentralized stigmergic dynamics in Ant Colony Optimization for spatial network analysis.
- Demonstrated that the Stigmergic Index shares baseline structural properties with traditional betweenness centrality on simple grids while accounting for path polarization effects that diverge from strict shortest-path assumptions.
- Shifted the perspective of swarm intelligence in network analysis from optimization tasks (e.g., vehicle routing) to gathering diagnostic structural information about underlying networks.

## Limitations

The abstract does not specify empirical limitations, scale constraints, or computational complexity bounds of the proposed index.

## Key Concepts

- [[stigmergic-index]]: A novel topological and behavioural edge centrality metric based on decentralized stigmergic dynamics from Ant Colony Optimization.

## Archivist Review

Approved the Stigmergic Index as a novel topological and behavioral edge centrality metric that expands spatial network analysis. Ant Colony Optimization was correctly rejected as a pre-existing metaheuristic.

### Approved Concepts
- Stigmergic Index: It is the core methodological contribution of the paper, providing a biomimetic edge centrality metric based on ant colony optimization and stigmergic dynamics.

### Rejected Candidates
- [concept] Ant Colony Optimization (`ant-colony-optimization`) - not_novel: Ant Colony Optimization is a well-established foundational metaheuristic rather than a novel concept introduced by this paper.

## Links

- [Abstract](https://arxiv.org/abs/2611.30301)
- [PDF](https://arxiv.org/pdf/2611.30301)

