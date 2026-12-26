---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "The paper proposes EvoHGS, a large language model (LLM)-guided evolutionary framework designed to automatically generate, evaluate, and refine search operators for Hybrid Genetic Search (HGS) in Vehicle Routing Problems (VRPs). By leveraging reinforcement learning feedback from the evolutionary process, the LLM progressively adapts its generated operators to diverse VRP variants. Experiments demonstrate that EvoHGS outperforms standard HGS baselines and exhibits strong zero-shot generalization to unseen problem variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "evolutionary-algorithms"
  - "machine-learning"
timestamp: "2026-12-26T11:24:14Z"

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
    description: "An LLM-guided evolutionary framework that automatically co-evolves search operators for Hybrid Genetic Search in vehicle routing problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:24:14Z"
created_at: "2026-12-26T11:24:14Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

The paper proposes EvoHGS, a large language model (LLM)-guided evolutionary framework designed to automatically generate, evaluate, and refine search operators for Hybrid Genetic Search (HGS) in Vehicle Routing Problems (VRPs). By leveraging reinforcement learning feedback from the evolutionary process, the LLM progressively adapts its generated operators to diverse VRP variants. Experiments demonstrate that EvoHGS outperforms standard HGS baselines and exhibits strong zero-shot generalization to unseen problem variants.

## Key Contributions

- EvoHGS integrates LLM-based heuristic generation with evolutionary search to automatically design and refine Hybrid Genetic Search operators across vehicle routing problem variants.
- EvoHGS uses feedback collected during evolution to finetune the LLM via reinforcement learning, aligning generation with downstream search performance.
- Experiments across multiple VRP variants demonstrate that EvoHGS outperforms original HGS baselines and shows promising zero-shot generalization to unseen variants.

## Limitations

The evaluation focuses primarily on scales used for evolution and larger instances, with potential scaling limitations when transitioning to drastically different problem sizes.

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically co-evolves search operators for Hybrid Genetic Search in vehicle routing problems.

## Archivist Review

Approved the core concept 'evohgs' as a novel co-evolutionary framework for combinatorial optimization solvers. Rejected the open question as an incremental extension rather than a structural bottleneck. No new datasets were introduced.

### Approved Concepts
- EvoHGS: EvoHGS is the core methodological contribution of the paper, introducing a co-evolutionary framework between LLMs and heuristic search operators for vehicle routing.

### Rejected Candidates
- [open_question] Jointly Evolving Multiple HGS Operators (`joint-evolution-multiple-hgs-operators`) - low_impact: This is an incremental extension into joint operator tuning rather than a foundational open research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

