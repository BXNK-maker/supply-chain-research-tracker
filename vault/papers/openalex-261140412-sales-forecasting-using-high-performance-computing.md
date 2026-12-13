---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sales Forecasting Using High-Performance Computing"
description: "This paper investigates high-performance computing methods for retail sales forecasting to improve inventory management and assortment planning at a national retailer. The authors build upon a bottoms-up regression model by leveraging the Bell cluster and Dask machine learning libraries for large-scale feature engineering, second-degree interaction terms, PCA, and hyper-parameter tuning. Evaluating linear, lasso, and ordinary least squares regression across SKU-store level data for batteries, brakes, and filters, the final model is selected based on adjusted R-square and root mean square error."
resource: "https://arxiv.org/abs/2611.40412"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-13T19:45:14Z"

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
processed_at: "2026-12-13T19:45:14Z"
created_at: "2026-12-13T19:45:14Z"
---

# Sales Forecasting Using High-Performance Computing

**Authors**: Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai, Ashutosh Porwal, Swati Srivastava, Vineet Suhas Soni, Yang Wang
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40412](https://arxiv.org/abs/2611.40412)

## Summary

This paper investigates high-performance computing methods for retail sales forecasting to improve inventory management and assortment planning at a national retailer. The authors build upon a bottoms-up regression model by leveraging the Bell cluster and Dask machine learning libraries for large-scale feature engineering, second-degree interaction terms, PCA, and hyper-parameter tuning. Evaluating linear, lasso, and ordinary least squares regression across SKU-store level data for batteries, brakes, and filters, the final model is selected based on adjusted R-square and root mean square error.

## Key Contributions

- Improved retail inventory management and assortment planning through reliable bottoms-up sales forecasting at the unique SKU-store level.
- Built robust regression models incorporating optimal interaction terms, feature engineering (including PCA), and hyper-parameter tuning using high-performance computing (Bell cluster and Dask).
- Evaluated linear regression, lasso regression, and ordinary least squares (OLS) models across three categories (batteries, brakes, filters) using adjusted R-square and root mean square error metrics.

## Limitations

Abstract cuts off mid-sentence and does not detail final numerical performance or scalability boundaries beyond the Bell cluster and Dask framework.

## Links

- [Abstract](https://arxiv.org/abs/2611.40412)
- [PDF](https://arxiv.org/pdf/2611.40412)

