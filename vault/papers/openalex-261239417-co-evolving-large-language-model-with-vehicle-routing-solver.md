---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "The paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves large language models and Hybrid Genetic Search (HGS) operators to solve diverse Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with evolutionary optimization and reinforcement learning feedback, EvoHGS automatically discovers and refines search operators. Experiments show that EvoHGS outperforms standard HGS baselines, generalizes to larger instances, and demonstrates zero-shot transfer to unseen VRP variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "evolutionary-algorithms"
  - "reinforcement-learning"
timestamp: "2026-12-28T13:51:31Z"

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
  - name: "joint-evolution-multiple-hgs-operators"
    description: "Investigate how to jointly evolve multiple interacting HGS operators and extend the co-evolutionary framework to additional internal components beyond crossover and population management."
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:51:31Z"
created_at: "2026-12-28T13:51:31Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

The paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves large language models and Hybrid Genetic Search (HGS) operators to solve diverse Vehicle Routing Problem (VRP) variants. By combining LLM-based heuristic generation with evolutionary optimization and reinforcement learning feedback, EvoHGS automatically discovers and refines search operators. Experiments show that EvoHGS outperforms standard HGS baselines, generalizes to larger instances, and demonstrates zero-shot transfer to unseen VRP variants.

## Key Contributions

- Proposed EvoHGS, an LLM-guided evolutionary framework that automatically improves Hybrid Genetic Search (HGS) across multiple Vehicle Routing Problem (VRP) variants.
- Integrated LLM-based heuristic generation with evolutionary search and reinforcement learning feedback loops to iteratively refine search operators.
- Demonstrated consistent outperformance against original HGS baselines at evolution scale, maintaining competitiveness on larger instances and showing zero-shot generalization to unseen VRP variants.

## Limitations

Limited to the scale used for evolution, though demonstrating generalization to larger instances and unseen variants.

## Open Questions & Future Work

- [[joint-evolution-multiple-hgs-operators]]

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically discovers and refines search operators for Hybrid Genetic Search in vehicle routing problems.

## Archivist Review

Approved the core concept evohgs as a significant LLM-evolutionary framework for combinatorial optimization. The open question candidate was rejected as a duplicate of the existing vault question 'joint-evolution-multiple-hgs-operators'. No datasets met the strict novelty and standalone reusability criteria.

### Approved Concepts
- EvoHGS: EvoHGS is the core methodological contribution of the paper, integrating LLM-based heuristic generation with evolutionary search for Vehicle Routing Problems.

### Approved Open Questions
- Jointly Evolving Interacting Solvers: Extending automated operator evolution to multiple interacting components is crucial for moving beyond single-heuristic tuning and fully automating combinatorial optimization solvers.

### Rejected Candidates
- [open_question] Jointly Evolving Interacting Solvers (`jointly-evolving-interacting-hgs-operators`) - duplicate_existing: Duplicate of existing vault question 'joint-evolution-multiple-hgs-operators'.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

