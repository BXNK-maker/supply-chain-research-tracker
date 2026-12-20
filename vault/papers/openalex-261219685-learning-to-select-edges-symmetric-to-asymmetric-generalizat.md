---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search"
description: "The authors propose a Graph Neural Network (GNN) to guide $k$-opt local search in LKH3 by predicting which incumbent edges are likely to appear in high-quality reference solutions for Vehicle Routing Problems (VRPs). By prioritizing the removal of non-preserved edges while incorporating a stochastic release rule, the method improves local search efficiency. Trained solely on the symmetric Capacitated Vehicle Routing Problem (CVRP), the edge selector demonstrates strong symmetric-to-asymmetric generalization across TSP, CVRP, and VRPTW variants, consistently outperforming the LKH3 baseline in primal integral and final solution gap."
resource: "https://arxiv.org/abs/2612.19685"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
  - "vehicle-routing-problem"
  - "machine-learning"
timestamp: "2026-12-20T10:33:15Z"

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
processed_at: "2026-12-20T10:33:15Z"
created_at: "2026-12-20T10:33:15Z"
---

# Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search

**Authors**: Bachtiar Herdianto, Christine Solnon
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.19685](https://arxiv.org/abs/2612.19685)

## Summary

The authors propose a Graph Neural Network (GNN) to guide $k$-opt local search in LKH3 by predicting which incumbent edges are likely to appear in high-quality reference solutions for Vehicle Routing Problems (VRPs). By prioritizing the removal of non-preserved edges while incorporating a stochastic release rule, the method improves local search efficiency. Trained solely on the symmetric Capacitated Vehicle Routing Problem (CVRP), the edge selector demonstrates strong symmetric-to-asymmetric generalization across TSP, CVRP, and VRPTW variants, consistently outperforming the LKH3 baseline in primal integral and final solution gap.

## Key Contributions

- Proposed a GNN that guides $k$-opt local search in LKH3 by identifying promising edges in an incumbent solution of VRPs
- Trained the edge selector exclusively on the symmetric CVRP and successfully generalized to asymmetric variants of CVRP, TSP, and VRPTW
- Improved the LKH3 baseline across six routing variants, achieving lower mean primal integrals and smaller gaps to best-known solutions

## Links

- [Abstract](https://arxiv.org/abs/2612.19685)
- [PDF](https://arxiv.org/pdf/2612.19685)

