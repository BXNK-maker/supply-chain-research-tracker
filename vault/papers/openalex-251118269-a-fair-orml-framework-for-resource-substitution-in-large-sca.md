---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper presents a combined operations research (OR) and machine learning (ML) framework for solving the resource substitution problem in large-scale logistics networks under a fairness lens. The OR component models network imbalances and substitution costs, while the ML component uses historical data to learn operational preferences, guide search, and dynamically filter resources to enhance computational efficiency. Evaluated on the network of a major package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining high solution quality in a rolling-horizon setting."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "machine-learning"
  - "network-analysis"
  - "logistics"
timestamp: "2026-12-26T11:24:18Z"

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
processed_at: "2026-12-26T11:24:18Z"
created_at: "2026-12-26T11:24:18Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper presents a combined operations research (OR) and machine learning (ML) framework for solving the resource substitution problem in large-scale logistics networks under a fairness lens. The OR component models network imbalances and substitution costs, while the ML component uses historical data to learn operational preferences, guide search, and dynamically filter resources to enhance computational efficiency. Evaluated on the network of a major package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining high solution quality in a rolling-horizon setting.

## Key Contributions

- Proposes a generic OR-ML framework for fair resource substitution in large-scale logistics networks that incorporates individual preferences and fairness considerations.
- Leverages machine learning to learn substitution patterns, guide decision-space exploration, and dynamically select top-kappa resources for network arcs.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods on real-world package delivery network data while preserving solution quality.

## Archivist Review

Applied strict curation standards, rejecting the generic future work direction as it lacks a specific, novel algorithmic bottleneck. No concepts or datasets were proposed or deemed necessary.

### Rejected Candidates
- [open_question] Stochastic and Distributed Resource Substitution (`stochastic-and-distributed-resource-substitution`) - not_novel: Standard future work calling for stochastic and distributed extensions without a specific unresolved methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

