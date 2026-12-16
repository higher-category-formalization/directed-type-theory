# Directed type theory

Can a finite computational directed dependent type theory support strict substitution and moving boundaries, normalize and decide conversion, extract categorical proofs with designated universal cells from arbitrary directed derivations, and characterize its own directed geometric models by an internal-language equivalence?

## Phase III (current draft — specification `8c97f8ab716bc372`)

**[Read Theorem VI (unified synthesis)](okf/phase3/08-synthesis/synthesis.md)** · [Browse Phase III collection](okf/phase3/index.md) · [Common specification](okf/phase3/00-specification/judgments.md) · [Five applications](okf/phase3/08-synthesis/applications.md) · [Dependency & replacement map](okf/phase3/08-synthesis/dependency-map.md)

The specification ID identifies the seven source files at review time. The [specification index](okf/phase3/00-specification/index.md) distinguishes the three rule documents from four later reading guides. Cite a Git commit to identify an edition. All ten goals and the synthesis received independent AI review.

- **Computational strict calculus (`core`, `strict`, `joint`, `normalization`, `checking`)**: finite annotated directed calculus `C1` ([judgments](okf/phase3/00-specification/judgments.md)), simultaneous split realization on elegant Reedy presheaves ([split-guards](okf/phase3/01-strictification/split-guards.md), [joint-actions](okf/phase3/01-strictification/joint-actions.md)), sieve-supported constructor separation ([separation](okf/phase3/02-metatheory/separation.md)), normalization and scoped canonicity ([normalization](okf/phase3/02-metatheory/normalization.md)), and terminating sound/complete core checking ([checking](okf/phase3/03-normalization/checking.md)).
- **Coherent comparison (`comparison`)**: natural equivalence between localized strict interpretation and Phase II coherent semantics across all five applications ([localization](okf/phase3/04-comparison/localization.md), [competitors](okf/phase3/07-applications/competitors.md)).
- **Substantive conservativity & effective extraction (`3c`: `conservativity`, `extraction`)**: elimination of intermediate universe, modal, and univalent reasoning on polarized diagram assertions ([relative-interpretation](okf/phase3/05-extraction/relative-interpretation.md), [opaque-codes](okf/phase3/05-extraction/opaque-codes.md)) and a terminating proof-extraction algorithm returning categorical proofs, used signatures, and comparison paths ([effective](okf/phase3/05-extraction/effective.md)).
- **Directed internal language (`3d`: `relative`, `global`)**: fixed-ground and varying-ground internal-language equivalences for bounded geometric `C1` models ([recognition](okf/phase3/06-internal-language/recognition.md), [presentations](okf/phase3/06-internal-language/presentations.md), [total](okf/phase3/06-internal-language/total.md)), plus a uniformly bounded exhaustive elementary union theorem with an explicit wedge obstruction to unrestricted realization ([elementary](okf/phase3/06-internal-language/elementary.md)).

## Tiny intervals & directed univalence (independent track — specification `23b28d8e6b81d5cc`)

**[Read the Construction theorem (synthesis)](okf/tiny/05-synthesis/synthesis.md)** · [Browse tiny-interval collection](okf/tiny/index.md) · [Dependency & assumption map](okf/tiny/05-synthesis/dependency-map.md)

An independent companion track leaving the frozen Phase III C1 specification (`8c97f8ab716bc372`) untouched: exact retract criteria for tiny exponentials across simplicial, cubical and finite-poset sites ([probes](okf/tiny/01-obstructions/probes.md)), arbitrary-base covariance equivalence with or without tininess ([space-reflection](okf/tiny/02-models/space-reflection.md)), stratified directed univalence and Rezk completeness comparing tiny transposition against direct descent ([stratified-classifiers](okf/tiny/02-models/stratified-classifiers.md), [directed-gluing](okf/tiny/02-models/directed-gluing.md)), a conservative powered-lock extension of C1 with normalization and split realization ([powered-lock](okf/tiny/03-calculus/powered-lock.md), [split-realization](okf/tiny/03-calculus/split-realization.md)), and a stratified audit of triangulated axioms (`rar`, canonical discreteness, conditional `dirglue`, `S-is-rezk-II`) ([triangulated-audit](okf/tiny/04-hcfp/triangulated-audit.md), [glue-audit](okf/tiny/04-hcfp/glue-audit.md)).

## C1 algorithms (search-free NbE & evidence-preserving extraction — specification `6b5ad07df004fc34`)

**[Read Theorem S (integrated calculus)](okf/algorithms/03-synthesis/synthesis-calculus.md)** · [Browse C1 algorithms collection](okf/algorithms/index.md) · [Execution order](okf/algorithms/03-synthesis/synthesis-execution.md) · [Joint worked example](okf/algorithms/03-synthesis/synthesis-example.md)

A companion algorithmic track on the unchanged frozen Phase III C1 calculus (`8c97f8ab716bc372`): replaces equality-proof enumeration in `N §9` / `K §2` with a concrete proof-producing directed NbE evaluator and restriction-aware readback ([conversion-machine](okf/algorithms/01-conversion/conversion-machine.md), [conversion-totality](okf/algorithms/01-conversion/conversion-totality.md), [conversion-interface](okf/algorithms/01-conversion/conversion-interface.md)), and replaces auxiliary proof search in `X §3`–`§5` with evidence-preserving direct extraction across the full certified `X1` domain ([extraction-realizers](okf/algorithms/02-extraction/extraction-realizers.md), [extraction-certificate](okf/algorithms/02-extraction/extraction-certificate.md)), validated independently by the non-circular explicit verifier.

