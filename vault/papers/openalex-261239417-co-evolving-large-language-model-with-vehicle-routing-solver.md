---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "The paper introduces EvoHGS, a large language model (LLM)-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across vehicle routing problem variants. By integrating LLM heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS automatically designs and refines better-performing operators. Experimental results show consistent improvements over baseline HGS across multiple variants, alongside competitive transfer to larger instances and zero-shot generalization to unseen variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "evolutionary-algorithms"
  - "reinforcement-learning"
  - "machine-learning"
timestamp: "2026-12-27T11:32:04Z"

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
    description: "A large language model-guided evolutionary framework that automatically improves hybrid genetic search for vehicle routing problems."
datasets:
  []
open_questions:
  - name: "joint-evolution-multiple-hgs-operators"
    description: "Future work includes evaluating the scalability of evolved HGS operator modifications beyond 1000 nodes to larger instances, as well as extending the co-evolutionary framework to jointly evolve multiple interacting solver components and broader components within the HGS framework rather than single operators like crossover or population management."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:32:04Z"
created_at: "2026-12-27T11:32:04Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

The paper introduces EvoHGS, a large language model (LLM)-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across vehicle routing problem variants. By integrating LLM heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS automatically designs and refines better-performing operators. Experimental results show consistent improvements over baseline HGS across multiple variants, alongside competitive transfer to larger instances and zero-shot generalization to unseen variants.

## Key Contributions

- EvoHGS integrates LLM-based heuristic generation with evolutionary search to automatically generate, evaluate, select, and refine search operators for Hybrid Genetic Search (HGS).
- EvoHGS uses reinforcement learning feedback collected during evolution to finetune the LLM, aligning operator generation with downstream search performance.
- Experiments demonstrate that EvoHGS consistently outperforms the original HGS baseline across multiple vehicle routing problem variants at the evolution scale, while maintaining competitive performance on larger instances and unseen variants.

## Limitations

Performance at larger problem scales depends on the generalizability of operators evolved at smaller scales.

## Open Questions & Future Work

- [[joint-evolution-multiple-hgs-operators]]

## Key Concepts

- [[evohgs]]: A large language model-guided evolutionary framework that automatically improves hybrid genetic search for vehicle routing problems.

## Archivist Review

Approved EvoHGS as a core reusable framework for LLM-guided evolutionary operator design in routing solvers, and retained the open question on joint evolution of multiple operators.

### Approved Concepts
- EvoHGS: Central framework introduced to co-evolve large language models and hybrid genetic search for vehicle routing problems.

### Approved Open Questions
- Joint Evolution of Multiple Hgs Operators: Understanding how to scale and jointly evolve multiple interacting algorithmic components is critical for moving beyond single-operator heuristics to fully automated solver design.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

