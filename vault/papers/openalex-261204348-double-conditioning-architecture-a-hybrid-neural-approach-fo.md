---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts"
description: "This paper introduces the Double Conditioning Architecture (DCA), a hybrid modular neural approach designed to refine multi-horizon demand forecasts via double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets using three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) initialized via Overall Weighted Average (OWA) selection, DCA achieves significant reductions in error metrics like WAPE and sMAPE as well as improvements in Global Relative Accuracy (GRA). The results demonstrate that DCA is an extensible framework for enhancing existing forecasting pipelines, though its performance depends on specific demand characteristics."
resource: "https://arxiv.org/abs/2612.04348"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-05T13:59:19Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Adolfo González"
  - literal: "Víctor Parada"
issued:
  date-parts:
    - [2026, 12, 2]

# Domain-specific custom fields
paper_id: "2612.04348"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "double-conditioning-architecture"
    description: "A hybrid modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:59:19Z"
created_at: "2026-12-05T13:59:19Z"
---

# Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts

**Authors**: Adolfo González, Víctor Parada
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.04348](https://arxiv.org/abs/2612.04348)

## Summary

This paper introduces the Double Conditioning Architecture (DCA), a hybrid modular neural approach designed to refine multi-horizon demand forecasts via double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets using three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) initialized via Overall Weighted Average (OWA) selection, DCA achieves significant reductions in error metrics like WAPE and sMAPE as well as improvements in Global Relative Accuracy (GRA). The results demonstrate that DCA is an extensible framework for enhancing existing forecasting pipelines, though its performance depends on specific demand characteristics.

## Key Contributions

- Proposed Double Conditioning Architecture (DCA), a hybrid and modular neural architecture for refining multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control.
- Demonstrated consistent improvements across three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) combined with Overall Weighted Average (OWA) initial signals.
- Evaluated across nine heterogeneous datasets, three temporal partitions, and a twelve-period forecasting horizon, showing statistically significant aggregate reductions in WAPE and sMAPE alongside improvements in Global Relative Accuracy (GRA).

## Limitations

Performance varied across different demand characteristics, indicating that refinement efficacy depends on underlying demand properties.

## Key Concepts

- [[double-conditioning-architecture]]: A hybrid modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control.

## Archivist Review

Approved the central architectural contribution (Double Conditioning Architecture) as a reusable concept note for time-series forecasting refinement, while correctly rejecting standard evaluation metrics and combination weights. No novel standalone open questions or specific named public datasets qualified for the vault.

### Approved Concepts
- Double Conditioning Architecture: Introduces a novel hybrid neural architecture that refines multi-horizon demand forecasts using double conditioning and volumetric adjustment.

### Rejected Candidates
- [concept] Overall Weighted Average (`overall-weighted-average`) - not_novel: Standard statistical forecasting combination method rather than a novel machine learning concept introduced by the paper.
- [concept] Global Relative Accuracy (`global-relative-accuracy`) - not_novel: Evaluation metric rather than a reusable architecture or algorithmic method.

## Links

- [Abstract](https://arxiv.org/abs/2612.04348)
- [PDF](https://arxiv.org/pdf/2612.04348)

