---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
description: "This paper introduces an automatic heuristic design (AHD) framework that leverages large language models (LLMs) to autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems (CVRP). Unlike prior methods that rely on task-specific neural networks, the proposed approach generates generalizable and interpretable heuristics to directly construct and solve subproblems. Experiments demonstrate that the LLM-discovered heuristics match in-distribution baselines while surpassing neural network-based policies on out-of-distribution, large-scale problem instances."
resource: "https://arxiv.org/abs/2611.31090"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "interpretable-machine-learning"
timestamp: "2026-11-30T16:27:32Z"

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
    description: "An LLM-driven framework for autonomously discovering and refining heuristics to solve large-scale combinatorial optimization problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:27:32Z"
created_at: "2026-11-30T16:27:32Z"
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

**Authors**: Zhengyang Wang, Renfei Tan, Shuze Liu, David Simchi‐Levi
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31090](https://arxiv.org/abs/2611.31090)

## Summary

This paper introduces an automatic heuristic design (AHD) framework that leverages large language models (LLMs) to autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems (CVRP). Unlike prior methods that rely on task-specific neural networks, the proposed approach generates generalizable and interpretable heuristics to directly construct and solve subproblems. Experiments demonstrate that the LLM-discovered heuristics match in-distribution baselines while surpassing neural network-based policies on out-of-distribution, large-scale problem instances.

## Key Contributions

- Proposes an automatic heuristic design (AHD) framework where an LLM autonomously refines heuristics for subproblem selection in large-scale capacitated vehicle routing problems (CVRP).
- Discovers generalizable, interpretable LLM-generated heuristics that directly construct subproblems without requiring task-specific neural network training.
- Achieves comparable in-distribution performance and outperforms neural network-based policies on out-of-distribution large-scale CVRP instances.

## Key Concepts

- [[automatic-heuristic-design]]: An LLM-driven framework for autonomously discovering and refining heuristics to solve large-scale combinatorial optimization problems.

## Archivist Review

The concept 'Automatic Heuristic Design' was approved as a reusable framework for LLM-driven combinatorial optimization. The open question was rejected because it reduces to routine validation across broader test panels rather than addressing a fundamental theoretical or algorithmic limitation.

### Approved Concepts
- Automatic Heuristic Design: Introduces a novel framework where LLMs autonomously refine heuristics for subproblem selection in combinatorial optimization, replacing task-specific neural networks.

### Rejected Candidates
- [open_question] Multi-Environment Validation Protocols for AHD (`multi-environment-validation-protocols-for-ahd`) - low_impact: This open question amounts to a routine request for broader empirical validation across different datasets and solvers rather than addressing a deep unresolved algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31090)
- [PDF](https://arxiv.org/pdf/2611.31090)

