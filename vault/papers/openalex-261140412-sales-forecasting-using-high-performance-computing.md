---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sales Forecasting Using High-Performance Computing"
description: "This paper presents a high-performance computing approach for sales forecasting to improve inventory management and assortment planning at a national retailer. By scaling a bottom-up regression model using the Bell cluster and Dask machine learning libraries, the authors perform extensive feature engineering, including second-degree interaction terms and PCA analysis, across SKU-store level data. Comparing linear regression, lasso regression, and OLS models, the final model is selected based on adjusted R-square and root mean square error metrics."
resource: "https://arxiv.org/abs/2611.40412"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-12T20:22:20Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sowmya Bhatraju"
  - literal: "Pavan Ghantasala"
  - literal: "Yu Lin Tai"
  - literal: "Ashutosh Porwal"
  - literal: "Swati Srivastava"
  - literal: "Vineet Suhas Soni"
  - literal: "Yang Wang"
issued:
  date-parts:
    - [2026, 11, 30]

# Domain-specific custom fields
paper_id: "2611.40412"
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
processed_at: "2026-12-12T20:22:20Z"
created_at: "2026-12-12T20:22:20Z"
---

# Sales Forecasting Using High-Performance Computing

**Authors**: Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai, Ashutosh Porwal, Swati Srivastava, Vineet Suhas Soni, Yang Wang
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40412](https://arxiv.org/abs/2611.40412)

## Summary

This paper presents a high-performance computing approach for sales forecasting to improve inventory management and assortment planning at a national retailer. By scaling a bottom-up regression model using the Bell cluster and Dask machine learning libraries, the authors perform extensive feature engineering, including second-degree interaction terms and PCA analysis, across SKU-store level data. Comparing linear regression, lasso regression, and OLS models, the final model is selected based on adjusted R-square and root mean square error metrics.

## Key Contributions

- Improved inventory management and assortment planning for a national retailer via robust regression modeling with optimal interaction terms and hyper-parameter tuning using high-performance computing.
- Leveraged advanced programming and distributed computing frameworks, specifically the Bell cluster and Dask machine learning libraries, to process large-scale SKU-store combinations across batteries, brakes, and filter categories.
- Built and compared linear regression, lasso regression, and OLS models using second-degree feature interactions and PCA analysis, selecting the final model based on the highest adjusted R-square and lowest root mean square error.

## Limitations

The abstract does not specify performance comparisons against state-of-the-art deep learning time-series models or discuss out-of-sample generalization across volatile market conditions.

## Archivist Review

The submitted paper describes a standard application of high-performance computing and distributed regression modeling (via Dask and clusters) to retail sales forecasting. The proposed open question is a routine request for scaling feature interactions using more compute, which lacks standalone conceptual novelty or technical depth. Therefore, all candidates have been rejected.

### Rejected Candidates
- [open_question] Scaling Feature Interactions with HPC (`scaling-feature-interactions-hpc`) - low_impact: This question is a routine incremental scaling and performance optimization request rather than a substantial unresolved conceptual bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.40412)
- [PDF](https://arxiv.org/pdf/2611.40412)

