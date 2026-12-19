---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search"
description: "The authors propose a Graph Neural Network-based edge selector to guide k-opt local search heuristics in LKH3 for Vehicle Routing Problems by predicting which edges are preserved in high-quality reference solutions. Incorporating a stochastic release rule alongside this edge selection enables effective symmetric-to-asymmetric generalization. Evaluated across six routing variants including TSP, CVRP, and VRPTW, the proposed method consistently improves both solution quality and convergence speed over baseline LKH3."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "routing-solver"
  - "machine-learning"
timestamp: "2026-12-19T10:32:18Z"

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
processed_at: "2026-12-19T10:32:18Z"
created_at: "2026-12-19T10:32:18Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

The authors propose a Graph Neural Network-based edge selector to guide k-opt local search heuristics in LKH3 for Vehicle Routing Problems by predicting which edges are preserved in high-quality reference solutions. Incorporating a stochastic release rule alongside this edge selection enables effective symmetric-to-asymmetric generalization. Evaluated across six routing variants including TSP, CVRP, and VRPTW, the proposed method consistently improves both solution quality and convergence speed over baseline LKH3.

## Key Contributions

- Proposes a Graph Neural Network edge selector to guide k-opt local search in LKH3 for Vehicle Routing Problems.
- Introduces a stochastic release rule combining edge preservation with randomized moves to balance exploitation and exploration.
- Demonstrates zero-shot symmetric-to-asymmetric generalization by training on symmetric CVRP and evaluating across six routing variants including TSP, CVRP, and VRPTW.

## Limitations

Evaluated specifically within the LKH3 framework and tested for generalization under a time limit using primal integral and final gap.

## Archivist Review

Applied strict scarcity and novelty filters. The candidate open question about real-world scenarios represents standard future application testing rather than a core theoretical bottleneck, and no vault-worthy concepts or datasets were proposed.

### Rejected Candidates
- [open_question] Real-World Transportation Scenario Evaluation (`real-world-transportation-evaluation`) - weak_evidence: This is a standard future work suggestion for real-world testing rather than an explicit unresolved technical or algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

