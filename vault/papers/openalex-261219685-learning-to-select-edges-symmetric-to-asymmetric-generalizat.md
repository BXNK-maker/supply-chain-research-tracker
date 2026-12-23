---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search"
description: "This paper proposes a Graph Neural Network to guide k-opt local search in LKH3 for Vehicle Routing Problems by predicting which incumbent edges are preserved in high-quality reference solutions. By combining preferential removal of non-preserved edges with a stochastic release rule, the method achieves symmetric-to-asymmetric generalization, improving solution quality and primal integral across six routing variants when trained solely on symmetric CVRP."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
timestamp: "2026-12-23T12:03:39Z"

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
  - name: "learning-to-select-edges"
    description: "A Graph Neural Network that guides k-opt local search by predicting whether incumbent edges appear in a high-quality reference solution."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:03:39Z"
created_at: "2026-12-23T12:03:39Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient k-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

This paper proposes a Graph Neural Network to guide k-opt local search in LKH3 for Vehicle Routing Problems by predicting which incumbent edges are preserved in high-quality reference solutions. By combining preferential removal of non-preserved edges with a stochastic release rule, the method achieves symmetric-to-asymmetric generalization, improving solution quality and primal integral across six routing variants when trained solely on symmetric CVRP.

## Key Contributions

- Proposed a Graph Neural Network to guide k-opt local search in LKH3 by predicting which incumbent edges are preserved in high-quality reference solutions.
- Introduced a stochastic release rule allowing preserved edges to be removed selectively to balance search exploration and exploitation.
- Demonstrated robust symmetric-to-asymmetric generalization by training on symmetric CVRP and evaluating across symmetric and asymmetric variants of CVRP, TSP, and VRPTW, improving both final gap and primal integral over the LKH3 baseline.

## Key Concepts

- [[learning-to-select-edges]]: A Graph Neural Network that guides k-opt local search by predicting whether incumbent edges appear in a high-quality reference solution.

## Archivist Review

Approved the central concept 'Learning to Select Edges' as a reusable and well-formulated GNN guidance technique for local search in routing solvers. Rejected the open question because it represents generic future work proposing real-world deployment evaluation rather than an unresolved theoretical or algorithmic bottleneck.

### Approved Concepts
- Learning to Select Edges: Introduces a GNN-guided edge selection mechanism for k-opt local search in routing solvers that generalizes across symmetric and asymmetric VRP variants.

### Rejected Candidates
- [open_question] Real-World Transportation Scenario Evaluation (`real-world-transportation-evaluation`) - low_impact: Boilerplate future work requesting real-world application evaluation without specifying a concrete technical or algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

