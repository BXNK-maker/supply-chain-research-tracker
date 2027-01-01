---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
description: "This paper investigates whether an LLM agent running on local hardware can discover effective forecasting rules for intermittent spare-part demand. Evaluating on three real-world datasets from aviation and automotive domains, the agent produces short, readable programs that compete with traditional smoothing, state-space models, Gaussian processes, and global neural forecasters at low computational cost. Additionally, the authors identify a metric aggregation flaw in existing literature where a parameter-free median baseline outperforms fitted models, and propose alternative error aggregations."
resource: "https://arxiv.org/abs/2612.43594"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2027-01-01T13:24:15Z"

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
processed_at: "2027-01-01T13:24:15Z"
created_at: "2027-01-01T13:24:15Z"
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**Authors**: Rafet Sifa, Thiago Bell, Tobias Deußer, David Berghaus
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43594](https://arxiv.org/abs/2612.43594)

## Summary

This paper investigates whether an LLM agent running on local hardware can discover effective forecasting rules for intermittent spare-part demand. Evaluating on three real-world datasets from aviation and automotive domains, the agent produces short, readable programs that compete with traditional smoothing, state-space models, Gaussian processes, and global neural forecasters at low computational cost. Additionally, the authors identify a metric aggregation flaw in existing literature where a parameter-free median baseline outperforms fitted models, and propose alternative error aggregations.

## Key Contributions

- Demonstrates that an LLM agent running on local hardware can discover short, readable programs for intermittent spare-part demand forecasting.
- Shows that agent-discovered programs are competitive with Croston-type smoothing, intermittent state-space models, Tweedie Gaussian processes, and global neural forecasters at a fraction of their computational cost across three real-world datasets.
- Identifies a methodological flaw in standard item-by-item root scaled error averaging where a parameter-free in-sample median outperforms all fitted forecasters, and proposes two alternative error aggregations.

## Archivist Review

The single candidate open question was evaluated against existing vault entries and found to be a duplicate of inventory-outcome-forecasting-evaluation. No new concepts or datasets met the strict novelty and reusability standards.

### Rejected Candidates
- [open_question] Inventory Outcomes in Forecast Evaluation (`inventory-outcomes-forecasting-evaluation`) - duplicate_existing: Closely overlaps with existing vault questions like inventory-outcome-forecasting-evaluation without offering a fundamentally distinct theoretical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.43594)
- [PDF](https://arxiv.org/pdf/2612.43594)

