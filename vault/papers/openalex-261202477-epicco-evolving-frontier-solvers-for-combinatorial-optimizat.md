---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents"
description: "This paper introduces EpicCO, a multi-agent evolutionary framework that leverages large language models to improve complete, expert-refined combinatorial optimization solvers through source-code modifications. By organizing agents into lead and scout islands with migration mechanisms and paired statistical tests, EpicCO effectively explores diverse algorithmic variants. Evaluated across eight state-of-the-art solvers for classical and real-world problems, EpicCO consistently improves performance, reducing solution gaps and surpassing previous competition winners and published baselines."
resource: "https://arxiv.org/abs/2612.02477"
tags:
  - "combinatorial-optimization"
  - "evolutionary-algorithms"
  - "machine-learning"
  - "vehicle-routing-problem"
  - "last-mile-delivery"
timestamp: "2026-12-06T14:12:26Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ni Zhang"
  - literal: "Kuan Xu"
  - literal: "Zhiguang Cao"
issued:
  date-parts:
    - [2026, 11, 22]

# Domain-specific custom fields
paper_id: "2612.02477"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "epicco"
    description: "A multi-agent evolutionary framework using lead and scout islands to evolve and improve complete combinatorial optimization solver implementations."
datasets:
  []
open_questions:
  - name: "llm-agents-mature-solvers"
    description: "Investigate whether and how large language model agents can effectively extend beyond optimizing isolated heuristic components or templates to further improve and discover innovations across large-scale, mature state-of-the-art combinatorial optimization solvers comprising thousands of lines of highly optimized code."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:12:26Z"
created_at: "2026-12-06T14:12:26Z"
---

# EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents

**Authors**: Ni Zhang, Kuan Xu, Zhiguang Cao
**Date**: 2026-11-22
**Paper ID**: [openalex:2612.02477](https://arxiv.org/abs/2612.02477)

## Summary

This paper introduces EpicCO, a multi-agent evolutionary framework that leverages large language models to improve complete, expert-refined combinatorial optimization solvers through source-code modifications. By organizing agents into lead and scout islands with migration mechanisms and paired statistical tests, EpicCO effectively explores diverse algorithmic variants. Evaluated across eight state-of-the-art solvers for classical and real-world problems, EpicCO consistently improves performance, reducing solution gaps and surpassing previous competition winners and published baselines.

## Key Contributions

- Formulates solver improvement as an evolutionary search over complete solver implementations using a multi-agent framework (EpicCO) with lead and scout islands.
- Employs migration mechanisms and paired statistical tests to reliably integrate source-code modifications and select superior solver variants.
- Evaluated across eight state-of-the-art solvers spanning classical and real-world combinatorial optimization problems, consistently improving performance and establishing new state-of-the-art results.
- Surpasses challenge winners and best published results on benchmarks such as last-mile routing and critical node detection.

## Open Questions & Future Work

- [[llm-agents-mature-solvers]]

## Key Concepts

- [[epicco]]: A multi-agent evolutionary framework using lead and scout islands to evolve and improve complete combinatorial optimization solver implementations.

## Archivist Review

Approved EpicCO as a distinct multi-agent source-code level evolutionary framework and reused the existing vault open question for LLM-driven mature solver optimization. No novel named standalone datasets were present.

### Approved Concepts
- EpicCO: Introduces a novel multi-agent evolutionary framework for improving state-of-the-art combinatorial optimization solvers via source-code modifications.

### Approved Open Questions
- LLM Agents for Mature Solvers: Understanding the limits of LLM-driven software engineering and program-level search for highly optimized scientific code is crucial for advancing automated algorithm design beyond toy heuristics.

## Links

- [Abstract](https://arxiv.org/abs/2612.02477)
- [PDF](https://arxiv.org/pdf/2612.02477)

