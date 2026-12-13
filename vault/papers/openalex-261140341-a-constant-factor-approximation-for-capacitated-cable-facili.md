---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities"
description: "This paper studies the capacitated-cable facility location problem with hard facility capacities (H-CCFL) under split demands on general metrics. The authors present the first constant-factor approximation algorithm for this problem. As direct applications, they also obtain the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs, as well as the multiple-depot split delivery vehicle routing problem with limited fleets."
resource: "https://arxiv.org/abs/2611.40341"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-13T19:48:19Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jingyang Zhao"
  - literal: "Mingyu Xiao"
issued:
  date-parts:
    - [2026, 11, 30]

# Domain-specific custom fields
paper_id: "2611.40341"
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
processed_at: "2026-12-13T19:48:19Z"
created_at: "2026-12-13T19:48:19Z"
---

# A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities

**Authors**: Jingyang Zhao, Mingyu Xiao
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40341](https://arxiv.org/abs/2611.40341)

## Summary

This paper studies the capacitated-cable facility location problem with hard facility capacities (H-CCFL) under split demands on general metrics. The authors present the first constant-factor approximation algorithm for this problem. As direct applications, they also obtain the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs, as well as the multiple-depot split delivery vehicle routing problem with limited fleets.

## Key Contributions

- Proposed the first constant-factor approximation algorithm for the capacitated-cable facility location problem with hard facility capacities (H-CCFL) under split demands on general metrics.
- Derived the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs.
- Derived the first constant-factor approximation algorithms on general metrics for the multiple-depot split delivery vehicle routing problem with limited fleets.

## Archivist Review

The paper presents theoretical approximation algorithms for a specialized combinatorial optimization problem (H-CCFL). No new core ML concepts or reusable datasets were proposed. The single open question concerns approximation limits for unsplit demands under polynomial time hardness, which is too narrow and paper-local for permanent vault inclusion.

### Rejected Candidates
- [open_question] Approximation Limits for Unsplit H-CCFL (`h-ccfl-unsplit-demand-approximation-limits`) - low_impact: The open question pertains to a very niche theoretical hardness result on unsplit H-CCFL, which is closely tied to existing bin-packing reductions and lacks broad applicability across general machine learning or optimization domains.

## Links

- [Abstract](https://arxiv.org/abs/2611.40341)
- [PDF](https://arxiv.org/pdf/2611.40341)

