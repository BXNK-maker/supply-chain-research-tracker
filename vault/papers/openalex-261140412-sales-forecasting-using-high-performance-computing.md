---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sales Forecasting Using High-Performance Computing"
description: "This paper presents a scalable sales forecasting framework for a national retailer to improve inventory management and assortment planning at the SKU-store level. By utilizing high-performance computing resources including the Bell cluster and Dask, the authors process large-scale multi-category retail data through rigorous feature engineering, PCA, and interaction terms. Various regression models such as OLS, linear regression, and lasso regression are trained and compared using adjusted R-square and root mean square error metrics."
resource: "https://arxiv.org/abs/2611.40412"
tags:
  - "demand-forecasting"
  - "machine-learning"
  - "time-series"
timestamp: "2026-12-06T14:09:52Z"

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
processed_at: "2026-12-06T14:09:52Z"
created_at: "2026-12-06T14:09:52Z"
---

# Sales Forecasting Using High-Performance Computing

**Authors**: Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai, Ashutosh Porwal, Swati Srivastava, Vineet Suhas Soni, Yang Wang
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40412](https://arxiv.org/abs/2611.40412)

## Summary

This paper presents a scalable sales forecasting framework for a national retailer to improve inventory management and assortment planning at the SKU-store level. By utilizing high-performance computing resources including the Bell cluster and Dask, the authors process large-scale multi-category retail data through rigorous feature engineering, PCA, and interaction terms. Various regression models such as OLS, linear regression, and lasso regression are trained and compared using adjusted R-square and root mean square error metrics.

## Key Contributions

- Improved inventory management and assortment planning for a national retailer using a robust regression-based sales forecasting model at a unique SKU-store combination level.
- Leveraged high-performance computing via the Bell cluster and Dask machine learning libraries to scale feature engineering, hyper-parameter tuning, and exploratory data analysis across multiple product categories (batteries, brakes, and filters).
- Evaluated multiple regression techniques (linear regression, lasso regression, and OLS) using second-degree interaction terms and PCA analysis, selecting the model with the highest adjusted R-square and lowest root mean square error.

## Limitations

The abstract is cut off, and specific quantitative performance improvements or dataset scales are not detailed.

## Archivist Review

Applied rigorous review standards to ensure high selectivity. The paper presents a standard application of high-performance computing and regression models to retail sales forecasting, which does not introduce broadly reusable conceptual primitives or foundational open questions suitable for a permanent research vault.

### Rejected Candidates
- [open_question] Expanding Feature Interactions via HPC (`expanding-feature-interactions-hpc`) - low_impact: The proposed open question is a routine request for scaling experiments and higher-order polynomial features without a deep algorithmic or theoretical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.40412)
- [PDF](https://arxiv.org/pdf/2611.40412)

