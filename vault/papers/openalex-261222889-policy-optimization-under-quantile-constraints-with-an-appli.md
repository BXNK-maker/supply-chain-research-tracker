---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper proposes a causal framework and policy optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders must be placed months in advance under severe demand uncertainty and coarse data. The approach models displacement and morbidity drivers within a Markov setting, identifying forecasted quantiles of untreated cases and minimizing ordered supplies subject to quantile constraints under shift interventions. A gradient-based optimization method is developed and evaluated across 100 morbidities and four conflict-displacement scenarios, showing significant improvements over current UNHCR protocols in uncertainty control."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-16T16:04:46Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dan Cunha"
  - literal: "Muhammad Hamid Zaman"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.22889"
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
processed_at: "2026-12-16T16:04:46Z"
created_at: "2026-12-16T16:04:46Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper proposes a causal framework and policy optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders must be placed months in advance under severe demand uncertainty and coarse data. The approach models displacement and morbidity drivers within a Markov setting, identifying forecasted quantiles of untreated cases and minimizing ordered supplies subject to quantile constraints under shift interventions. A gradient-based optimization method is developed and evaluated across 100 morbidities and four conflict-displacement scenarios, showing significant improvements over current UNHCR protocols in uncertainty control.

## Key Contributions

- Introduces a causal framework combining displacement, morbidity, and camp medical operation models to address medical-demand forecasting and supply optimization for camps for forcibly displaced people.
- Formulates policy optimization as minimizing ordered medical supplies subject to a quantile constraint on potential untreated cases under a shift intervention.
- Develops a gradient-based methodology to scale medical supply optimization to handle large numbers of potential morbidities.
- Demonstrates through simulation across four conflict-displacement scenarios that quantile-based constraints outperform current UNHCR protocols by providing robust uncertainty control.

## Limitations

Evaluated via simulation under four conflict-displacement scenarios rather than real-time field deployment.

## Archivist Review

Applied strict filtering standards to ensure scarcity. No concepts or open questions met the bar for permanent inclusion, as the paper's contributions are domain-specific applications of policy optimization to humanitarian logistics rather than broad foundational machine learning methodology.

### Rejected Candidates
- [open_question] Operational Constraints in Humanitarian Medical Procurement (`operational-constraints-medical-procurement`) - low_impact: The open question is too specific to humanitarian supply chain logistics and medication expiration, making it a domain-local extension rather than a broad methodology question for the ML vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

