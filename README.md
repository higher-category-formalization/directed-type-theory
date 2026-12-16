# Directed type theory

Can a finite computational directed dependent type theory support strict substitution and moving boundaries, normalize and decide conversion, extract categorical proofs with designated universal cells from arbitrary directed derivations, and characterize its own directed geometric models by an internal-language equivalence?

## Overview

The core result is **Phase III**, whose finite annotated directed calculus **C1** is frozen at specification `8c97f8ab716bc372`. Six companion tracks build on C1 without modifying it. The first two strengthen C1 itself. The other four extend it towards *Higher Topos Theory* (HTT) and *Higher Algebra* (HA).

| Track | Specification | Entry point | Scope |
|---|---|---|---|
| Phase III | `8c97f8ab716bc372` | [Theorem VI](okf/phase3/08-synthesis/synthesis.md) | C1: strictification, normalization, conservativity, extraction, internal language |
| Tiny intervals | `23b28d8e6b81d5cc` | [Construction theorem](okf/tiny/05-synthesis/synthesis.md) | Tiny exponentials, directed univalence, powered-lock extension |
| C1 algorithms | `6b5ad07df004fc34` | [Theorem S](okf/algorithms/03-synthesis/synthesis-calculus.md) | Search-free NbE conversion and evidence-preserving extraction |
| Marked transfer | `416eeb2270439cfe` | [Unified transfer theorem](okf/transfer/05-synthesis/synthesis.md) | Boundary transfer and coherent promotion of universal objects |
| Cat_∞ universe | `d0a4379b7c9c3d7f` | [Composite theorem](okf/cat-universe/05-synthesis/synthesis.md) | Cocartesian classifier, straightening, HTT/HA gateways |
| Presentability | `f9b4df4861705588` | [Integrated theorem](okf/presentability/05-synthesis/synthesis.md) | HTT Ch. 5–6: κ-smallness, presentability, ∞-topoi |
| ∞-operads | `e6a937e507cedaf8` | [Composite theorem](okf/operads/05-synthesis/synthesis.md) | HA Ch. 2–4: operads over $\mathrm{Fin}_*$, algebras, Day convolution |

**How to cite.** A specification ID identifies a track's source files at review time. Cite a Git commit to identify an edition. Each track's specification index separates its rule documents from later reading guides; for Phase III see the [specification index](okf/phase3/00-specification/index.md).

## Phase III — the C1 calculus

[Browse collection](okf/phase3/index.md) · [Common specification](okf/phase3/00-specification/judgments.md) · [Five applications](okf/phase3/08-synthesis/applications.md) · [Dependency & replacement map](okf/phase3/08-synthesis/dependency-map.md)

All ten goals and the synthesis received independent AI review.

1. **Strict calculus and its metatheory** (`core`, `strict`, `joint`, `normalization`, `checking`)
   - The calculus C1: [judgments](okf/phase3/00-specification/judgments.md)
   - Simultaneous split realization on elegant Reedy presheaves: [split-guards](okf/phase3/01-strictification/split-guards.md), [joint-actions](okf/phase3/01-strictification/joint-actions.md)
   - Sieve-supported constructor separation: [separation](okf/phase3/02-metatheory/separation.md)
   - Normalization and scoped canonicity: [normalization](okf/phase3/02-metatheory/normalization.md)
   - Terminating, sound and complete core checking: [checking](okf/phase3/03-normalization/checking.md)
2. **Coherent comparison** (`comparison`): natural equivalence between localized strict interpretation and Phase II coherent semantics across all five applications — [localization](okf/phase3/04-comparison/localization.md), [competitors](okf/phase3/07-applications/competitors.md)
3. **Conservativity and extraction** (`3c`: `conservativity`, `extraction`)
   - Elimination of intermediate universe, modal and univalent reasoning on polarized diagram assertions: [relative-interpretation](okf/phase3/05-extraction/relative-interpretation.md), [opaque-codes](okf/phase3/05-extraction/opaque-codes.md)
   - Terminating extraction returning categorical proofs, used signatures and comparison paths: [effective](okf/phase3/05-extraction/effective.md)
4. **Directed internal language** (`3d`: `relative`, `global`)
   - Fixed-ground and varying-ground equivalences for bounded geometric C1 models: [recognition](okf/phase3/06-internal-language/recognition.md), [presentations](okf/phase3/06-internal-language/presentations.md), [total](okf/phase3/06-internal-language/total.md)
   - Uniformly bounded elementary union theorem, with an explicit wedge obstruction to unrestricted realization: [elementary](okf/phase3/06-internal-language/elementary.md)

## Companion tracks on C1

### Tiny intervals & directed univalence

[Browse collection](okf/tiny/index.md) · [Dependency & assumption map](okf/tiny/05-synthesis/dependency-map.md)

