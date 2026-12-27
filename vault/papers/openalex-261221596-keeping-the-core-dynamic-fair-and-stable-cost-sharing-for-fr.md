---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) to manage cost sharing among independent logistics providers pooling shipments on shared platforms over time. Because cost games are graphical, the authors propose a two-stage rule utilizing linear programming to minimize non-negative subsidies and quadratic programming to track the Shapley value, certified efficiently via tradelane factor graphs without enumerating coalitions. Experiments on synthetic freight platforms with up to 1,280 providers show that the approach maintains fairness, stability, and consistency with minimal subsidies (1-7%) while outperforming existing baselines."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "cooperative-games"
  - "logistics"
  - "game-theory"
timestamp: "2026-12-27T11:31:53Z"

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
    description: "A problem formulation and two-stage algorithmic rule for dynamic, fair, and stable cost sharing in graphical cooperative games where players arrive over time."
datasets:
  []
open_questions:
  - name: "strategic-early-arrival-incentives-in-dynamic-cost-sharing"
    description: "Investigate how to simultaneously provide core stability, fairness, and strategic incentives for early arrival alongside dynamic consistency in online cooperative cost-sharing games."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:31:53Z"
created_at: "2026-12-27T11:31:53Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) to manage cost sharing among independent logistics providers pooling shipments on shared platforms over time. Because cost games are graphical, the authors propose a two-stage rule utilizing linear programming to minimize non-negative subsidies and quadratic programming to track the Shapley value, certified efficiently via tradelane factor graphs without enumerating coalitions. Experiments on synthetic freight platforms with up to 1,280 providers show that the approach maintains fairness, stability, and consistency with minimal subsidies (1-7%) while outperforming existing baselines.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to address fairness, stability, and consistency in dynamic cost sharing for graphical cooperative games.
- Developed a two-stage rule combining a linear program to minimize total subsidy and a quadratic program to break ties toward the Shapley value.
- Leveraged tradelane factor graphs to decompose Shapley values per lane, cache across arrivals, and certify stability without enumerating coalitions.
- Demonstrated via synthetic experiments with up to 1,280 providers that the method requires only 1-7% average closing subsidies and outperforms sequential-Shapley, fairest-core, and online marginal-cost baselines.

## Limitations

Execution time scales with the width of the elimination order in the tradelane factor graph, taking up to 20 to 33 minutes for larger or denser problem instances.

## Open Questions & Future Work

- [[strategic-early-arrival-incentives-in-dynamic-cost-sharing]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem-dsfap]]: A problem formulation and two-stage algorithmic rule for dynamic, fair, and stable cost sharing in graphical cooperative games where players arrive over time.

## Archivist Review

Approved the core problem formulation (DSFAP) and its associated open question regarding strategic early arrival incentives in dynamic cost-sharing games. No distinct datasets were approved as the evaluation relies on synthetic instances without a standalone named benchmark.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem: Introduces a novel formulation and two-stage allocation rule (linear program followed by quadratic program) for dynamic cost sharing in graphical cooperative games.

### Approved Open Questions
- Strategic Early Arrival Incentives: Connecting coalitional stability guarantees under dynamic arrivals with strategy-proof early-arrival incentives remains a major theoretical challenge in algorithmic game theory and collaborative platforms.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

