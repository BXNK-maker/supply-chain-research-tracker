---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "This paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across multiple Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS automatically discovers and refines high-performing operators without manual tuning. Experimental results show that EvoHGS outperforms standard HGS baselines, generalizes to larger problem instances, and achieves promising zero-shot generalization on unseen VRP variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "evolutionary-algorithms"
  - "machine-learning"
timestamp: "2027-01-01T13:21:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zihao Guo"
  - literal: "Yiding Shi"
  - literal: "Xia Jiang"
  - literal: "Yaoxin Wu"
  - literal: "Jie Gao"
  - literal: "Andrea Giuseppe Araldo"
  - literal: "Awais Hussain Sani"
  - literal: "Nassima Ould-Ouali"
  - literal: "Mounim A. El Yacoubi"
issued:
  date-parts:
    - [2026, 12, 23]

# Domain-specific custom fields
paper_id: "2612.39417"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "evohgs"
    description: "An LLM-guided evolutionary framework that automatically co-evolves operators for Hybrid Genetic Search in vehicle routing problems."
datasets:
  []
open_questions:
  - name: "joint-evolution-interacting-solver-components-vrp"
    description: "Extend the current co-evolutionary framework beyond individual components like crossover and population management to jointly evolve multiple interacting components within complex routing solvers."
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:21:13Z"
created_at: "2027-01-01T13:21:13Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

This paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across multiple Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS automatically discovers and refines high-performing operators without manual tuning. Experimental results show that EvoHGS outperforms standard HGS baselines, generalizes to larger problem instances, and achieves promising zero-shot generalization on unseen VRP variants.

## Key Contributions

- Proposes EvoHGS, an LLM-guided evolutionary framework to automatically improve Hybrid Genetic Search (HGS) across multiple vehicle routing problem (VRP) variants.
- Integrates LLM-based heuristic generation with evolutionary search and reinforcement learning feedback to align generation with downstream search performance.
- Demonstrates consistent performance improvements over original HGS baselines at evolution scale, competitive scaling to larger instances, and zero-shot generalization to unseen VRP variants.

## Open Questions & Future Work

- [[joint-evolution-interacting-solver-components-vrp]]

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically co-evolves operators for Hybrid Genetic Search in vehicle routing problems.

## Archivist Review

Approved EvoHGS as a distinct, reusable concept for LLM-guided combinatorial optimization solver design, along with its corresponding open question on joint component evolution. Rejected all routine datasets and subcomponents.

### Approved Concepts
- EvoHGS: EvoHGS introduces a novel LLM-guided evolutionary framework for automatically generating and refining hybrid genetic search operators across diverse vehicle routing problem variants.

### Approved Open Questions
- Joint Evolution of Interacting Solver Components: Extending automated solver design to mutually dependent, interacting pipeline components represents a major architectural frontier for algorithmic optimization that remains largely unexplored.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