- Exact retract criteria for tiny exponentials over simplicial, cubical and finite-poset sites: [probes](okf/tiny/01-obstructions/probes.md)
- Covariance equivalence over arbitrary bases, with or without tininess: [space-reflection](okf/tiny/02-models/space-reflection.md)
- Stratified directed univalence and Rezk completeness, comparing tiny transposition with direct descent: [stratified-classifiers](okf/tiny/02-models/stratified-classifiers.md), [directed-gluing](okf/tiny/02-models/directed-gluing.md)
- Conservative powered-lock extension of C1 with normalization and split realization: [powered-lock](okf/tiny/03-calculus/powered-lock.md), [split-realization](okf/tiny/03-calculus/split-realization.md)
- Stratified audit of the triangulated axioms (`rar`, canonical discreteness, conditional `dirglue`, `S-is-rezk-II`): [triangulated-audit](okf/tiny/04-hcfp/triangulated-audit.md), [glue-audit](okf/tiny/04-hcfp/glue-audit.md)

### C1 algorithms

[Browse collection](okf/algorithms/index.md) · [Execution order](okf/algorithms/03-synthesis/synthesis-execution.md) · [Joint worked example](okf/algorithms/03-synthesis/synthesis-example.md)

- **Conversion** — replaces equality-proof enumeration in `N §9` / `K §2` with a proof-producing directed NbE evaluator and restriction-aware readback: [conversion-machine](okf/algorithms/01-conversion/conversion-machine.md), [conversion-totality](okf/algorithms/01-conversion/conversion-totality.md), [conversion-interface](okf/algorithms/01-conversion/conversion-interface.md)
- **Extraction** — replaces auxiliary proof search in `X §3`–`§5` with direct extraction over the full certified `X1` domain: [extraction-realizers](okf/algorithms/02-extraction/extraction-realizers.md), [extraction-certificate](okf/algorithms/02-extraction/extraction-certificate.md)
- Both are checked independently by the non-circular explicit verifier.

### Marked transfer & coherent promotion

[Browse collection](okf/transfer/index.md) · [Specifications](okf/transfer/00-specification/index.md) · [Dependency map](okf/transfer/05-synthesis/dependency-map.md)

Connects C1, polarized extraction (`D/G/O/X`) and the direct covariant classifier $S'_i$.

- Marked boundary transfer across $T \dashv E$ without observer locality, and into $S'_i$ / `J1`–`J2`: [marked-comparison](okf/transfer/01-marked-transfer/marked-comparison.md), [classified-lifts](okf/transfer/01-marked-transfer/classified-lifts.md)
- Promotion of mere or flat pointwise existence of universal objects to chosen coherent families, via Rezk completeness and subterminal descent: [coherent-promotion](okf/transfer/02-coherent-promotion/coherent-promotion.md), [universal-constructions](okf/transfer/02-coherent-promotion/universal-constructions.md)
- Upgrades of four HCFP benchmark families: pointwise right Kan extensions, Quillen A/B, classified covariant Yoneda and HA Ch. 1 stability — [applications](okf/transfer/04-applications/applications.md), [quillen](okf/transfer/04-applications/quillen.md), [stability](okf/transfer/04-applications/stability.md)

## Towards HTT and HA

### Cat_∞ internal universe, straightening & gateways

[Browse collection](okf/cat-universe/index.md) · [Specifications](okf/cat-universe/00-specification/index.md) · [Dependency map](okf/cat-universe/05-synthesis/dependency-map.md)

Extends the direct-classifier and change-of-mode framework to small cocartesian fibrations.

- Indexed cocartesian reflection across $T \dashv E$, with full transformation categories and a sharp lattice-site criterion: [cocartesian-reflection](okf/cat-universe/01-cocart-reflection/cocartesian-reflection.md), [nonlattice-sites](okf/cat-universe/01-cocart-reflection/nonlattice-sites.md)
- Stratified non-tiny complete Segal classifier $\mathrm{Cat}'_i$ and diagram straightening: [direct-classifier](okf/cat-universe/02-cat-classifier/direct-classifier.md), [poset-straightening](okf/cat-universe/02-cat-classifier/poset-straightening.md)
- Marked partial cocartesian transfer into C1: [marked-straightening](okf/cat-universe/03-marked-straightening/marked-straightening.md), [split-extraction](okf/cat-universe/03-marked-straightening/split-extraction.md)
- **HTT Ch. 5–6 gateway**: small-base presentability and topos theorems — [fiberwise-colimits](okf/cat-universe/04-gateways/fiberwise-colimits.md), [small-base-sections](okf/cat-universe/04-gateways/small-base-sections.md)
- **HA Ch. 2 gateway**: the active envelope $W(A)$ over inert-marked $\mathrm{Fin}_*$ — [inert-envelope](okf/cat-universe/04-gateways/inert-envelope.md)

### Presentability, κ-smallness & ∞-topoi (HTT Ch. 5–6)

[Browse collection](okf/presentability/index.md) · [Specifications](okf/presentability/00-specification/index.md) · [Dependency map](okf/presentability/05-synthesis/dependency-map.md) · [Compact comparison (I1–I3)](okf/presentability/05-synthesis/compact-comparison.md)

