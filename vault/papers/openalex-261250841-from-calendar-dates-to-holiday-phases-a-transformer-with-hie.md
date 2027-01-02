---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Calendar Dates to Holiday Phases: A Transformer With Hierarchical Event Memory for Multi-Store Sales Forecasting"
description: "The paper introduces the Transformer With Hierarchical Event Memory (THEM), a probabilistic forecasting architecture designed to handle moving lunar holidays and statutory adjusted workdays in multi-store retail demand. THEM integrates a causal four-level event-phase memory into temporal self-attention, utilizes multi-scale depthwise convolutions for calendar-shift offsets, and applies coverage-masked cross-attention for peer trajectory retrieval. Evaluated on a large dataset of Chinese retail stores, THEM significantly outperforms existing models during moving holiday periods while preserving ordinary-day accuracy."
resource: "https://arxiv.org/abs/2612.50841"
tags:
  - "time-series"
  - "demand-forecasting"
  - "retail-automation"
timestamp: "2027-01-02T11:57:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhenkun Zhou"
  - literal: "Zhanhong Wu"
  - literal: "Baiying Li"
  - literal: "Jun Zhang"
issued:
  date-parts:
    - [2026, 12, 31]

# Domain-specific custom fields
paper_id: "2612.50841"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "transformer-with-hierarchical-event-memory-them"
    description: "A probabilistic multi-horizon forecasting transformer that embeds a causal four-level event-phase memory into temporal self-attention to handle moving holidays and calendar shifts."
datasets:
  []
open_questions:
  - name: "cross-market-intermittent-sku-forecasting"
    description: "Investigate whether event-phase retrieval models like THEM can generalize beyond single-national-market store-level revenue to intermittent SKU-by-store count series and other moving-calendar holiday regimes such as Ramadan, Diwali, or Easter."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:57:13Z"
created_at: "2027-01-02T11:57:13Z"
---

# From Calendar Dates to Holiday Phases: A Transformer With Hierarchical Event Memory for Multi-Store Sales Forecasting

**Authors**: Zhenkun Zhou, Zhanhong Wu, Baiying Li, Jun Zhang
**Date**: 2026-12-31
**Paper ID**: [openalex:2612.50841](https://arxiv.org/abs/2612.50841)

## Summary

The paper introduces the Transformer With Hierarchical Event Memory (THEM), a probabilistic forecasting architecture designed to handle moving lunar holidays and statutory adjusted workdays in multi-store retail demand. THEM integrates a causal four-level event-phase memory into temporal self-attention, utilizes multi-scale depthwise convolutions for calendar-shift offsets, and applies coverage-masked cross-attention for peer trajectory retrieval. Evaluated on a large dataset of Chinese retail stores, THEM significantly outperforms existing models during moving holiday periods while preserving ordinary-day accuracy.

## Key Contributions

- Proposes the Transformer With Hierarchical Event Memory (THEM) architecture, embedding a causal four-level event-phase memory directly into temporal self-attention to handle moving lunar holidays and statutory adjusted workdays.
- Uses multi-scale depthwise convolutions to absorb small calendar-shift offsets and coverage-masked cross-attention to retrieve and weight store and peer trajectories.
- Employs decomposed residual calibration to generate non-crossing predictive quantiles for probabilistic multi-horizon forecasting.
- Demonstrates substantial improvements in point, probabilistic, and inventory-aligned accuracy on a multi-year panel of 3,971 Chinese retail stores during moving holidays while maintaining parity on ordinary days.

## Open Questions & Future Work

- [[cross-market-intermittent-sku-forecasting]]

## Key Concepts

- [[transformer-with-hierarchical-event-memory-them]]: A probabilistic multi-horizon forecasting transformer that embeds a causal four-level event-phase memory into temporal self-attention to handle moving holidays and calendar shifts.

## Archivist Review

Approved the core architecture THEM as a reusable time-series concept for shifting calendar and holiday modeling. Approved one open question on cross-market generalizability to other holiday regimes and SKU-level series while rejecting the graph-adaptation question as standard iterative extension.

### Approved Concepts
- Transformer With Hierarchical Event Memory (THEM): Introduces a novel causal four-level event-phase memory embedded into temporal self-attention to handle moving lunar holidays and calendar shifts.

### Approved Open Questions
- Cross-Market Intermittent SKU Forecasting: Extending event-phase memory architectures to diverse product hierarchies and international holiday regimes is crucial for establishing general applicability across global retail supply chains.

### Rejected Candidates
- [open_question] Learned Similarity Graphs and Adaptive Event Boundaries (`learned-similarity-graphs-adaptive-boundaries`) - low_impact: Routine future work exploring learned graph topologies rather than a critical foundational bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.50841)
- [PDF](https://arxiv.org/pdf/2612.50841)

