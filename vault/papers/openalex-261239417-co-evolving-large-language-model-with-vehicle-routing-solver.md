---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "This paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across multiple vehicle routing problem (VRP) variants. By combining LLM-based heuristic generation with reinforcement learning feedback from evolutionary search, EvoHGS automatically adapts operators to diverse problem structures. Experiments show that EvoHGS outperforms original HGS baselines, scales effectively to larger instances, and exhibits zero-shot generalization to unseen VRP variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "operations-research"
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "evolutionary-algorithms"
  - "machine-learning"
timestamp: "2027-01-02T11:53:16Z"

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
    description: "An LLM-guided evolutionary framework that automatically generates, evaluates, and refines search operators for Hybrid Genetic Search across vehicle routing problem variants."
datasets:
  []
open_questions:
  - name: "joint-multi-component-operator-evolution"
    description: "Investigate the joint evolution of multiple interacting Hybrid Genetic Search operators and extend the proposed framework to cover additional internal components beyond crossover and population management."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:53:16Z"
created_at: "2027-01-02T11:53:16Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

This paper introduces EvoHGS, an LLM-guided evolutionary framework that co-evolves search operators for Hybrid Genetic Search (HGS) across multiple vehicle routing problem (VRP) variants. By combining LLM-based heuristic generation with reinforcement learning feedback from evolutionary search, EvoHGS automatically adapts operators to diverse problem structures. Experiments show that EvoHGS outperforms original HGS baselines, scales effectively to larger instances, and exhibits zero-shot generalization to unseen VRP variants.

## Key Contributions

- Proposes EvoHGS, an LLM-guided evolutionary framework that automatically generates, evaluates, and refines Hybrid Genetic Search (HGS) operators for vehicle routing problems.
- Uses reinforcement learning feedback from evolutionary search to finetune the LLM, aligning operator generation with downstream search performance across various VRP variants.
- Demonstrates consistent outperformance over original HGS baselines, competitive transfer to larger instances, and zero-shot generalization to unseen VRP variants.

## Open Questions & Future Work

- [[joint-multi-component-operator-evolution]]

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically generates, evaluates, and refines search operators for Hybrid Genetic Search across vehicle routing problem variants.

## Archivist Review

Applied a high selectivity bar, approving only the core framework concept (EvoHGS) and its explicit future work direction regarding joint operator evolution, while keeping dataset and concept lists concise and non-duplicative.

### Approved Concepts
- EvoHGS: EvoHGS is the central methodological contribution, introducing a co-evolutionary framework combining LLMs and hybrid genetic search for vehicle routing problems.

### Approved Open Questions
- Joint Multi-Component Operator Evolution: Important for scaling automated algorithm design from single isolated components to complex multi-component interdependent software architectures.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

