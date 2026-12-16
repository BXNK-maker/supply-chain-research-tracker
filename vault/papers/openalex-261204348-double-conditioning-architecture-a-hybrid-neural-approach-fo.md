---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts"
description: "This paper introduces Double Conditioning Architecture (DCA), a hybrid neural approach for refining pre-existing multi-horizon demand forecasts using double conditioning, volumetric adjustments, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets with three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA improves temporal accuracy and cumulative volume estimation, yielding significant reductions in WAPE and sMAPE as well as improvements in Global Relative Accuracy (GRA)."
resource: "https://arxiv.org/abs/2612.04348"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-16T16:04:01Z"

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
    description: "A hybrid and modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning and volumetric adjustment."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T16:04:01Z"
created_at: "2026-12-16T16:04:01Z"
---

# Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts

**Authors**: Adolfo González, Víctor Parada
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.04348](https://arxiv.org/abs/2612.04348)

## Summary

This paper introduces Double Conditioning Architecture (DCA), a hybrid neural approach for refining pre-existing multi-horizon demand forecasts using double conditioning, volumetric adjustments, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets with three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA improves temporal accuracy and cumulative volume estimation, yielding significant reductions in WAPE and sMAPE as well as improvements in Global Relative Accuracy (GRA).

## Key Contributions

- Proposed Double Conditioning Architecture (DCA), a hybrid modular neural approach to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control.
- Evaluated across nine heterogeneous datasets, three temporal partitions, and a twelve-period horizon using three neural configurations: DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA.
- Demonstrated consolidated descriptive improvements in Global Relative Accuracy (GRA) and statistically significant reductions in WAPE and sMAPE compared to initial Overall Weighted Average (OWA) selection signals.

## Key Concepts

- [[double-conditioning-architecture]]: A hybrid and modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning and volumetric adjustment.

## Archivist Review

Approved the core architectural concept 'double-conditioning-architecture' which already exists in the vault. No new concepts, open questions, or datasets met the strict novelty and reusability standards for standalone vault inclusion.

### Approved Concepts
- Double Conditioning Architecture: It is the core architectural contribution of the paper, introducing a modular neural framework for refining multi-horizon demand forecasts via double conditioning and volumetric adjustment.

## Links

- [Abstract](https://arxiv.org/abs/2612.04348)
- [PDF](https://arxiv.org/pdf/2612.04348)

