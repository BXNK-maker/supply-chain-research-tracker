---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GLIDE: Scalable and Event-Aware Inductive Forecasting over Evolving Logistics Graphs"
description: "Accurate order volume forecasting at scale-effect hotspots is crucial for efficient order pooling in on-demand food delivery platforms, but is hindered by dynamic topologies, scale-volume heterogeneity, and event-driven disruptions. To address these challenges, this paper presents GLIDE, a production-ready framework that models evolving logistics graphs in a scalable latent space. GLIDE introduces a Graph-Guided Latent Aggregation mechanism that dynamically projects varying physical subgraphs into a fixed-size, semantically stable latent space via differentiable sparse assignment, effectively adapting to heterogeneous demand regimes and exogenous shifts."
resource: "https://arxiv.org/abs/2611.23942"
tags:
  - "time-series"
  - "demand-forecasting"
  - "fleet-scheduling"
  - "last-mile-delivery"
  - "retail-automation"
timestamp: "2026-11-30T16:27:37Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhi Sheng"
  - literal: "Chuyue Wang"
  - literal: "Jiahao Ji"
  - literal: "Yile Liang"
  - literal: "Xuetao Ding"
  - literal: "Jinghua Hao"
  - literal: "Jie Feng"
  - literal: "Yong Li"
issued:
  date-parts:
    - [2026, 11, 18]

# Domain-specific custom fields
paper_id: "2611.23942"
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
processed_at: "2026-11-30T16:27:37Z"
created_at: "2026-11-30T16:27:37Z"
---

# GLIDE: Scalable and Event-Aware Inductive Forecasting over Evolving Logistics Graphs

**Authors**: Zhi Sheng, Chuyue Wang, Jiahao Ji, Yile Liang, Xuetao Ding, Jinghua Hao, Jie Feng, Yong Li
**Date**: 2026-11-18
**Paper ID**: [openalex:2611.23942](https://arxiv.org/abs/2611.23942)

## Summary

Accurate order volume forecasting at scale-effect hotspots is crucial for efficient order pooling in on-demand food delivery platforms, but is hindered by dynamic topologies, scale-volume heterogeneity, and event-driven disruptions. To address these challenges, this paper presents GLIDE, a production-ready framework that models evolving logistics graphs in a scalable latent space. GLIDE introduces a Graph-Guided Latent Aggregation mechanism that dynamically projects varying physical subgraphs into a fixed-size, semantically stable latent space via differentiable sparse assignment, effectively adapting to heterogeneous demand regimes and exogenous shifts.

## Key Contributions

- Introduces GLIDE, a production-ready framework for scalable and event-aware inductive forecasting over evolving logistics graphs in on-demand food delivery platforms.
- Proposes a Graph-Guided Latent Aggregation mechanism to dynamically project varying physical subgraphs into a fixed-size, semantically stable latent space via differentiable sparse assignment.
- Addresses dynamic topology, scale-volume heterogeneity, and event-driven disruptions in large-scale logistics networks.

## Archivist Review

Applied strict filtering standards to reject paper-local framework titles and hyper-specific modulation tuning questions, ensuring the vault only retains widely reusable concepts and generalizable bottlenecks.

### Rejected Candidates
- [concept] GLIDE (`glide`) - paper_local: GLIDE is a specific end-to-end framework and system name tailored for on-demand food delivery scale-effect hotspot forecasting rather than a broadly reusable methodological primitive.
- [open_question] Event Knowledge Bank Calibration (`llm-event-knowledge-bank-calibration`) - low_impact: The calibration of LLM-distilled event impact vectors is too specific to the prompt's particular event modulation component and does not represent a broadly enduring research challenge.

## Links

- [Abstract](https://arxiv.org/abs/2611.23942)
- [PDF](https://arxiv.org/pdf/2611.23942)

