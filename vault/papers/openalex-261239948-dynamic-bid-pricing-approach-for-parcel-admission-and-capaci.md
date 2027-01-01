---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, formulating it as an infinite-horizon discounted Markov decision process. To achieve scalability in large networks, the authors develop a dynamic bid-price policy (DBP) based on a fluid relaxation, along with approximate linear programming benchmarks and interpretable decision-tree distillation. Results show that DBP outperforms existing heuristics and scales effectively to realistic urban networks like NYC LockerNYC where standard approximation approaches become intractable."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "last-mile-delivery"
  - "operations-research"
  - "dynamic-pricing"
  - "resource-allocation"
timestamp: "2027-01-01T13:22:11Z"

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
processed_at: "2027-01-01T13:22:11Z"
created_at: "2027-01-01T13:22:11Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, formulating it as an infinite-horizon discounted Markov decision process. To achieve scalability in large networks, the authors develop a dynamic bid-price policy (DBP) based on a fluid relaxation, along with approximate linear programming benchmarks and interpretable decision-tree distillation. Results show that DBP outperforms existing heuristics and scales effectively to realistic urban networks like NYC LockerNYC where standard approximation approaches become intractable.

## Key Contributions

- Formulates the smart locker capacity management problem as an infinite-horizon discounted Markov decision process with stochastic pickups and hard deadlines.
- Develops a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation to handle admission, placement, and relocation decisions.
- Proposes an approximate linear programming (ALP) approach and an AOP-inspired heuristic (H-AOP) for benchmarking.
- Distills DBP into shallow decision-tree rules trained on one million simulated days that achieve statistically indistinguishable profit while agreeing on 93-99% of operational decisions.
- Demonstrates that DBP scales effectively to a realistic urban network modeled after NYC LockerNYC data where ALP becomes intractable.

## Limitations

Evaluated primarily on base instances and NYC LockerNYC data; relies on accurate modeling of customer preference profiles and stochastic pickups.

## Archivist Review

The paper studies dynamic bid pricing and fluid relaxations for smart locker capacity management. No reusable novel ML architecture or distinct standalone concept meets the strict reusability bar, and the open questions are broad future-work extensions rather than sharp technical bottlenecks.

### Rejected Candidates
- [open_question] Integrated Locker Routing and Learning (`integrated-locker-routing-and-learning-approximations`) - low_impact: Standard multi-direction future work wishlist covering routing, learning, and non-stationary demand rather than a single sharp technical bottleneck.
- [open_question] Multi-Purpose Transaction Locker Allocation (`multi-purpose-transaction-locker-allocation`) - low_impact: Domain extension request for inbound/outbound returns rather than a core methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

