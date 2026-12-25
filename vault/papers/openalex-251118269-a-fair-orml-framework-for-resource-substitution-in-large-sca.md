---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper presents a generic operations research and machine learning framework for addressing the resource substitution problem in large-scale logistics networks under fairness and decentralized constraints. The approach uses ML to learn historical substitution patterns, guide decision exploration, and dynamically select top-κ resources, while the OR component models network imbalance and fairness. Applied to the network of a major package delivery company, the framework delivers an 80% reduction in model size and a 90% decrease in execution time while supporting rolling-horizon deployment."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "fleet-scheduling"
  - "last-mile-delivery"
timestamp: "2026-12-25T11:54:35Z"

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
processed_at: "2026-12-25T11:54:35Z"
created_at: "2026-12-25T11:54:35Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper presents a generic operations research and machine learning framework for addressing the resource substitution problem in large-scale logistics networks under fairness and decentralized constraints. The approach uses ML to learn historical substitution patterns, guide decision exploration, and dynamically select top-κ resources, while the OR component models network imbalance and fairness. Applied to the network of a major package delivery company, the framework delivers an 80% reduction in model size and a 90% decrease in execution time while supporting rolling-horizon deployment.

## Key Contributions

- Introduces a generic OR-ML framework for resource substitution in large-scale networks, incorporating fairness and decentralized preferences.
- The ML component leverages historical data to learn substitution patterns, guide decision space exploration, and dynamically filter top-κ resources for each network arc.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods on a real-world dataset from a major package delivery company while preserving solution quality.
- Demonstrates effectiveness in a rolling-horizon deployment setting, maintaining high-quality and fair recommendations across successive planning periods.

## Archivist Review

Applied strict review standards to ensure high quality and prevent the admission of paper-local frameworks and standard boilerplate future work suggestions. Both candidates were rejected because they are overly domain-specific and do not represent broad, enduring foundational concepts or well-defined bottlenecks for the vault.

### Rejected Candidates
- [concept] Fair OR-ML Framework for Resource Substitution (`fair-or-ml-framework-for-resource-substitution`) - paper_local: Too specific to this particular paper's logistics application and combination of techniques rather than representing a broad, widely reusable foundational ML concept.
- [open_question] Stochastic Uncertainty and Distributed Execution (`stochastic-uncertainty-distributed-resource-substitution`) - not_reusable: Standard boilerplate future work request for extending deterministic models to stochastic and distributed settings.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

