---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "The paper studies dynamic parcel-locker capacity management under stochastic demand and uncertain customer pickup behavior, formulating the problem as an infinite-horizon discounted Markov decision process. To achieve scalability in large urban networks where approximate linear programming becomes intractable, the authors develop a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. Furthermore, DBP is successfully distilled into interpretable shallow decision-tree rules that match the performance of the complex policy while offering high operational transparency."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "operations-research"
  - "last-mile-delivery"
  - "dynamic-pricing"
  - "resource-allocation"
timestamp: "2027-01-02T11:53:27Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shahryar Moradi"
  - literal: "Antoine Sauré"
  - literal: "Jonathan Patrick"
issued:
  date-parts:
    - [2026, 12, 23]

# Domain-specific custom fields
paper_id: "2612.39948"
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
processed_at: "2027-01-02T11:53:27Z"
created_at: "2027-01-02T11:53:27Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

The paper studies dynamic parcel-locker capacity management under stochastic demand and uncertain customer pickup behavior, formulating the problem as an infinite-horizon discounted Markov decision process. To achieve scalability in large urban networks where approximate linear programming becomes intractable, the authors develop a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. Furthermore, DBP is successfully distilled into interpretable shallow decision-tree rules that match the performance of the complex policy while offering high operational transparency.

## Key Contributions

- Formulated parcel-locker capacity management under stochastic demand and uncertain pickups as an infinite-horizon discounted Markov decision process.
- Developed a scalable dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation.
- Proposed an approximate linear programming (ALP) approach, its approximate optimal policy (AOP), and an AOP-inspired heuristic (H-AOP).
- Distilled DBP into shallow decision-tree rules trained on one million simulated days, achieving 93-99% agreement with DBP and statistically indistinguishable profit.
- Demonstrated through realistic urban network experiments (modeled after NYC LockerNYC data) that DBP scales effectively and outperforms alternative policies.

## Archivist Review

Strict review applied: no concepts or datasets were provided, and the open questions are domain-specific applications in operations research rather than reusable general ML or algorithmic bottlenecks. All candidates were rejected to maintain vault purity.

### Rejected Candidates
- [open_question] Integrated Parcel Locker Management (`integrated-parcel-locker-management`) - not_reusable: This question is highly specific to the operations research domain of parcel locker management and does not represent a general, reusable machine learning research bottleneck.
- [open_question] Scalable Interpretable Locker Rules (`scalable-interpretable-locker-rules`) - not_reusable: This is a narrow application-specific question about translating threshold rules for smart locker networks rather than a fundamental machine learning or broader algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

