---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
description: "This paper proposes an automatic heuristic design (AHD) framework where a large language model autonomously refines heuristics for selecting subproblems to solve large-scale capacitated vehicle routing problems (CVRP). Unlike prior methods that train task-specific neural networks, this approach discovers generalizable and interpretable LLM-generated heuristics that directly construct subproblems. Experiments demonstrate that the proposed method achieves strong in-distribution performance and outperforms existing neural network-based policies on out-of-distribution large-scale instances."
resource: "https://arxiv.org/abs/2611.31090"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "machine-learning"
  - "interpretable-machine-learning"
timestamp: "2026-12-03T04:31:39Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhengyang Wang"
  - literal: "Renfei Tan"
  - literal: "Shuze Liu"
  - literal: "David Simchi‐Levi"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2611.31090"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "automatic-heuristic-design"
    description: "A framework for automatic heuristic design using large language models to refine subproblem selection heuristics for large-scale combinatorial optimization."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:31:39Z"
created_at: "2026-12-03T04:31:39Z"
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

**Authors**: Zhengyang Wang, Renfei Tan, Shuze Liu, David Simchi‐Levi
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31090](https://arxiv.org/abs/2611.31090)

## Summary

This paper proposes an automatic heuristic design (AHD) framework where a large language model autonomously refines heuristics for selecting subproblems to solve large-scale capacitated vehicle routing problems (CVRP). Unlike prior methods that train task-specific neural networks, this approach discovers generalizable and interpretable LLM-generated heuristics that directly construct subproblems. Experiments demonstrate that the proposed method achieves strong in-distribution performance and outperforms existing neural network-based policies on out-of-distribution large-scale instances.

## Key Contributions

- Proposes automatic heuristic design (AHD), a framework leveraging large language models to autonomously refine subproblem selection heuristics for large-scale CVRP.
- Discovers generalizable, interpretable LLM-generated heuristics that directly construct subproblems instead of relying on task-specific neural networks.
- Demonstrates competitive in-distribution performance and superior out-of-distribution generalization on large-scale instances compared to neural network-based policies.

## Key Concepts

- [[automatic-heuristic-design]]: A framework for automatic heuristic design using large language models to refine subproblem selection heuristics for large-scale combinatorial optimization.

## Archivist Review

Approved the concept 'Automatic Heuristic Design' as it already exists in the vault and represents a well-defined paradigm for LLM-driven combinatorial optimization. Rejected the open question as it is a paper-local experimental validation detail rather than a broad, reusable research bottleneck.

### Approved Concepts
- Automatic Heuristic Design: Introduces a novel framework where LLMs autonomously refine heuristics for vehicle routing subproblem selection.

### Rejected Candidates
- [open_question] Multi-Domain Validation Panels for AHD (`multi-domain-validation-panels-ahd`) - paper_local: This is a paper-local procedural implementation detail regarding how validation panels are constructed and tested, rather than a standalone fundamental bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31090)
- [PDF](https://arxiv.org/pdf/2611.31090)