## Marked transfer & coherent promotion (specification `416eeb2270439cfe`)

**[Read the Unified transfer theorem (synthesis)](okf/transfer/05-synthesis/synthesis.md)** · [Browse transfer collection](okf/transfer/index.md) · [Specifications](okf/transfer/00-specification/index.md) · [Dependency map](okf/transfer/05-synthesis/dependency-map.md)

Connects frozen Phase III C1 (`8c97f8ab716bc372`), polarized extraction (`D/G/O/X`), and the direct covariant classifier $S'_i$: proves marked boundary transfer across $T \dashv E$ without observer locality and into $S'_i$ / `J1`–`J2` ([marked-comparison](okf/transfer/01-marked-transfer/marked-comparison.md), [classified-lifts](okf/transfer/01-marked-transfer/classified-lifts.md)), proves a general promotion theorem elevating mere / flat pointwise existence of universal objects to chosen coherent families via Rezk completeness and subterminal descent ([coherent-promotion](okf/transfer/02-coherent-promotion/coherent-promotion.md), [universal-constructions](okf/transfer/02-coherent-promotion/universal-constructions.md)), and upgrades four HCFP benchmark families—pointwise right Kan extensions, Quillen A/B, classified covariant Yoneda, and HA Ch. 1 stability ([applications](okf/transfer/04-applications/applications.md), [quillen](okf/transfer/04-applications/quillen.md), [stability](okf/transfer/04-applications/stability.md)).

## Cat_infty internal universe, straightening & HTT/HA gateways (specification `d0a4379b7c9c3d7f`)

**[Read the Composite theorem (synthesis)](okf/cat-universe/05-synthesis/synthesis.md)** · [Browse Cat_infty collection](okf/cat-universe/index.md) · [Specifications](okf/cat-universe/00-specification/index.md) · [Dependency map](okf/cat-universe/05-synthesis/dependency-map.md)

Extends the direct-classifier and change-of-mode framework to small cocartesian fibrations without modifying frozen Phase III C1 (`8c97f8ab716bc372`): indexed cocartesian reflection across $T \dashv E$ with full transformation categories and the sharp lattice site criterion ([cocartesian-reflection](okf/cat-universe/01-cocart-reflection/cocartesian-reflection.md), [nonlattice-sites](okf/cat-universe/01-cocart-reflection/nonlattice-sites.md)), the stratified non-tiny complete Segal classifier $\mathrm{Cat}'_i$ and diagram straightening ([direct-classifier](okf/cat-universe/02-cat-classifier/direct-classifier.md), [poset-straightening](okf/cat-universe/02-cat-classifier/poset-straightening.md)), marked partial cocartesian transfer into frozen C1 ([marked-straightening](okf/cat-universe/03-marked-straightening/marked-straightening.md), [split-extraction](okf/cat-universe/03-marked-straightening/split-extraction.md)), and both downstream gateways—small-base presentability/topos theorems for HTT Ch. 5–6 ([fiberwise-colimits](okf/cat-universe/04-gateways/fiberwise-colimits.md), [small-base-sections](okf/cat-universe/04-gateways/small-base-sections.md)) and the active envelope $W(A)$ over inert-marked $\mathrm{Fin}_*$ for HA Ch. 2 ([inert-envelope](okf/cat-universe/04-gateways/inert-envelope.md)).

## Phase II (general coherent semantics & infinity-cosmos bridge)

**[Read Phase II Theorem 0.1](okf/phase2/00-synthesis/synthesis.md)** · [Browse Phase II collection](okf/phase2/index.md) · [Phase II dependency map](okf/phase2/00-synthesis/dependency-map.md)

Grothendieck infinity-topos semantics without external witness choice or vertex detection (`3b`), model-independent infinity-cosmos transfer (`3a`), and the internal–external comparison bridge (`3c`), split into GitHub math-safe chapter pages.

## Phase I (archived baseline)

**[Read Phase I integrated paper](okf/research/00-program/integrated.md)** · [Browse Phase I collection](okf/research/index.md) · [Trace Phase I proofs](okf/research/00-program/integration-map.md) · [Check Phase I sources](okf/research/00-program/evidence-map.md)

## Status

Phases I, II, and III are public research drafts generated and reviewed by independent AI agents. Independent human mathematical refereeing and machine verification remain open. Phase III uses classical sets, external choice for strict presentations, and finite inaccessible universe hierarchies; semantic univalence adds no conversion rule, checking requires annotated evidence choices, and unrestricted elementary realization fails by the proved wedge obstruction. The papers do not certify the existing Rzk compiler.

## Relation to HCFP

The [Knowledge Hub](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories) coordinates formalization and integration. This repository holds the mathematical specifications and paper proofs. The [implementation notes](okf/research/07-decisions/implementation.md) and [open questions](okf/research/07-decisions/hub-proposal.md) are proposals and do not change project priorities or discharge formal obligations in [Rzk Lean Core](https://github.com/higher-category-formalization/rzk-lean-core).
