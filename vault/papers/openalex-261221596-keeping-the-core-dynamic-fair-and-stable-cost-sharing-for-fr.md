---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "Independent logistics providers pooling shipments on shared platforms induce graphical cost games that form dynamically over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP), which subtracts the smallest non-negative subsidy from Shapley costs to restore stability and consistency. A scalable two-stage optimization rule leveraging tradelane factor graph structures ensures efficient computation and coalitional guarantees without enumerating coalitions. Experiments on synthetic freight platforms demonstrate that the approach maintains fairness, stability, and consistency while requiring modest closing subsidies."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
timestamp: "2026-12-26T11:24:02Z"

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
  - name: "dynamic-stable-and-fair-allocation-problem-dsfap"
    description: "A cost-sharing formulation where each provider pays its Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency."
datasets:
  []
open_questions:
  - name: "strategic-dynamic-cost-sharing-extensions"
    description: "Future research needs to address provider departures, the single-large-lane regime, strategic misreporting of requests or capacity, false-name participation, and incentive-compatible early arrival guarantees alongside core stability."
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:24:02Z"
created_at: "2026-12-26T11:24:02Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

Independent logistics providers pooling shipments on shared platforms induce graphical cost games that form dynamically over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP), which subtracts the smallest non-negative subsidy from Shapley costs to restore stability and consistency. A scalable two-stage optimization rule leveraging tradelane factor graph structures ensures efficient computation and coalitional guarantees without enumerating coalitions. Experiments on synthetic freight platforms demonstrate that the approach maintains fairness, stability, and consistency while requiring modest closing subsidies.

## Key Contributions

- Formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) to compute cost allocations that are simultaneously fair, stable, and consistent under dynamic provider arrivals.
- Proposes a two-stage rule combining a linear program (minimizing total subsidy) and a quadratic program (breaking ties toward the Shapley value).
- Leverages tradelane factor graph structures to verify stability without enumerating coalitions, enabling scalable computation in seconds to minutes on synthetic freight platforms with up to 1,280 providers.

## Open Questions & Future Work

- [[strategic-dynamic-cost-sharing-extensions]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem-dsfap]]: A cost-sharing formulation where each provider pays its Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency.

## Archivist Review

Approved the central game-theoretic concept of DSFAP and its associated open questions regarding strategic extensions and departures in dynamic cost sharing. No datasets met the criteria for standalone vault notes.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem (DSFAP): Core problem formulation introduced by the paper to achieve dynamic fair, stable, and consistent cost sharing in graphical cost games.

### Approved Open Questions
- Extensions for Dynamic Cost Sharing: Crucial for extending dynamic cost-sharing mechanisms from purely additive sequential arrivals to fully strategic, robust, and open multi-agent logistics platforms.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

