---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper investigates dynamic cost sharing for independent logistics providers pooling shipments on shared platforms, where induced cost games are graphical and form over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) to address the lack of stability and consistency in standard Shapley-based allocations by introducing a minimal subsidy rule. By exploiting the underlying tradelane factor graph structure, the proposed two-stage optimization approach scales efficiently to thousands of providers while guaranteeing coalitional stability without full coalition enumeration."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
  - "combinatorial-optimization"
timestamp: "2026-12-21T12:31:07Z"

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
  - name: "strategic-misreporting-and-incentive-compatible-early-arrival-in-dynamic-cost-sharing"
    description: "Develop cost-sharing and allocation mechanisms under strategic misreporting, false-name participation, and dynamic arrival settings that simultaneously satisfy incentives for early arrival (I4EA) alongside core stability and fairness guarantees."
skill: "GeneralMLSkill"
processed_at: "2026-12-21T12:31:07Z"
created_at: "2026-12-21T12:31:07Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper investigates dynamic cost sharing for independent logistics providers pooling shipments on shared platforms, where induced cost games are graphical and form over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) to address the lack of stability and consistency in standard Shapley-based allocations by introducing a minimal subsidy rule. By exploiting the underlying tradelane factor graph structure, the proposed two-stage optimization approach scales efficiently to thousands of providers while guaranteeing coalitional stability without full coalition enumeration.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to compute dynamic, fair, and stable cost-sharing allocations in graphical cost games.
- Developed a two-stage computational rule combining a linear program for subsidy minimization and a quadratic program for Shapley value alignment.
- Leveraged tradelane factor graphs to verify stability without enumerating coalitions, enabling scaling to large platforms with up to 1,280 providers.
- Demonstrated through experiments that the proposed rule requires low closing subsidies (1-7% of total cost) while maintaining fairness, stability, and consistency against baselines.

## Open Questions & Future Work

- [[strategic-misreporting-and-incentive-compatible-early-arrival-in-dynamic-cost-sharing]]

## Archivist Review

Evaluated the paper against rigorous vault standards. The single proposed open question on strategic misreporting and incentive compatibility in dynamic cooperative cost sharing represents a meaningful game-theoretic research direction beyond a single paper and was approved. No concepts or datasets met the strict novelty and standalone reusability criteria.

### Approved Open Questions
- Strategic Misreporting and Early Arrival Incentives: Extending dynamic fair and stable cost-sharing frameworks to handle strategic gaming, capacity/request misreporting, and incentive-compatible early arrival is crucial for real-world deployment in decentralized collaborative logistics platforms where participants may act strategically.

### Rejected Candidates
- [open_question] Strategic Misreporting and Early Arrival Incentives (`strategic-misreporting-and-incentive-compatible-early-arrival-in-dynamic-cost-sharing`) - other: Approved.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

