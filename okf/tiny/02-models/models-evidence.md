---
type: research-note
title: "Evidence for L through W"
---

[Tiny intervals](../index.md) · [Stratified space-valued models and directed gluing (L–W)](index.md)

# Evidence for L through W

The five primary editions below were checked directly against their edition-specific PDF and page-indexed texts. Page numbers count PDF pages from one. I used the indexed text, including the surrounding hypotheses and arguments. Some mathematical glyphs in the text extraction are degraded. The formulas in the papers here are reconstructions with proofs, independent of transcription of those glyphs. The bibliographical checks give no verification of a mathematical argument. A supplementary search supplied no additional primary identification for the implementation names. The comparisons use the mathematical obligations specified here. Matching any particular implementation remains for the audit.

**Tags for use of evidence.** External choice as in L, including ordinary presentation choices in W. Vertex detection only as proved. Strict pullbacks absent from the derived conclusions. Universe hierarchy / resizing as in L, with a sufficiently large common inaccessible for comparison to a model presentation, no resizing. Sources may use different assumptions.

## Triangulated model and targets

Gratzer, Weinberger and Buchholtz, Directed univalence in simplicial homotopy type theory, arXiv 2407.09146v2, 15 January 2026.

* Page 12, Axioms 1 to 3, predicate preceding Proposition 3.2 and Convention 3.3. The adjunction is phrased by crisp representatives and a counit inducing equivalences of flat maps. Simpliciality uses extension from the comparison proposition. Pages 13 to 14 separate Axioms 4 to 10, including cube testing in 8, stability on simplex tests in 9 and the finitely presented algebra requirement in 10. Pages 15 to 16, Lemma 3.17, address the passage to the dependent operation and the small-fiber issue. Q proves the needed bound using small representing tests. The derived checks in V do not import duality or full multimodal rules.
* Page 19, Definition 4.8 and Proposition 4.9, and page 21, Lemma 4.15 and Theorems 4.16 to 4.17. Their model uses injective fibrations of cubical spaces. In Lemma 4.15 the power is restriction along product, preserving injective cofibrations and, by objectwise equivalences, trivial cofibrations. The right adjoint therefore preserves fibrant objects. The reduction from the type-theoretic assertion to these maps belongs to that model. L and Q instead give a derived adjunction and a family of representatives over the space of all crisp inputs. No inference from a pointwise construction to strict type-theoretic substitution is used.
* Page 22, Definition 5.2, Convention 5.3 and Lemma 5.8. The lift condition has a variable target with fixed start, equivalently initial orthogonality. The authors usually assume a Segal base. N and O prove the claims over arbitrary bases. Pages 23 to 25, Section 5.2, Definition 5.10 and Lemmas 5.11 and 5.13, distinguish the predicate on the whole context from ordinary covariance in one variable. R reconciles the universal reparametrization version with the single comparison on the space of all lines.
* Pages 27 to 28, Definition 6.1, Lemma 6.2, Theorem 6.5 and Remark 6.6. Their universal comparison motivates S. Pages 28 to 30, Lemmas 6.8 and 6.10, concern detection on vertices and simplicial exchange. Pages 30 to 31, Lemma 6.12, Theorem 6.13, Definition 6.14, Lemmas 6.15 to 6.16, Corollaries 6.17 to 6.18 and Lemma 6.19, specify the transport map, the directed glue via a fiber conditional on zero, Segal structure, composition, completeness and simpliciality. T through V prove the conclusions used here without importing the Segal sketch.

## Tiny universes and locks

Licata, Orton, Pitts and Spitters, Internal Universes in Models of Homotopy Type Theory, arXiv 1801.07664v4, 5 July 2018. Pages 8 to 9 distinguish crisp inputs. Pages 10 to 12, Figure 1, Theorems 5.1 and 5.2, and equation (16) use global transposition and construct coding for the specified composition structures under their axioms (1) to (4) and tininess. The base is formed by pullback using the transpose and the image of the generic display. Page 13, Remark 5.3, discusses iteration. P through R use the pullback idea with a monomorphism and classify cores in spaces. Neither their judgmental equations nor a claim of their univalence are inputs.

