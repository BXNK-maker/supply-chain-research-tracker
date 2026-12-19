---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent providers join dynamically over time. The authors propose a two-stage rule minimizing subsidies to achieve fair, stable, and consistent cost-sharing allocations using tradelane factor graph inference to bypass exponential coalition enumeration. Experiments show the approach scales to over a thousand providers with minimal subsidy overhead compared to standard baselines."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
timestamp: "2026-12-19T10:27:46Z"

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
processed_at: "2026-12-19T10:27:46Z"
created_at: "2026-12-19T10:27:46Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent providers join dynamically over time. The authors propose a two-stage rule minimizing subsidies to achieve fair, stable, and consistent cost-sharing allocations using tradelane factor graph inference to bypass exponential coalition enumeration. Experiments show the approach scales to over a thousand providers with minimal subsidy overhead compared to standard baselines.

## Key Contributions

- Formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) to maintain fair, stable, and consistent cost sharing for dynamic freight platforms.
- Proposes a two-stage rule combining a linear program for minimum subsidy and a quadratic program for Shapley value alignment, guaranteeing individual rationality and coalitional stability.
- Leverages tradelane factor graph inference to efficiently certify stability without enumerating coalitions, enabling scalability to large instances up to 1,280 providers.
- Demonstrates through synthetic experiments that the approach requires low closing subsidies (1-7% of total cost) and outperforms sequential-Shapley, fairest-core, and online marginal-cost baselines.

## Archivist Review

Applied strict scarcity and novelty filters. No new concepts or open questions met the high threshold for permanent standalone vault notes.

### Rejected Candidates
- [open_question] Strategic and Dense Logistics Cost Sharing (`strategic-and-dense-logistics-cost-sharing`) - paper_local: The question primarily lists paper-local extensions like strategic departures, false-name bids, and single-lane regimes without constituting a generalizable open technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

