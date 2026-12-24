---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search"
description: "This paper introduces a Graph Neural Network (GNN) that guides $k$-opt local search in the LKH3 solver by predicting whether incumbent edges in vehicle routing problems appear in high-quality reference solutions. By training on symmetric Capacitated Vehicle Routing Problems (CVRP), the model generalizes effectively in a zero-shot manner to asymmetric variants, Traveling Salesman Problems (TSP), and Vehicle Routing Problems with Time Windows (VRPTW). Guided by a stochastic release rule, the learned edge selection mechanism consistently improves baseline performance across six routing variants in terms of primal integral and solution quality."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "routing-solver"
  - "vehicle-routing-problem"
  - "machine-learning"
timestamp: "2026-12-24T12:07:15Z"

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
    description: "A GNN-based edge selection mechanism that guides k-opt local search by predicting which incumbent edges appear in high-quality reference solutions."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:07:15Z"
created_at: "2026-12-24T12:07:15Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

This paper introduces a Graph Neural Network (GNN) that guides $k$-opt local search in the LKH3 solver by predicting whether incumbent edges in vehicle routing problems appear in high-quality reference solutions. By training on symmetric Capacitated Vehicle Routing Problems (CVRP), the model generalizes effectively in a zero-shot manner to asymmetric variants, Traveling Salesman Problems (TSP), and Vehicle Routing Problems with Time Windows (VRPTW). Guided by a stochastic release rule, the learned edge selection mechanism consistently improves baseline performance across six routing variants in terms of primal integral and solution quality.

## Key Contributions

- Proposed a GNN-based edge selector that guides k-opt local search in LKH3 by predicting whether incumbent edges appear in high-quality reference solutions.
- Implemented a stochastic release rule allowing preserved edges to be removed with controlled probability during local search moves.
- Demonstrated zero-shot symmetric-to-asymmetric generalization by training on symmetric CVRP and evaluating across symmetric and asymmetric variants of CVRP, TSP, and VRPTW.
- Improved baseline LKH3 performance across six routing variants, achieving lower mean primal integrals and smaller final gaps to best-known solutions within time limits.

## Limitations

Evaluation relies on time-limit constraints using primal integrals and gaps to best-known solutions.

## Key Concepts

- [[learning-to-select-edges]]: A GNN-based edge selection mechanism that guides k-opt local search by predicting which incumbent edges appear in high-quality reference solutions.

## Archivist Review

Approved the core methodological concept 'learning-to-select-edges' since it is already present in the vault and represents a well-defined approach for guiding local search heuristics in combinatorial optimization. No new open questions or datasets met the strict vault inclusion criteria.

### Approved Concepts
- Learning to Select Edges: Central methodological framework for guiding k-opt local search via edge selection and symmetric-to-asymmetric generalization.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

