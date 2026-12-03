---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sales Forecasting Using High-Performance Computing"
description: "This paper addresses inventory management and assortment planning for a national retailer by scaling sales forecasting through high-performance computing using the Bell cluster and Dask. The methodology integrates exploratory data analysis, advanced feature engineering with second-degree interaction terms and PCA, and rigorous hyperparameter tuning across linear, lasso, and OLS regression models. Models are evaluated at the unique SKU-store level across multiple product categories to maximize adjusted R-square and minimize root mean square error."
resource: "https://arxiv.org/abs/2611.40412"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-03T04:35:27Z"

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
processed_at: "2026-12-03T04:35:27Z"
created_at: "2026-12-03T04:35:27Z"
---

# Sales Forecasting Using High-Performance Computing

**Authors**: Sowmya Bhatraju, Pavan Ghantasala, Yu Lin Tai, Ashutosh Porwal, Swati Srivastava, Vineet Suhas Soni, Yang Wang
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40412](https://arxiv.org/abs/2611.40412)

## Summary

This paper addresses inventory management and assortment planning for a national retailer by scaling sales forecasting through high-performance computing using the Bell cluster and Dask. The methodology integrates exploratory data analysis, advanced feature engineering with second-degree interaction terms and PCA, and rigorous hyperparameter tuning across linear, lasso, and OLS regression models. Models are evaluated at the unique SKU-store level across multiple product categories to maximize adjusted R-square and minimize root mean square error.

## Key Contributions

- Developed a robust regression framework using high-performance computing (Bell cluster and Dask) to improve inventory management and assortment planning for a national retailer.
- Performed extensive feature engineering, including second-degree interaction terms and principal component analysis (PCA), on SKU-store level data across battery, brake, and filter product categories.
- Evaluated multiple regression models (linear regression, lasso regression, and OLS) to identify the optimal model maximizing adjusted R-square and minimizing root mean square error.

## Limitations

The abstract cuts off mid-sentence, so specific quantitative improvements and full evaluation details are not available.

## Archivist Review

The paper presents an application of distributed computing and feature engineering to retail sales forecasting using standard regression models. No novel foundational concepts or substantive theoretical open questions meet the rigorous inclusion criteria for the vault.

### Rejected Candidates
- [open_question] Expanding Feature Interactions via HPC (`expanding-feature-interactions-hpc`) - low_impact: The question of scaling feature interactions via high-performance computing is a generic performance and compute scaling exercise rather than a distinct conceptual bottleneck in modeling or generalization.

## Links

- [Abstract](https://arxiv.org/abs/2611.40412)
- [PDF](https://arxiv.org/pdf/2611.40412)

