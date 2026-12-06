---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Service location flexibility in dynamic vehicle routing"
description: "This paper investigates service location flexibility in the dynamic traveling repairman problem, where a delivery vehicle can serve customers anywhere within a given radius r of their location (e.g., via parcel lockers or delivery robots). By analyzing the heavy-traffic regime as the on-site load approaches one, the authors derive the scaling behavior of the optimal mean system time and show that flexibility significantly reduces the order of delay compared to traditional strict-location routing. They also demonstrate that simple fixed covering routes can achieve asymptotic optimality under specific radius scaling regimes."
resource: "https://arxiv.org/abs/2611.31596"
tags:
  - "vehicle-routing-problem"
  - "stochastic-demands"
  - "autonomous-delivery"
timestamp: "2026-12-06T14:10:32Z"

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
processed_at: "2026-12-06T14:10:32Z"
created_at: "2026-12-06T14:10:32Z"
---

# Service location flexibility in dynamic vehicle routing

**Authors**: Gérard P. Cachon, Bora Cetin, Sophie H. Yu, Gérard P. Cachon, Bora Cetin, Sophie H. Yu
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31596](https://arxiv.org/abs/2611.31596)

## Summary

This paper investigates service location flexibility in the dynamic traveling repairman problem, where a delivery vehicle can serve customers anywhere within a given radius r of their location (e.g., via parcel lockers or delivery robots). By analyzing the heavy-traffic regime as the on-site load approaches one, the authors derive the scaling behavior of the optimal mean system time and show that flexibility significantly reduces the order of delay compared to traditional strict-location routing. They also demonstrate that simple fixed covering routes can achieve asymptotic optimality under specific radius scaling regimes.

## Key Contributions

- Analyzes service location flexibility in the dynamic traveling repairman problem where a vehicle can serve customers within a radius r of their demand location.
- Proves that in the heavy-traffic regime (as on-site load rho tends to 1), the optimal mean system time is of order (1-rho)^(-1)(1+min{1/r, 1/(1-rho)}), improving upon the (1-rho)^(-2) order without flexibility.
- Demonstrates that when radius r is on the order of 1-rho or larger, a fixed covering route passing within r of every location attains the optimal order.

## Links

- [Abstract](https://arxiv.org/abs/2611.31596)
- [PDF](https://arxiv.org/pdf/2611.31596)

