---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents"
description: "General-purpose large language model agents often rely on problem-specific engineered workflows, limiting the reuse of development expertise across combinatorial optimization problems. To address this, the authors propose AutoSECO, an automated skill evolution method that links solver evaluation feedback to guidance deficiencies by tracing performance shortfalls through code and recorded development decisions. Evolved solely on the traveling salesperson problem, the resulting skill successfully generalizes to guide fresh agents on capacitated vehicle routing, job-shop scheduling, and 3D bin packing problems."
resource: "https://arxiv.org/abs/2611.30139"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-05T14:01:14Z"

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
    description: "An automated skill evolution method that learns reusable solver-development guidance for LLM agents across combinatorial optimization problems."
datasets:
  []
open_questions:
  - name: "cross-problem-skill-generalization-source-diversity"
    description: "An open question remains regarding how guidance affects the decision to continue development or stop. Recording the evidence used at this point, together with the gains and costs of further development, could support stopping rules that balance expected improvement against additional effort. Furthermore, evolution across multiple source combinatorial optimization problems would test whether broader development experience yields more transferable guidance."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T14:01:14Z"
created_at: "2026-12-05T14:01:14Z"
---

# AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents

**Authors**: Zirui Zhu, Cong Zhang, Ni Zhang, Kuan Xu, Zhiguang Cao, Zhiguang Cao
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30139](https://arxiv.org/abs/2611.30139)

## Summary

General-purpose large language model agents often rely on problem-specific engineered workflows, limiting the reuse of development expertise across combinatorial optimization problems. To address this, the authors propose AutoSECO, an automated skill evolution method that links solver evaluation feedback to guidance deficiencies by tracing performance shortfalls through code and recorded development decisions. Evolved solely on the traveling salesperson problem, the resulting skill successfully generalizes to guide fresh agents on capacitated vehicle routing, job-shop scheduling, and 3D bin packing problems.

## Key Contributions

- Proposes AutoSECO, an automated skill evolution method that learns reusable solver-development guidance for LLM agents from experience.
- Connects external evaluation feedback to guidance deficiencies by tracing performance shortfalls through solver code and recorded development decisions.
- Demonstrates that a skill evolved solely on the traveling salesperson problem (TSP) successfully guides fresh agents in developing solvers for capacitated vehicle routing, job-shop scheduling, and 3D bin packing without further evolution.
- Achieves a final mean benchmark gap of 0.52% on TSP (compared to 0.98% for SkillOpt) and outperforms baseline approaches across all evaluated combinatorial optimization problems.

## Open Questions & Future Work

- [[cross-problem-skill-generalization-source-diversity]]

## Key Concepts

- [[autoseco]]: An automated skill evolution method that learns reusable solver-development guidance for LLM agents across combinatorial optimization problems.

## Archivist Review

Approved the core framework AutoSECO as a reusable concept for LLM agent skill evolution. The open question was mapped to the existing vault duplicate cross-problem-skill-generalization-source-diversity to maintain knowledge base hygiene. No named datasets were present in the source material.

### Approved Concepts
- AutoSECO: AutoSECO introduces an automated skill evolution method that extracts reusable solver-development guidance from experience for LLM agents across combinatorial optimization problems.

### Approved Open Questions
- Cross-Problem Skill Generalization and Source Diversity: Understanding optimal stopping rules and multi-source skill evolution is crucial for making LLM agentic optimization workflows more autonomous, cost-effective, and robust across diverse computational domains.

### Rejected Candidates
- [open_question] Stopping Rules and Multi-Source Skill Evolution (`stopping-rules-multi-source-skill-evolution`) - duplicate_existing: The content of this open question substantially overlaps with existing vault item cross-problem-skill-generalization-source-diversity, so we reuse the canonical slug.

## Links

- [Abstract](https://arxiv.org/abs/2611.30139)
- [PDF](https://arxiv.org/pdf/2611.30139)

