---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions"
description: "This paper introduces a hierarchical forecast reconciliation framework using a Fully Connected Reconciler (FCR) to ensure exact structural consistency between station-level and origin-destination (OD) passenger demand forecasts in urban rail transit systems. Evaluated on a Copenhagen S-train subnetwork dataset under both regular operations and operational disruptions, FCR outperforms classical and ML-based reconciliation baselines across one-step and multi-step settings. The approach successfully guarantees coherence while yielding statistically significant improvements in accuracy metrics."
resource: "https://arxiv.org/abs/2606.07044"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-01T23:26:08Z"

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
  - name: "scalable-hierarchical-reconciliation-urban-rail"
    description: "For larger urban transit networks, standard fully connected reconcilers scale with parameters growing as O(N^4) because the number of origin-destination pairs grows quadratically. Developing structurally constrained reconcilers or graph-aware architectures that reduce parameter growth to O(N^2) while maintaining exact hierarchical coherence remains an important direction for future scalability."
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:26:08Z"
created_at: "2026-12-01T23:26:08Z"
---

# Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions

**Authors**: Dang Viet Anh Nguyen, Alma Fazlagic, Kristine Pryds Loft, Filipe Rodrigues
**Date**: 2026-11-24
**Paper ID**: [openalex:2606.07044](https://arxiv.org/abs/2606.07044)

## Summary

This paper introduces a hierarchical forecast reconciliation framework using a Fully Connected Reconciler (FCR) to ensure exact structural consistency between station-level and origin-destination (OD) passenger demand forecasts in urban rail transit systems. Evaluated on a Copenhagen S-train subnetwork dataset under both regular operations and operational disruptions, FCR outperforms classical and ML-based reconciliation baselines across one-step and multi-step settings. The approach successfully guarantees coherence while yielding statistically significant improvements in accuracy metrics.

## Key Contributions

- Develops a hierarchical forecast reconciliation framework using a Fully Connected Reconciler (FCR) to map incoherent base forecasts to coherent station- and OD-level predictions with exact structural consistency guaranteed by construction.
- Demonstrates that FCR achieves the lowest one-step error across OD, station, and full-hierarchy levels compared to classical and machine-learning reconciliation methods, and outperforms horizon-specific MinT across all six horizons with its shared-weight multi-step extension.
- Shows that FCR reduces OD MSE by 5–6% under train delays and destination-side cancellations, outperforming MinT-Sample under operational disruptions.

## Open Questions & Future Work

- [[scalable-hierarchical-reconciliation-urban-rail]]

## Archivist Review

The paper proposes a Fully Connected Reconciler for hierarchical forecast reconciliation in urban rail transit. The concepts and dataset are too paper-local/application-specific, but the open question regarding O(N^4) parameter scaling for hierarchical reconcilers exposes a genuine and reusable scalability bottleneck.

### Approved Open Questions
- Scalable Hierarchical Forecast Reconciliation: Crucial for scaling hierarchical forecast reconciliation from small subnetworks to large metropolitan transit systems with dozens or hundreds of stations.

### Rejected Candidates
- [dataset] Copenhagen S-train smart-card and operational dataset (`Copenhagen S-train smart-card and operational dataset`) - not_reusable: Regional transit subnetwork dataset that is too localized and application-specific to warrant a permanent vault note.

## Links

- [Abstract](https://arxiv.org/abs/2606.07044)
- [PDF](https://arxiv.org/pdf/2606.07044)

