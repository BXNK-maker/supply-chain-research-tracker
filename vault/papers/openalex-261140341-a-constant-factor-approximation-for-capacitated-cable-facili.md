---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities"
description: "This paper studies the capacitated-cable facility location problem with hard facility capacities (H-CCFL), which combines facility location, network design, and capacity constraints. For split demands under general metrics, the authors develop the first constant-factor approximation algorithm. As direct applications, this yields the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs as well as the multiple-depot split delivery vehicle routing problem with limited fleets."
resource: "https://arxiv.org/abs/2611.40341"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
timestamp: "2026-12-06T14:12:39Z"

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
  - name: "h-ccfl-approximation-ratio-improvement"
    description: "Investigate whether the approximation constant for the capacitated-cable facility location problem with hard facility capacities can be significantly improved or optimized from the large constant factor currently established."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:12:39Z"
created_at: "2026-12-06T14:12:39Z"
---

# A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities

**Authors**: Jingyang Zhao, Mingyu Xiao
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40341](https://arxiv.org/abs/2611.40341)

## Summary

This paper studies the capacitated-cable facility location problem with hard facility capacities (H-CCFL), which combines facility location, network design, and capacity constraints. For split demands under general metrics, the authors develop the first constant-factor approximation algorithm. As direct applications, this yields the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs as well as the multiple-depot split delivery vehicle routing problem with limited fleets.

## Key Contributions

- Obtained the first constant-factor approximation algorithm on general metrics for the capacitated-cable facility location problem with hard facility capacities (H-CCFL) under split demands.
- Obtained the first constant-factor approximation algorithm on general metrics for the airport and railway problem with arbitrary opening costs.
- Obtained the first constant-factor approximation algorithm on general metrics for the multiple-depot split delivery vehicle routing problem with limited fleets.

## Open Questions & Future Work

- [[h-ccfl-approximation-ratio-improvement]]

## Archivist Review

The paper introduces a novel approximation algorithm for capacitated-cable facility location with hard facility capacities (H-CCFL). The open question regarding optimizing the approximation ratio is closely tied to the paper's specific upper bound constant (2^33) and does not represent a broadly recurring general research bottleneck in the vault. Therefore, the open question is rejected, and no notes are approved.

### Approved Open Questions
- Optimizing H-CCFL Approximation Ratio: The current approximation ratio uses an extremely large constant factor (\\Gamma = 2^{33}), leaving a substantial gap in understanding the tight approximability bounds for network design problems combining hard facility capacities and cable installations.

### Rejected Candidates
- [open_question] Optimizing H-CCFL Approximation Ratio (`h-ccfl-approximation-ratio-improvement`) - paper_local: This open question is specific to the exact approximation bounds and large constants of the newly introduced H-CCFL problem rather than a broadly recurring ML or optimization research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.40341)
- [PDF](https://arxiv.org/pdf/2611.40341)

