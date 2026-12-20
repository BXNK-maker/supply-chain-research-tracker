---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper investigates dynamic fair and stable cost sharing for freight forwarding platforms where independent providers pool shipments over shared tradelanes. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP), proposing a two-stage subsidy allocation rule that guarantees individual rationality, coalitional stability, and consistency upon newcomer arrivals. By exploiting the underlying graphical structure of tradelanes, the proposed approach computes Shapley values and certifies stability without enumerating coalitions, scaling efficiently to platforms with over a thousand providers."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
timestamp: "2026-12-20T10:31:22Z"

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
processed_at: "2026-12-20T10:31:22Z"
created_at: "2026-12-20T10:31:22Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper investigates dynamic fair and stable cost sharing for freight forwarding platforms where independent providers pool shipments over shared tradelanes. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP), proposing a two-stage subsidy allocation rule that guarantees individual rationality, coalitional stability, and consistency upon newcomer arrivals. By exploiting the underlying graphical structure of tradelanes, the proposed approach computes Shapley values and certifies stability without enumerating coalitions, scaling efficiently to platforms with over a thousand providers.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding cost sharing under dynamic arrivals.
- Designed a two-stage allocation rule (minimizing total subsidy via linear programming, then breaking ties toward the Shapley value via quadratic programming) that guarantees fairness, stability, and consistency at every step.
- Leveraged tradelane factor graph inference to certify stability without enumerating coalitions, enabling scaling to platforms with up to 1,280 providers.

## Archivist Review

No concepts or open questions met the strict standalone vault threshold. The proposed open question focuses on economic mechanism design and strategic game theory in logistics rather than core machine learning or optimization methodology.

### Rejected Candidates
- [open_question] Strategic Behavior and Dynamic Participation (`strategic-behavior-and-dynamic-participation-in-cost-sharing`) - low_impact: Too specific to economic/game-theoretic cost-sharing games in logistics platforms rather than broader machine learning or algorithmic optimization bottlenecks.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

