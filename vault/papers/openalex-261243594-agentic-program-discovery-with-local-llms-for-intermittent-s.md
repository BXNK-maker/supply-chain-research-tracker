---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
description: "This paper investigates the use of a local LLM agent to automatically discover program-based forecasting rules for intermittent spare-part demand. Tested on three real-world aircraft and automotive parts collections, the agent-discovered programs achieve performance competitive with classical and neural baselines while requiring significantly lower computational cost. Additionally, the authors identify a critical evaluation flaw regarding item-by-item error averaging where trivial baselines inadvertently win, and they propose two alternative aggregation methods to fix it."
resource: "https://arxiv.org/abs/2612.43594"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2027-01-02T11:56:00Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Rafet Sifa"
  - literal: "Thiago Bell"
  - literal: "Tobias Deußer"
  - literal: "David Berghaus"
issued:
  date-parts:
    - [2026, 12, 27]

# Domain-specific custom fields
paper_id: "2612.43594"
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
processed_at: "2027-01-02T11:56:00Z"
created_at: "2027-01-02T11:56:00Z"
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**Authors**: Rafet Sifa, Thiago Bell, Tobias Deußer, David Berghaus
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43594](https://arxiv.org/abs/2612.43594)

## Summary

This paper investigates the use of a local LLM agent to automatically discover program-based forecasting rules for intermittent spare-part demand. Tested on three real-world aircraft and automotive parts collections, the agent-discovered programs achieve performance competitive with classical and neural baselines while requiring significantly lower computational cost. Additionally, the authors identify a critical evaluation flaw regarding item-by-item error averaging where trivial baselines inadvertently win, and they propose two alternative aggregation methods to fix it.

## Key Contributions

- Demonstrated that an LLM agent running on local hardware can discover short, readable programs for intermittent spare-part demand forecasting.
- Achieved competitive forecasting accuracy compared to Croston-type smoothing, intermittent state-space models, Tweedie Gaussian processes, and global neural forecasters at a fraction of their computational cost across three real-world datasets.
- Identified and corrected an evaluation flaw in item-by-item root scaled error averaging where a parameter-free in-sample median baseline outperforms all fitted forecasters, proposing two alternative error aggregations.

## Archivist Review

No reusable concepts or datasets met the strict novelty and reusability criteria for permanent vault notes.

## Links

- [Abstract](https://arxiv.org/abs/2612.43594)
- [PDF](https://arxiv.org/pdf/2612.43594)

