---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
description: "This paper introduces an automatic heuristic design (AHD) framework that leverages large language models (LLMs) to autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems (CVRP). Unlike traditional task-specific neural networks, the LLM-generated heuristics directly construct subproblems, providing greater interpretability and out-of-distribution generalization. Experiments demonstrate that this approach achieves strong performance on large-scale instances, outperforming existing neural network-based routing policies on out-of-distribution settings."
resource: "https://arxiv.org/abs/2611.31090"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "interpretable-machine-learning"
  - "machine-learning"
timestamp: "2026-12-01T23:22:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhengyang Wang"
  - literal: "Renfei Tan"
  - literal: "Shuze Liu"
  - literal: "David Simchi-Levi"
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
    description: "A framework in which a large language model autonomously refines heuristics for selecting subproblems to optimize large-scale combinatorial problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:22:47Z"
created_at: "2026-12-01T23:22:47Z"
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

**Authors**: Zhengyang Wang, Renfei Tan, Shuze Liu, David Simchi-Levi
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31090](https://arxiv.org/abs/2611.31090)

## Summary

This paper introduces an automatic heuristic design (AHD) framework that leverages large language models (LLMs) to autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems (CVRP). Unlike traditional task-specific neural networks, the LLM-generated heuristics directly construct subproblems, providing greater interpretability and out-of-distribution generalization. Experiments demonstrate that this approach achieves strong performance on large-scale instances, outperforming existing neural network-based routing policies on out-of-distribution settings.

## Key Contributions

- Proposes an automatic heuristic design (AHD) framework where an LLM autonomously refines heuristics for subproblem selection in large-scale vehicle routing.
- Discovers generalizable, interpretable LLM-generated heuristics that directly construct subproblems for large-scale capacitated vehicle routing problems (CVRP).
- Demonstrates comparable in-distribution performance and superior out-of-distribution performance on large-scale instances compared to task-specific neural network-based policies.

## Limitations

Limited to subproblem decomposition strategies for routing problems; relies on the capability of the underlying LLM to generate effective code or text heuristics.

## Key Concepts

- [[automatic-heuristic-design]]: A framework in which a large language model autonomously refines heuristics for selecting subproblems to optimize large-scale combinatorial problems.

## Archivist Review

Approved 'Automatic Heuristic Design' because it is already present in the vault as an established concept from prior work and represents a clear overarching mechanism. Rejected the open question candidate as it is a paper-local validation discussion rather than a widespread general ML research bottleneck. No new datasets were approved.

### Approved Concepts
- Automatic Heuristic Design: Introduces a novel framework where an LLM is used to autonomously discover and refine heuristics for subproblem selection in combinatorial optimization.

### Rejected Candidates
- [open_question] Robust Validation for Automated Heuristics (`robust-ahd-validation-protocols`) - paper_local: This open question is primarily a paper-local discussion about choosing validation instances for vehicle routing and does not represent a foundational, broad unresolved bottleneck in ML.

## Links

- [Abstract](https://arxiv.org/abs/2611.31090)
- [PDF](https://arxiv.org/pdf/2611.31090)

