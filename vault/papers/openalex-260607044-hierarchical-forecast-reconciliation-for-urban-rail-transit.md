---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions"
description: "This paper presents a hierarchical forecast reconciliation framework for urban rail transit demand prediction, employing a neural Fully Connected Reconciler (FCR) to guarantee exact structural consistency between origin-destination flows and station-level aggregates. Evaluated on smart-card and operational data from the Copenhagen S-train system under both normal conditions and operational disruptions, FCR consistently outperforms classical reconciliation methods across one-step and multi-step settings. The approach successfully resolves cross-level inconsistencies while yielding statistically significant improvements in prediction accuracy."
resource: "https://arxiv.org/abs/2606.07044"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-03T04:36:35Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dang Viet Anh Nguyen"
  - literal: "Alma Fazlagic"
  - literal: "Kristine Pryds Loft"
  - literal: "Filipe Rodrigues"
issued:
  date-parts:
    - [2026, 11, 24]

# Domain-specific custom fields
paper_id: "2606.07044"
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
processed_at: "2026-12-03T04:36:35Z"
created_at: "2026-12-03T04:36:35Z"
---

# Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions

**Authors**: Dang Viet Anh Nguyen, Alma Fazlagic, Kristine Pryds Loft, Filipe Rodrigues
**Date**: 2026-11-24
**Paper ID**: [openalex:2606.07044](https://arxiv.org/abs/2606.07044)

## Summary

This paper presents a hierarchical forecast reconciliation framework for urban rail transit demand prediction, employing a neural Fully Connected Reconciler (FCR) to guarantee exact structural consistency between origin-destination flows and station-level aggregates. Evaluated on smart-card and operational data from the Copenhagen S-train system under both normal conditions and operational disruptions, FCR consistently outperforms classical reconciliation methods across one-step and multi-step settings. The approach successfully resolves cross-level inconsistencies while yielding statistically significant improvements in prediction accuracy.

## Key Contributions

- Develops a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to map incoherent base forecasts to structurally coherent passenger demand predictions in urban rail transit systems.
- Demonstrates that FCR achieves the lowest one-step error across OD, station, and full-hierarchy levels compared to classical and machine-learning reconciliation methods, with a shared-weight multi-step extension outperforming horizon-specific MinT across all horizons.
- Shows that under operational disruptions such as train delays and destination-side cancellations, FCR reduces OD MSE by 5-6%, outperforming traditional reconciliation baselines.

## Archivist Review

Applied strict quality filters: rejected the proposed open question as a routine extension of point-forecasting models to probabilistic outputs without a novel structural bottleneck. No concepts or datasets met the strict bar for vault inclusion.

### Rejected Candidates
- [open_question] Probabilistic Hierarchical Forecast Reconciliation (`probabilistic-hierarchical-reconciliation`) - low_impact: Extending point forecasting frameworks to probabilistic/distributional forecasts is a standard incremental extension across time-series applications rather than a distinct structural research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2606.07044)
- [PDF](https://arxiv.org/pdf/2606.07044)

