---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents"
description: "AutoSECO is an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance for combinatorial optimization problems from experience. By tracing performance shortfalls through solver code and development decisions, AutoSECO refines general instructions that improve solver generation. Evolved solely on the traveling salesperson problem (TSP), the frozen skill successfully guides fresh agents in developing competitive solvers for capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing without further training."
resource: "https://arxiv.org/abs/2611.30139"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-03T04:35:50Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zirui Zhu"
  - literal: "Cong Zhang"
  - literal: "Ni Zhang"
  - literal: "Kuan Xu"
  - literal: "Zhiguang Cao"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2611.30139"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "autoseco"
    description: "An automated skill evolution method for LLM agents that learns reusable solver-development guidance from experience across combinatorial optimization problems."
datasets:
  []
open_questions:
  - name: "cross-problem-skill-generalization-source-diversity"
    description: "Investigate how source diversity, multi-source training coverage, and cross-domain adaptation affect the transferability and generality of evolved solver-development skills across heterogeneous combinatorial optimization problems."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:35:50Z"
created_at: "2026-12-03T04:35:50Z"
---

# AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents

**Authors**: Zirui Zhu, Cong Zhang, Ni Zhang, Kuan Xu, Zhiguang Cao
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30139](https://arxiv.org/abs/2611.30139)

## Summary

AutoSECO is an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance for combinatorial optimization problems from experience. By tracing performance shortfalls through solver code and development decisions, AutoSECO refines general instructions that improve solver generation. Evolved solely on the traveling salesperson problem (TSP), the frozen skill successfully guides fresh agents in developing competitive solvers for capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing without further training.

## Key Contributions

- Proposed AutoSECO, an automated skill evolution method that learns reusable solver-development guidance from experience for general-purpose LLM agents.
- Connected external evaluation feedback to guidance deficiencies by tracing performance shortfalls through solver code and recorded development decisions.
- Achieved superior generalization across capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing using a skill evolved solely on the traveling salesperson problem (TSP).
- Reduced the mean benchmark gap on TSP to 0.52%, outperforming the skill-evolution baseline SkillOpt (0.98%).

## Limitations

Evaluated primarily on classical combinatorial optimization problems (TSP, CVRP, JSSP, 3D bin packing) using general-purpose LLM agents.

## Open Questions & Future Work

- [[cross-problem-skill-generalization-source-diversity]]

## Key Concepts

- [[autoseco]]: An automated skill evolution method for LLM agents that learns reusable solver-development guidance from experience across combinatorial optimization problems.

## Archivist Review

Approved AutoSECO as a core concept representing automated skill evolution for code-generating LLM agents, and the open question regarding cross-problem skill generalization and source diversity. Both meet the vault's high standards for conceptual novelty and reusability.

### Approved Concepts
- AutoSECO: AutoSECO introduces an automated skill evolution method that enables LLM agents to learn reusable solver-development guidance across diverse combinatorial optimization problems.

### Approved Open Questions
- Cross-Problem Skill Generalization and Source Diversity: Understanding how training source diversity impacts skill transfer is crucial for building robust, universally applicable optimization agents.

## Links

- [Abstract](https://arxiv.org/abs/2611.30139)
- [PDF](https://arxiv.org/pdf/2611.30139)

