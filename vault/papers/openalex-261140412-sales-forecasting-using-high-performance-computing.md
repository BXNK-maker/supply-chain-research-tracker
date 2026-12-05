---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sales Forecasting Using High-Performance Computing"
description: "This paper addresses inventory management and assortment planning for a national retailer by scaling up sales forecasting using high-performance computing frameworks such as the Bell cluster and Dask. The authors perform extensive feature engineering, including second-degree interaction terms and principal component analysis (PCA), on SKU-store level sales data across three product categories. By comparing models such as linear regression, lasso regression, and ordinary least squares (OLS), the best-performing model is selected using adjusted R-square and root mean square error metrics."
resource: "https://arxiv.org/abs/2611.40412"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-05T13:58:16Z"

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
processed_at: "2026-12-05T13:58:16Z"
created_at: "2026-12-05T13:58:16Z"
---

# Sales Forecasting Using High-Performance Computing

**Authors**: Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai, Ashutosh Porwal, Swati Srivastava, Vineet Suhas Soni, Yang Wang
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40412](https://arxiv.org/abs/2611.40412)

## Summary

This paper addresses inventory management and assortment planning for a national retailer by scaling up sales forecasting using high-performance computing frameworks such as the Bell cluster and Dask. The authors perform extensive feature engineering, including second-degree interaction terms and principal component analysis (PCA), on SKU-store level sales data across three product categories. By comparing models such as linear regression, lasso regression, and ordinary least squares (OLS), the best-performing model is selected using adjusted R-square and root mean square error metrics.

## Key Contributions

- Improved inventory management and assortment planning for a national retailer via robust regression-based sales forecasting using high-performance computing (Bell cluster and Dask).
- Evaluated feature engineering techniques including second-degree interaction terms and PCA across multiple data categories (batteries, brakes, and filters) at a unique SKU-store level.
- Compared linear regression, lasso regression, and ordinary least squares (OLS) models, selecting the optimal configuration based on adjusted R-square and root mean square error (RMSE).

## Limitations

Limitations and future work are not detailed in the provided abstract excerpt.

## Archivist Review

The paper presents an application of high-performance computing and standard regression models to retail sales forecasting. Because the methods and open question are primarily routine engineering applications rather than distinct, reusable methodological breakthroughs or fundamental bottlenecks, all candidates were rejected to maintain high vault standards.

### Rejected Candidates
- [open_question] Scaling Feature Interactions via HPC (`scaling-feature-interactions-hpc`) - low_impact: This open question focuses on scaling polynomial feature interactions using high-performance computing, which is a routine computational scaling problem rather than a fundamental methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.40412)
- [PDF](https://arxiv.org/pdf/2611.40412)

