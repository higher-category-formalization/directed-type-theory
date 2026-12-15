---
type: research-note
title: "A classifier test for the models goal"
---

[Tiny intervals](../index.md) · [Site adjunctions, cube varieties and set-valued classifiers (A–K)](index.md) · Next → [evidence](evidence.md)

# A classifier test for the models goal

For each statement the tags are **external choice** none, **vertex detection** none assumed, **strict pullbacks** none assumed, **universe hierarchy / resizing** small sites in the bottom universe, nested Grothendieck universes, no resizing. Equality is ordinary equality of sets and functions. We prove an application to unique lifts, the set-valued part of the covariance problem. This is a separate result from any claim about a univalent universe.

## I. A restricted classifier from the root

Fix $0:1\to I$ and a map $p:E\to X$ in $P C$. Write $e_0$ for evaluation at that endpoint. Say $p$ is covariant here when the canonical map

$$
q_p:E^I\longrightarrow X^I\times_X E,\qquad h\mapsto(p h,e_0 h)
$$

is invertible, using $e_0:X^I\to X$ on the right. Thus at $c$ every diagram giving a base $y c\times I\to X$ and a lift at zero has a unique lift. Call the property tested when $u^*q_p$ is invertible. Pulling $p$ back along $f:Y\to X$ pulls the comparison back over $f^I$ in the sense of families over $X^I$, since powers preserve pullbacks and evaluation is natural. This proves stability for both properties.

To specify sizes, for level $i$ use the presheaf $U_i$ whose elements at $c$ are functors from the opposite of the category of arrows into $c$ to level $i$ sets. Use actual family data and reindex by precomposing with postcomposition of arrows. The displayed family at $(c,A)$ has set $A(\mathrm{id}_c)$, with restriction supplied by $A$ on the arrow into the identity. Given any level $i$ family $B$ on $X$, the classifying map sends $x\in X(c)$ to the diagram $h\mapsto B(\mathrm{dom}(h),X(h)x)$ with its given restrictions. Decoding recovers $B$ on the nose. Conversely naturality of a code at $h$ and evaluation there at the identity recover its original diagram, including the arrow action by using the restrictions of the decoded family. These equalities use a split diagram presentation of families. For an arbitrary map use its fiber family, recovering the original map up to canonical isomorphism. $U_i$ and the total space of its universal map $p_i$ live at level $i+1$. This takes no representatives of isomorphism classes and gives no univalence.

Suppose A holds. Work at level $i+1$, with the test base $X$ also in that level. For larger test bases take A at a level containing them. The formula for $R$ on the original small data is unchanged. Over $F U_i$ form a subobject $M$ by taking those $z$ at $d$ where the fiber map of $u^*q_{p_i}$ is bijective at every restriction of $z$, including the identity. This is a subpresheaf by composition. For any map into $F U_i$ factoring through $M$ is equivalent to invertibility of that comparison after pulling back to the map's domain. Indeed a pointwise bijection is natural in its inverses, and all restrictions of a point of the domain are again points there. Define

$$
V_i=U_i\times_{R F U_i}R M
$$

using the unit and the image of the inclusion. This is a subobject because $R$ preserves monos, as is also immediate from A. A code $f:X\to U_i$ factors through $V_i$ exactly when $F f$ factors through $M$ by the unit and the adjunction. By the pullback formula this holds exactly for tested covariance of the decoded family. The generic family over $V_i$ has the property by taking its own inclusion. The construction is natural in $X$ and stays at level $i+1$. Equivalently use the section construction of C1 at the universe once, and reindex the resulting predicate. Monicity removes any choice of witness. If $u$ is the identity this gives full covariance.

The distinction is necessary. In simplicial sets take $I=y_1$, and take $p$ to be the boundary inclusion in $y_2$, where boundary means the union of proper faces. All edges and vertices belong to the boundary, so the zero-row comparison is bijective. At dimension one the map of nerves from $[1]\times[1]$ to $[2]$ given by addition has its bottom edge in the boundary and no lift, since a maximal chain visits all three vertices. This also works after pulling back to a mixed product with an independent cube factor. Thus even the largest successful restriction from D fails to classify full covariance by this tested predicate.

