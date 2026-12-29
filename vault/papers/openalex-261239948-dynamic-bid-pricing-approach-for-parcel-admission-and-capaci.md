---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper investigates the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, addressing admission, placement, and relocation decisions. The authors formulate the problem as an infinite-horizon discounted Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To enhance interpretability, DBP is successfully distilled into shallow decision-tree rules that match DBP performance. Furthermore, DBP scales effectively on a realistic NYC LockerNYC urban network where standard approximate linear programming approaches become intractable."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "last-mile-delivery"
  - "inventory-management"
  - "stochastic-demands"
  - "dynamic-pricing"
  - "logistics"
  - "retail-automation"
timestamp: "2026-12-29T13:14:43Z"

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
  - name: "NYC LockerNYC"
    description: "Realistic urban network dataset based on GoLocker data used for evaluating parcel locker capacity management and routing scalability."
open_questions:
  - name: "integrated-locker-routing-and-learning"
    description: "Integrating locker-capacity control with vehicle routing, courier capacity, and stochastic transportation lead times, nonstationary demand, adaptive rule thresholds, online parameter learning, customer cancellations, pickup incentives, and nonlinear or hybrid reinforcement-learning approximations remains an open direction for future research."
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:14:43Z"
created_at: "2026-12-29T13:14:43Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper investigates the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, addressing admission, placement, and relocation decisions. The authors formulate the problem as an infinite-horizon discounted Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To enhance interpretability, DBP is successfully distilled into shallow decision-tree rules that match DBP performance. Furthermore, DBP scales effectively on a realistic NYC LockerNYC urban network where standard approximate linear programming approaches become intractable.

## Key Contributions

- Developed a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation for parcel locker capacity management
- Formulated an approximate linear programming (ALP) approach and built an AOP-inspired heuristic (H-AOP) as a benchmark
- Distilled DBP into shallow decision-tree rules trained on one million simulated days, achieving 98%, 93%, and 99% decision agreement with DBP
- Demonstrated scalability of DBP on a realistic urban network modeled after NYC LockerNYC (GoLocker) data where ALP is intractable

## Open Questions & Future Work

- [[integrated-locker-routing-and-learning]]

## Archivist Review

Approved the dataset NYC LockerNYC because it is a specific named urban logistics dataset used for evaluation, and approved the open question on integrated locker routing and learning. No concepts met the high bar for standalone novelty across machine learning.

### Approved Open Questions

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

