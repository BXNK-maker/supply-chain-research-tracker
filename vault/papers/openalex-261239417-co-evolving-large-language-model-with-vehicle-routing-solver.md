---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search"
description: "This paper introduces EvoHGS, a large language model-guided evolutionary framework designed to automatically improve Hybrid Genetic Search operators for vehicle routing problems. By integrating LLM-based heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS iteratively refines search operators to better match solver dynamics. Experiments demonstrate that EvoHGS outperforms standard HGS baselines and generalizes well to larger instances and unseen routing problem variants."
resource: "https://arxiv.org/abs/2612.39417"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "evolutionary-algorithms"
  - "reinforcement-learning"
timestamp: "2026-12-31T12:50:37Z"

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
processed_at: "2026-12-31T12:50:37Z"
created_at: "2026-12-31T12:50:37Z"
---

# Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Giuseppe Araldo, Awais Hussain Sani, Nassima Ould-Ouali, Mounim A. El Yacoubi
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39417](https://arxiv.org/abs/2612.39417)

## Summary

This paper introduces EvoHGS, a large language model-guided evolutionary framework designed to automatically improve Hybrid Genetic Search operators for vehicle routing problems. By integrating LLM-based heuristic generation with evolutionary search and reinforcement learning feedback, EvoHGS iteratively refines search operators to better match solver dynamics. Experiments demonstrate that EvoHGS outperforms standard HGS baselines and generalizes well to larger instances and unseen routing problem variants.

## Key Contributions

- Proposes EvoHGS, an LLM-guided evolutionary framework that automatically generates, evaluates, and refines Hybrid Genetic Search operators across vehicle routing problem variants.
- Integrates reinforcement learning feedback collected during evolutionary search to finetune the LLM and align generation with downstream solver performance.
- Demonstrates consistent outperformance over the standard HGS baseline, competitive performance on larger problem instances, and zero-shot generalization to unseen VRP variants.

## Limitations

Performance scaling when applied to significantly larger instances compared to the evolution scale requires further study.

## Key Concepts

- [[evohgs]]: An LLM-guided evolutionary framework that automatically designs and refines search operators for Hybrid Genetic Search across vehicle routing problem variants.

## Archivist Review

The concept 'evohgs' is approved as it represents a distinct and reusable co-evolutionary framework combining LLMs with metaheuristic hybrid genetic search. The proposed open question is rejected as a paper-local extension of the framework's search components. No standalone datasets are named.

### Approved Concepts
- EvoHGS: EvoHGS is the central framework introduced by the paper, combining LLM-based heuristic generation with evolutionary search and reinforcement learning feedback.

### Rejected Candidates
- [open_question] Jointly Evolving Multiple HGS Operators (`joint-evolution-multiple-hgs-operators`) - low_impact: This open question is a routine request for extending an operator-evolution framework to multiple interacting operators and lacks sufficient standalone theoretical depth across general ML.

## Links

- [Abstract](https://arxiv.org/abs/2612.39417)
- [PDF](https://arxiv.org/pdf/2612.39417)

