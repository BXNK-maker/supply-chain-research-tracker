---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Organization of Reserve Capacity"
description: "This paper models how organizations jointly choose reserve capacity and directed access relationships to others' reserves, demonstrating that strict Nash equilibria naturally adopt a core-periphery structure. The analysis reveals nuanced comparative statics, such as higher ordinary activity returns increasing aggregate reserves alongside higher shortage exposure, and highlights implications for endogenous access adjustments on optimal subsidies. Applications span hospital surge planning, emergency response, and decentralized inventory management."
resource: "https://arxiv.org/abs/2612.24960"
tags:
  - "game-theory"
  - "network-analysis"
timestamp: "2026-12-25T11:57:50Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Luiz Carpizo"
  - literal: "Timo Hiller"
issued:
  date-parts:
    - [2026, 12, 15]

# Domain-specific custom fields
paper_id: "2612.24960"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "simultaneous-demand-shocks-and-systemic-disruptionsama"
    description: "Extend the current framework to account for simultaneous demand shocks hitting multiple organizations or system-wide disruptions, rather than relying on the assumption of rare, isolated local demand shocks."
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:57:50Z"
created_at: "2026-12-25T11:57:50Z"
---

# The Organization of Reserve Capacity

**Authors**: Luiz Carpizo, Timo Hiller
**Date**: 2026-12-15
**Paper ID**: [openalex:2612.24960](https://arxiv.org/abs/2612.24960)

## Summary

This paper models how organizations jointly choose reserve capacity and directed access relationships to others' reserves, demonstrating that strict Nash equilibria naturally adopt a core-periphery structure. The analysis reveals nuanced comparative statics, such as higher ordinary activity returns increasing aggregate reserves alongside higher shortage exposure, and highlights implications for endogenous access adjustments on optimal subsidies. Applications span hospital surge planning, emergency response, and decentralized inventory management.

## Key Contributions

- Establishes that every strict Nash equilibrium in the reserve capacity model exhibits a core-periphery structure with core organizations holding more reserves and peripheral organizations relying on external access.
- Shows that in a weighted-star equilibrium, an increased return to ordinary activity can simultaneously raise aggregate reserves and increase exposure to shortages.
- Demonstrates that when access relationships adjust endogenously, the optimal reserve subsidy can diverge from the fixed-link setting.

## Open Questions & Future Work

- [[simultaneous-demand-shocks-and-systemic-disruptionsama]]

## Archivist Review

The paper explores network game theory and reserve capacity allocation, which falls outside core machine learning research and modeling methodologies. The open question is specific to game-theoretic network modeling rather than general ML or operations research bottlenecks.

### Approved Open Questions
- Simultaneous Demand Shocks and Systemic Disruptions: Real-world emergencies and capacity crunches (e.g., pandemics, multi-region disasters, or simultaneous bank runs) frequently involve correlated or simultaneous shocks across multiple nodes, which can fundamentally alter optimal reserve allocations and network resilience.

### Rejected Candidates
- [open_question] Simultaneous Demand Shocks and Systemic Disruptions (`simultaneous-demand-shocks-and-systemic-disruptionsama`) - low_impact: While interesting, the paper does not propose concepts or technical frameworks directly adaptable to core ML or general algorithmic research.

## Links

- [Abstract](https://arxiv.org/abs/2612.24960)
- [PDF](https://arxiv.org/pdf/2612.24960)

