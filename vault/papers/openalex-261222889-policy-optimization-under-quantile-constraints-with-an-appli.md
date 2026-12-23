---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper introduces a causal framework for medical-demand forecasting and inventory optimization in camps for forcibly displaced people, where orders must be placed over a year in advance amidst high stochasticity in population dynamics and morbidity. The authors formulate policy optimization under quantile constraints to bound the number of untreated cases, developing a gradient-based method to handle a large number of potential morbidities. Through simulations across multiple conflict-displacement scenarios, the proposed quantile-based constraint framework outperforms current UNHCR protocols by providing robust uncertainty control."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-23T12:11:48Z"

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
processed_at: "2026-12-23T12:11:48Z"
created_at: "2026-12-23T12:11:48Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper introduces a causal framework for medical-demand forecasting and inventory optimization in camps for forcibly displaced people, where orders must be placed over a year in advance amidst high stochasticity in population dynamics and morbidity. The authors formulate policy optimization under quantile constraints to bound the number of untreated cases, developing a gradient-based method to handle a large number of potential morbidities. Through simulations across multiple conflict-displacement scenarios, the proposed quantile-based constraint framework outperforms current UNHCR protocols by providing robust uncertainty control.

## Key Contributions

- Provides a causal framework combining displacement and morbidity drivers with camp medical operations to address medical-demand forecasting and optimization.
- Derives identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulates medical supply optimization as minimizing ordered supplies subject to a quantile constraint on potential untreated cases under shift interventions.
- Develops a gradient-based methodology to scale optimization to handle large numbers of potential morbidities.

## Archivist Review

Applied strict curation standards, rejecting the domain-specific open question because it focuses on niche humanitarian logistics extensions (such as medication expiry and storage constraints) rather than generalizable machine learning research bottlenecks.

### Rejected Candidates
- [open_question] Extending Supply Optimization Logistical Constraints (`extending-supply-optimization-logistical-constraints`) - low_impact: The proposed open question focuses on domain-specific extensions such as medication expiration dates and storage constraints for humanitarian logistics rather than a broad, reusable machine learning or methodological research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

