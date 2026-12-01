---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents"
description: "General-purpose LLM agents often rely on problem-specific engineered workflows, limiting the reuse of solver-development expertise. To address this, the authors propose AutoSECO, an automated skill evolution method that links solver evaluation feedback to guidance deficiencies by tracing code and development decisions. Evolved solely on the traveling salesperson problem, AutoSECO successfully transfers reusable skills to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing, significantly outperforming existing baselines."
resource: "https://arxiv.org/abs/2611.30139"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-01T23:26:02Z"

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
    description: "An automated skill evolution method that learns reusable solver-development guidance from experience for cross-problem combinatorial optimization."
datasets:
  []
open_questions:
  - name: "stopping-rules-for-agentic-skill-evolution"
    description: "An open question in automated skill evolution for combinatorial optimization agents is how to incorporate stopping rules that balance expected solution improvement against computational effort. Specifically, recording the evidence used during solver development, together with the gains and costs of further iteration, could inform principled criteria for halting evolution or development runs when marginal returns diminish."
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:26:02Z"
created_at: "2026-12-01T23:26:02Z"
---

# AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents

**Authors**: Zirui Zhu, Cong Zhang, Ni Zhang, Kuan Xu, Zhiguang Cao
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30139](https://arxiv.org/abs/2611.30139)

## Summary

General-purpose LLM agents often rely on problem-specific engineered workflows, limiting the reuse of solver-development expertise. To address this, the authors propose AutoSECO, an automated skill evolution method that links solver evaluation feedback to guidance deficiencies by tracing code and development decisions. Evolved solely on the traveling salesperson problem, AutoSECO successfully transfers reusable skills to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing, significantly outperforming existing baselines.

## Key Contributions

- Proposed AutoSECO, an automated skill evolution method that learns reusable solver-development guidance from experience for LLM agents.
- Achieved a final mean benchmark gap of 0.52% on the traveling salesperson problem (TSP), outperforming the baseline SkillOpt (0.98%).
- Demonstrated zero-shot transfer of evolved skills from TSP to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing without further skill evolution.
- Showed that frozen evolved skills robustly support solver development across alternative model-harness configurations.

## Open Questions & Future Work

- [[stopping-rules-for-agentic-skill-evolution]]

## Key Concepts

- [[autoseco]]: An automated skill evolution method that learns reusable solver-development guidance from experience for cross-problem combinatorial optimization.

## Archivist Review

Approved the core conceptual framework AutoSECO and the open question regarding stopping rules for agentic skill evolution, while adhering to scarcity guidelines and rejecting comparison baselines.

### Approved Concepts
- AutoSECO: Central to the paper as the proposed automated skill evolution method for cross-problem combinatorial optimization using LLM agents.

### Approved Open Questions
- Stopping Rules for Agentic Skill Evolution: Establishing principled stopping criteria helps prevent wasted computational budgets during automated agentic algorithm design and skill evolution.

### Rejected Candidates
- [concept] SkillOpt (`skillopt`) - not_novel: Baseline method used for comparison; not the primary reusable contribution of this work.

## Links

- [Abstract](https://arxiv.org/abs/2611.30139)
- [PDF](https://arxiv.org/pdf/2611.30139)

