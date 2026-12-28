---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) to allocate costs among independent logistics providers pooling shipments on shared tradelane platforms over time. By defining a two-stage rule—minimizing total subsidy via linear programming followed by Shapley tie-breaking via quadratic programming—the method guarantees fairness, stability, and consistency with minimal non-negative subsidies. Leveraging factor graph inference over tradelane structures avoids explicit coalition enumeration, enabling the exact rule to scale to platforms with up to 1,280 providers."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
  - "logistics"
timestamp: "2026-12-28T13:50:24Z"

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
    description: "A dynamic cost-sharing framework ensuring fairness, stability, and consistency through minimal non-negative subsidies."
datasets:
  []
open_questions:
  - name: "strategic-early-arrival-incentives-in-dynamic-cost-sharing"
    description: "Investigate how to incorporate strategic entry, false-name proofness, and incentive mechanisms for early arrival (I4EA) alongside core stability in dynamic cost-sharing games with graphical structures."
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:50:24Z"
created_at: "2026-12-28T13:50:24Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) to allocate costs among independent logistics providers pooling shipments on shared tradelane platforms over time. By defining a two-stage rule—minimizing total subsidy via linear programming followed by Shapley tie-breaking via quadratic programming—the method guarantees fairness, stability, and consistency with minimal non-negative subsidies. Leveraging factor graph inference over tradelane structures avoids explicit coalition enumeration, enabling the exact rule to scale to platforms with up to 1,280 providers.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to compute minimal non-negative subsidies restoring coalitional stability and consistency for dynamic Shapley cost sharing.
- Developed a two-stage rule combining a linear program for subsidy minimization and a quadratic program for Shapley value tie-breaking.
- Leveraged tradelane factor graph inference to certify stability without enumerating coalitions, enabling scaling to platforms with up to 1,280 providers.
- Demonstrated via experiments that the exact rule requires average closing subsidies of only 1-7% of total cost and outperforms sequential-Shapley, fairest-core, cost-of-stability, and online marginal-cost baselines.

## Limitations

Computation time increases with graph width and denseness, taking around 20 to 33 minutes for larger market configurations.

## Open Questions & Future Work

- [[strategic-early-arrival-incentives-in-dynamic-cost-sharing]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem-dsfap]]: A dynamic cost-sharing framework ensuring fairness, stability, and consistency through minimal non-negative subsidies.

## Archivist Review

Approved the Dynamic Stable and Fair Allocation Problem (DSFAP) concept as it already exists in the vault under a canonical slug, and reused that existing slug. Approved the open question on strategic entry and incentives, which maps cleanly to existing vault topics or stands on its own merits as a well-defined game-theoretic bottleneck. No datasets met the strict criteria.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem: Central problem formulation establishing a budget-subsidized coalitional guarantee for dynamic graphical cost sharing.

### Approved Open Questions
- Strategic Entry and Incentives for Early Arrival: Extending core-stable dynamic cost sharing to handle strategic timing and misreporting remains an open frontier in algorithmic game theory and collaborative logistics.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

