---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Service location flexibility in dynamic vehicle routing"
description: "This paper studies service location flexibility—such as utilizing parcel lockers or delivery robots to serve customers within a nearby radius r—within the context of the dynamic traveling repairman problem. Using a heavy-traffic asymptotic analysis as on-site load rho approaches one, the authors prove that flexibility significantly reduces the optimal mean system time from O((1-rho)^(-2)) down to O((1-rho)^(-1)(1+min{1/r, 1/(1-rho)})). Furthermore, they show that a simple fixed covering route achieves this optimal order when the radius r is on the order of 1-rho or larger."
resource: "https://arxiv.org/abs/2611.31596"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
timestamp: "2026-12-05T13:58:28Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Gérard P. Cachon"
  - literal: "Bora Cetin"
  - literal: "Sophie H. Yu"
  - literal: "Gérard P. Cachon"
  - literal: "Bora Cetin"
  - literal: "Sophie H. Yu"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2611.31596"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "customer-acceptance-service-location-flexibility"
    description: "It remains an empirical question whether customers would accept pickup distances that yield substantial travel and wait time savings in a practical delivery system, or how carriers should allocate a fixed budget of service radii across customers in dense versus sparse neighborhoods."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:58:28Z"
created_at: "2026-12-05T13:58:28Z"
---

# Service location flexibility in dynamic vehicle routing

**Authors**: Gérard P. Cachon, Bora Cetin, Sophie H. Yu, Gérard P. Cachon, Bora Cetin, Sophie H. Yu
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31596](https://arxiv.org/abs/2611.31596)

## Summary

This paper studies service location flexibility—such as utilizing parcel lockers or delivery robots to serve customers within a nearby radius r—within the context of the dynamic traveling repairman problem. Using a heavy-traffic asymptotic analysis as on-site load rho approaches one, the authors prove that flexibility significantly reduces the optimal mean system time from O((1-rho)^(-2)) down to O((1-rho)^(-1)(1+min{1/r, 1/(1-rho)})). Furthermore, they show that a simple fixed covering route achieves this optimal order when the radius r is on the order of 1-rho or larger.

## Key Contributions

- Analyzes service location flexibility in the dynamic traveling repairman problem where a vehicle can serve customers within a radius r of their location.
- Proves that in heavy traffic (as on-site load rho tends to 1), the optimal mean system time is of order (1-rho)^(-1)(1+min{1/r, 1/(1-rho)}), improving upon the classical (1-rho)^(-2) bound without flexibility.
- Demonstrates that when the flexibility radius r is on the order of 1-rho or larger, a simple fixed covering route (e.g., passing within r of every location) achieves the optimal order.

## Open Questions & Future Work

- [[customer-acceptance-service-location-flexibility]]

## Archivist Review

Applied strict selectivity: no concepts met the threshold for reusable machine learning or algorithmic primitives, and the single open question was rejected as a localized empirical last-mile logistics issue rather than a core computational bottleneck.

### Approved Open Questions
- Customer acceptance of pickup distances: Understanding customer willingness to accept pickup distance flexibility bridges theoretical vehicle routing models with empirical last-mile logistics implementation and cost-benefit trade-offs.

### Rejected Candidates
- [open_question] Customer acceptance of pickup distances (`customer-acceptance-service-location-flexibility`) - low_impact: The open question focuses on an empirical question about consumer behavior and last-mile logistics implementation rather than an algorithmic or theoretical machine learning bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31596)
- [PDF](https://arxiv.org/pdf/2611.31596)

