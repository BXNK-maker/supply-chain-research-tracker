---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents"
description: "The paper introduces AutoSECO, an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance from experience. By tracing evaluation feedback and performance shortfalls through solver code and development decisions, AutoSECO refines general instructions for combinatorial optimization. Evolved solely on the traveling salesperson problem (TSP), the frozen skill successfully transfers to capacitated vehicle routing, job-shop scheduling, and 3D bin packing without additional tuning, outperforming existing baselines."
resource: "https://arxiv.org/abs/2611.30139"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-11-30T16:31:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zirui Zhu"
  - literal: "Cong Zhang"
  - literal: "Ni Zhang"
  - literal: "Kuan Xu"
  - literal: "Zhiguang Cao"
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
    description: "An automated skill evolution method that learns reusable solver-development guidance from experience for LLM agents."
datasets:
  []
open_questions:
  - name: "stopping-rules-and-multi-source-evolution"
    description: "Investigate how guidance affects the decision to continue development or stop, including how to record the evidence used at this point together with the gains and costs of further development to support stopping rules that balance expected improvement against additional effort. Furthermore, explore evolution across multiple source combinatorial optimization problems to test whether broader development experience yields more transferable guidance."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:31:41Z"
created_at: "2026-11-30T16:31:41Z"
---

# AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents

**Authors**: Zirui Zhu, Cong Zhang, Ni Zhang, Kuan Xu, Zhiguang Cao, Zhiguang Cao
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30139](https://arxiv.org/abs/2611.30139)

## Summary

The paper introduces AutoSECO, an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance from experience. By tracing evaluation feedback and performance shortfalls through solver code and development decisions, AutoSECO refines general instructions for combinatorial optimization. Evolved solely on the traveling salesperson problem (TSP), the frozen skill successfully transfers to capacitated vehicle routing, job-shop scheduling, and 3D bin packing without additional tuning, outperforming existing baselines.

## Key Contributions

- Proposes AutoSECO, an automated skill evolution method that learns reusable solver-development guidance for LLM agents from experience.
- Connects external evaluation feedback to guidance deficiencies by tracing performance shortfalls through solver code and recorded development decisions.
- Demonstrates that a skill evolved solely on the traveling salesperson problem (TSP) successfully guides fresh agents in developing solvers for capacitated vehicle routing, job-shop scheduling, and 3D bin packing without further evolution.
- Achieves a lower mean benchmark gap of 0.52% on TSP compared to 0.98% for SkillOpt, alongside superior aggregate performance across multiple combinatorial optimization problems.

## Open Questions & Future Work

- [[stopping-rules-and-multi-source-evolution]]

## Key Concepts

- [[autoseco]]: An automated skill evolution method that learns reusable solver-development guidance from experience for LLM agents.

## Archivist Review

AutoSECO is approved as a central reusable framework for automated skill evolution in LLM-based combinatorial optimization. The open question regarding stopping rules and multi-source evolution is also approved as it captures a distinct, explicit research challenge highlighted by the work. No datasets or additional concepts met the stringent criteria for standalone notes.

### Approved Concepts
- AutoSECO: Introduces an automated framework for evolving reusable solver-development skills across combinatorial optimization problems using LLM agents.

### Approved Open Questions
- Stopping Rules and Multi-Source Evolution: Understanding how development termination rules and multi-source skill evolution impact agent generalizability is critical for developing robust, autonomous algorithm design frameworks across diverse optimization domains.

## Links

- [Abstract](https://arxiv.org/abs/2611.30139)
- [PDF](https://arxiv.org/pdf/2611.30139)

