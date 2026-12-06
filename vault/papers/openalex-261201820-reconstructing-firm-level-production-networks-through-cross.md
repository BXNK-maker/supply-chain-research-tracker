---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Reconstructing firm-level production networks through cross-country transfer learning"
description: "This paper introduces a cross-country transfer learning approach to reconstruct firm-level production networks (FPNs) for countries lacking such data. By leveraging a machine-learning model trained on one country's FPN using only firm sectors, sales, and locations, the method accurately infers supply chains in entirely different economies, as validated across Ecuador and Japan. The approach successfully captures degree distributions, geographic supply link patterns, and systemic risk, scaling up to reconstruct large national networks with hundreds of millions of links."
resource: "https://arxiv.org/abs/2612.01820"
tags:
  - "machine-learning"
timestamp: "2026-12-06T14:09:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Thijs ter Horst"
  - literal: "Christian Diem"
  - literal: "Hiroyasu Inoue"
  - literal: "Pablo Astudillo-Estévez"
  - literal: "Jim Hall"
  - literal: "François Lafond"
issued:
  date-parts:
    - [2026, 12, 1]

# Domain-specific custom fields
paper_id: "2612.01820"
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
processed_at: "2026-12-06T14:09:47Z"
created_at: "2026-12-06T14:09:47Z"
---

# Reconstructing firm-level production networks through cross-country transfer learning

**Authors**: Thijs ter Horst, Christian Diem, Hiroyasu Inoue, Pablo Astudillo-Estévez, Jim Hall, François Lafond
**Date**: 2026-12-01
**Paper ID**: [openalex:2612.01820](https://arxiv.org/abs/2612.01820)

## Summary

This paper introduces a cross-country transfer learning approach to reconstruct firm-level production networks (FPNs) for countries lacking such data. By leveraging a machine-learning model trained on one country's FPN using only firm sectors, sales, and locations, the method accurately infers supply chains in entirely different economies, as validated across Ecuador and Japan. The approach successfully captures degree distributions, geographic supply link patterns, and systemic risk, scaling up to reconstruct large national networks with hundreds of millions of links.

## Key Contributions

- Demonstrates that machine-learning models trained on firm-level production network (FPN) data from one country can infer the FPN of a completely different economy using only firm sectors, sales, and location.
- Validates cross-country transfer learning using extensive empirical data from Ecuador (3.4 million links) and Japan (4.8 million links), showing successful recovery of degree distributions, sector-to-sector links, geography of supply links, and sector-level systemic risk.
- Scales to large national economies, reconstructing a complete VAT-like FPN for Japan from Ecuador's FPN with approximately 150 million links.

## Archivist Review

Applied strict standards for novelty and reusability. The candidate open questions are domain-specific applications of network reconstruction rather than general ML/optimization research bottlenecks, so they were rejected. No candidate concepts or datasets met the threshold for vault inclusion.

### Rejected Candidates
- [open_question] Reconstructing Global Firm-Level Production Networks (`global-firm-level-production-networks`) - low_impact: This question focuses on scaling the specific domain application rather than a reusable algorithmic or optimization bottleneck.
- [open_question] Reconstructing Weighted Production Networks (`weighted-firm-level-production-networks`) - low_impact: This is primarily an application-specific extension for firm-level networks rather than a general methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.01820)
- [PDF](https://arxiv.org/pdf/2612.01820)

