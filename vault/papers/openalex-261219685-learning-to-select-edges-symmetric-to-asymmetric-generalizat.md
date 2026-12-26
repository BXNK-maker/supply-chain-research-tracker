---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search"
description: "This paper proposes a Graph Neural Network to guide k-opt local search in LKH3 for Vehicle Routing Problems by predicting whether incumbent edges appear in high-quality reference solutions. The edge selector is trained on symmetric CVRP and demonstrates symmetric-to-asymmetric generalization across six routing variants, including asymmetric CVRP, TSP, and VRPTW. The proposed mechanism consistently improves baseline LKH3 performance, achieving lower mean primal integrals and smaller gaps to best-known solutions."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "combinatorial-optimization"
  - "traveling-salesman-problem"
  - "vehicle-routing-problem"
  - "routing-solver"
timestamp: "2026-12-26T11:25:42Z"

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
processed_at: "2026-12-26T11:25:42Z"
created_at: "2026-12-26T11:25:42Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

This paper proposes a Graph Neural Network to guide k-opt local search in LKH3 for Vehicle Routing Problems by predicting whether incumbent edges appear in high-quality reference solutions. The edge selector is trained on symmetric CVRP and demonstrates symmetric-to-asymmetric generalization across six routing variants, including asymmetric CVRP, TSP, and VRPTW. The proposed mechanism consistently improves baseline LKH3 performance, achieving lower mean primal integrals and smaller gaps to best-known solutions.

## Key Contributions

- Proposed a Graph Neural Network edge selector that guides k-opt local search in LKH3 for Vehicle Routing Problems.
- Trained the selector on symmetric CVRP and generalized successfully to asymmetric variants of CVRP, TSP, and VRPTW.
- Improved baseline LKH3 performance across six routing variants, achieving lower mean primal integral and smaller mean gap to best-known solutions.

## Archivist Review

Applied rigorous standards for vault admission. The paper's conceptual contribution ('symmetric-to-asymmetric generalization') is already covered by existing vault terminology or is too paper-local, and the proposed open question is standard boilerplate future work. Thus no items are approved.

### Rejected Candidates
- [open_question] Real-World Transportation Extension (`real-world-transportation-extension`) - not_novel: Boilerplate future work requesting real-world application extension without a specific unresolved technical mechanism or bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

