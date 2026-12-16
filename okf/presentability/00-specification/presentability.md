---
type: research-note
title: "Presentability, reflections and adjoints"
---

[Presentability & HTT](../index.md) · [Presentability and HTT Ch. 5–6 specification (f9b4df4861705588)](index.md) · Next → [topoi](topoi.md)

# Presentability, reflections and adjoints

Use the smallness interface unchanged. P0 through P9 are semantic paper proofs in the approved categorical models. They add no C1 rule.

**Tags for every clause. External choice** uses K0, small presentations, classical cardinal arithmetic and P2's transfinite recursion with component representatives. No internal selection. **Vertex detection** uses V1 through V3, H2 and S1 through S3 within their stated hypotheses, Yoneda, pointwise functor comparisons and K5's generating tests. **Strict pullbacks** are absent. Keep the coherent units, cone legs and mate paths. **Universe hierarchy / resizing** uses small standard $i$, supplied strongly inaccessible cuts $\theta_i$ and the finite costs below, without resizing. **Cardinal / accessibility rank** uses small infinite regular cardinals. P0 bounds a small list of presentations and earlier ranks by a small infinite $\mu$ and can take $(2^\mu)^+$ for simultaneous accessibility and compactness of those objects. For functorial preservation of all compacts retain K6.

## Presentations

Presentable means accessible with all small colimits. Among accessible categories, completeness and cocompleteness for small diagrams imply each other. At any accessibility witness $\kappa$ the following test suffices and is necessary. The full $\kappa$-compact part admits $\kappa$-small colimits in its own right. Equivalently one can present the category as $\mathrm{Ind}_\kappa(A)$ for small $A$ admitting $\kappa$-small colimits. Another characterization is local smallness and small cocompleteness with a small set of objects compact at some common rank, every object a small colimit of a diagram in the full subcategory on that set. In the presentable case an accessibility witness remains one at every larger small regular rank.

Equivalently there is an accessible reflective localization of some $P_i(B)$ with $B$ small. Specifically take $j:A\to C$ presenting all $\kappa$-compacts of a presentable $C$ at an accessibility witness. Then $Q\dashv N$ with $N$ fully faithful is given by

$$
Q(F)=\mathrm{colim}_{(a,t)\in E_F} ja,\qquad N(x)(a)=\mathrm{Map}_C(ja,x).
$$

The image consists of the presheaves local for the small list of comparisons from the colimit of the Yoneda diagram to Yoneda of the colimit for each $\kappa$-small diagram in $A$ up to recoding. It creates small limits and small $\kappa$-filtered colimits. Restriction to $A$ identifies cocontinuous functors into any fixed small-cocomplete target with functors preserving $\kappa$-small colimits, including all transformations.

## Localization

A reflection is an adjunction $L\dashv J$ with $J$ fully faithful. For accessible source, accessibility of the target, accessibility of $JL$, closure of the image under small filtered colimits at some accessibility rank of the source, and description of the image by locality for a small list of arrows are equivalent. Local means precomposition with each arrow induces an equivalence of mapping spaces into the object. Colimits are reflected from the source. Limits existing there are created by the inclusion.

In a presentable source every small list gives such a reflection. At an accessibility rank with compact endpoints the inclusion creates filtered colimits of that rank and the target is accessible at that rank. P2 uses all finite iterations of folds and a chain of length the rank. The inverted arrows are the least class containing the list closed under pushouts, small arrow colimits and two out of three. Among small-colimit-preserving functors, factoring through the reflector is equivalent to inverting the list, with all transformations. No assertion of small generation for every reflective subcategory.

## Representability and adjoints

On a presentable category a small-valued presheaf is representable exactly when it sends small colimits to limits. A small-valued covariant functor is corepresentable exactly when accessible and small-limit-preserving. For the latter P5 uses the limit of compact objects with a point of the functor at a common rank of accessibility and continuity. The compatible tautological points lift by limit preservation.

A functor from a presentable category to any locally small target has a right adjoint exactly when it takes small colimit cones to colimit cones. Between accessible categories with complete source a functor has a left adjoint exactly when accessible and carrying small limit cones to limit cones. These statements include both tests between presentable categories.

For small raw bases as in S1 with presentable fibers, marked sections are presentable if all transports preserve small colimits, or if all are accessible and marked transports preserve small limits. In the first case evaluations are left adjoints, in the second right adjoints. Use the small chain restriction in reconstructed mode. For a preserving family map with fiberwise left adjoints, these assemble as a preserving left adjoint exactly when the transport mates on every edge are invertible. Ordinary section adjoints do not supply these comparisons.

## Classifier bounds

Inside $\mathrm{Cat}'_{i+1}$ retain the presentable objects relative to $i$ and either the cocontinuous edges for $\mathrm{Pr}^L_i$ or the accessible limit-preserving edges for $\mathrm{Pr}^R_i$. The resulting subcategories are antiequivalent by simultaneous cartesian and cocartesian families over ordinals. Small limits in both are computed in the classifier. Reverse adjoints to compute small colimits by limits on the other side.

Presentable categories and fixed functor categories between their chosen presentations fit at $i+1$, their codes at $i+2$. Individual transformation spaces between left adjoints or between right adjoints are essentially $i$-small. The mapping spaces in the two categories of presentables are the corresponding cores at $i+1$, in general too large for $i$. The actual classifier subobjects use $i+2$, with type codes at $i+3$. P9 gives equivalent presentations at $i+1$ by the count of compact presentations. Use separate lifts and supplied closure and rank witnesses in a finite non-cumulative stack. For split use take $h\ge\mathrm{max}(n+1,p)$ with all actual expression levels and proof bounds and retain the frozen deduction, safety and realization premises.
