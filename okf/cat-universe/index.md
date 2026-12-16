---
type: index
title: "Cat_infty internal universe, cocartesian straightening and HTT/HA gateways"
---

# Cat_infty internal universe, cocartesian straightening and HTT/HA gateways

[Publication status and review guide](../../README.md) · Cat_infty universe & straightening track (specification `d0a4379b7c9c3d7f`, frozen C1 `8c97f8ab716bc372`)

**[Read the Composite theorem (synthesis)](05-synthesis/synthesis.md)** · [Specification](00-specification/index.md) · [Dependency map](05-synthesis/dependency-map.md) · [Phase III (C1)](../phase3/index.md) · [Transfer & promotion](../transfer/index.md) · [Tiny intervals](../tiny/index.md)

This track extends the direct-classifier and change-of-mode architecture from covariant fibrations to **small cocartesian fibrations and the stratified internal universe $\mathrm{Cat}_\infty$**, and constructs the downstream gateways to **HTT Ch. 5–6 (presentability and $\infty$-topoi)** and **HA Ch. 2 (active operadic envelopes over inert-marked $\mathrm{Fin}_*$)**. Every page stays under 470 mathematical expressions for clean GitHub rendering.

## Reading routes

- **Composite theorem and specifications.** Start with the [Composite theorem (§§1–9)](05-synthesis/synthesis.md), the [three reviewed specifications](00-specification/index.md), and the [dependency map](05-synthesis/dependency-map.md).
- **Cocartesian reflection (L1–N4).** Read [cocartesian reflection](01-cocart-reflection/cocartesian-reflection.md) and the [nonlattice site obstructions](01-cocart-reflection/nonlattice-sites.md).
- **Stratified $\mathrm{Cat}'_i$ classifier (I1–T5).** Read [poset straightening](02-cat-classifier/poset-straightening.md), [direct classifier](02-cat-classifier/direct-classifier.md), and [powered comparison](02-cat-classifier/transposed-classifier.md).
- **Marked straightening & frozen C1 (Z1–A6).** Read [marked straightening](03-marked-straightening/marked-straightening.md), [split extraction](03-marked-straightening/split-extraction.md), and [designated edges](03-marked-straightening/designated-edges.md).
- **HTT & HA gateways (G1–S4).** Read [fiberwise colimits](04-gateways/fiberwise-colimits.md), [inert envelope over Fin_*](04-gateways/inert-envelope.md), and [small-base presentability & topoi](04-gateways/small-base-sections.md).

## Scope

All four mandatory goals (`cocart-reflection`, `cat-classifier`, `marked-straightening`, `gateways`) and final synthesis passed independent AI agent review on specification `d0a4379b7c9c3d7f` without modifying frozen Phase III C1 (`8c97f8ab716bc372`). The track proves (1) indexed equivalence of small cocartesian fibrations with full transformation categories across $T \dashv E$ (with automatic relative locality characterized sharply by lattice sites), (2) the stratified direct complete Segal classifier $\mathrm{Cat}'_i$ and diagram straightening without tininess, (3) marked partial cocartesian transfer and polarized C1 extraction ($h \ge \max(n+1, p)$), and (4) both HTT Ch. 5–6 presentability/topos theorems on small bases and the HA Ch. 2 active envelope $W(A)$ over inert-marked $\mathrm{Fin}_*$ with exact colimit-preservation criteria. All results are paper proofs with external choice for presentations and nested inaccessible bounds; Lean formalization and human review remain open.

## Collection

| Section | Notes | How to read it |
| --- | ---: | --- |
| [Unified synthesis and dependency guide](05-synthesis/index.md) | 3 | Start with the Composite theorem in synthesis (§§1–9), then follow the acyclic dependency map and source audit. |
| [Cat_infty universe specification (d0a4379b7c9c3d7f)](00-specification/index.md) | 3 | Reviewed interface specifications for cocartesian reflection, the stratified Cat'_i classifier and both HTT/HA gateways. |
| [Cocartesian reflection and lattice criterion (L1–L4, R1–R7, N1–N4)](01-cocart-reflection/index.md) | 5 | Chain restriction T -| E on small cocartesian fibrations with full transformation categories, relative locality and the sharp lattice site criterion. |
| [Stratified Cat'_i classifier and straightening (I1–I4, P1–P6, D1–D6, T1–T5)](02-cat-classifier/index.md) | 5 | Direct non-tiny complete Segal classifier Cat'_i, universal cocartesian projection, diagram straightening equivalence and comparison with powered transposition. |
| [Marked cocartesian transfer and frozen C1 integration (Z1–Z5, Y1–Y5, Q1–Q6, A1–A6)](03-marked-straightening/index.md) | 5 | Partial cocartesian families with designated edges, coherent promotion, split presentation bounds and polarized extraction on frozen C1 (8c97f8ab716bc372). |
| [HTT Ch. 5–6 presentability and HA Ch. 2 Fin_* envelope gateways (G1–H6, O1–V4, S1–S4)](04-gateways/index.md) | 6 | Marked-base Chevalley criteria, fiberwise colimits, small-base presentability/topos theorems, and the active envelope W(A) over inert-marked Fin_*. |
