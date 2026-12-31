---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
description: "This paper investigates whether local LLM agents can autonomously discover short, readable forecasting programs for intermittent spare-part demand. Evaluated on three real-world automotive and aircraft spare-part collections, the discovered programs compete effectively against traditional smoothing models, state-space models, Tweedie Gaussian processes, and global neural forecasters while incurring significantly lower computational overhead. Furthermore, the authors uncover an evaluation flaw in standard item-by-item root scaled error aggregations—where a parameter-free in-sample median outperforms all fitted models—and propose alternative aggregation methods to resolve it."
resource: "https://arxiv.org/abs/2612.43594"
tags:
  - "demand-forecasting"
  - "time-series"
  - "interpretable-machine-learning"
timestamp: "2026-12-31T12:54:26Z"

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
  - name: "agentic-program-discovery"
    description: "An agentic framework using local LLMs to discover readable forecasting rules for intermittent demand."
datasets:
  []
open_questions:
  - name: "inventory-outcome-forecasting-evaluation"
    description: "Investigate the impact of inventory outcomes and downstream replenishment costs on forecasting evaluation, rather than relying solely on abstract error metrics like scaled squared errors which may not fully reflect operational inventory performance."
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:54:26Z"
created_at: "2026-12-31T12:54:26Z"
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**Authors**: Rafet Sifa, Thiago Bell, Tobias Deußer, David Berghaus
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43594](https://arxiv.org/abs/2612.43594)

## Summary

This paper investigates whether local LLM agents can autonomously discover short, readable forecasting programs for intermittent spare-part demand. Evaluated on three real-world automotive and aircraft spare-part collections, the discovered programs compete effectively against traditional smoothing models, state-space models, Tweedie Gaussian processes, and global neural forecasters while incurring significantly lower computational overhead. Furthermore, the authors uncover an evaluation flaw in standard item-by-item root scaled error aggregations—where a parameter-free in-sample median outperforms all fitted models—and propose alternative aggregation methods to resolve it.

## Key Contributions

- Demonstrated that local LLM agents can discover short, interpretable forecasting programs for intermittent spare-part demand.
- Showed that agent-discovered programs are competitive with Croston-type smoothing, state-space models, Tweedie Gaussian processes, and global neural forecasters at lower computational cost.
- Identified a major evaluation pitfall in averaging root scaled errors item-by-item where a simple in-sample median baseline outperforms all fitted models, and proposed alternative error aggregations.

## Limitations

Evaluated specifically on intermittent spare-part demand collections; evaluation metric aggregation requires careful handling to avoid baseline anomalies.

## Open Questions & Future Work

- [[inventory-outcome-forecasting-evaluation]]

## Key Concepts

- [[agentic-program-discovery]]: An agentic framework using local LLMs to discover readable forecasting rules for intermittent demand.

## Archivist Review

Approved Agentic Program Discovery as a central concept representing automated program synthesis via local LLMs for time-series forecasting. Approved the inventory-aware forecasting evaluation open question because it highlights a genuine operational evaluation gap in sparse demand tasks. No specific datasets were named in the paper text, so datasets were omitted in accordance with the strict filtering rules.

### Approved Concepts
- Agentic Program Discovery: Introduces an agentic framework for discovering readable forecasting programs using local LLMs.

### Approved Open Questions
- Inventory-Aware Intermittent Forecasting Evaluation: Crucial for bridging the gap between statistical forecasting accuracy and actual supply chain/inventory management utility.

## Links

- [Abstract](https://arxiv.org/abs/2612.43594)
- [PDF](https://arxiv.org/pdf/2612.43594)

