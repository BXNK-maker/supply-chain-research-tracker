---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support"
description: "This study evaluates and extends a transactional information system for fuel logistics, comparing a baseline system (R0) against a revised SQL Server architecture (R1) across twelve scenarios using synthetic transactions and public US energy data. The revised system (R1) successfully reduces integration defect rates and introduces stock-movement records, automated alerts, and recovery controls. However, demand forecasting models did not outperform historical means, and organizational benefits like reduced replenishment delays were observed via simulation rather than operational settings."
resource: "https://arxiv.org/abs/2611.25542"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-01T23:22:42Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mohamed Loutis"
  - literal: "Esma Aimeur"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.25542"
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
processed_at: "2026-12-01T23:22:42Z"
created_at: "2026-12-01T23:22:42Z"
---

# Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support

**Authors**: Mohamed Loutis, Esma Aimeur
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.25542](https://arxiv.org/abs/2611.25542)

## Summary

This study evaluates and extends a transactional information system for fuel logistics, comparing a baseline system (R0) against a revised SQL Server architecture (R1) across twelve scenarios using synthetic transactions and public US energy data. The revised system (R1) successfully reduces integration defect rates and introduces stock-movement records, automated alerts, and recovery controls. However, demand forecasting models did not outperform historical means, and organizational benefits like reduced replenishment delays were observed via simulation rather than operational settings.

## Key Contributions

- Proposed a revised transactional information system architecture (R1) for fuel logistics that improves data integration, reporting accuracy, and stock-movement traceability compared to baseline systems.
- Reduced integration defect rates from 2.90-3.46% (R0) to 0.14-0.49% (R1) across controlled SQL Server tests and twelve evaluation scenarios.
- Demonstrated through simulation that traceable inventory records, automated alerts, and recovery controls can mitigate manual workload and replenishment delays, while noting that demand forecasting methods did not significantly outperform historical means.

## Limitations

Demand forecasting methods failed to significantly outperform the previous-year mean, and simulated organizational benefits regarding manual workload and replenishment delays depend on modelling assumptions rather than direct operational settings.

## Archivist Review

Applied strict scarcity and generality standards. The paper presents a domain-specific transactional information system for fuel supply chain logistics and database performance evaluation rather than a transferable machine learning methodology, architectural pattern, or foundational research question. Therefore, no standalone concepts, datasets, or open questions were approved.

### Rejected Candidates
- [open_question] Operational Field Evaluation and User Studies (`operational-field-evaluation-fuel-logistics`) - not_reusable: Routine call for future field testing and user studies specific to a domain-specific IT system rather than a core machine learning bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.25542)
- [PDF](https://arxiv.org/pdf/2611.25542)

