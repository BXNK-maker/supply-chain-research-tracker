---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions"
description: "This paper proposes a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to map incoherent base forecasts to coherent predictions for urban rail transit passenger demand, ensuring exact structural consistency between origin-destination flows and station-level aggregates. Benchmarked on smart-card and operational data from the Copenhagen S-train system across regular and disrupted conditions, FCR consistently outperforms classical and machine learning reconciliation baselines."
resource: "https://arxiv.org/abs/2606.07044"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-06T14:13:04Z"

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
  - name: "scalable-hierarchical-reconciliation-architecture-transit-networks"
    description: "Developing computationally scalable hierarchical reconciliation architectures for large-scale transit networks that reduce parameter growth from quartic complexity to quadratic complexity, while maintaining exact structural consistency."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:13:04Z"
created_at: "2026-12-06T14:13:04Z"
---

# Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions

**Authors**: Dang Viet Anh Nguyen, Alma Fazlagic, Kristine Pryds Loft, Filipe Rodrigues
**Date**: 2026-11-24
**Paper ID**: [openalex:2606.07044](https://arxiv.org/abs/2606.07044)

## Summary

This paper proposes a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to map incoherent base forecasts to coherent predictions for urban rail transit passenger demand, ensuring exact structural consistency between origin-destination flows and station-level aggregates. Benchmarked on smart-card and operational data from the Copenhagen S-train system across regular and disrupted conditions, FCR consistently outperforms classical and machine learning reconciliation baselines.

## Key Contributions

- Develops a hierarchical forecast reconciliation framework with a neural Fully Connected Reconciler (FCR) that guarantees exact structural consistency between station-level and OD-level urban rail transit demand.
- Demonstrates that FCR achieves the lowest one-step error at OD, station, and full-hierarchy levels compared to classical and ML-based reconciliation methods on smart-card data from the Copenhagen S-train system.
- Shows that FCR's shared-weight multi-step extension significantly outperforms horizon-specific MinT reconciliation across all six horizons.
- Evaluates performance under operational disruptions (train delays and destination-side cancellations), where FCR reduces OD Mean Squared Error by 5-6%, outperforming MinT-Sample.

## Open Questions & Future Work

- [[scalable-hierarchical-reconciliation-architecture-transit-networks]]

## Archivist Review

The Fully Connected Reconciler (FCR) concept is already stored in the vault, so it was rejected as a duplicate. The Copenhagen S-train dataset is a local transit subnetwork dataset rather than a general public benchmark, so it was rejected. Of the two open questions, scalable reconciliation architectures for transit networks addresses a concrete mathematical complexity bottleneck (O(N^4) parameter growth) and was approved, while probabilistic extension was deemed standard future work.

### Approved Open Questions
- Scalable Hierarchical Reconciliation for Transit Networks: The O(N^4) parameter growth of fully connected reconciliation networks poses a major computational bottleneck for scaling hierarchical forecast reconciliation to metropolitan-scale rail networks with dozens or hundreds of stations.

### Rejected Candidates
- [concept] Fully Connected Reconciler (`fully-connected-reconciler`) - duplicate_existing: The fully connected reconciler concept is already present in the vault under the exact slug fully-connected-reconciler.
- [dataset] Copenhagen S-train system (`copenhagen-s-train-system`) - low_impact: This is a local proprietary or regional subset dataset rather than a major general ML benchmark dataset.
- [open_question] Coherent Probabilistic Forecast Reconciliation (`coherent-probabilistic-hierarchical-forecast-reconciliation`) - low_impact: This open question represents a general extension to probabilistic forecasting that is too broad and standard for the vault.

## Links

- [Abstract](https://arxiv.org/abs/2606.07044)
- [PDF](https://arxiv.org/pdf/2606.07044)

