---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Reconstructing firm-level production networks through cross-country transfer learning"
description: "This paper introduces a cross-country transfer learning approach to reconstruct firm-level production networks (FPNs) for countries lacking such data. By using only firms' sectors, sales, and location data, a machine learning model trained on one country's network can accurately infer the supply links and systemic economic properties of another completely different economy. The method is validated on large-scale empirical datasets from Ecuador and Japan, demonstrating strong performance in reproducing degree distributions, spatial geography of supply, and sector-level systemic risk while scaling to massive national economies."
resource: "https://arxiv.org/abs/2612.01820"
tags:
  - "machine-learning"
  - "time-series"
timestamp: "2026-12-12T20:20:05Z"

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
  - name: "cross-country-network-reconstruction"
    description: "A machine learning approach that infers firm-level production networks in target countries using models trained on different source countries."
datasets:
  []
open_questions:
  - name: "global-firm-level-production-network-reconstruction"
    description: "Reconstructing complete global firm-level production networks requires resolving three key steps: estimating weighted transaction values from binary links using aggregate economic constraints like input-output tables, improving computational scalability and individual-link recovery by integrating partial external data, and inferring cross-border supplier-buyer relationships to connect disparate domestic networks into a unified global network."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:20:05Z"
created_at: "2026-12-12T20:20:05Z"
---

# Reconstructing firm-level production networks through cross-country transfer learning

**Authors**: Thijs ter Horst, Christian Diem, Hiroyasu Inoue, Pablo Astudillo-Estévez, Jim Hall, François Lafond
**Date**: 2026-12-01
**Paper ID**: [openalex:2612.01820](https://arxiv.org/abs/2612.01820)

## Summary

This paper introduces a cross-country transfer learning approach to reconstruct firm-level production networks (FPNs) for countries lacking such data. By using only firms' sectors, sales, and location data, a machine learning model trained on one country's network can accurately infer the supply links and systemic economic properties of another completely different economy. The method is validated on large-scale empirical datasets from Ecuador and Japan, demonstrating strong performance in reproducing degree distributions, spatial geography of supply, and sector-level systemic risk while scaling to massive national economies.

## Key Contributions

- Demonstrates that machine learning models trained on one country's firm-level production network (FPN) can successfully infer the FPN of a completely different economy.
- Uses only firms' sectors, sales, and location without requiring specific information on target country supply links.
- Validates the cross-country transfer learning approach using large-scale empirical datasets from Ecuador (3.4 million links, 87,000 firms) and Japan (4.8 million links, 1.5 million firms).
- Reconstructs a complete VAT-like FPN for Japan with approximately 150 million links from Ecuador's network, proving scalability to large national economies.

## Open Questions & Future Work

- [[global-firm-level-production-network-reconstruction]]

## Key Concepts

- [[cross-country-network-reconstruction]]: A machine learning approach that infers firm-level production networks in target countries using models trained on different source countries.

## Archivist Review

Approved the core concept of cross-country network reconstruction and the substantive open question concerning global FPN integration, while rejecting specific empirical country datasets that lack independent reuse across broader machine learning benchmarks.

### Approved Concepts
- Cross-Country Network Reconstruction: Demonstrates generalization of firm-level production networks across entirely different national economies without target-country supply link data.

### Approved Open Questions
- Reconstructing the Global FPN: Mapping global production networks is critical for international trade analysis and macroeconomic stress testing, but bridging disparate domestic FPNs remains an unsolved multi-scale challenge.

### Rejected Candidates
- [dataset] Ecuador VAT Network (`ecuador-vat-network`) - not_reusable: code:not_reusable
- [dataset] Japan Survey Network (`japan-survey-network`) - not_reusable: code:not_reusable

## Links

- [Abstract](https://arxiv.org/abs/2612.01820)
- [PDF](https://arxiv.org/pdf/2612.01820)

