---
type: index
title: "Phase III: Strict directed type theory, proof extraction and internal language"
---

# Phase III: Strict directed type theory, proof extraction and internal language

[Publication status and review guide](../../README.md) · Phase III research draft (specification `8c97f8ab716bc372`)

**[Read Theorem VI (synthesis)](08-synthesis/synthesis.md)** · [Five applications](08-synthesis/applications.md) · [Common specification](00-specification/judgments.md) · [Dependency & replacement map](08-synthesis/dependency-map.md) · [Phase II](../phase2/index.md) · [Phase I](../research/index.md)

Phase III unifies **a computational strict directed type theory (`C1`)**, **effective categorical proof extraction and conservativity (`3c`)**, and **relative and global directed internal-language theorems (`3d`)** on one common specification (`8c97f8ab716bc372`). Every page contains under 400 mathematical expressions for clean GitHub rendering.

## Reading routes

- **Main theorem and applications.** Start with [Theorem VI](08-synthesis/synthesis.md), [the five universal applications](08-synthesis/applications.md), and the [dependency and replacement map](08-synthesis/dependency-map.md).
- **Common specification and strict realization.** Read [judgments](00-specification/judgments.md) and [equality policy](00-specification/equality-policy.md), then [split guards](01-strictification/split-guards.md) and [joint actions](01-strictification/joint-actions.md).
- **Computation and checking.** Read [constructor separation](02-metatheory/separation.md), [normalization (Theorem N)](02-metatheory/normalization.md), and [annotated core checking (Theorem K)](03-normalization/checking.md).
- **Comparison and 3c extraction.** Read [localization comparison (Theorem L)](04-comparison/localization.md), [polarized conservativity (D/G/O)](05-extraction/relative-interpretation.md), and [terminating proof extraction (Theorem X)](05-extraction/effective.md).
- **3d directed internal language.** Read [fixed-ground recognition & presentations (R1–R5)](06-internal-language/recognition.md), [varying grounds & total localization (B1–B3)](06-internal-language/total.md), and [bounded elementary unions & wedge obstruction (B4)](06-internal-language/elementary.md).

## Scope

All ten Phase III research entries and final synthesis (Theorem VI) passed independent AI agent review on the single frozen specification `8c97f8ab716bc372`. Phase III establishes a computational strict directed calculus `C1` (with normalization, terminating core checking, and simultaneous split realization), localization comparison with Phase II, substantive categorical conservativity and terminating proof extraction on polarized diagrams (`3c`), and fixed-ground, varying-ground, and uniformly bounded exhaustive elementary internal-language theorems (`3d`) together with explicit obstructions. All results are paper proofs with external presentation choice and finite inaccessible universe towers; machine verification and independent human refereeing remain open.

## Collection

| Section | Notes | How to read it |
| --- | ---: | --- |
| [Unified synthesis, applications and dependency guide](08-synthesis/index.md) | 5 | Start with Theorem VI in synthesis, then follow the five competitor applications, the acyclic dependency and replacement map, and the source audits. |
| [Common specification (8c97f8ab716bc372)](00-specification/index.md) | 7 | Judgments, equality policy and assumptions define the reviewed C1 rules. The other four pages are later explanatory guides. The Git revision identifies this reading edition. |
| [Split strictification and joint model (S I.1–4)](01-strictification/index.md) | 6 | Split comprehension, simultaneous moving and marked guard conditions, derived comparisons, and joint realization of locks, reversal, classifiers and coercions. |
| [Core metatheory and normalization (S II.1–3)](02-metatheory/index.md) | 7 | Structural rules, typed conversion, sieve-supported constructor separation, overlap/moving examples, and full normalization with scoped canonicity. |
| [Core checking and elaboration (S II.4)](03-normalization/index.md) | 2 | Terminating, sound, and complete annotated core checking and conversion algorithms with separate elaboration guarantees. |
| [Localization comparison with Phase II (A III)](04-comparison/index.md) | 2 | Natural comparison of localized strict interpretation against direct Phase II coherent semantics, including bounded certificate levels. |
| [Conservativity and effective proof extraction (3c)](05-extraction/index.md) | 6 | Polarized diagram conservativity eliminating intermediate universes, modalities and univalence, opaque-code obstructions, and terminating proof extraction. |
| [Relative and global directed internal language (3d)](06-internal-language/index.md) | 9 | Intrinsic geometric models, fixed-ground reconstruction and localization, varying-ground equivalence, and the bounded exhaustive elementary construction with its wedge obstruction. |
| [Shared universal-property applications](07-applications/index.md) | 1 | Detailed competitor-map comparisons for Yoneda, cartesian transport, higher adjunctions, pointwise Kan extensions, and cofinality. |
