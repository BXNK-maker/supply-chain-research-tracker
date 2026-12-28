---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "This paper introduces the persistent Tor of quivers, a novel topological framework that tracks Tor groups of quiver path algebras as a tolerance parameter for parallel path agreement grows. The resulting barcodes are proven to be stable under data perturbations and capable of capturing non-trivial algebraic relations that are not determined by path counts alone. The authors demonstrate the method on quantum gate calibration, showing that degree-two bars recover exact matrix identities and provide basis-independent measures of their violation."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "topological-data-analysis"
timestamp: "2026-12-28T13:54:42Z"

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
    description: "A persistent homology framework using Tor groups of path algebras of quivers to measure approximate commutativity and relations across varying tolerances."
datasets:
  []
open_questions:
  - name: "higher-degree-persistent-tor-quivers"
    description: "Develop a structural description and interpretation for the persistent Tor groups of quivers in degrees three and higher, analogous to the cycle-based and relation-based descriptions established in degrees one and two."
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:54:42Z"
created_at: "2026-12-28T13:54:42Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

This paper introduces the persistent Tor of quivers, a novel topological framework that tracks Tor groups of quiver path algebras as a tolerance parameter for parallel path agreement grows. The resulting barcodes are proven to be stable under data perturbations and capable of capturing non-trivial algebraic relations that are not determined by path counts alone. The authors demonstrate the method on quantum gate calibration, showing that degree-two bars recover exact matrix identities and provide basis-independent measures of their violation.

## Key Contributions

- Introduces persistent Tor of quivers, a barcode-based topological tool that tracks Tor groups of path algebras under varying tolerances of parallel path agreement.
- Proves stability of the persistent Tor barcode under perturbations of input data and establishes that it is not determined solely by path class numbers.
- Demonstrates applications in quantum gate calibration by recovering exact matrix identities and quantifying their violations in a basis-independent manner.

## Open Questions & Future Work

- [[higher-degree-persistent-tor-quivers]]

## Key Concepts

- [[persistent-tor-of-quivers]]: A persistent homology framework using Tor groups of path algebras of quivers to measure approximate commutativity and relations across varying tolerances.

## Archivist Review

Approved the central concept of 'Persistent Tor of Quivers' and its corresponding open question regarding higher-degree characterization, as both represent novel, reusable topological data analysis tools and explicit mathematical bottlenecks.

### Approved Concepts
- Persistent Tor of Quivers: Introduces a novel topological data analysis tool combining quiver representations and Tor groups to track path agreement across tolerances.

### Approved Open Questions
- Characterizing Higher-Degree Persistent Tor: Higher-degree Tor groups encode complex homological interactions and multi-path dependencies that are crucial for fully understanding the persistent Tor invariant beyond simple cycles and generating relations.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

