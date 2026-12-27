---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Disruptions in Supply Chains: Definition, Origins, and Assessment Measures"
description: "This chapter establishes a unified framework for understanding supply chain disruptions by contrasting them with general uncertainty, classifying their origins across natural, geopolitical, technological, and market dimensions, and analyzing their vertical and horizontal network propagation. As its central contribution, the paper reviews operations research metrics for assessing supply chain resilience—including time-to-recovery, performance loss, and resilience indices—and evaluates whether disruption measurement and resilience assessment are analytically distinct."
resource: "https://arxiv.org/abs/2612.38529"
tags:
  - "logistics"
  - "routing-solver"
  - "stochastic-demands"
timestamp: "2026-12-27T11:34:23Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Hossein Mirzaee"
issued:
  date-parts:
    - [2026, 12, 23]

# Domain-specific custom fields
paper_id: "2612.38529"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "supply-chain-disruption-assessment"
    description: "A unified framework and formal operational research formulations for assessing supply chain disruptions, resilience indices, and recovery targets."
datasets:
  []
open_questions:
  - name: "standardizing-supply-chain-resilience-metrics"
    description: "Develop and standardize resilience metrics across studies to enable valid cross-context and cross-industry comparisons."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:23Z"
created_at: "2026-12-27T11:34:23Z"
---

# Disruptions in Supply Chains: Definition, Origins, and Assessment Measures

**Authors**: Hossein Mirzaee
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38529](https://arxiv.org/abs/2612.38529)

## Summary

This chapter establishes a unified framework for understanding supply chain disruptions by contrasting them with general uncertainty, classifying their origins across natural, geopolitical, technological, and market dimensions, and analyzing their vertical and horizontal network propagation. As its central contribution, the paper reviews operations research metrics for assessing supply chain resilience—including time-to-recovery, performance loss, and resilience indices—and evaluates whether disruption measurement and resilience assessment are analytically distinct.

## Key Contributions

- Develops a unified conceptual perspective of supply chain disruptions differentiated from supply chain uncertainty.
- Classifies disruption origins spanning natural disasters, geopolitical shocks, technological failures, and supplier/demand vulnerabilities.
- Analyzes disruption consequences by distinguishing vertical impact depth at a disrupted node from horizontal network propagation (the ripple effect).
- Presents formal operations research formulations of time-to-recovery, performance loss, and resilience indices to assess supply chain resilience.

## Limitations

The abstract outlines a conceptual and analytical framework based on existing literature and case illustrations without reporting empirical validation results on a new benchmark dataset.

## Open Questions & Future Work

- [[standardizing-supply-chain-resilience-metrics]]

## Key Concepts

- [[supply-chain-disruption-assessment]]: A unified framework and formal operational research formulations for assessing supply chain disruptions, resilience indices, and recovery targets.

## Archivist Review

Approved the foundational concept of supply chain disruption assessment and one critical open question on metric standardization. Rejected auxiliary open questions that duplicate existing vault themes or address tangential sustainability concerns.

### Approved Concepts
- Supply Chain Disruption Assessment: Presents formal operations research formulations of time-to-recovery, performance loss, and resilience indices for supply chain disruptions.

### Approved Open Questions
- Standardizing Supply Chain Resilience Metrics: Without standardized metrics, quantitative findings on supply chain resilience remain fragmented and difficult to compare or operationalize broadly.

### Rejected Candidates
- [open_question] Unified Structural and Performance Indices (`unified-structural-performance-resilience-indices`) - duplicate_existing: Substantially overlaps with existing standardization and resilience metric questions in the supply chain domain.
- [open_question] Coupling Resilience with Sustainability (`coupling-resilience-with-sustainability`) - low_impact: Too broad and tangential to core algorithmic or ML decision-making models in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.38529)
- [PDF](https://arxiv.org/pdf/2612.38529)

