---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "This paper introduces EvoHGS, an LLM-guided evolutionary framework designed to automatically generate, evaluate, and refine search operators for Hybrid Genetic Search (HGS) applied to vehicle routing problems. By leveraging reinforcement learning feedback from downstream search dynamics, the framework co-evolves the large language model to produce better-adapted operators. Experiments demonstrate that EvoHGS consistently outperforms traditional HGS baselines and exhibits promising zero-shot generalization to unseen problem variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "operations-research"
  - "evolutionary-algorithms"
timestamp: "2026-12-30T12:29:03Z"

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
    description: "An LLM-guided evolutionary framework that automatically generates and refines search operators for hybrid genetic search in vehicle routing problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-30T12:29:03Z"
created_at: "2026-12-30T12:29:03Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

This paper introduces EvoHGS, an LLM-guided evolutionary framework designed to automatically generate, evaluate, and refine search operators for Hybrid Genetic Search (HGS) applied to vehicle routing problems. By leveraging reinforcement learning feedback from downstream search dynamics, the framework co-evolves the large language model to produce better-adapted operators. Experiments demonstrate that EvoHGS consistently outperforms traditional HGS baselines and exhibits promising zero-shot generalization to unseen problem variants.

## Key Contributions

- Proposed EvoHGS, an LLM-guided evolutionary framework that automates the design of search operators for Hybrid Genetic Search (HGS) across multiple vehicle routing problem variants.
- Integrated iterative reinforcement learning based on downstream search feedback to finetune the LLM and progressively adapt generated operators to HGS search dynamics.
- Demonstrated consistent performance improvements over the original HGS baseline at evolution scale, competitive generalization to larger problem instances, and zero-shot transferability to unseen VRP variants.

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically generates and refines search operators for hybrid genetic search in vehicle routing problems.

## Archivist Review

Approved the core framework concept 'EvoHGS' as it represents a novel and reusable co-evolutionary reinforcement learning approach for optimizing combinatorial metaheuristics. No open questions or datasets met the strict vault standards.

### Approved Concepts
- EvoHGS: EvoHGS is the primary methodological contribution of the paper, introducing a co-evolving framework for large language models and vehicle routing solvers.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