Riley, A Type Theory with a Tiny Object, arXiv 2403.01939v1, 4 March 2024. Pages 13 to 14, Definition 3.11, Propositions 3.12 to 3.14 and Remark 3.15. The internal statements have an additional modality and lock-dependent inputs. The proof of Proposition 3.14 expands by eta principles. The unrestricted hom obstruction in M concerns a different formula. Q supplies the dependent right adjoint on a powered context. No rules from that syntax or eta equations are imported.

## Direct route

Cavallo, Riehl and Sattler, Directed univalence for simplicial objects in an infinity-topos, arXiv 2607.02420v1, 2 July 2026.

* Page 9, Theorem 2.2.4 and Lemma 2.2.7 provide the Kan example including fibration-extensivity. Page 11, footnote 10 defines the relative ordinary size test. Pages 16 to 17, Definition 2.4.3 and Lemmas 2.4.6, 2.4.8, 2.4.10, specify initial squares, base change, detection and internal orthogonality. Page 37, Definitions 4.2.2 and 4.2.3, specify the Reedy presentation and the trivial-fibration test. W uses these definitions for small replacements.
* Pages 44 to 45, Theorem 4.4.4, give right Quillen comparisons with diagrams indexed by an ordinary category and transformations for the derived comparison. Page 47, Definition 5.1.1, Lemmas 5.1.2 to 5.1.3 and Proposition 5.1.4 supply the structured construction and a fibrant univalent classifier for relatively presentable left fibrations at the indicated sufficiently large regular cardinals. W imports this last existence and classification statement only for its comparison, at a common inaccessible above the threshold. Page 48, Remark 5.1.5, discusses determination up to homotopy. W uses the univalence property itself to compare paths, plus small presentations for essential surjectivity.
* Page 57, Theorem 6.2.5 gives a pointwise equivalence natural up to homotopy. Page 59, Definition 6.3.3 and Corollary 6.3.7 give internal Segal and Rezk statements. The coherent family comparison of T is proved separately for finite posets. The explicit conditional fiber formula in U does not depend on identifying their chosen inverse with a specified term.

## Foundations and the split comparison

Lurie, Higher Topos Theory, revision 9 April 2017. Pages 338, 343 and 345, Proposition 5.1.3.1, Lemma 5.1.5.3 and Theorem 5.1.5.6 give Yoneda, density and free colimit extension. Pages 566 to 567, Theorem 6.1.3.9 and Proposition 6.1.3.10, give descent by the slice functor for infinity-topoi. Both presheaf categories are such by the identity localization. Theorem 6.1.6.8 on page 588 gives general existence for sufficiently large regular bounds. P uses the direct presheaf construction to control the levels instead. Pages 53, 57, 107 and 155, Propositions 1.2.5.3 and 1.2.7.3, Theorem 2.2.5.1, Lemma 2.2.5.2 and Corollary 2.4.6.5 provide the core, functor invariance and categorical model facts used in V. Pages 90 and 276, Theorem 2.2.0.1, Proposition 4.2.4.4 and Remark 4.2.4.5 justify the diagram presentation in W. Ordinary indices enriched discretely have Kan mapping spaces and the required rigidification equivalence by the counit theorem. Take simplicial sets in the Kan model at the small bound, using the entire model as chunk in a larger bound, also for its diagram model by Example A.3.4.4 and Definition A.3.4.9 on pages 903 and 906. The diagram comparison is compatible with evaluation.

The read-only split evidence is Phase III, 01-strictification, joint-universes sections 1 and 4 to 5, joint-diagrams sections 1 to 6. The former gives a derived classification assertion for the actual tables. The latter constructs a strict diagram adjunction, a derived counit, coherent change of label and identification of the forward map by evaluation of a lift. W conditions the identification of that output on those frozen results. T uses the first-vertex idea, gives a cone proof on finite posets and then descends in the base. It makes no assertion about a strict representative of the derived inverse.

## Dependency of claims on literature

The ambient adjunction, conditional comparison, relative unit, crisp representatives, predicate, coherent equivalence of classifiers, gluing and completeness are paper arguments here, using ordinary infinity-category foundations above. Prior constructions and overlaps are identified above. The agreement with a specific CRS universe uses their Proposition 5.1.4. The agreement with the split output uses the archived J1 and J2 assertions. Neither identification is used to construct the model or prove its directed equivalence.
