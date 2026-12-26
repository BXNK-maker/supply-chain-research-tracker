---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "This paper introduces persistent Tor of quivers, a topological data analysis tool that tracks Tor groups of path algebras as a tolerance parameter grows to study approximate commutative relations in network data. The authors prove that the resulting barcode is stable under perturbations and characterize bars in degrees one and two in terms of cycles and independent relations. They illustrate the framework on quantum gate calibration, using degree-two long bars to recover matrix identities and quantify their violations."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "topological-data-analysis"
  - "algebraic-topology"
timestamp: "2026-12-26T11:25:38Z"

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
    description: "A topological data analysis tool that tracks Tor groups of quiver path algebras across tolerance parameters to yield stable barcodes measuring approximate path commutativity."
datasets:
  []
open_questions:
  - name: "higher-degree-persistent-tor-quivers"
    description: "Determine explicit interpretations and structural descriptions for persistent Tor groups of quivers in homological degrees greater than two."
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:25:38Z"
created_at: "2026-12-26T11:25:38Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

This paper introduces persistent Tor of quivers, a topological data analysis tool that tracks Tor groups of path algebras as a tolerance parameter grows to study approximate commutative relations in network data. The authors prove that the resulting barcode is stable under perturbations and characterize bars in degrees one and two in terms of cycles and independent relations. They illustrate the framework on quantum gate calibration, using degree-two long bars to recover matrix identities and quantify their violations.

## Key Contributions

- Introduces persistent Tor of quivers, generating barcodes to measure the tolerance at which composite maps along parallel quiver paths agree.
- Proves stability of the persistent Tor barcode under data perturbations and shows it is not determined solely by path class numbers.
- Characterizes degree-one bars as graph cycles of two parallel paths and degree-two bars as independent relations between paths.
- Demonstrates application to quantum gate calibration, recovering exact matrix identities and providing a basis-independent measure of violation.

## Open Questions & Future Work

- [[higher-degree-persistent-tor-quivers]]

## Key Concepts

- [[persistent-tor-of-quivers]]: A topological data analysis tool that tracks Tor groups of quiver path algebras across tolerance parameters to yield stable barcodes measuring approximate path commutativity.

## Archivist Review

Approved the overarching concept 'Persistent Tor of Quivers' and its corresponding open question on higher-degree interpretations, as both are mathematically distinct, central to the paper, and reusable across topological data analysis. No other candidates were provided.

### Approved Concepts
- Persistent Tor of Quivers: Core methodological contribution extending persistent homology and homological algebra to quiver path algebras via Tor groups.

### Approved Open Questions
- Higher-Degree Persistent Tor Interpretation: Extending the characterization of barcodes to higher homological degrees is necessary to understand higher-order syzygies and network dependencies.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