## J. An alternative without a simplicial root

In $P(A\times\Delta)$ write $S'$ for the chain interval as in H. For an arbitrary map $p$ the following are equivalent.

1. $p$ is covariant for $S'$.
2. At every $a,n$ each base simplex $x$ lifts uniquely given a lift of its initial vertex at the same parameter $a$.

Here condition 2 is a theorem about a lifting problem. It does not assert that simplices in an arbitrary presheaf are detected by vertices.

**Proof.** For 1 implies 2 use the monotone map $[n]\times[1]\to[n]$ which is constantly zero at time zero and the identity at time one. Pull $x$ along its nerve and use the constant lift at the bottom. The top gives a lift of $x$. Its initial vertex is the prescribed one because the restriction along the initial vertex is a lift of a constant edge and uniqueness gives the constant lift. Any simplex lift with that initial vertex precomposes with the same contraction to solve the prism problem, so it agrees at the top.

For the converse fix $a,n$ and a lifting problem on the prism, the nerve of $[n]\times[1]$ with parameter $y a$. By Yoneda in $A$ it suffices to work in the simplicial sets evaluated at $a$. For a base edge define transport on vertex fibers by lifting from its source and taking its target. Degenerate edges transport by the identity by uniqueness. The lift of a base triangle from its first vertex restricts to the lifts of its edges with the induced sources. Thus transport along the long edge equals the composite along the two short ones. Assign to each prism vertex transport from the prescribed lower left lift along the unique poset arrow from the least vertex. On the bottom these are the prescribed values. For any comparable pair the triangle through the least vertex proves that transport carries the assigned source to the assigned target. Now lift each chain simplex from its assigned first vertex. Restriction to its edges from the first vertex shows all its vertices have their assigned values. Every restriction along a chain map is therefore the lift from its new first vertex by uniqueness. This gives a simplicial lift which agrees with the bottom by the same uniqueness. Any lift has to make these vertex assignments and then all the same simplex assignments. This proves 1.

Consequently one can classify this property by a subpresheaf of $U_i$ directly. Keep the codes at $(a,n)$ whose families over the representable $y a\otimes y_n$ satisfy 2. This is stable by pullback, since lifting a simplex in a pullback is lifting its projected simplex with the other component fixed. A classifying map landing in this subpresheaf has property 2 on every simplex by pulling back to that simplex and applying 2 to the identity there. Conversely a family with 2 restricts to these codes on all simplices. This yields full set-level covariance on the chain side without an adjoint to the chain power. In the mixed example of I the dimension two identity already violates 2.

## K. Comparison through the reflection

Take $T\dashv E$ from H. Then $T$ carries cubically covariant maps to simplicially covariant maps. $E$ preserves and reflects covariance. Moreover every cubically covariant map over a local base has local total space. This identifies the two classes over corresponding local bases.

**Proof.** In cubes the implication from covariance to unique lifting from the least vertex works for $y_q$ and $D_n$ with parameter $y a$. In either case $B$ is the presheaf of maps into a finite poset with least vertex. The monotone contraction constant at the least vertex at time zero and the identity at time one defines $B\times L\to B$ by pointwise composition. The lifting property applies also with an arbitrary parameter object in place of a representable by taking maps into the isomorphism $q_p$. Use the top and the constant initial edge as in J. Applied to $D_n$ this gives precisely criterion 2 of J for $T p$, since $D_0=y_0$. In the other direction the exponential formula of H is compatible with evaluation at zero by its construction from products and the preserved endpoint. Since $E$ preserves limits and is fully faithful, $q_{E p'}$ is identified with $E q_{p'}$, proving preservation and reflection.

