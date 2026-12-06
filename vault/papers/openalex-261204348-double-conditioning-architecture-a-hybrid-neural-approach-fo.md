---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts"
description: "This paper introduces the Double Conditioning Architecture (DCA), a modular neural approach designed to refine pre-existing multi-horizon demand forecasts by combining double conditioning, volumetric adjustment, and deviation control relative to an external signal. Evaluated across nine heterogeneous datasets with three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA achieves statistically significant reductions in WAPE and sMAPE alongside improvements in cumulative demand volume accuracy. The results demonstrate the potential of conditioning-based hybrid refinement for multi-horizon forecasting."
resource: "https://arxiv.org/abs/2612.04348"
tags:
  - "time-series"
  - "demand-forecasting"
  - "machine-learning"
timestamp: "2026-12-06T14:10:52Z"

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
    description: "A hybrid and modular neural architecture designed to refine existing multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:10:52Z"
created_at: "2026-12-06T14:10:52Z"
---

# Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts

**Authors**: Adolfo González, Víctor Parada
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.04348](https://arxiv.org/abs/2612.04348)

## Summary

This paper introduces the Double Conditioning Architecture (DCA), a modular neural approach designed to refine pre-existing multi-horizon demand forecasts by combining double conditioning, volumetric adjustment, and deviation control relative to an external signal. Evaluated across nine heterogeneous datasets with three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA achieves statistically significant reductions in WAPE and sMAPE alongside improvements in cumulative demand volume accuracy. The results demonstrate the potential of conditioning-based hybrid refinement for multi-horizon forecasting.

## Key Contributions

- Proposed Double Conditioning Architecture (DCA), a hybrid and modular neural approach for refining existing multi-horizon demand forecasts using volumetric adjustment and deviation control.
- Evaluated three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) across nine heterogeneous datasets with a twelve-period forecasting horizon.
- Demonstrated statistically significant aggregate reductions in WAPE and sMAPE alongside descriptive improvements in Global Relative Accuracy (GRA) for cumulative demand volumes.

## Limitations

Performance varied across different demand characteristics, indicating that refinement efficacy depends on underlying demand patterns.

## Key Concepts

- [[double-conditioning-architecture]]: A hybrid and modular neural architecture designed to refine existing multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control.

## Archivist Review

Approved the central architectural concept 'Double Conditioning Architecture' which already exists in the vault. No datasets or open questions met the rigorous scarcity and novelty standards for permanent vault storage.

### Approved Concepts
- Double Conditioning Architecture: Introduces a novel modular neural approach for refining multi-horizon demand forecasts via double conditioning and volumetric adjustment.

## Links

- [Abstract](https://arxiv.org/abs/2612.04348)
- [PDF](https://arxiv.org/pdf/2612.04348)

