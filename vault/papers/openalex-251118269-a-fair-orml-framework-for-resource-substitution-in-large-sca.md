---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper presents a generic operations research and machine learning framework for fair resource substitution in large-scale logistics networks. The OR component models network imbalances and substitution under fairness constraints, while the ML component learns historical patterns and operational preferences to dynamically guide decision-space exploration. Applied to a major package delivery network, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to baseline methods. Furthermore, the approach maintains high-quality, fair recommendations when deployed in a rolling-horizon setting."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "logistics"
  - "machine-learning"
  - "mixed-integer-linear-programming"
timestamp: "2026-12-27T11:32:09Z"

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
processed_at: "2026-12-27T11:32:09Z"
created_at: "2026-12-27T11:32:09Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper presents a generic operations research and machine learning framework for fair resource substitution in large-scale logistics networks. The OR component models network imbalances and substitution under fairness constraints, while the ML component learns historical patterns and operational preferences to dynamically guide decision-space exploration. Applied to a major package delivery network, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to baseline methods. Furthermore, the approach maintains high-quality, fair recommendations when deployed in a rolling-horizon setting.

## Key Contributions

- Proposes a generic OR-ML framework combining operations research and machine learning for fair resource substitution in large-scale logistics networks.
- The ML component leverages historical data to learn substitution patterns and operational preferences, guiding intelligent exploration and reducing decision space.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining high solution quality.
- Demonstrates effectiveness in a rolling-horizon setting for a major global package delivery company.

## Limitations

None explicitly mentioned in the abstract.

## Archivist Review

The proposed concept and open question are tightly coupled to the specific logistics domain of resource substitution and do not represent sufficiently broad architectural paradigms or universal open bottlenecks to warrant permanent vault notes.

### Rejected Candidates
- [concept] OR-ML Framework for Resource Substitution (`or-ml-framework-for-resource-substitution`) - paper_local: Too paper-local and specific to resource substitution logistics, lacking broad general reusability across diverse machine learning subfields.
- [open_question] Stochastic Demand and Distributed Execution (`stochastic-uncertainty-and-distributed-resource-substitution`) - not_novel: Standard future work direction for extending a deterministic logistics optimization model to stochastic settings.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

