---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "This paper introduces EvoHGS, an LLM-guided evolutionary framework designed to automatically generate and refine search operators for Hybrid Genetic Search (HGS) across multiple Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with reinforcement learning feedback from evolutionary search, EvoHGS overcomes the need for manual operator design and empirical tuning. Experimental results show that the framework consistently outperforms standard HGS baselines, generalizes to larger problem scales, and achieves promising zero-shot performance on unseen VRP variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "evolutionary-algorithms"
  - "reinforcement-learning"
timestamp: "2026-12-29T13:14:24Z"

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
    description: "An LLM-guided evolutionary framework that automatically discovers and refines search operators for Hybrid Genetic Search in vehicle routing problems."
datasets:
  []
open_questions:
  - name: "jointly-evolving-multiple-hgs-operators"
    description: "Investigate the automated joint evolution of multiple interacting Hybrid Genetic Search operators and extend the co-evolutionary framework to additional internal components beyond crossover and population management."
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:14:24Z"
created_at: "2026-12-29T13:14:24Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

This paper introduces EvoHGS, an LLM-guided evolutionary framework designed to automatically generate and refine search operators for Hybrid Genetic Search (HGS) across multiple Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with reinforcement learning feedback from evolutionary search, EvoHGS overcomes the need for manual operator design and empirical tuning. Experimental results show that the framework consistently outperforms standard HGS baselines, generalizes to larger problem scales, and achieves promising zero-shot performance on unseen VRP variants.

## Key Contributions

- Proposes EvoHGS, an LLM-guided evolutionary framework that automatically improves Hybrid Genetic Search (HGS) operators across various Vehicle Routing Problem (VRP) variants.
- Integrates LLM-based heuristic generation with evolutionary search and reinforcement learning feedback to progressively refine operators tailored to search dynamics.
- Demonstrates consistent performance improvements over the baseline HGS, competitive generalization to larger problem instances, and promising zero-shot generalization to unseen VRP variants.

## Limitations

The evaluation focuses on specific VRP variants and instance scales used during evolution, with generalizability evaluated primarily on larger instances and zero-shot settings.

## Open Questions & Future Work

- [[jointly-evolving-multiple-hgs-operators]]

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically discovers and refines search operators for Hybrid Genetic Search in vehicle routing problems.

## Archivist Review

Approved the core framework EvoHGS as a novel paradigm for co-evolving LLM-driven operators for combinatorial optimization solvers, along with its specific open question on jointly evolving interacting operators while avoiding duplication with existing vault items.

### Approved Concepts
- EvoHGS: EvoHGS is the primary methodological contribution of the paper, combining LLM-based heuristic generation with evolutionary search for Vehicle Routing Problems.

### Approved Open Questions
- Jointly Evolving Interacting Solvers: Extending automated discovery from isolated operators to tightly coupled, interacting algorithmic components is crucial for advancing AI-driven solver design and understanding complex search dynamics.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

