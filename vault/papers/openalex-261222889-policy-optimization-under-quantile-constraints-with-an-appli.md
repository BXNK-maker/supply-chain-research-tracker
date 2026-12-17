---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper presents a causal framework and gradient-based policy optimization methodology for managing medical supply procurement in camps for forcibly displaced people under severe stochastic uncertainty and long lead times. The approach integrates displacement and morbidity models with camp operations, identifying forecasted quantiles of untreated cases within a Markov setting. By formulating the problem as minimizing ordered supplies subject to strict quantile constraints under delayed shift interventions, the method scales to numerous morbidities and outperforms current UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-17T11:43:10Z"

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
processed_at: "2026-12-17T11:43:10Z"
created_at: "2026-12-17T11:43:10Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper presents a causal framework and gradient-based policy optimization methodology for managing medical supply procurement in camps for forcibly displaced people under severe stochastic uncertainty and long lead times. The approach integrates displacement and morbidity models with camp operations, identifying forecasted quantiles of untreated cases within a Markov setting. By formulating the problem as minimizing ordered supplies subject to strict quantile constraints under delayed shift interventions, the method scales to numerous morbidities and outperforms current UNHCR protocols.

## Key Contributions

- Proposed a causal framework combining displacement and morbidity drivers with camp medical operations to forecast and optimize medical supplies under stochastic uncertainty.
- Derived identification of forecasted quantiles of potential untreated cases within a Markov setting to enforce uncertainty control.
- Formulated medical supply optimization as minimizing order quantities subject to zero-quantile constraints on untreated cases under delayed-delivery shift interventions.
- Developed a gradient-based methodology capable of scaling supply optimization to 100 potential morbidities across different conflict-displacement scenarios, outperforming UNHCR protocols.

## Archivist Review

Applied strict screening standards to maintain vault quality. The candidate open question was rejected as application-local domain extensions rather than a reusable core machine learning or optimization research bottleneck. No concepts or datasets were proposed or approved.

### Rejected Candidates
- [open_question] Operational Constraints in Humanitarian Supply Optimization (`operational-constraints-humanitarian-supply-optimization`) - paper_local: The open question focuses on domain-specific humanitarian supply chain details (cold storage, drug expiration, budget limits) that are too application-local and do not represent a reusable machine learning research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

