---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper investigates cost-sharing mechanisms for freight forwarding platforms where independent logistics providers pool shipments dynamically over shared tradelanes, inducing a graphical cooperative game. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) and propose a two-stage optimization rule using linear and quadratic programming to compute fair, stable, and consistent cost allocations with minimal non-negative subsidies. By exploiting the underlying tradelane factor graph structure, the proposed method scales efficiently to large instances with over a thousand providers without requiring explicit enumeration of all coalitions."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "combinatorial-optimization"
  - "fleet-scheduling"
timestamp: "2026-12-16T15:44:37Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T15:44:37Z"
created_at: "2026-12-16T15:44:37Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper investigates cost-sharing mechanisms for freight forwarding platforms where independent logistics providers pool shipments dynamically over shared tradelanes, inducing a graphical cooperative game. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) and propose a two-stage optimization rule using linear and quadratic programming to compute fair, stable, and consistent cost allocations with minimal non-negative subsidies. By exploiting the underlying tradelane factor graph structure, the proposed method scales efficiently to large instances with over a thousand providers without requiring explicit enumeration of all coalitions.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to address instability and inconsistency in dynamic online cost sharing for graphical cooperative games in logistics platforms.
- Developed a two-stage computational rule combining linear programming (to minimize subsidy) and quadratic programming (to break ties toward the Shapley value) that guarantees fairness, stability, and consistency at every step.
- Leveraged the underlying tradelane factor graph structure to scale coalition stability certification without enumerating exponential coalitions, achieving execution times of seconds to minutes on platforms with up to 1,280 providers.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

