---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Service location flexibility in dynamic vehicle routing"
description: "This paper investigates service location flexibility in the dynamic traveling repairman problem, where delivery vehicles can serve customers within a radius r of their exact locations using delivery robots or parcel lockers. In the heavy-traffic limit as on-site load ρ approaches one, the authors derive the optimal scaling of the mean system time as a function of r and ρ. The results demonstrate that sufficient flexibility—specifically when the service radius r is of order $1-ρ$ or larger—strictly reduces the asymptotic order of optimal mean system time compared to traditional fixed-location delivery. Furthermore, simple fixed covering routes are shown to achieve this optimal heavy-traffic scaling performance."
resource: "https://arxiv.org/abs/2611.31596"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "stochastic-demands"
timestamp: "2026-12-03T04:31:57Z"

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
processed_at: "2026-12-03T04:31:57Z"
created_at: "2026-12-03T04:31:57Z"
---

# Service location flexibility in dynamic vehicle routing

**Authors**: Gérard P. Cachon, Bora Cetin, Sophie H. Yu, Gérard P. Cachon, Bora Cetin, Sophie H. Yu
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31596](https://arxiv.org/abs/2611.31596)

## Summary

This paper investigates service location flexibility in the dynamic traveling repairman problem, where delivery vehicles can serve customers within a radius r of their exact locations using delivery robots or parcel lockers. In the heavy-traffic limit as on-site load ρ approaches one, the authors derive the optimal scaling of the mean system time as a function of r and ρ. The results demonstrate that sufficient flexibility—specifically when the service radius r is of order $1-ρ$ or larger—strictly reduces the asymptotic order of optimal mean system time compared to traditional fixed-location delivery. Furthermore, simple fixed covering routes are shown to achieve this optimal heavy-traffic scaling performance.

## Key Contributions

- Analyzed the dynamic traveling repairman problem with service location flexibility where demands can be served within a radius r of their location.
- Proved that in the heavy-traffic regime as on-site load ρ tends to one, the optimal mean system time is of order $(1-ρ)^{-1}(1+\min\{1/r,1/(1-ρ)\})$.
- Demonstrated that service location flexibility reduces the order of optimal mean system time from $(1-ρ)^{-2}$ to $(1-ρ)^{-1}$ when r is on the order of $1-ρ$ or larger.
- Showed that fixed covering routes (such as a grid route through parcel lockers) can attain the optimal routing order under sufficient radius flexibility.

## Archivist Review

The paper provides a theoretical analysis of service location flexibility in the dynamic traveling repairman problem under heavy traffic. The proposed open question focuses on empirical customer acceptance and operational implementation, which falls outside the primary scope of core machine learning and optimization methodology tracked in this vault.

### Rejected Candidates
- [open_question] Empirical Customer Acceptance and Flexibility Allocation (`empirical-customer-acceptance-and-flexibility-allocation`) - low_impact: This is an empirical application and operational adoption question rather than a core theoretical or algorithmic bottleneck in machine learning or optimization.

## Links

- [Abstract](https://arxiv.org/abs/2611.31596)
- [PDF](https://arxiv.org/pdf/2611.31596)

