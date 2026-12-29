---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cut Generation with Large Language Models and Formal Verification"
description: "This paper introduces a Neuro-Symbolic Cut Generation (NSCG) framework that leverages large language models to propose new cutting planes and separation algorithms for mixed integer programming, with mathematical validity and separation correctness formally verified via Lean 4. Evaluated on the capacitated vehicle routing problem and maximum edge-disjoint paths problem, NSCG generates certified cut families that improve solver efficiency and achieve competitiveness with established separators."
resource: "https://arxiv.org/abs/2612.29783"
tags:
  - "mixed-integer-linear-programming"
  - "routing-solver"
timestamp: "2026-12-29T13:19:20Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yuan Sun"
  - literal: "Andreas T Ernst"
  - literal: "Xiaodong Li"
  - literal: "Angus Kenny"
  - literal: "Simon Bowly"
issued:
  date-parts:
    - [2026, 12, 17]

# Domain-specific custom fields
paper_id: "2612.29783"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "neuro-symbolic-cut-generation"
    description: "A framework that uses large language models to propose cutting planes and separation algorithms, verified formally via Lean 4, to enhance mixed integer programming solvers."
datasets:
  []
open_questions:
  - name: "verifying-cut-strength-and-separation-quality"
    description: "Extend formal verification protocols in cut generation frameworks to evaluate the strength, depth, or facet-defining properties of generated cutting planes, as well as the completeness and convergence properties of the separation algorithms rather than solely verifying basic validity and violation."
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:19:20Z"
created_at: "2026-12-29T13:19:20Z"
---

# Cut Generation with Large Language Models and Formal Verification

**Authors**: Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29783](https://arxiv.org/abs/2612.29783)

## Summary

This paper introduces a Neuro-Symbolic Cut Generation (NSCG) framework that leverages large language models to propose new cutting planes and separation algorithms for mixed integer programming, with mathematical validity and separation correctness formally verified via Lean 4. Evaluated on the capacitated vehicle routing problem and maximum edge-disjoint paths problem, NSCG generates certified cut families that improve solver efficiency and achieve competitiveness with established separators.

## Key Contributions

- Developed the Neuro-Symbolic Cut Generation (NSCG) framework integrating LLMs with Lean 4 formal verification to automate cutting plane discovery and separation algorithm design for mixed integer programming.
- Proved that generated cutting planes are mathematically valid for all integer-feasible solutions and that separators correctly return violated cuts before reaching the solver.
- Demonstrated that NSCG-generated cuts help Gurobi solve the capacitated vehicle routing problem (CVRP) and maximum edge-disjoint paths problem more efficiently than default solvers, achieving competitiveness with well-established CVRP separators.

## Open Questions & Future Work

- [[verifying-cut-strength-and-separation-quality]]

## Key Concepts

- [[neuro-symbolic-cut-generation]]: A framework that uses large language models to propose cutting planes and separation algorithms, verified formally via Lean 4, to enhance mixed integer programming solvers.

## Archivist Review

Approved the core 'neuro-symbolic-cut-generation' concept and its associated open question regarding cut strength verification, as both represent distinctive methodological contributions and meaningful research directions in neuro-symbolic optimization without duplication.

### Approved Concepts
- Neuro-Symbolic Cut Generation: It is the core methodological contribution of the paper, combining LLMs with formal theorem provers for automated cutting plane generation.

### Approved Open Questions
- Verifying Cut Strength and Separation Quality: Crucial for transitioning automated neuro-symbolic cut generators from producing valid cuts to generating practically efficient, high-performing cuts that rival expert-designed cutting planes without incurring performance degradation.

## Links

- [Abstract](https://arxiv.org/abs/2612.29783)
- [PDF](https://arxiv.org/pdf/2612.29783)

