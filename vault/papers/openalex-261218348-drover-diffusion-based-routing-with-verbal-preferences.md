---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "DROVER is a discrete diffusion-based routing solver that addresses Preference-Conditioned Combinatorial Optimization (PCond-CO) by generating solutions guided by natural-language verbal preferences. It utilizes combinatorial reference guidance (CRG) with joint graph-text encoders and reusable decoder representations to achieve high preference-satisfaction rates on TSP and CVRP while maintaining high inference speeds and strong out-of-distribution generalization."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "discrete-diffusion"
  - "machine-learning"
timestamp: "2026-12-23T12:02:36Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jesse van Remmerden"
  - literal: "Yaoxin Wu"
  - literal: "Yingqian Zhang"
  - literal: "Zaharah Allah Bukhsh"
  - literal: "Jesse van Remmerden"
  - literal: "Yaoxin Wu"
  - literal: "Yingqian Zhang"
  - literal: "Zaharah Allah Bukhsh"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18348"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "preference-conditioned-combinatorial-optimization"
    description: "A problem formulation for combinatorial optimization where natural-language preferences dictate acceptable structurally feasible solutions."
  - name: "combinatorial-reference-guidance"
    description: "A guidance mechanism for discrete diffusion routing solvers that incorporates verbal preferences using reference-free predictions."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:02:36Z"
created_at: "2026-12-23T12:02:36Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh, Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

DROVER is a discrete diffusion-based routing solver that addresses Preference-Conditioned Combinatorial Optimization (PCond-CO) by generating solutions guided by natural-language verbal preferences. It utilizes combinatorial reference guidance (CRG) with joint graph-text encoders and reusable decoder representations to achieve high preference-satisfaction rates on TSP and CVRP while maintaining high inference speeds and strong out-of-distribution generalization.

## Key Contributions

- Formalized Preference-Conditioned Combinatorial Optimization (PCond-CO) to handle natural-language instance-specific preferences in routing problems.
- Introduced DROVER, a discrete diffusion solver employing combinatorial reference guidance (CRG) to generate preference-satisfying routes without online satisfaction checks.
- Achieved preference-feasible solution rates of 98-100% on TSP and 80-96% on CVRP across various condition types, outperforming diffusion and LLM baselines.
- Demonstrated strong generalization to unseen condition types, achieving 87-90% success rates on four unseen TSP condition types compared to 0% for diffusion baselines.

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A problem formulation for combinatorial optimization where natural-language preferences dictate acceptable structurally feasible solutions.
- [[combinatorial-reference-guidance]]: A guidance mechanism for discrete diffusion routing solvers that incorporates verbal preferences using reference-free predictions.

## Archivist Review

Approved the two core concepts from the paper since both are already present as exact vault matches or clean canonical entries. Rejected the open question as it heavily overlaps with existing scaling and guidance challenges in combinatorial diffusion models.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Formalizes the problem class of solving combinatorial optimization problems under natural-language verbal preferences.
- Combinatorial Reference Guidance: Introduces a novel guidance mechanism for discrete diffusion models using reference distributions to incorporate verbal preferences efficiently.

### Rejected Candidates
- [open_question] Global Coordination and Exact Counting (`global-coordination-exact-counting-diffusion-cvrp`) - duplicate_existing: Subsumed by broader scaling and guidance bottlenecks for discrete diffusion and routing models already tracked in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

