---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Service location flexibility in dynamic vehicle routing"
description: "This paper studies service location flexibility—where a vehicle can serve customers anywhere within a radius r of their demand locations, modeling parcel lockers and delivery robots—within the dynamic traveling repairman problem under heavy traffic. Using queueing and routing analysis, the authors show that such flexibility reduces the optimal mean system time scaling from (1-rho)^-2 to (1-rho)^-1(1 + min(1/r, 1/(1-rho)) as load rho approaches one. Furthermore, they demonstrate that repeating a fixed covering route achieves this optimal scaling when the radius r is on the order of (1-rho) or larger."
resource: "https://arxiv.org/abs/2611.31596"
tags:
  - "fleet-scheduling"
  - "vehicle-routing-problem"
timestamp: "2026-12-01T23:23:03Z"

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
processed_at: "2026-12-01T23:23:03Z"
created_at: "2026-12-01T23:23:03Z"
---

# Service location flexibility in dynamic vehicle routing

**Authors**: Gérard P. Cachon, Bora Cetin, Sophie H. Yu, Gérard P. Cachon, Bora Cetin, Sophie H. Yu
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31596](https://arxiv.org/abs/2611.31596)

## Summary

This paper studies service location flexibility—where a vehicle can serve customers anywhere within a radius r of their demand locations, modeling parcel lockers and delivery robots—within the dynamic traveling repairman problem under heavy traffic. Using queueing and routing analysis, the authors show that such flexibility reduces the optimal mean system time scaling from (1-rho)^-2 to (1-rho)^-1(1 + min(1/r, 1/(1-rho)) as load rho approaches one. Furthermore, they demonstrate that repeating a fixed covering route achieves this optimal scaling when the radius r is on the order of (1-rho) or larger.

## Key Contributions

- Establishes that service location flexibility within a radius r reduces the order of optimal mean system time in the dynamic traveling repairman problem under heavy traffic from (1-rho)^-2 to (1-rho)^-1(1 + min(1/r, 1/(1-rho))).
- Proves that when the flexibility radius r scales as (1-rho) or larger, a simple fixed covering route passing within r of every location achieves the optimal heavy-traffic scaling order.

## Archivist Review

The paper investigates service location flexibility in the dynamic traveling repairman problem under heavy traffic. The proposed open question focuses on empirical customer acceptance and incentive design, which falls outside core algorithmic machine learning or operations-research technical bottlenecks suitable for permanent vault notes.

### Rejected Candidates
- [open_question] Empirical customer acceptance of pickup distances (`empirical-customer-acceptance-pickup-distances-routing`) - low_impact: The question asks about empirical customer behavior and incentive design rather than an architectural or technical machine learning bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31596)
- [PDF](https://arxiv.org/pdf/2611.31596)