Builds a hybrid synthetic/analytic bridge.

1. **κ-smallness**: external cardinal contracts matching the Lean HTT 5.3 predicates, the universal property of $\mathrm{Ind}_\kappa$, and vertex compactness of marked sections — [filtered-ind](okf/presentability/01-kappa-smallness/filtered-ind.md), [marked-ranks](okf/presentability/01-kappa-smallness/marked-ranks.md)
2. **Presentability**: small-list reflective localizations, presentability recognition, both Adjoint Functor Theorems, and $\mathrm{Pr}^L_i / \mathrm{Pr}^R_i$ bounds — [presentations](okf/presentability/02-presentability/presentations.md), [adjoints](okf/presentability/02-presentability/adjoints.md)
3. **∞-topoi**: Giraud equivalence, stratified relative κ-compact object classifiers without resizing, and the compact-diagram comparison criterion — [giraud](okf/presentability/03-topoi-classifiers/giraud.md), [classifiers](okf/presentability/03-topoi-classifiers/classifiers.md), [compact-comparison](okf/presentability/05-synthesis/compact-comparison.md)
4. **C1 bridge**: non-cumulative Lean cardinal-universe stacks and finite-height split transfer ($h \ge \max(n+1, p)$) — [cardinal-data](okf/presentability/04-c1-bridge/cardinal-data.md), [split-transfer](okf/presentability/04-c1-bridge/split-transfer.md), [integrated-examples](okf/presentability/05-synthesis/integrated-examples.md)

### ∞-operads, $\mathrm{Fin}_*$ & Higher Algebra (HA Ch. 2–4)

[Browse collection](okf/operads/index.md) · [Specifications](okf/operads/00-specification/index.md) · [Dependency map](okf/operads/05-synthesis/dependency-map.md)

Builds the bridge from marked partial cocartesian fibrations to C1.

1. **Operadic codes**: Lurie ∞-operad codes over $\mathrm{Fin}_*$ with sharp substitution and fold criteria — [operadic-codes](okf/operads/01-operadic-codes/operadic-codes.md)
2. **Envelopes and extensions**: relative active envelopes $W_R(A)$, exact base-change slice criteria, operadic left Kan extensions and Day convolution norms $N_P(C,D)$ — [relative-envelopes](okf/operads/02-relative-envelopes/relative-envelopes.md), [operadic-extensions](okf/operads/02-relative-envelopes/operadic-extensions.md), [day-convolution](okf/operads/02-relative-envelopes/day-convolution.md)
3. **Algebras**: limits of algebras, sifted and active colimits, free algebras and Barr–Beck–Lurie monadicity — [algebra-cones](okf/operads/03-algebras-colimits/algebra-cones.md), [free-algebras](okf/operads/03-algebras-colimits/free-algebras.md)
4. **C1 transfer**: finite-height split transfer ($h \ge \max(n+1, p)$) with dictionary examples from HA Ch. 2–3 quasicategories — [split-operadic-transfer](okf/operads/04-c1-operadic-transfer/split-operadic-transfer.md), [model-dictionary](okf/operads/04-c1-operadic-transfer/model-dictionary.md)

## Phase II (general coherent semantics & infinity-cosmos bridge)

**[Read Phase II Theorem 0.1](okf/phase2/00-synthesis/synthesis.md)** · [Browse Phase II collection](okf/phase2/index.md) · [Phase II dependency map](okf/phase2/00-synthesis/dependency-map.md)

Grothendieck infinity-topos semantics without external witness choice or vertex detection (`3b`), model-independent infinity-cosmos transfer (`3a`), and the internal–external comparison bridge (`3c`), split into GitHub math-safe chapter pages.

## Phase I (archived baseline)

**[Read Phase I integrated paper](okf/research/00-program/integrated.md)** · [Browse Phase I collection](okf/research/index.md) · [Trace Phase I proofs](okf/research/00-program/integration-map.md) · [Check Phase I sources](okf/research/00-program/evidence-map.md)

## Status

Phases I, II, and III are public research drafts generated and reviewed by independent AI agents. Independent human mathematical refereeing and machine verification remain open. Phase III uses classical sets, external choice for strict presentations, and finite inaccessible universe hierarchies; semantic univalence adds no conversion rule, checking requires annotated evidence choices, and unrestricted elementary realization fails by the proved wedge obstruction. The papers do not certify the existing Rzk compiler.

## Relation to HCFP

The [Knowledge Hub](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories) coordinates formalization and integration. This repository holds the mathematical specifications and paper proofs. The [implementation notes](okf/research/07-decisions/implementation.md) and [open questions](okf/research/07-decisions/hub-proposal.md) are proposals and do not change project priorities or discharge formal obligations in [Rzk Lean Core](https://github.com/higher-category-formalization/rzk-lean-core).
