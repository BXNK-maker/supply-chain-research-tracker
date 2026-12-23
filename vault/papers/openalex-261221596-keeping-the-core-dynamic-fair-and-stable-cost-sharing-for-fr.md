---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The paper addresses the challenge of fair, stable, and consistent cost-sharing for independent logistics providers pooling shipments on shared platforms over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) and propose a two-stage optimization rule that minimizes subsidies needed to maintain the core property. By exploiting the underlying tradelane factor graph structure, the method verifies stability and computes allocations efficiently without combinatorial coalition enumeration, outperforming existing online and static baselines on synthetic freight platform experiments."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "game-theory"
  - "cost-sharing"
timestamp: "2026-12-23T11:57:30Z"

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
    description: "A dynamic cost-sharing framework that minimizes subsidies to maintain stability, fairness, and consistency as providers join over time."
datasets:
  []
open_questions:
  - name: "strategic-arrival-and-incentives-in-dynamic-cost-sharing"
    description: "Investigate the integration of strategic arrival timing incentives (such as incentives for early arrival, I4EA) alongside core stability in dynamic cost-sharing games, particularly addressing potential provider misreporting, false-name participation, and the single-large-lane regime where per-lane decompositions become computationally intractable."
skill: "GeneralMLSkill"
processed_at: "2026-12-23T11:57:30Z"
created_at: "2026-12-23T11:57:30Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The paper addresses the challenge of fair, stable, and consistent cost-sharing for independent logistics providers pooling shipments on shared platforms over time. The authors formulate the Dynamic Stable and Fair Allocation Problem (DSFAP) and propose a two-stage optimization rule that minimizes subsidies needed to maintain the core property. By exploiting the underlying tradelane factor graph structure, the method verifies stability and computes allocations efficiently without combinatorial coalition enumeration, outperforming existing online and static baselines on synthetic freight platform experiments.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to ensure fairness, stability, and consistency in dynamic cost-sharing games.
- Designed a two-stage rule combining a linear program for total subsidy minimization and a quadratic program for Shapley value proximity.
- Leveraged tradelane factor graphs to verify stability without enumerating coalitions, enabling scaling to large platforms.
- Demonstrated on synthetic freight platforms that the approach requires only 1-7% average closing subsidies and outperforms baselines.

## Limitations

The computation time scales with the width of the elimination order on denser factor graphs, taking around 20 minutes to 33 minutes for larger configurations.

## Open Questions & Future Work

- [[strategic-arrival-and-incentives-in-dynamic-cost-sharing]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem]]: A dynamic cost-sharing framework that minimizes subsidies to maintain stability, fairness, and consistency as providers join over time.

## Archivist Review

Approved the overarching Dynamic Stable and Fair Allocation Problem concept as it is already present in the vault and maps directly to the paper's main contribution. Approved the open question regarding strategic arrival incentives in dynamic cost-sharing as it highlights a persistent game-theoretic bottleneck.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem: Introduces a formal problem and solution framework combining coalitional stability, fairness, and consistency for dynamic cost-sharing games.

### Approved Open Questions
- Strategic Arrival and Incentives in Dynamic Cost Sharing: This problem is technically important because current dynamic cost-sharing mechanisms either guarantee individual-level incentives for early arrival under exact budget balance or coalitional core stability with subsidies, but achieving both simultaneously while handling strategic manipulations or dense/single-lane networks remains an unresolved challenge in algorithmic game theory.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

