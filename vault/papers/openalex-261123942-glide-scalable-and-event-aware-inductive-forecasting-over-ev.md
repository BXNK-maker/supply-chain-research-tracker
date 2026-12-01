---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "GLIDE: Scalable and Event-Aware Inductive Forecasting over Evolving Logistics Graphs"
description: "The paper presents GLIDE, a production-ready framework for scalable and event-aware inductive forecasting over evolving logistics graphs in on-demand food delivery platforms. It addresses key challenges such as dynamic topologies, scale-volume heterogeneity, and event-driven disruptions by employing a graph-guided latent aggregation mechanism that projects varying physical subgraphs into a fixed-size latent space. This design allows accurate order volume forecasting at scale-effect hotspots while overcoming computational bottlenecks and prediction bias."
resource: "https://arxiv.org/abs/2611.23942"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-01T23:22:52Z"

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
processed_at: "2026-12-01T23:22:52Z"
created_at: "2026-12-01T23:22:52Z"
---

# GLIDE: Scalable and Event-Aware Inductive Forecasting over Evolving Logistics Graphs

**Authors**: Zhi Sheng, Chuyue Wang, Jiahao Ji, Yile Liang, Xuetao Ding, Jinghua Hao, Jie Feng, Yong Li
**Date**: 2026-11-18
**Paper ID**: [openalex:2611.23942](https://arxiv.org/abs/2611.23942)

## Summary

The paper presents GLIDE, a production-ready framework for scalable and event-aware inductive forecasting over evolving logistics graphs in on-demand food delivery platforms. It addresses key challenges such as dynamic topologies, scale-volume heterogeneity, and event-driven disruptions by employing a graph-guided latent aggregation mechanism that projects varying physical subgraphs into a fixed-size latent space. This design allows accurate order volume forecasting at scale-effect hotspots while overcoming computational bottlenecks and prediction bias.

## Key Contributions

- Proposed GLIDE, a production-ready framework for inductive forecasting over evolving logistics graphs in on-demand food delivery.
- Introduced a Graph-Guided Latent Aggregation mechanism to project varying physical subgraphs into a fixed-size, semantically stable latent space via differentiable sparse assignment.
- Addressed dynamic topologies, scale-volume heterogeneity, and event-driven disruptions in large-scale logistics networks.

## Archivist Review

The proposed framework GLIDE and its associated open question are specific to logistics demand forecasting and on-demand food delivery rather than representing broadly reusable foundational primitives or core research bottlenecks. Therefore, both candidates have been rejected to maintain vault selectivity.

### Rejected Candidates
- [concept] GLIDE (`glide`) - not_reusable: Specific application framework for logistics order forecasting rather than a broadly reusable machine learning primitive.
- [open_question] LLM Event Knowledge Calibration (`llm-event-knowledge-calibration-logistics`) - low_impact: Domain-specific calibration issue for logistics event knowledge banks rather than a foundational open bottleneck in machine learning.

## Links

- [Abstract](https://arxiv.org/abs/2611.23942)
- [PDF](https://arxiv.org/pdf/2611.23942)

