---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "This paper introduces the persistent Tor of quivers, a topological data analysis framework that constructs persistence barcodes by tracking the Tor groups of path algebras whose relations depend on tolerance thresholds for parallel paths. The authors prove that these barcodes are stable under data perturbations and demonstrate their utility in characterizing network maps, cycle agreements, and algebraic relations. Specifically, the framework is applied to quantum gate calibration to recover exact matrix identities and measure their violations."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "topological-data-analysis"
timestamp: "2026-12-23T12:03:24Z"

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
    description: "A persistence barcode derived from Tor groups of path algebras of quivers under varying tolerance relations."
datasets:
  []
open_questions:
  - name: "higher-degree-persistent-tor-characterization"
    description: "Investigate the theoretical properties, structural interpretation, and general behavior of persistent Tor groups of quivers in homological degrees above two, where current descriptions are limited compared to degrees one and two."
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:03:24Z"
created_at: "2026-12-23T12:03:24Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

This paper introduces the persistent Tor of quivers, a topological data analysis framework that constructs persistence barcodes by tracking the Tor groups of path algebras whose relations depend on tolerance thresholds for parallel paths. The authors prove that these barcodes are stable under data perturbations and demonstrate their utility in characterizing network maps, cycle agreements, and algebraic relations. Specifically, the framework is applied to quantum gate calibration to recover exact matrix identities and measure their violations.

## Key Contributions

- Introduces persistent Tor of quivers, a novel barcode framework for network data with linear maps by tracking Tor groups of path algebras across varying tolerance thresholds.
- Proves the theoretical stability of the persistent Tor barcode under data perturbations.
- Demonstrates that persistent Tor of degree one captures cycles of parallel paths agreeing at specific tolerances, while degree two captures independent relations between paths.
- Applies the framework to quantum gate calibration to recover matrix identities and quantify their violations in a basis-independent manner.

## Open Questions & Future Work

- [[higher-degree-persistent-tor-characterization]]

## Key Concepts

- [[persistent-tor-of-quivers]]: A persistence barcode derived from Tor groups of path algebras of quivers under varying tolerance relations.

## Archivist Review

Approved the core concept of persistent Tor of quivers and its open question on higher-degree characterization, as they represent a novel, distinct topological data analysis framework with clear theoretical and reusability value.

### Approved Concepts
- Persistent Tor of Quivers: Introduces a novel topological data analysis framework combining quiver representations with Tor groups and persistence.

### Approved Open Questions
- Higher Degree Persistent Tor Characterization: Extending the geometric and algebraic interpretation of persistent Tor beyond degree two is essential for understanding higher-dimensional syzygies and homological invariants in network data analysis.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

