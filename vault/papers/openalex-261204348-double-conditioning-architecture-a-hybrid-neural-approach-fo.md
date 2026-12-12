---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts"
description: "This paper introduces the Double Conditioning Architecture (DCA), a hybrid and modular neural approach designed to refine multi-horizon demand forecasts using double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets and a twelve-period horizon using three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) combined with Overall Weighted Average (OWA) selection, DCA achieves improvements in Global Relative Accuracy (GRA) and significant reductions in WAPE and sMAPE. The results highlight DCA as an extensible mechanism for post-processing and correcting multi-horizon forecasts."
resource: "https://arxiv.org/abs/2612.04348"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-12T20:22:31Z"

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
processed_at: "2026-12-12T20:22:31Z"
created_at: "2026-12-12T20:22:31Z"
---

# Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts

**Authors**: Adolfo González, Víctor Parada
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.04348](https://arxiv.org/abs/2612.04348)

## Summary

This paper introduces the Double Conditioning Architecture (DCA), a hybrid and modular neural approach designed to refine multi-horizon demand forecasts using double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. Evaluated across nine heterogeneous datasets and a twelve-period horizon using three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) combined with Overall Weighted Average (OWA) selection, DCA achieves improvements in Global Relative Accuracy (GRA) and significant reductions in WAPE and sMAPE. The results highlight DCA as an extensible mechanism for post-processing and correcting multi-horizon forecasts.

## Key Contributions

- Proposed Double Conditioning Architecture (DCA), a hybrid modular neural approach that refines multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal.
- Evaluated three neural configurations (DNN-LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA) across nine heterogeneous datasets and a twelve-period forecasting horizon using Overall Weighted Average (OWA) selection.
- Demonstrated consolidated descriptive improvements in Global Relative Accuracy (GRA) alongside statistically significant aggregate reductions in WAPE and sMAPE.

## Limitations

Performance varied across different demand characteristics, indicating that refinement efficacy depends on underlying data properties.

## Key Concepts

- [[double-conditioning-architecture]]: A hybrid modular neural architecture designed to refine multi-horizon demand forecasts through double conditioning, volumetric adjustment, and deviation control.

## Archivist Review

Approved the central Double Conditioning Architecture (DCA) concept as it is already present in the vault and represents the core methodology of the paper. No additional concepts, datasets, or open questions met the strict novelty and reusability standards.

### Approved Concepts
- Double Conditioning Architecture: Introduces a novel hybrid modular neural architecture designed specifically for refining multi-horizon demand forecasts via double conditioning and volumetric adjustment.

## Links

- [Abstract](https://arxiv.org/abs/2612.04348)
- [PDF](https://arxiv.org/pdf/2612.04348)

