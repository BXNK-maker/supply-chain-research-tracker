---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents"
description: "The paper introduces EpicCO, a multi-agent evolutionary search framework that leverages large language models to improve complete, expert-refined state-of-the-art combinatorial optimization solvers. EpicCO employs a lead and scout island architecture with source-code modifications, migration mechanisms, and paired statistical tests to reliably select improvements. Evaluated across eight diverse classical and industrial combinatorial optimization problems, EpicCO consistently outperforms existing solvers and establishes new state-of-the-art results under comparable or reduced computational budgets."
resource: "https://arxiv.org/abs/2612.02477"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "evolutionary-algorithms"
timestamp: "2026-12-05T13:59:31Z"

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
    description: "A multi-agent evolutionary search framework for improving complete combinatorial optimization solver implementations using large language models."
datasets:
  []
open_questions:
  - name: "llm-agents-mature-solvers"
    description: "Explore whether large language model agents can be extended beyond localized heuristic tuning to discover foundational architectural modifications, complex data structures, and novel control strategies across extremely large, mature codebases of state-of-the-art optimization software without human intervention."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:59:31Z"
created_at: "2026-12-05T13:59:31Z"
---

# EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents

**Authors**: Ni Zhang, Kuan Xu, Zhiguang Cao
**Date**: 2026-11-22
**Paper ID**: [openalex:2612.02477](https://arxiv.org/abs/2612.02477)

## Summary

The paper introduces EpicCO, a multi-agent evolutionary search framework that leverages large language models to improve complete, expert-refined state-of-the-art combinatorial optimization solvers. EpicCO employs a lead and scout island architecture with source-code modifications, migration mechanisms, and paired statistical tests to reliably select improvements. Evaluated across eight diverse classical and industrial combinatorial optimization problems, EpicCO consistently outperforms existing solvers and establishes new state-of-the-art results under comparable or reduced computational budgets.

## Key Contributions

- Formulated solver improvement as an evolutionary search over complete solver implementations using LLM agents.
- Proposed EpicCO, a multi-agent framework featuring lead and scout islands with migration and paired statistical tests for reliable selection.
- Evaluated on eight state-of-the-art solvers covering four classical and four real-world/industrial combinatorial optimization problems, consistently improving all of them under comparable or smaller computational budgets.
- Achieved new state-of-the-art results including surpassing challenge winners in last-mile routing and significantly reducing gaps to best-known solutions across vehicle routing, weighted vertex coloring, and glass cutting.

## Open Questions & Future Work

- [[llm-agents-mature-solvers]]

## Key Concepts

- [[epicco]]: A multi-agent evolutionary search framework for improving complete combinatorial optimization solver implementations using large language models.

## Archivist Review

Approved the core concept EpicCO as a significant multi-agent evolutionary search framework for combinatorial optimization solver codebases, along with the open question regarding LLM agent scaling on mature expert-refined software. No standalone datasets were approved since the benchmarks evaluated were standard problem suites rather than specific named datasets meeting vault criteria.

### Approved Concepts
- EpicCO: Introduces a novel multi-agent evolutionary search framework over complete solver implementations to improve state-of-the-art combinatorial optimization solvers.

### Approved Open Questions
- LLM Agents for Mature Solvers: Determining the scaling limits of LLM-based software optimization on massive codebases is vital for understanding whether AI agents can autonomously push past decades of human expert engineering in complex engineering domains.

## Links

- [Abstract](https://arxiv.org/abs/2612.02477)
- [PDF](https://arxiv.org/pdf/2612.02477)

