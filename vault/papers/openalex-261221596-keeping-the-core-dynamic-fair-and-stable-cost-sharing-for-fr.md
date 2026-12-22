---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "The paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent logistics providers pool shipments over graphical tradelanes. To reconcile fairness, stability, and consistency as providers join sequentially, the authors propose a two-stage rule minimizing non-negative subsidies to maintain core stability. Leveraging tradelane factor graph structures, the exact algorithm scales effectively to large provider networks while requiring minimal subsidy."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
  - "combinatorial-optimization"
timestamp: "2026-12-22T12:23:58Z"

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
    description: "A problem formulation where each provider pays its Shapley cost minus the minimal subsidy required to maintain core stability and fairness over time."
datasets:
  []
open_questions:
  - name: "strategic-manipulation-and-departures-in-dynamic-cost-sharing"
    description: "Extend the dynamic stable and fair allocation framework to account for strategic departures, misreporting of transport requests or container capacities, and false-name participation while preserving core stability and consistency guarantees."
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:23:58Z"
created_at: "2026-12-22T12:23:58Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

The paper formulates the Dynamic Stable and Fair Allocation Problem (DSFAP) for freight forwarding platforms where independent logistics providers pool shipments over graphical tradelanes. To reconcile fairness, stability, and consistency as providers join sequentially, the authors propose a two-stage rule minimizing non-negative subsidies to maintain core stability. Leveraging tradelane factor graph structures, the exact algorithm scales effectively to large provider networks while requiring minimal subsidy.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) for dynamic freight forwarding platforms to achieve fair, stable, and consistent cost allocations.
- Developed a two-stage rule combining linear programming (minimizing total subsidy) and quadratic programming (breaking ties toward the Shapley value).
- Proved that tradelane structure allows exact Shapley value decomposition and efficient stability certification without enumerating all coalitions.
- Demonstrated on 30-provider and 1,280-provider platforms that the method requires only 1-7% subsidy while outperforming sequential-Shapley, fairest-core, and online baseline methods.

## Limitations

Scalability depends on the elimination order's width in the tradelane factor graph, taking up to 20-33 minutes for denser markets with large provider counts.

## Open Questions & Future Work

- [[strategic-manipulation-and-departures-in-dynamic-cost-sharing]]

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem]]: A problem formulation where each provider pays its Shapley cost minus the minimal subsidy required to maintain core stability and fairness over time.

## Archivist Review

Approved the central problem formulation (DSFAP) as a distinct and reusable cooperative game theory problem, and kept the open question regarding strategic manipulation and departures in dynamic cost sharing. Rejected standard game-theoretic tools like Shapley values.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem (DSFAP): Central problem formulation for dynamic cost sharing in graphical cooperative games with sequential arrivals.

### Approved Open Questions
- Strategic Manipulation and Departures in Dynamic Cost-Sharing: Crucial for real-world deployment where participants may attempt to manipulate the system through false reporting or strategic timing, bridging the gap between theoretical cooperative game solutions and robust auction-like protocol design.

### Rejected Candidates
- [concept] Shapley Cost Sharing (`shapley-cost-sharing`) - not_novel: Standard cooperative game theory concept rather than a novel mechanism introduced by the paper.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

