---
type: research-note
title: "Smallness, filtered colimits and Ind completion"
---

[Presentability & HTT](../index.md) · [Presentability and HTT Ch. 5–6 specification (f9b4df4861705588)](index.md) · Next → [presentability](presentability.md)

# Smallness, filtered colimits and Ind completion

This interface supplies mathematical predicates and semantic results to accessibility, topoi, transfer and synthesis. Its proofs are K0 through K6 and M1 through M6. It adds no Phase III judgment.

**Assumption tags for every clause. External choice** uses classical external cardinal arithmetic, small presentations and the Stage 3 model comparisons, with no internal witness selection. **Vertex detection** uses V1 through V3, R2 through R5 and H1 through H3 within their hypotheses, pointwise presheaf operations, and the explicit compactness criteria below. **Strict pullbacks** are absent. Retain the extension, transport and cone comparison paths. **Universe hierarchy / resizing** uses the small standard at $i$, the Stage 3 tower of parametrically supplied strongly inaccessible cuts $\theta_i$, and finite larger levels for codes and collections. No resizing. **Cardinal / accessibility rank** fixes an infinite regular $\kappa<\theta_i$ represented at the small level. Rank changes require separate bounds as below.

## Shapes and maps

IsKappaSmall counts all nondegenerate simplices together, strictly below $\kappa$. Use a specified simplicial set presentation before reflection. At $\omega$ this means finitely many cells. Only for uncountable regular $\kappa$ may one substitute the separate degree bounds or count all simplices including degeneracies. IsKappaFiltered for an infinity-category requires existence of a right cone for every diagram on such a shape, including the empty one. IsKappaRightExact for $f:A\to B$ requires that pulling back a right fibration with $\kappa$-filtered total give a $\kappa$-filtered total. Equivalently test the comma category of arrows $f(a)\to b$ for every $b$. With all $\kappa$-small colimits in the source this is equivalent to preserving those colimits. Without existence only the forward implication is guaranteed.

Continuity at $\kappa$ means preserving small $\kappa$-filtered colimits. Here and below small refers to $i$, independently of the rank. In a category admitting these colimits, an object is $\kappa$-compact when mapping out of it is continuous at $\kappa$, enlarging the space bound if necessary. Compact objects are closed under retracts and existing $\kappa$-small colimits. The analytic commutation input is HTT 5.3.3.3 in spaces.

## Completion and recognition

For small $C$ use $P_i(C)=\mathrm{Fun}(C^{\mathrm{op}},\mathcal S_i)$. Its full subcategory $\mathrm{Ind}_\kappa(C)$ consists of presheaves whose right fibration of elements has $\kappa$-filtered total. Equivalently these are single small $\kappa$-filtered colimits of representables. The inclusion creates those colimits, and the compact objects are exactly retracts of representables at this rank. For any fixed target $D$ admitting these colimits, restriction along Yoneda gives

$$
\mathrm{Fun}_{\kappa}(\mathrm{Ind}_\kappa(C),D)\simeq\mathrm{Fun}(C,D).
$$

The subscript imposes continuity alone, with all transformations. Extension takes the colimit over the elements. It is an equivalence from the completion to $D$ exactly for fully faithful input with compact images generating under these colimits. Generation means that the smallest replete full subcategory containing the images and closed under these colimits is all of $D$.

Accessibility at $\kappa$ means admitting such an Ind presentation, equivalently having these colimits and an essentially small full generating subcategory of $\kappa$-compacts. This implies local smallness and essential smallness of the full compact subcategory. Accessibility of a category or a functor out of an accessible category uses some small regular witness for accessibility or continuity respectively. For a small list one can arrange simultaneous accessibility and preservation of filtered colimits and compact objects at a larger rank by K6. Use the two successive exponentiation and successor bounds there, or supply corresponding rank hypotheses. No automatic accessibility at each larger regular cardinal.

## Marked sections

For a fully cocartesian Stage 3 family with any component mark containing identities, fiber existence and preservation by every transport give pointwise small $\kappa$-filtered colimits in marked sections stable under substitution. Conversely, given existence in fibers, pointwise computation on each edge restriction with induced mark forces transport preservation. A preserving family map with continuous fiber maps at this rank preserves these section colimits. No base smallness is required for this clause.

For M2 retain the hypotheses of M1. The fibers admit all small $\kappa$-filtered colimits and every transport preserves them, so marked section colimits of this class exist and are computed at vertices. Under these hypotheses, on a horizontal $\kappa$-small simplicial set a section is $\kappa$-compact if its values and their transports along every edge are $\kappa$-compact. Existence of these section colimits alone does not suffice.

For the following stronger conclusion assume the base small at $i$ and the opposite index of its simplex resolution presented by a $\kappa$-small simplicial set. Require uncountable $\kappa$, $\kappa$-accessible fibers and transports preserving both these colimits and compact objects. For some infinite regular $\delta<\kappa$ require fiber colimits of ordinal $\delta$-chains of compact objects and preservation of these cones by transports. Then marked sections are $\kappa$-accessible with compactness equivalent to compactness at vertices. Under mere accessibility of fibers and transports on a small base this conclusion holds at a common larger rank chosen by M5. Use the chain restriction $TX$ for reconstructed ambient families. M4 gives a separate generator criterion using left adjoints to evaluation.

## Levels and split use

Small categories have codes in $\mathrm{Cat}'_i$ at $i+1$. Presheaf and Ind categories and small-base sections of fibers bounded at $i+1$ have presentations at $i+1$ and codes in $\mathrm{Cat}'_{i+1}$ at $i+2$. Coding that classifier as a type uses $i+3$. Larger inputs raise the corresponding bounds. In a finite non-cumulative stack use explicit lifts of data and cardinals to common comparison levels, with small presentations, closure hypotheses and rank witnesses supplied separately. This does not construct an inaccessible within a level. For split C1 use require the frozen deduction, safety and realization hypotheses and $h\ge\mathrm{max}(n+1,p)$ with all expression levels in $n$ and all proof bounds in $p$. No semantic result alone provides these data.
