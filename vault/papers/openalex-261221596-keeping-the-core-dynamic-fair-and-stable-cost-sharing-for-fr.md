---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent logistics providers pool shipments over shared tradelanes. They propose a two-stage optimization rule utilizing linear and quadratic programming to compute minimal subsidies that ensure individual rationality, coalitional stability, and consistency as providers arrive sequentially. By exploiting factor graph inference over the tradelane structure, the method scales to large platforms with over a thousand providers while maintaining strong fairness and stability guarantees compared to baseline methods."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
  - "routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-18T10:56:50Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shih-Fen Cheng"
  - literal: "Pang-Jin Tan"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.21596"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "dynamic-stable-and-fair-allocation-problem"
    description: "A dynamic cost-sharing formulation that computes the Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency over time."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-18T10:56:50Z"
created_at: "2026-12-18T10:56:50Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent logistics providers pool shipments over shared tradelanes. They propose a two-stage optimization rule utilizing linear and quadratic programming to compute minimal subsidies that ensure individual rationality, coalitional stability, and consistency as providers arrive sequentially. By exploiting factor graph inference over the tradelane structure, the method scales to large platforms with over a thousand providers while maintaining strong fairness and stability guarantees compared to baseline methods.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) for graphical cooperative games with dynamic provider arrivals.
- Developed a two-stage optimization rule combining linear and quadratic programming to minimize subsidy while preserving Shapley proximity, stability, and consistency.
- Leveraged tradelane factor graph inference to certify stability without enumerating coalitions, enabling scaling to platforms with up to 1,280 providers.
- Demonstrated via synthetic experiments that the approach runs efficiently, requires minimal subsidies (1-7% of total cost), and outperforms sequential-Shapley and fairest-core baselines.

## Limitations

Future work could explore relaxed structural assumptions or extend the approach to handle more complex stochastic demand patterns and varying service levels in large-scale logistics networks.

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem]]: A dynamic cost-sharing formulation that computes the Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency over time.

## Archivist Review

Approved the single core methodological concept 'dynamic-stable-and-fair-allocation-problem' which is already present in the existing vault, and preserved its established canonical entry.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem: Introduces a new formulation and optimization approach for dynamic cost sharing in graphical cooperative games with coalitional stability guarantees.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

