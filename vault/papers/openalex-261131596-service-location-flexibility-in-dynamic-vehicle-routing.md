---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Service location flexibility in dynamic vehicle routing"
description: "This paper studies service location flexibility in the dynamic traveling repairman problem, where a vehicle can serve customers anywhere within a radius r of their location (such as via parcel lockers or delivery robots). Under a heavy-traffic regime where load rho approaches one, the authors derive the optimal scaling of mean system time as a function of r and rho. They prove that flexibility strictly improves the scaling order compared to traditional vehicle routing without location flexibility when r shrinks more slowly than 1-rho. Furthermore, they show that simple fixed covering routes can attain this optimal scaling when r is sufficiently large."
resource: "https://arxiv.org/abs/2611.31596"
tags:
  - "vehicle-routing-problem"
  - "stochastic-demands"
timestamp: "2026-11-30T16:27:47Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:27:47Z"
created_at: "2026-11-30T16:27:47Z"
---

# Service location flexibility in dynamic vehicle routing

**Authors**: Gérard P. Cachon, Bora Cetin, Sophie H. Yu, Gérard P. Cachon, Bora Cetin, Sophie H. Yu
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31596](https://arxiv.org/abs/2611.31596)

## Summary

This paper studies service location flexibility in the dynamic traveling repairman problem, where a vehicle can serve customers anywhere within a radius r of their location (such as via parcel lockers or delivery robots). Under a heavy-traffic regime where load rho approaches one, the authors derive the optimal scaling of mean system time as a function of r and rho. They prove that flexibility strictly improves the scaling order compared to traditional vehicle routing without location flexibility when r shrinks more slowly than 1-rho. Furthermore, they show that simple fixed covering routes can attain this optimal scaling when r is sufficiently large.

## Key Contributions

- Analyzes the dynamic traveling repairman problem with service location flexibility where demands can be served within a radius r of their location.
- Proves that in heavy traffic (as load rho tends to one), the optimal mean system time is of order (1-rho)^{-1}(1+\min\{1/r,1/(1-rho)\}).
- Demonstrates that service location flexibility reduces the order of optimal mean system time compared to the traditional O((1-rho)^{-2}) bound when r shrinks more slowly than 1-rho.
- Shows that when r is on the order of 1-rho or larger, a simple fixed covering route (e.g., a fixed grid route through parcel lockers) achieves the optimal order.

## Archivist Review

No concepts or datasets were proposed, and the single open question pertains to empirical customer behavior in logistics rather than a core algorithmic or machine learning research bottleneck.

### Rejected Candidates
- [open_question] Empirical Customer Pickup Acceptance (`empirical-customer-pickup-acceptance`) - low_impact: This is an empirical behavior and incentive question rather than a core computational or algorithmic machine learning research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31596)
- [PDF](https://arxiv.org/pdf/2611.31596)

