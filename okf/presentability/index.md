---
type: index
title: "Presentability, kappa-smallness, Ind_kappa and infinity-topoi (HTT Ch. 5–6)"
---

# Presentability, kappa-smallness, Ind_kappa and infinity-topoi (HTT Ch. 5–6)

[Publication status and review guide](../../README.md) · Stage 4a Presentability & HTT Ch. 5–6 track (specification `f9b4df4861705588`, frozen C1 `8c97f8ab716bc372`)

**[Read the Integrated theorem (synthesis)](05-synthesis/synthesis.md)** · [Compact comparison (I1–I3)](05-synthesis/compact-comparison.md) · [Specification](00-specification/index.md) · [Dependency map](05-synthesis/dependency-map.md) · [Cat_infty universe](../cat-universe/index.md) · [Phase III (C1)](../phase3/index.md)

This track builds the mathematical and Lean/C1 bridge for **Lurie’s *Higher Topos Theory* Chapters 5–6**—$\kappa$-smallness, $\mathrm{Ind}_\kappa$-completion, accessible and presentable $\infty$-categories, the Adjoint Functor Theorem, Giraud’s axioms, and stratified object classifiers without resizing—on top of the approved Stage 3 `cat-universe` (`d0a4379b7c9c3d7f`) and frozen Phase III `C1` (`8c97f8ab716bc372`). Every page stays under 230 mathematical expressions for clean GitHub rendering.

## Reading routes

- **Integrated theorem and specifications.** Start with the [Integrated theorem (§§1–8)](05-synthesis/synthesis.md), the [compact comparison criterion (I1–I3)](05-synthesis/compact-comparison.md), [linked examples (E1–E2)](05-synthesis/integrated-examples.md), and the [three reviewed specifications](00-specification/index.md).
- **Kappa-smallness & $\mathrm{Ind}_\kappa$ (K0–M6).** Read [filtered colimits and Ind](01-kappa-smallness/filtered-ind.md) and [marked section ranks](01-kappa-smallness/marked-ranks.md).
- **Presentability & AFT (P0–P9).** Read [presentations and localizations](02-presentability/presentations.md) and [adjoints and Pr^L/Pr^R](02-presentability/adjoints.md).
- **Topoi & object classifiers (T0–T9).** Read [Giraud axioms](03-topoi-classifiers/giraud.md), [stratified classifiers](03-topoi-classifiers/classifiers.md), and [indexed section topoi](03-topoi-classifiers/indexed-topoi.md).
- **Lean/C1 cardinal-universe bridge (B1–B12).** Read [cardinal data and universe stacks](04-c1-bridge/cardinal-data.md), [finite-height split transfer](04-c1-bridge/split-transfer.md), and [worked transfers](04-c1-bridge/worked-transfers.md).

## Scope

All four mandatory goals (`kappa-smallness`, `presentability`, `topoi-classifiers`, `c1-bridge`) and final synthesis passed independent AI agent review on specification `f9b4df4861705588` without modifying frozen Phase III C1 (`8c97f8ab716bc372`) or earlier archived tracks. The track proves (1) external cardinal contracts matching Lean HTT 5.3 predicates, $\mathrm{Ind}_\kappa$ universal property, compact generation and marked-section vertex compactness (`K0`–`K6`, `M1`–`M6`), (2) small-list reflective localizations, presentability recognition, both Adjoint Functor Theorems, family mate criteria and $\mathrm{Pr}^L_i / \mathrm{Pr}^R_i$ bounds (`P0`–`P9`), (3) Giraud equivalence, descent, stratified relative $\kappa$-compact object classifiers without resizing and the compact-diagram classifier comparison criterion (`T0`–`T9`, `I1`–`I3`), and (4) non-cumulative Lean cardinal-universe comparisons and finite-height ($h \ge \max(n+1, p)$) split transfer on frozen C1 (`B1`–`B12`, `E1`–`E2`). All results are paper proofs; Hub audit, Lean formalization and human review remain open.

## Collection

| Section | Notes | How to read it |
| --- | ---: | --- |
| [Unified synthesis, compact comparison and dependency guide](05-synthesis/index.md) | 5 | Start with the Integrated theorem in synthesis (§§1–8), then read the compact classifier comparison (I1–I3), worked examples (E1–E2), dependency map and evidence register. |
| [Presentability and HTT Ch. 5–6 specification (f9b4df4861705588)](00-specification/index.md) | 3 | Reviewed interface specifications for kappa-smallness and Ind_kappa, accessible/presentable categories and AFT, and Giraud topoi with stratified classifiers. |
| [Kappa-smallness, Ind_kappa and marked section ranks (K0–K6, M1–M6)](01-kappa-smallness/index.md) | 2 | External cardinal contracts matching Lean HTT 5.3 predicates, Ind_kappa universal property, compact generation, rank enlargement and vertex compactness in marked sections. |
| [Accessible and presentable categories, localizations and AFT (P0–P9)](02-presentability/index.md) | 2 | Small-list reflective localizations, presentability recognition, both Adjoint Functor Theorems, family mate criteria, Pr^L / Pr^R reversal and level bounds. |
| [Giraud axioms, descent and stratified object classifiers (T0–T9)](03-topoi-classifiers/index.md) | 3 | Equivalence between left-exact accessible localizations and Giraud axioms, relative kappa-compact classifiers without resizing, and marked-section topoi. |
| [Lean/C1 cardinal-universe bridge and worked transfers (B1–B12)](04-c1-bridge/index.md) | 3 | Non-cumulative Lean universe comparisons, finite-height split transfer on frozen C1 (8c97f8ab716bc372), parametric inaccessible vs stack interpretations and worked HTT Ch. 5–6 transfers. |
