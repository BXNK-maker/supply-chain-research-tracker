---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts"
description: "This study introduces the Double Conditioning Architecture (DCA), a hybrid neural framework designed to refine multi-horizon demand forecasts by incorporating external predictive signals through double conditioning, volumetric adjustment, and deviation control. Evaluated across nine heterogeneous datasets using three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA achieved significant aggregate error reductions in WAPE and sMAPE alongside improved Global Relative Accuracy (GRA). The findings highlight DCA as a modular and extensible approach for enhancing cumulative volume estimation and temporal accuracy in demand forecasting."
resource: "https://arxiv.org/abs/2612.04348"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-13T19:45:41Z"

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
    description: "A hybrid modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:45:41Z"
created_at: "2026-12-13T19:45:41Z"
---

# Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts

**Authors**: Adolfo González, Víctor Parada
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.04348](https://arxiv.org/abs/2612.04348)

## Summary

This study introduces the Double Conditioning Architecture (DCA), a hybrid neural framework designed to refine multi-horizon demand forecasts by incorporating external predictive signals through double conditioning, volumetric adjustment, and deviation control. Evaluated across nine heterogeneous datasets using three distinct neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA), DCA achieved significant aggregate error reductions in WAPE and sMAPE alongside improved Global Relative Accuracy (GRA). The findings highlight DCA as a modular and extensible approach for enhancing cumulative volume estimation and temporal accuracy in demand forecasting.

## Key Contributions

- Proposed Double Conditioning Architecture (DCA), a hybrid modular neural framework for refining multi-horizon demand forecasts via double conditioning, volumetric adjustment, and deviation control.
- Demonstrated consolidated descriptive improvements in Global Relative Accuracy (GRA) and statistically significant reductions in WAPE and sMAPE across nine heterogeneous datasets over a twelve-period horizon.
- Evaluated three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) utilizing Overall Weighted Average (OWA) initial predictive signals.

## Limitations

Performance varied across different demand characteristics, indicating that demand patterns influence the effectiveness of the refinement mechanism.

## Key Concepts

- [[double-conditioning-architecture]]: A hybrid modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal.

## Archivist Review

Approved the core concept 'Double Conditioning Architecture' which is already present in the vault as an existing concept, ensuring consistency and preventing duplication. No open questions or datasets qualified under high standards.

### Approved Concepts
- Double Conditioning Architecture: It is the primary methodological contribution of the paper, serving as a modular hybrid neural approach for refining multi-horizon demand forecasts.

## Links

- [Abstract](https://arxiv.org/abs/2612.04348)
- [PDF](https://arxiv.org/pdf/2612.04348)

