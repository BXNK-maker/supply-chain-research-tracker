---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper proposes a generic operations research and machine learning framework to address the resource substitution problem in large-scale logistics networks under fairness constraints. The OR component models network imbalance and substitution fairness, while the ML component learns historical preferences and filters the decision space (e.g., selecting top-kappa resources per arc) to guide intelligent exploration. Evaluated on a network from a major global package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while preserving solution quality and supporting rolling-horizon deployments."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "logistics"
  - "vehicle-routing-problem"
  - "machine-learning"
  - "mixed-integer-linear-programming"
timestamp: "2026-12-28T13:52:11Z"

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
  - name: "stochastic-demand-distributed-resource-substitution"
    description: "Investigate how to incorporate stochastic demand and supply uncertainties, adaptive online learning approaches, and distributed implementations to enhance scalability and operational flexibility in real-world network resource substitution settings."
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:52:11Z"
created_at: "2026-12-28T13:52:11Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper proposes a generic operations research and machine learning framework to address the resource substitution problem in large-scale logistics networks under fairness constraints. The OR component models network imbalance and substitution fairness, while the ML component learns historical preferences and filters the decision space (e.g., selecting top-kappa resources per arc) to guide intelligent exploration. Evaluated on a network from a major global package delivery company, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while preserving solution quality and supporting rolling-horizon deployments.

## Key Contributions

- Proposed a generic OR-ML framework for fair resource substitution in large-scale logistics networks, combining optimization with machine learning-driven decision space exploration.
- Leveraged ML on historical data to dynamically select the top-kappa resources for each network arc, enhancing computational efficiency.
- Achieved an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining solution quality on a large-scale package delivery network.
- Demonstrated successful rolling-horizon deployment, maintaining high-quality and fair recommendations across successive planning periods.

## Open Questions & Future Work

- [[stochastic-demand-distributed-resource-substitution]]

## Archivist Review

Applied strict filtering standards to the candidates. The concept of a fair OR-ML framework for resource substitution is too application-specific and paper-local to serve as a standalone general method note. The open question regarding stochastic demand and distributed resource substitution highlights a notable generalization challenge and was approved as a useful research direction. No datasets were proposed or approved.

### Approved Open Questions
- Stochastic Demand and Distributed Optimization: Extending deterministic frameworks to handle stochastic demand and distributed coordination is a key operational bottleneck for large-scale logistics networks.

### Rejected Candidates
- [concept] Fair OR-ML Framework for Resource Substitution (`fair-or-ml-framework-for-resource-substitution`) - paper_local: Too closely tied to a specific problem domain (logistics resource substitution) and reads more like an application-specific system than a general reusable ML primitive.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

