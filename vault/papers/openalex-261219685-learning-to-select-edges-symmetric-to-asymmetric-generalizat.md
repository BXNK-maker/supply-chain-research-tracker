---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search"
description: "The authors propose a Graph Neural Network (GNN) to guide k-opt local search in LKH3 by identifying promising edges that appear in high-quality reference solutions. By training the selector on symmetric CVRP instances and applying a stochastic release rule, the method demonstrates robust symmetric-to-asymmetric generalization. Evaluations across six routing problem variants, including asymmetric CVRP, TSP, and VRPTW, show improvements in both mean primal integral and final gap to the best-known solution."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "travelling-salesman-problem"
  - "vehicle-routing-problem"
  - "machine-learning"
  - "routing-solver"
timestamp: "2026-12-25T11:56:29Z"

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
  - name: "symmetric-to-asymmetric-generalization"
    description: "A generalization paradigm allowing models trained on symmetric routing instances to solve asymmetric variants."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:56:29Z"
created_at: "2026-12-25T11:56:29Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

The authors propose a Graph Neural Network (GNN) to guide k-opt local search in LKH3 by identifying promising edges that appear in high-quality reference solutions. By training the selector on symmetric CVRP instances and applying a stochastic release rule, the method demonstrates robust symmetric-to-asymmetric generalization. Evaluations across six routing problem variants, including asymmetric CVRP, TSP, and VRPTW, show improvements in both mean primal integral and final gap to the best-known solution.

## Key Contributions

- Proposes a GNN-guided k-opt local search mechanism for LKH3 that predicts promising edges in incumbent solutions of Vehicle Routing Problems.
- Introduces a symmetric-to-asymmetric generalization framework where edge selectors trained on symmetric CVRP are evaluated on asymmetric variants, TSP, and VRPTW.
- Achieves lower mean primal integral and smaller mean gap to best-known solutions across six routing variants compared to the baseline.

## Key Concepts

- [[symmetric-to-asymmetric-generalization]]: A generalization paradigm allowing models trained on symmetric routing instances to solve asymmetric variants.

## Archivist Review

Approved the core concept of symmetric-to-asymmetric generalization for routing optimization as it represents a distinct and reusable transfer paradigm. Rejected the open question as boilerplate future work about applying models to real-world scenarios.

### Approved Concepts
- Symmetric-to-Asymmetric Generalization: Enables models trained on symmetric variants to generalize effectively to asymmetric routing problems.

### Rejected Candidates
- [open_question] Real-World Transportation Evaluation (`real-world-transportation-evaluation`) - other: Standard future work request to test on real-world scenarios without identifying a precise mechanistic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

