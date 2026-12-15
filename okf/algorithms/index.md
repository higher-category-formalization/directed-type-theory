---
type: index
title: "C1 algorithms: search-free directed conversion and evidence-preserving extraction"
---

# C1 algorithms: search-free directed conversion and evidence-preserving extraction

[Publication status and review guide](../../README.md) · C1 algorithms track (frozen C1 `8c97f8ab716bc372`, specification `6b5ad07df004fc34`)

**[Read Theorem S (integrated calculus)](03-synthesis/synthesis-calculus.md)** · [Execution order](03-synthesis/synthesis-execution.md) · [Joint worked example](03-synthesis/synthesis-example.md) · [Phase III (C1)](../phase3/index.md) · [Tiny intervals](../tiny/index.md)

This companion track resolves the two open algorithmic bottlenecks on frozen Phase III `C1` (`8c97f8ab716bc372`): replacing equality-proof enumeration in `Convert` with a **proof-producing directed NbE evaluator**, and replacing auxiliary proof search in `X3` with **evidence-preserving direct extraction** on the full certified `X1` domain. Every page stays under 250 mathematical expressions for clean GitHub rendering.

## Reading routes

- **Integrated Theorem S and worked example.** Start with [synthesis-calculus](03-synthesis/synthesis-calculus.md), then read [synthesis-execution](03-synthesis/synthesis-execution.md) and the [joint moving-evidence & ordinal-nerve example](03-synthesis/synthesis-example.md).
- **Directed NbE & conversion (`conversion`).** Read [conversion-machine](01-conversion/conversion-machine.md), [conversion-totality](01-conversion/conversion-totality.md), and the [Lean verifier interface](01-conversion/conversion-interface.md).
- **Evidence-preserving extraction (`extraction`).** Read [extraction-basis](02-extraction/extraction-basis.md), [extraction-realizers](02-extraction/extraction-realizers.md), [extraction-certificate](02-extraction/extraction-certificate.md), and [extraction-application](02-extraction/extraction-application.md).

## Scope

Both algorithmic goals (`conversion`, `extraction`) and final synthesis (Theorem S) passed independent AI agent review on the unchanged frozen Phase III C1 calculus (`8c97f8ab716bc372`). The track replaces proof-enumeration in `N §9` / `K §2` with a concrete proof-producing directed NbE evaluator and restriction-aware readback, and replaces auxiliary proof search in `X §3`–`§5` with evidence-preserving direct extraction across the full certified `X1` domain. Both algorithms emit explicit certificates checked independently by the non-circular explicit verifier. All results are paper proofs; Lean formalization and independent human refereeing remain open.

## Collection

| Section | Notes | How to read it |
| --- | ---: | --- |
| [Integrated Theorem S, execution order and worked example](03-synthesis/index.md) | 4 | Start with Theorem S in synthesis-calculus, then follow the acyclic execution order, the joint moving-evidence and ordinal-nerve example, and the source audit. |
| [Proof-producing directed NbE and conversion decision (replacing K §2 enumeration)](01-conversion/index.md) | 4 | Concrete evaluator and restriction-aware readback for certified frozen C1 inputs, totality and semantic uniqueness, and the explicit Lean verifier interface. |
| [Search-free evidence-preserving direct extraction (refining X3 on full X1)](02-extraction/index.md) | 5 | Proof-relevant evidence programs carrying hidden safety and fixed-descent witnesses through normalization, typed D conversion and exact X3 reconstruction without auxiliary proof search. |