Now for $p:Y\to X$ covariant compare $Y$ to $E T Y$ over $X\to E T X$. The latter is invertible for local $X$, and the former is invertible on $(a,0)$ by the unit on chain tests. Both vertical maps are covariant. For each base cube, the sets of cube lifts on the two sides are in bijection with the corresponding sets of least-vertex lifts by the preceding contraction. The latter sets correspond bijectively, and the unit commutes with evaluation. Thus the unit on $Y$ is pointwise invertible. This proves the result. In particular the decoded covariant families agree under the correspondence up to isomorphism, without requiring the chosen universe of codes itself to be local. Small fibers stay small under $T$ and $E$ over the transformed base. For $T$ or $E$ a fiber is the set of lifts of a fixed map from one of the small test presheaves in H. It is a subset of the small product of the specified small fibers indexed by elements of that presheaf, with restriction equations.

**What the classifiers compare.** Fix the small parameter category $A$ of H, a level $i+1$ base $X$ in $P(A\times Q)$ and the unit $\eta_X:X\to E T X$. Assume $X$ local, so $\eta_X$ is invertible. Write $\mathrm{Cov}_i(X)$ for the full subcategory of maps over $X$ isomorphic over $X$ to decodings of level $i$ families satisfying I for the full interval. On the chain side use the same convention with $S'$ in place of $L$. There is an equivalence

$$
\mathrm{Cov}_i(X)\simeq\mathrm{Cov}_i(T X).
$$

Indeed $T$ acts on the maps and triangles over $X$. In the reverse direction apply $E$ and pull back along $\eta_X$. These operations preserve the specified class by the lifting and size arguments above, using small diagrams of lifts for the new fiber presentations. For $p:Y\to X$, the comparison into this pullback is induced by $p$ and $\eta_Y$. It is invertible since both units are invertible. In the other direction $T$ preserves the pullback and the counit $T E\to\mathrm{Id}$ is invertible. Its component at $T X$ is inverse to $T\eta_X$ by the triangle law, giving the desired isomorphism over $T X$. Naturality follows from the naturality of unit and counit and the pullback property. These comparisons also respect changes between local bases up to canonical isomorphism since $T,E$ preserve pullbacks and $\eta$ is natural. Thus decoding the ambient root predicate of I with all tests and decoding the initial-vertex predicate of J yield corresponding families up to isomorphism.

The split codes themselves need not be local. Take $A$ terminal and work over $y_2=L^2$. Make two families assigning singletons to all arrows $h:q\to 2$, with the unique restriction maps. Use the same singleton everywhere except that at the identity square the second family uses a distinct singleton. These are functorial, and both projections are isomorphisms, hence covariant. They give different maps $y_2\to V_i$ by the split coding of I. On the comparison union $W$ the two codes agree, since an arrow with comparable coordinates and every precomposition of it still have comparable coordinates, whereas the identity square does not. Restriction from $y_2$ to $W$ therefore fails injectivity for $V_i$. In particular this ambient classifier cannot be isomorphic to an object in the image of $E$, even though the decoded families in the example are uniquely isomorphic.

## Interface and remaining work

* For an ambient Dedekind lattice use the full $L$-power and root of A and F, with the parameter site absent or independent. Use C1 for families over the image context. C2 is available for dependent product, subject to C3 when moving its right adjoint across ordinary substitutions. A rule demanding that move along every substitution is obstructed. Set-indexed crisp transposition is given by B. A right adjoint for an affine fresh variable uses the different functor in E of the probe paper.
* Use H for conditional comparison into local targets. Chain contexts test the reflection. The zero simplicial row of F suffices only for a restricted root. It cannot replace all covariance tests. I through K give a strict unique-lift analogue of forming the predicate needed for rar, with a direct non-tiny route on chains. They establish neither a homotopy-coherent classifier nor equality of chosen universe codes across modes.
* For models, specify the fibrations and universe levels, prove preservation or derived versions of the powers, roots and relative reflection with the required substitutions, and replace set bijections by contractible spaces of lifts. In particular global mapping-space representability, uniform coherent coding in the crisp parameter, smallness, and stability of the chosen representatives must each be justified. To obtain dirglue construct families realizing given fiber maps with the prescribed ends and prove the inverse comparison including its coherence. Then check locality, Segal and Rezk completeness of the universe and any extensionality or reflection hypotheses. No such conclusion follows just from the hom bijections above. No change to the frozen calculus is used.
