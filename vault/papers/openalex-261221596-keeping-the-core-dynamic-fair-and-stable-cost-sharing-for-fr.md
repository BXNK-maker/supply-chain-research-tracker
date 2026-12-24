---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) for cost sharing among independent logistics providers pooling shipments on shared platforms. Because provider interactions form a graphical cost game dynamically over time, standard Shapley cost allocations lack stability and consistency. The authors propose a two-stage rule—minimizing subsidies via a linear program and breaking ties via a quadratic program—that guarantees fairness, stability, and consistency at every step. By exploiting the underlying tradelane factor graph structure, the method scales efficiently without enumerating coalitions, successfully handling platforms with up to 1,280 providers with low subsidy requirements."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
timestamp: "2026-12-24T12:03:05Z"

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
    description: "A cost-sharing formulation where providers pay their Shapley cost minus the minimal non-negative subsidy required to restore stability and consistency."
datasets:
  []
open_questions:
  - name: "strategic-arrival-and-incentives-for-early-arrival-in-dynamic-cost-sharing"
    description: "Investigate dynamic allocation mechanisms that simultaneously guarantee core stability, Shapley-anchored fairness, and consistency (online individual rationality) under strategic or arbitrary arrival orderings, while extending beyond static settings or budget-balanced models that sacrifice coalitional guarantees."
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:03:05Z"
created_at: "2026-12-24T12:03:05Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) for cost sharing among independent logistics providers pooling shipments on shared platforms. Because provider interactions form a graphical cost game dynamically over time, standard Shapley cost allocations lack stability and consistency. The authors propose a two-stage rule—minimizing subsidies via a linear program and breaking ties via a quadratic program—that guarantees fairness, stability, and consistency at every step. By exploiting the underlying tradelane factor graph structure, the method scales efficiently without enumerating coalitions, successfully handling platforms with up to 1,280 providers with low subsidy requirements.

## Key Contributions

- Formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) to maintain fairness, stability, and consistency in dynamic cost-sharing games.
- Develops a two-stage rule combining a linear program for subsidy minimization and a quadratic program for Shapley value alignment.
- Leverages a tradelane factor graph structure to enable efficient stability certification and scaling without coalition enumeration.
- Demonstrates through synthetic freight platform experiments that the method runs in seconds to minutes, requires minimal subsidies (1-7%), and outperforms existing baselines.

## Open Questions & Future Work

- [[strategic-arrival-and-incentives-for-early-arrival-in-dynamic-cost-sharing]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem]]: A cost-sharing formulation where providers pay their Shapley cost minus the minimal non-negative subsidy required to restore stability and consistency.

## Archivist Review

Approved the central concept note for Dynamic Stable and Fair Allocation Problem and the open question regarding strategic arrival and incentives in dynamic cost sharing. Both items are well-supported, reusable, and fit the existing knowledge vault structure without duplication.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem: Central formulation introduced by the paper to handle fair and stable cost sharing over time under dynamic arrivals.

### Approved Open Questions
- Strategic Arrival and Incentives in Dynamic Cost Sharing: Addressing strategic arrival timings and merging core-stability coalitional guarantees with early arrival incentives remains a key unresolved challenge in dynamic cooperative games and collaborative logistics.

### Rejected Candidates
- [open_question] Strategic Arrival and I4EA in Dynamic Cost Sharing (`strategic-arrival-and-incentives-for-early-arrival-in-dynamic-cost-sharing`) - other: Rewriting the title slightly to align with existing vault style and naming conventions.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

