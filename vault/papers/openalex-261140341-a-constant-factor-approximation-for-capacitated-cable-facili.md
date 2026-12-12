---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities"
description: "This paper investigates the capacitated-cable facility location problem with hard facility capacities (H-CCFL), a variant combining facility location, network design, and capacity constraints. The authors develop the first constant-factor approximation algorithm for H-CCFL under split demands on general metric spaces. As direct applications, this yields the first constant-factor approximation algorithms for related problems such as the airport and railway problem with arbitrary opening costs and the multiple-depot split delivery vehicle routing problem with limited fleets."
resource: "https://arxiv.org/abs/2611.40341"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
timestamp: "2026-12-12T20:22:46Z"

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
  - name: "h-ccfl-unsplit-demands-approximation"
    description: "Determine whether constant-factor approximation algorithms or tighter bounds can be established for the capacitated-cable facility location problem with hard facility capacities under unsplit demands, or identify the precise complexity limits where polynomial-time approximations fail due to bin-packing-style hardness."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:22:46Z"
created_at: "2026-12-12T20:22:46Z"
---

# A Constant-Factor Approximation for Capacitated-Cable Facility Location with Hard Facility Capacities

**Authors**: Jingyang Zhao, Mingyu Xiao
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40341](https://arxiv.org/abs/2611.40341)

## Summary

This paper investigates the capacitated-cable facility location problem with hard facility capacities (H-CCFL), a variant combining facility location, network design, and capacity constraints. The authors develop the first constant-factor approximation algorithm for H-CCFL under split demands on general metric spaces. As direct applications, this yields the first constant-factor approximation algorithms for related problems such as the airport and railway problem with arbitrary opening costs and the multiple-depot split delivery vehicle routing problem with limited fleets.

## Key Contributions

- Obtained the first constant-factor approximation algorithm on general metrics for the capacitated-cable facility location problem with hard facility capacities (H-CCFL) under split demands.
- Derived the first constant-factor approximation algorithms on general metrics for the airport and railway problem with arbitrary opening costs.
- Derived the first constant-factor approximation algorithms on general metrics for the multiple-depot split delivery vehicle routing problem with limited fleets.

## Limitations

The current study focuses on split demands; extensions to unsplit (integral) demands remain open.

## Open Questions & Future Work

- [[h-ccfl-unsplit-demands-approximation]]

## Archivist Review

Approved the open question regarding H-CCFL with unsplit demands as it addresses a fundamental complexity gap in combinatorial optimization. No concepts or datasets were approved as none met the strict criteria for reusable ML vault notes.

### Approved Open Questions
- Approximating H-CCFL with Unsplit Demands: Understanding the exact approximability gap between split and unsplit demands in capacitated-cable facility location with hard capacities helps clarify the computational limits imposed by capacity indivisibility in integrated network design and routing.

## Links

- [Abstract](https://arxiv.org/abs/2611.40341)
- [PDF](https://arxiv.org/pdf/2611.40341)

