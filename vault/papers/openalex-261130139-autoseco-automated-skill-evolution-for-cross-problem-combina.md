---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents"
description: "AutoSECO is an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance for combinatorial optimization problems. By tracing performance shortfalls through solver code and development decisions, AutoSECO refines general instructions that improve solver generation. Evolved solely on the traveling salesperson problem, the frozen skill successfully generalizes to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing without further training."
resource: "https://arxiv.org/abs/2611.30139"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-06T14:12:57Z"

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
    description: "An automated skill evolution method that learns reusable solver-development guidance for general-purpose LLM agents across combinatorial optimization problems."
datasets:
  []
open_questions:
  - name: "cross-problem-skill-generalization-source-diversity"
    description: "Investigate how the diversity of source combinatorial optimization problems, the coverage of training instance sets, and instance difficulty distributions affect the cross-problem transferability and generalizability of evolved solver-development skills."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:12:57Z"
created_at: "2026-12-06T14:12:57Z"
---

# AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents

**Authors**: Zirui Zhu, Cong Zhang, Ni Zhang, Kuan Xu, Zhiguang Cao
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.30139](https://arxiv.org/abs/2611.30139)

## Summary

AutoSECO is an automated skill evolution method that enables general-purpose LLM agents to learn reusable solver-development guidance for combinatorial optimization problems. By tracing performance shortfalls through solver code and development decisions, AutoSECO refines general instructions that improve solver generation. Evolved solely on the traveling salesperson problem, the frozen skill successfully generalizes to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing without further training.

## Key Contributions

- Proposes AutoSECO, an automated skill evolution method that learns reusable solver-development guidance for general-purpose LLM agents from experience.
- Connects external evaluation feedback to guidance deficiencies by tracing performance shortfalls through solver code and recorded development decisions.
- Demonstrates zero-shot transfer of evolved skills from TSP to capacitated vehicle routing, job-shop scheduling, and three-dimensional bin packing, outperforming baseline methods and no-skill guidance.

## Limitations

Evaluated primarily on standard combinatorial optimization problems using specific LLM agent harness configurations.

## Open Questions & Future Work

- [[cross-problem-skill-generalization-source-diversity]]

## Key Concepts

- [[autoseco]]: An automated skill evolution method that learns reusable solver-development guidance for general-purpose LLM agents across combinatorial optimization problems.

## Archivist Review

AutoSECO is approved as a core concept representing automated skill evolution for LLM agents. The proposed open question is rejected as a duplicate of cross-problem-skill-generalization-source-diversity already present in the vault.

### Approved Concepts
- AutoSECO: AutoSECO introduces an automated skill evolution method that learns reusable solver-development guidance for general-purpose LLM agents across diverse combinatorial optimization problems.

### Approved Open Questions
- Source Diversity and Training Coverage: Understanding how source problem diversity and training instance coverage impact skill generalization is crucial for developing robust, universally applicable optimization agents.

### Rejected Candidates
- [open_question] Source Diversity and Training Coverage (`source-diversity-and-training-coverage-in-skill-evolution`) - duplicate_existing: Nearly identical to the existing vault open question cross-problem-skill-generalization-source-diversity.

## Links

- [Abstract](https://arxiv.org/abs/2611.30139)
- [PDF](https://arxiv.org/pdf/2611.30139)

