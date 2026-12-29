---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "The authors introduce persistent Tor of quivers, a topological data analysis method that tracks Tor groups of path algebras across varying tolerances to study approximate commutative relations in network data. They prove that the resulting barcode is stable under data perturbations and characterize its meaning in degrees one and two. Finally, they apply the framework to quantum gate calibration, recovering matrix identities and measuring their violations."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "topological-data-analysis"
  - "algebraic-topology"
timestamp: "2026-12-29T13:15:35Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Kaiyue He"
  - literal: "Guo-Wei Wei"
issued:
  date-parts:
    - [2026, 12, 18]

# Domain-specific custom fields
paper_id: "2612.30993"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "persistent-tor-of-quivers"
    description: "A topological data analysis framework that tracks Tor groups of path algebras over varying tolerances to analyze network data measurements."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:15:35Z"
created_at: "2026-12-29T13:15:35Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

The authors introduce persistent Tor of quivers, a topological data analysis method that tracks Tor groups of path algebras across varying tolerances to study approximate commutative relations in network data. They prove that the resulting barcode is stable under data perturbations and characterize its meaning in degrees one and two. Finally, they apply the framework to quantum gate calibration, recovering matrix identities and measuring their violations.

## Key Contributions

- Introduces the persistent Tor of quivers framework, yielding stability barcodes for network data measurements under varying tolerances.
- Proves stability of the persistent Tor barcode under perturbations of the data and shows it is not determined by path class numbers.
- Characterizes degree-one and degree-two bars in terms of graph cycles and independent relations between paths.
- Demonstrates application to quantum gate calibration for identifying matrix identities and quantifying their violations.

## Key Concepts

- [[persistent-tor-of-quivers]]: A topological data analysis framework that tracks Tor groups of path algebras over varying tolerances to analyze network data measurements.

## Archivist Review

Approved the core topological framework 'Persistent Tor of Quivers' as it establishes a novel methodological bridge between quiver representation theory and persistent homology. The open question regarding higher-degree Tor characterization was rejected because it represents a specialized mathematical gap rather than a generalizable ML or TDA research bottleneck.

### Approved Concepts
- Persistent Tor of Quivers: Introduces a novel topological data analysis framework combining quiver representations and Tor groups to measure tolerance of parallel paths.

### Rejected Candidates
- [open_question] Higher-Degree Persistent Tor Characterization (`higher-degree-persistent-tor-characterization`) - paper_local: This is a paper-specific mathematical extension question rather than a broad methodological bottleneck across machine learning or topological data analysis.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

