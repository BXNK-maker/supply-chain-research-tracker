---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cut Generation with Large Language Models and Formal Verification"
description: "This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which automates the creation of cutting planes and separation algorithms for mixed integer programming solvers. Large language models propose cut families and separation routines, while Lean 4 formally verifies their validity to ensure no invalid cuts reach the solver. Evaluated on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem, NSCG produces certified cuts that improve Gurobi's solving efficiency and yield cut families competitive with established human-designed separators."
resource: "https://arxiv.org/abs/2612.29783"
tags:
  - "machine-learning"
  - "combinatorial-optimization"
  - "routing-solver"
timestamp: "2026-12-23T12:11:34Z"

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
    description: "A framework that combines large language models to propose cutting planes and separation algorithms with formal verification via Lean 4 to ensure mathematical validity before solver integration."
datasets:
  []
open_questions:
  - name: "certifying-cut-strength-and-separation-quality"
    description: "Extend the formal proof obligations beyond validity and violation to explicitly cover cut strength and separation quality. This involves proving that generated cut families contain known strong families (such as rounded capacity cuts) or define facets of the integer hull, as well as proving that separators reliably find violated members whenever they exist within specific subsets of the family."
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:11:34Z"
created_at: "2026-12-23T12:11:34Z"
---

# Cut Generation with Large Language Models and Formal Verification

**Authors**: Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29783](https://arxiv.org/abs/2612.29783)

## Summary

This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which automates the creation of cutting planes and separation algorithms for mixed integer programming solvers. Large language models propose cut families and separation routines, while Lean 4 formally verifies their validity to ensure no invalid cuts reach the solver. Evaluated on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem, NSCG produces certified cuts that improve Gurobi's solving efficiency and yield cut families competitive with established human-designed separators.

## Key Contributions

- Introduced the Neuro-Symbolic Cut Generation (NSCG) framework, using Large Language Models to propose cutting planes and separation algorithms, and Lean 4 for formal verification of their validity.
- Applied NSCG to the capacitated vehicle routing problem (CVRP) and the maximum edge-disjoint paths problem, demonstrating that generated certified cuts help Gurobi solve problems more efficiently than the default solver.
- Showed that with solver feedback refinement, NSCG generates a cut family competitive with well-established human-designed separators for the CVRP.

## Open Questions & Future Work

- [[certifying-cut-strength-and-separation-quality]]

## Key Concepts

- [[neuro-symbolic-cut-generation]]: A framework that combines large language models to propose cutting planes and separation algorithms with formal verification via Lean 4 to ensure mathematical validity before solver integration.

## Archivist Review

Approved the primary neuro-symbolic cut generation concept and its corresponding open question on formal certification of cut strength. Both items are distinct, reusable, and fit the strict standards of the vault.

### Approved Concepts
- Neuro-Symbolic Cut Generation: Introduces a novel neuro-symbolic approach combining large language models for cut proposal and Lean 4 for formal verification in integer programming.

### Approved Open Questions
- Certifying Cut Strength and Separation Quality: Ensures that neuro-symbolic cut generation does not just produce valid inequalities, but guarantees deep mathematical strength and effective separation performance, bridging the gap between heuristic discovery and theoretical facet characterization.

## Links

- [Abstract](https://arxiv.org/abs/2612.29783)
- [PDF](https://arxiv.org/pdf/2612.29783)

