---
type: research-note
title: "Evidence for the synthesis and dependency proposal"
---

[Research](../index.md) · [Literature and source checks](index.md)

# Evidence for the synthesis and dependency proposal

No project implementation is a premise of the paper proof.

## Edition checks

Page numbers in this note count PDF pages from one. See [evidence](evidence.md) for corresponding printed pages of the original five.

* Cisinski, Cnossen and Walde, 10 December 2026 draft, 403 and 406–407. Theorem 13.1.8 gives the individual hypothesis before the all-shapes sufficient condition. Its proof ends by using the pointwise adjoint criterion when all inputs qualify. Oppose both shapes and the functor, keeping the target fixed.
* Riehl and Verity, 2017 journal article, 69, Proposition 5.2.4(ii), and *Elements*, 5 June 2025 author copy, 397–399, Theorem 12.3.9 and Corollary 12.3.10. The first tests ordinary extension with every comma pasting. The second assumes shape completeness. Using only one restricted diagram at each object in the module argument is a reconstruction.
* Lurie, *Higher Topos Theory*, 9 April 2017, 300 and 303–304, and *Kerodon*, 25 June 2026, 1537, 1564 and 1571–1572. Keep Lemma 4.3.2.13 for full inclusions separate from Definition 4.3.3.2 and Proposition 4.3.3.4. Definition 7.3.1.2 tests a given cell. Proposition 7.3.5.1 states existence and Warning 7.3.6.2 cautions against reversing the mapping property alone.
* Gratzer, Weinberger and Buchholtz, arXiv 2501.13229 v4, 6 November 2026, 15–16, 24–25 and 29–30. This is the version cited by the pinned right Kan development. See below.
* Riehl and Shulman, Higher Structures 1 (2017), 69 and 71, printed 215 and 217. Definition A.10 and Theorem A.16 represent sections with a boundary over an added shape. Kudasov, Sim and Ahrens, arXiv 2607.12207 v1, 25, distinguish the split constructors and identify their direct semantics as open there. Neither source requires the specific realization law discussed below.

## What the flat hypotheses do

In version 4, Remark 3.2 fixes the size conventions for presheaves and local smallness. Section 5 assumes a flat functor and target, with both indexing categories small in section 5.1. Definition 5.1 asks for an adjoint to precomposition. Theorem 5.3 fixes a flat diagram into a cocomplete category. It factors the diagram by Yoneda and a colimit-preserving left adjoint, extends Yoneda by Lemma 5.2, then uses adjunction twice to identify maps into an arbitrary test diagram. Cocontinuity transports the value formula at flat objects. Theorem 5.4 is the dual statement for complete targets. It does not separately print the right-hand proof or restate every annotation. The standing conventions and the dual of 5.3 are the basis for reading its parameters. Do not attribute the single-diagram result or our normalization proof to 5.4.

Definition 4.1 tests representability at flat arguments. Lemma 4.2 factors a presheaf diagram through representables with a comparison. Lemma 4.3 uses Axiom F to access flat initial objects of fibers of a cartesian family, then Theorem 2.46 to pass from flat tests to the general property. The fiber-selection claim is read using the projection of the chosen object as in the proof. Theorem 4.4 applies this to a comma family to produce an adjoint. Thus a flat test is not simply a variable available for ordinary abstraction. The external full-image argument has a related function, but supplies no semantics for those modalities.

## Project evidence and dates

Only cached objects were read. Hub revision aa33745, 14 December 2026 at 18:49:41 Japan time, records the source comparison in the blueprint index and the pointwise Kan row of chapter 01. Chapter 05, the direct restriction problem and the project log distinguish conditional soundness from the bounded results. The proposed diff concerns claims, without assuming that a particular live dependency edge exists.

* Rzk pin 086b01d, categories 04, defines the comma as an object paired with an arrow from b. Its limits parameter is a dependent function over all ordinary F and b. Two projections give the apex in that context. This explains exactly which assembly step is supplied. The transposition uses function extensionality and Segal conditions on B and C. The separate comma Segal argument also uses extension extensionality and Segalness of A. The counit reads the leg at the identity. The file identifies the identity transpose, the composite giving each leg and the equivalence by composition. These are meaningful conditional results. The external paper derives the analogous maps from eligibility. No equality of the two interpretations is available. The assumptions vary in several directions, so there is no unqualified ordering by strength.
* Core pin 1859ce2 and subsequent cached revision bb3a19a. In CoreSoundness the presentation asks for a section encoding every member trace and uses this for codes, terms and conversion. ProductComparison includes sum reconstruction, ordinary and guarded function comparisons and cube laws. A soundness proof confined to natural traces would have to reprove closure for the rules and all uses of realization. Merely restricting that quantifier in the conclusion cannot supply the old premise.
* In DecodedInterval and IntervalRestriction a supplied ordinal hierarchy of height three supports the selected level-zero code. A mixed boundary glues on disjoint ends, but a section over the edge must have equal endpoint colors. Pulling back a section of the telescope restriction to the mixed assignment would contradict this. In IntervalObstruction, given the stated evaluation laws and comparisons, use the boundary value on the face and the older variable elsewhere. This produces a member at every environment without a derivation of an inhabitant. Unrestricted realization would force the impossible section. For a proposed interpretation the incompatible theorem also needs a substitution and a map from reindexed sections to that mixed instance. Strict matching is a separate sufficient comparison under the split-category identification.
* The Hub pin predates Core bb3a19a at 18:50:04 Japan time on the same day. IntervalRecOr there restricts evaluation to ordered endpoint guards and indices zero or one. The two lookup equations determine the sections, and gluing yields a boundary on the whole face. Its test maps are natural by associativity of precomposition. The two side theorems compute the restrictions and the assignment theorems cover original and exchanged branches. This supports the bounded #1504 claim despite the older Hub summary. It does not identify evaluation of the enclosing restriction and forgetting.

No current Issue state, downstream import closure or source-to-model certification was checked. The additional cited edition was present locally. No further literature gap required public search for this synthesis. The earlier search boundary remains as recorded in [evidence](evidence.md). Project facts above come from reading source and documentation, without running a checker.
