---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper introduces an Operations Research and Machine Learning (OR-ML) framework for fair resource substitution in large-scale logistics networks with asymmetric demand patterns. The OR component models the resource substitution problem under fairness considerations, while the ML component leverages historical data to learn operational preferences and dynamically guide decision space exploration. Evaluated on the network of a major package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods. Furthermore, it operates effectively within a rolling-horizon setting, producing high-quality and fair recommendations over successive planning periods."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "logistics"
  - "machine-learning"
  - "operations-research"
  - "resource-allocation"
timestamp: "2026-12-29T13:14:33Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ved Mohan"
  - literal: "El Mehdi Er Raqabi"
  - literal: "Pascal Van Hentenryck"
issued:
  date-parts:
    - [2026, 12, 24]

# Domain-specific custom fields
paper_id: "2511.18269"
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
processed_at: "2026-12-29T13:14:33Z"
created_at: "2026-12-29T13:14:33Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper introduces an Operations Research and Machine Learning (OR-ML) framework for fair resource substitution in large-scale logistics networks with asymmetric demand patterns. The OR component models the resource substitution problem under fairness considerations, while the ML component leverages historical data to learn operational preferences and dynamically guide decision space exploration. Evaluated on the network of a major package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods. Furthermore, it operates effectively within a rolling-horizon setting, producing high-quality and fair recommendations over successive planning periods.

## Key Contributions

- Proposes a generic OR-ML framework for fair resource substitution in large-scale logistics networks, addressing persistent imbalances across network nodes.
- Incorporates a machine learning component to learn historical substitution patterns, operational preferences, and dynamically select top-kappa resources to accelerate decision-making.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining high solution quality.
- Demonstrates robust applicability in a rolling-horizon setting for one of the world's largest package delivery companies, providing fair and globally coordinated recommendations.

## Archivist Review

Applied strict selectivity criteria, approving no concepts, datasets, or open questions because the proposed future work represents generic problem extensions rather than a sharply defined reusable bottleneck.

### Rejected Candidates
- [open_question] Stochastic Demand and Adaptive Learning (`stochastic-demand-and-adaptive-online-learning-for-resource-substitution`) - not_reusable: Boilerplate future work request combining stochastic demand and distributed implementations without a specific algorithmic mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

