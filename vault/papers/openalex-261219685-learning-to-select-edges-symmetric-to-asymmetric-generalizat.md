---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search"
description: "The paper proposes a Graph Neural Network to guide k-opt local search in LKH3 by identifying promising edges in Vehicle Routing Problem solutions. The model is trained on the symmetric CVRP and successfully generalizes to various symmetric and asymmetric routing variants, including CVRP, TSP, and VRPTW. Experiments demonstrate consistent improvements over the baseline in both solution quality and convergence speed across all tested variants."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-22T12:28:04Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Bachtiar Herdianto"
  - literal: "Christine Solnon"
issued:
  date-parts:
    - [2026, 12, 12]

# Domain-specific custom fields
paper_id: "2612.19685"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:28:04Z"
created_at: "2026-12-22T12:28:04Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

The paper proposes a Graph Neural Network to guide k-opt local search in LKH3 by identifying promising edges in Vehicle Routing Problem solutions. The model is trained on the symmetric CVRP and successfully generalizes to various symmetric and asymmetric routing variants, including CVRP, TSP, and VRPTW. Experiments demonstrate consistent improvements over the baseline in both solution quality and convergence speed across all tested variants.

## Key Contributions

- Proposed a Graph Neural Network edge selector to guide k-opt local search in LKH3 for Vehicle Routing Problems.
- Demonstrated symmetric-to-asymmetric generalization by training on symmetric CVRP and evaluating across symmetric and asymmetric variants of CVRP, TSP, and VRPTW.
- Improved LKH3 baseline across six routing variants, achieving lower mean primal integral and smaller mean gap to best-known solutions.

## Archivist Review

No candidates qualified for permanent standalone vault notes under the strict relevance and reusability standards.

### Rejected Candidates
- [open_question] Real-World Transportation Scenarios Evaluation (`real-world-transportation-generalization`) - low_impact: This is a standard future work request for real-world evaluation which does not specify a concrete unresolved technical mechanism or bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

