---
type: research-note
title: "Topoi, descent and relative classifiers"
---

[Presentability & HTT](../index.md) · [Presentability and HTT Ch. 5–6 specification (f9b4df4861705588)](index.md)

# Topoi, descent and relative classifiers

T0 through T9 are semantic paper theorems downstream of the smallness and presentability interfaces and Stage 3. No new C1 rule is introduced.

**Assumption tags for every clause. External choice** uses K0, external models, representatives and small bounds, without internal choice. **Vertex detection** uses functor and generator tests, S1 through S4, M3, M5 and the proved T8 comparison only. **Strict pullbacks** are absent. Keep the units, counits, cartesian identifications and mate paths. **Universe hierarchy / resizing** uses small standard $i$, supplied cuts $\theta_i$ and the T9 level bounds without resizing. **Cardinal / accessibility rank** uses small infinite regular witnesses. T2 applies the two K6 bounds to the cospan limit and includes the terminal presentation. T5 proves finite-limit closure at every later regular rank for topoi. T8 includes the M5 index bound.

## Giraud and descent

For a category $X$ at a fixed presentation bound the following conditions are equivalent.

1. It is an accessible left exact reflective localization of space presheaves on an $i$-small category.
2. It is presentable and restriction from the slice over each small colimit to the limit of the slices under pullback is an equivalence of categories.
3. It is presentable with universal small colimits, disjoint binary coproducts and effective groupoid objects.

The gluing left adjoint takes the colimit of the domains. Universality is invertibility of its counit for every such diagram. Its unit compares each member of a cartesian family with the restriction of the glued object. Disjointness means that the binary sum square over the initial object is a pullback. Groupoid objects satisfy the pullback comparisons for two subsets covering the ordinal and meeting at one vertex. Effectiveness means that the realization augmentation is a Čech nerve.

Under condition 3 take the full compact part at the T2 rank and apply the P4 reflector. The T3 extension theorem shows that a cocontinuous functor from presheaves on a small finitely complete category to $X$ preserves finite limits exactly when its Yoneda restriction does. For any reflection with finitely complete source left exactness is equivalent to pullback stability of the entire inverted class.

## Relative classes

Write $X[B]$ for the slice. A map belongs to $R_\kappa$ if every pullback to a $\kappa$-compact test object has $\kappa$-compact domain. In a topos assume accessibility at $\kappa$ and closure of the compact part under pullbacks. Membership is then detected on the legs of every small colimit. A local class is pullback stable with its core of arrows sending small base colimits to limits. For any local class $S$, including all arrows, let $D_\kappa(B)$ be the full subcategory of $X[B]$ on $S\cap R_\kappa$. It is essentially $i$-small. There is a complete Segal object with

$$
\mathrm{Map}_X(B,U_{\kappa,n})\simeq\mathrm{Fun}([n],D_\kappa(B))^{\simeq}.
$$

The identity in degree zero gives the universal family $p_\kappa$. Codes with cartesian identification form a contractible space for each member. At increasing such ranks the inclusions give coherent degreewise monomorphisms and pullback squares of universal families. With all arrows the classes exhaust every small list of arrows. In a presentable category with universal colimits, existence of degree-zero classifiers for $R_\kappa$ on cofinal ranks already implies the topos conditions. Monomorphisms in a topos have their own classifier without imposing a rank.

## Variation and transfer

In slices use the product of the classifier with the slice base for the underlying relative class. For a left exact functor $F$ between topoi, preservation of the source relative class into the target one is equivalent to membership of $Fp_\kappa$ in the target class. Its code compares the two classifiers. This comparison is invertible exactly when the image family classifies the target class. Cocontinuous left exact functors preserve relative compactness at common eligible ranks where they preserve compact objects, hence eventually for small lists.

For fully cocartesian families on small raw bases as in S4 require topos fibers, small-colimit preservation on every edge and finite-limit preservation on marks. Bound the actual chain restriction in reconstructed mode. Marked sections form a topos. At the common T8 rank and every later small regular rank a section arrow is relatively compact exactly when all its values are. Restriction gives coherent comparisons as above. Assembling a preserving family adjunction still requires P7's invertible mates. Over a larger base with the same pointwise operations accessibility is the remaining topos test. Internal descent over a varying topos needs the additional internal hypotheses in T8.

The ambient presentations are at $i+1$, with category codes at $i+2$ and classifier type codes at $i+3$. The representing objects are in the topos, with $i$-small probe values in its presentation. All ranks together may require an $i+1$ index. In a finite non-cumulative stack supply explicit lifts, closures and rank witnesses. For split use require the frozen certification, safety and realization data with $h\ge\mathrm{max}(n+1,p)$ at the actual expression and proof bounds. Semantic classification supplies no strict universe operation or general type-former closure.
