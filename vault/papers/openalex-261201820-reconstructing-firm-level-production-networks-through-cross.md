---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Reconstructing firm-level production networks through cross-country transfer learning"
description: "This paper investigates cross-country transfer learning for reconstructing firm-level production networks (FPNs) in data-scarce economies. By relying solely on firms' sectors, sales, and locations without target country supply links, a machine-learning model trained on one country's FPN successfully infers the network of a completely different economy. Validated on large empirical datasets from Ecuador and Japan, the approach accurately captures degree distributions, geographical supply patterns, and systemic risk while scaling to massive national economies."
resource: "https://arxiv.org/abs/2612.01820"
tags:
  - "machine-learning"
  - "time-series"
timestamp: "2026-12-05T13:57:41Z"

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
processed_at: "2026-12-05T13:57:41Z"
created_at: "2026-12-05T13:57:41Z"
---

# Reconstructing firm-level production networks through cross-country transfer learning

**Authors**: Thijs ter Horst, Christian Diem, Hiroyasu Inoue, Pablo Astudillo-Estévez, Jim Hall, François Lafond
**Date**: 2026-12-01
**Paper ID**: [openalex:2612.01820](https://arxiv.org/abs/2612.01820)

## Summary

This paper investigates cross-country transfer learning for reconstructing firm-level production networks (FPNs) in data-scarce economies. By relying solely on firms' sectors, sales, and locations without target country supply links, a machine-learning model trained on one country's FPN successfully infers the network of a completely different economy. Validated on large empirical datasets from Ecuador and Japan, the approach accurately captures degree distributions, geographical supply patterns, and systemic risk while scaling to massive national economies.

## Key Contributions

- Demonstrates that machine-learning models trained on one country's firm-level production network (FPN) can infer the FPN of another entirely different economy using only firms' sectors, sales, and location.
- Validates the cross-country transfer learning approach using large-scale empirical data from Ecuador (VAT network) and Japan (survey-based network).
- Shows that reconstructions successfully reproduce degree distributions, sector-to-sector links, spatial geography of supply links, and sector-level systemic risk.
- Scales to large national economies by generating a complete, VAT-like FPN for Japan from Ecuador's network with approximately 150 million links.

## Archivist Review

The paper proposes an interesting cross-country transfer learning method for firm-level production networks, but does not introduce a standalone reusable algorithmic concept or open question that fits our strict long-term vault inclusion criteria.

## Links

- [Abstract](https://arxiv.org/abs/2612.01820)
- [PDF](https://arxiv.org/pdf/2612.01820)

