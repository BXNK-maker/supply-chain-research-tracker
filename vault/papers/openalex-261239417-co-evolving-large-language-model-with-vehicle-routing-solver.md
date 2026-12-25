---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "The paper introduces EvoHGS, a large language model-guided evolutionary framework that automates the design and refinement of search operators for Hybrid Genetic Search (HGS) in vehicle routing problems. By integrating LLM heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS progressively produces operators tailored to diverse VRP variants. Experiments demonstrate that EvoHGS outperforms original HGS baselines, transfers competitively to larger instances, and exhibits zero-shot generalization to unseen problem variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "evolutionary-algorithms"
  - "reinforcement-learning"
  - "routing-solver"
timestamp: "2026-12-25T11:54:29Z"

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
    description: "An LLM-guided evolutionary framework that automatically designs and refines search operators for Hybrid Genetic Search across vehicle routing problem variants."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:54:29Z"
created_at: "2026-12-25T11:54:29Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

The paper introduces EvoHGS, a large language model-guided evolutionary framework that automates the design and refinement of search operators for Hybrid Genetic Search (HGS) in vehicle routing problems. By integrating LLM heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS progressively produces operators tailored to diverse VRP variants. Experiments demonstrate that EvoHGS outperforms original HGS baselines, transfers competitively to larger instances, and exhibits zero-shot generalization to unseen problem variants.

## Key Contributions

- Proposes EvoHGS, an LLM-guided evolutionary framework that automates the design and refinement of search operators for Hybrid Genetic Search (HGS) across vehicle routing problem variants.
- Integrates LLM-based heuristic generation with evolutionary search and reinforcement learning feedback to align operator generation with downstream search performance.
- Demonstrates consistent performance improvements over the original HGS baseline at evolution scale, competitive transfer to larger instances, and zero-shot generalization to unseen VRP variants.

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically designs and refines search operators for Hybrid Genetic Search across vehicle routing problem variants.

## Archivist Review

The concept 'EvoHgs' was approved as a distinct and reusable paradigm for co-evolving LLM-based operators for combinatorial optimization solvers. The candidate open question was rejected because it represents routine future work extending the scope of the framework rather than a sharp theoretical bottleneck. No datasets met the standalone inclusion threshold.

### Approved Concepts
- EvoHGS: EvoHGS is the primary methodological contribution of the paper, introducing a co-evolutionary framework combining large language models and hybrid genetic search for vehicle routing problems.

### Rejected Candidates
- [open_question] Joint Evolution of HGS Components (`joint-evolution-of-interacting-hgs-operators-and-components`) - other: Routine future work suggestion proposing the extension of an evolutionary framework to additional components without defining a specific unresolved bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

