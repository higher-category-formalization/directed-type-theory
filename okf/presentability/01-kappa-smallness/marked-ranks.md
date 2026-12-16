---
type: research-note
title: "Compact generators for marked sections"
---

[Presentability & HTT](../index.md) · [Kappa-smallness, Ind_kappa and marked section ranks (K0–K6, M1–M6)](index.md)

# Compact generators for marked sections

This paper uses K0 through K6 and the approved H and S results. M2 through M5 give additional sufficient tests, with distinct hypotheses. M3 combines analytic theorems about oriented products, ordinary categorical pullbacks and limits with a calculation for partial marking. M4 gives a second construction of generators. M6 supplies sharp failures of uniform implications.

**Tags for all results M1 through M6, including proofs and examples. External choice** is classical as in K0, with small models of fibers, diagrams and categories of elements, and external simultaneous bounds on small lists. No internal selection of lifts. **Vertex detection** uses only Stage 3 H1 through H3, R2 through R5, V1 through V3, the equivalence test for transformations, and the deductions below. **Strict pullbacks** are absent. All products with a common base are categorical pullbacks with equivalence data unless explicitly oriented, in which case an arrow is part of the data. **Universe hierarchy / resizing** uses K0 with small standard $i$, fibers presented at $i+1$ and codes at $i+2$. Allow larger actual presentation bounds for larger bases, increasing the classifier correspondingly. No resizing. **Cardinal / accessibility rank** uses K0, except for the explicit change in M5. In Kerodon's two-cardinal statements set the upper cardinal to $\theta_i$ and work in the next universe. The required covering relation holds since for every small set even its power set is small. Kerodon compact generation means that every object admits a single such presentation by compacts, with no essential smallness built in. We check essential smallness separately. Use 9.4.3.4 and 9.4.3.13 for the two-cardinal forms of 9.4.3.6 and 9.4.3.14 respectively.

## M1. Pointwise construction and its uniform converse

Throughout M1 through M6 let $A\to X$ be a fully cocartesian Stage 3 family with component mark $M$ containing identities in the base. Write $D=\Gamma_X^M(A)$ for the full category of sections taking the specified edges to cocartesian edges. Work on chains, or on $TX$ for a relatively local reconstructed ambient family with the corresponding marks. A simplicial set as base means its discrete horizontal presentation. The ordinal steps of the simplex calculations use only finite ordinals $[n]$. Ordinals indexing chains of objects will be specified separately.

Throughout, continuous at this rank means preserving small $\kappa$-filtered colimits. Assume the fibers admit all small $\kappa$-filtered colimits and every transport $u_!$ preserves them. Then $D$ has these colimits, detected at vertices and stable under marked substitution. Indeed, in H2 the square on an edge $u:s\to t$ for a section diagram $a$ contains a transformation $u_!a_s\to a_t$. The comparison from maps out of $u_!\mathrm{colim}(a_s)$ to cones out of $u_!a_s$ is invertible. Its fiber at the composite with any competing cone is contractible. Relative spines and descent assemble the pointwise cones. On a marked edge the transformation is invertible, so the new arrow passes the mark. These are exactly the hypotheses of H2. A preserving family map with continuous fiber maps induces a continuous functor on sections by the H3 mate. None of this needs smallness of $X$ at $i$.

Conversely suppose the fibers have the indicated colimits and require pointwise computation after restriction to every edge with its induced mark. Then every transport preserves them. On an edge send $a$ to its cocartesian lift $L(a)$ as a section. This is left adjoint to evaluation at the source even when the edge is unmarked. Indeed a map from $L(a)$ to an arrow $u_!b\to c$ consists of $a\to b$ and a target map with a path to the forced composite, a contractible addition. The same formula holds on the full marked category. Thus for any such diagram $a$ its lifted diagram has colimit $L(\mathrm{colim}(a))$ by the adjunction. Evaluation at the target sends that cone to the transported cone. Pointwise computation forces it to be colimiting. This proves necessity for the uniform assertion with the original marks. It does not assert necessity for the single global section category.

If $X$ is small and the fibers locally small, $D$ is locally small. On an edge, maps in sections are commutative squares with a path, made of small source and target mapping spaces and a path in a small third mapping space. On an ordinal use consecutive edges and relative spines, then take the small limit on the category of simplices of $X$ as in S1. Passing to the full marked subcategory leaves these spaces unchanged.

## M2. Compactness from a bound on cells

Suppose M1 holds and $X$ is a simplicial set with fewer than $\kappa$ nondegenerate simplices. A sufficient condition for a marked section $x$ to be $\kappa$-compact is

* each $x_s$ is $\kappa$-compact in its fiber,
* each $u_!x_s$ is $\kappa$-compact in the target fiber.

The second requirement is automatic along the marked edges. In particular preservation of compacts by transports on all unmarked edges suffices in addition to the first test.

Proof. For unrestricted sections on an edge maps to $z$ have the form

$$
\mathrm{Map}(x_s,z_s)\times_{\mathrm{Map}(u_!x_s,z_t)}\mathrm{Map}(x_t,z_t).
$$

The two arrows use the structure arrow of $z$ after transport and precomposition by that of $x$. This is the V2 square, with its diagonal path. Let $z$ be the apex of a colimit cone on a small $\kappa$-filtered diagram $z_j$ of marked sections. M1 gives this cone and identifies the evaluated legs as colimit legs at $s$ and $t$. In particular the middle comparison factors as

$$
\mathrm{colim}_j\mathrm{Map}(u_!x_s,(z_j)_t)\longrightarrow\mathrm{Map}(u_!x_s,\mathrm{colim}_j(z_j)_t)\longrightarrow\mathrm{Map}(u_!x_s,z_t).
$$

Compactness makes the first arrow invertible. Pointwise computation makes the second invertible. The outside terms have the same two comparisons with $x_s$ and $x_t$ respectively. Naturality of the cone on the edge supplies the paths between the resulting maps of spans. K2 exchanges the pullback with this colimit, giving exactly the map induced by the legs. Over a finite ordinal the section category is the iterated categorical pullback on consecutive edges over their vertices, by the relative spine equivalences also with the transformation parameter. For fixed endpoints the mapping spaces are therefore the corresponding pullbacks, so the same calculation applies.

For arbitrary $X$ first use unrestricted sections. Attach the nondegenerate simplices by dimension along their boundaries. Each such pushout is a colimit of simplicial spaces, since in each degree the boundary inclusions are injections of discrete spaces. Mapping over $X$ with the additional ordinal parameter turns it into a pullback of section categories. Passing to maps with fixed endpoints preserves these limits. Induct on the dimension of skeleta using the same induction for the boundaries. Each step uses pullbacks and fewer than $\kappa$ factors. For unbounded dimension take the inverse limit of the skeleta. Its countable tower has countably many nondegenerate simplices, permitted for uncountable $\kappa$. At $\omega$ only finitely many dimensions occur. All restrictions of the colimit diagram are pointwise colimits by M1. K2 thus proves the assertion. Fullness and creation of these colimits restrict it to marked sections.

The proof works on a raw base as well if its simplex resolution has an opposite indexing category presented by a $\kappa$-small simplicial set. Use the ordinal calculation with S1 and K2 on that limit. At $\omega$ do not infer this index bound from a finite cell count.

This proves only sufficiency. M1 gives neither compact values nor a generating family. M3 proves both directions of its vertex test and generation using additional analytic inputs. M4 uses M1 to make evaluation preserve the specified colimits, with a different test for generators. For failure of the second comparison above even when the section colimit exists, see the marked cospan in M6.

## M3. A fixed rank theorem with partial marking

Suppose the fibers are $\kappa$-accessible and the transports preserve small $\kappa$-filtered colimits and $\kappa$-compacts. Assume $\kappa$ uncountable. Let $\delta<\kappa$ be infinite regular. Require colimits of ordinal chains of length $\delta$ of compact objects in each fiber, computed in the fiber, and preservation of those cones by all transports. Assume the opposite of the category of simplices of $X$ has a $\kappa$-small presentation. This includes every discrete horizontal simplicial set of K1(1) size, since its simplex category has fewer than $\kappa$ objects and arrows by degeneracy counting and its nerve has only finite strings. Assume $X$ is small at $i$.

Then $D$ is $\kappa$-accessible. A section is $\kappa$-compact if and only if all its values are. Write $D_0$ for a small presentation of the full marked sections on these values. Extension of the inclusion gives

$$
\mathrm{Ind}_\kappa(D_0)\simeq D .
$$

Here are details checking the rank hypotheses, including restrictions on nonconsecutive edges.

1. On a single unmarked edge the section category is the oriented product of the transport and the target identity. The objects have an arrow $u_!a\to b$. The transformation formula is M2. Kerodon 9.4.3.4 yields compact generation and exactly the two vertex tests for compactness. Induct from $[0]$ to unmarked $[n]$ by appending the last edge. Take as left leg the previous last evaluation followed by transport and as right leg the new target identity. The relative spine comparison identifies this oriented product with the section category. The left leg preserves compacts by induction and the transport hypothesis and preserves the filtered colimits by M1. This proves the assertion on every finite simplex. On one marked edge use instead the equivalence to the source. Target compactness follows by transport. All these assertions so far hold also at $\omega$ without the chain condition.
2. On a simplex $\sigma$ use all the specified nonidentity edges $e$ in its inverse image mark. Write $B$ for the unmarked sections there, $B_e$ for unrestricted sections on $e$, and $L_e$ for the cocartesian ones. The marked category is

$$
B\times_{\prod_e B_e}\prod_e L_e .
$$

Indeed the right leg is full and replete, and the given condition on objects is precisely membership after restriction, including the long edges. The extra equivalences to objects in the full subcategory have contractible choices on the image. Finite products here are compactly generated with componentwise compactness by Kerodon 9.4.3.14. Both legs preserve compacts by step 1, and the filtered colimits by M1. The compact parts of both domains have $\delta$-chain colimits. In fact H2 applies diagram by diagram by the chain hypothesis and step 1. Their vertex colimits are compact by K2 since the nerve of $\delta$ has $\delta<\kappa$ nondegenerate simplices. The chain colimits remain colimits in the entire categories, and both legs preserve them by evaluation. Thus Kerodon 9.4.4.4 applies and gives compact generation with compactness detected on the two domains. This is exactly the vertex condition by step 1. The empty product case agrees with the first step.
3. All simplex restrictions are now compact preserving by their values at vertices. They preserve the filtered colimits and the shorter chains of compacts by H2, including restrictions that collapse edges. In each marked simplex the shorter chains exist on compacts and stay compact by the same pointwise argument. The S1 limit presenting $D$ consequently satisfies Kerodon 9.4.5.17, with the stipulated bound on the index. It gives compact generation with compactness detected on all simplices, equivalent to detection on vertices. This argument uses the actual category of elements including paths in simplex labels.
4. For essential smallness, each fiber compact category is essentially small by K5. The full compact parts of the ordinal categories in step 1 are the corresponding oriented products on compact parts. One can take the arrow category of the compact target and pull back along the pair of endpoint functors. This uses small presentations and small limits only. Step 2 on compacts is again the displayed pullback on compact parts. In step 3 the limit on compact parts is the full subcategory on objects whose projections are compact, by the full-subcategory test on cones. A small limit of essentially small categories is essentially small, by replacing the diagram through the full essential image of small categories and taking a degreewise small limit in complete Segal spaces. Thus $D_0$ exists and K5 proves the stated equivalence.

A version at every rank, including $\omega$, follows for a horizontal graph with fewer than $\kappa$ cells, no marked nonidentity edges and a finite ordering by layers in which each edge strictly increases layer. No shorter chains are needed. Add one layer at a time. Its vertices supply a product of new fibers, and the common target of the two legs is the product of target fibers over all edges entering this layer. The old section category maps there by evaluation followed by transports, the new product by repeated projections. The oriented product describes precisely the new sections by gluing the edges at endpoints. Kerodon 9.4.3.14 and 9.4.3.6 apply as in step 1, with essential smallness as in step 4. The conclusion also holds on a single ordinal with only consecutive edges required to be cocartesian, appending either an oriented product or a marked lift with contractible choice. These arguments make no claim about extra relations in a graph with attached higher cells.

## M4. Fixed rank generators on an arbitrary small base using adjoints

Here assume $X$ small at $i$, possibly much larger than $\kappa$, and M1. Suppose the fibers are $\kappa$-accessible, $D$ has $\kappa$-small colimits and each vertex evaluation has a left adjoint $L_s$. Then $D$ is $\kappa$-accessible, with compact objects the retracts of the closure of the small family below under $\kappa$-small colimits.

$$
L_s a,\qquad a\in (A_s)^\kappa .
$$

Use representatives of vertices and of compact values. Each displayed object is compact by adjunction and M1. Their mapping functors jointly detect equivalences since the compact values generate in each fiber by K5, and an equivalence at every vertex is an equivalence of sections. These claims include an empty base, where the empty test family is conservative on the terminal category.

To prove generation take the replete full closure $B$ by adjoining the indicated colimits for $\kappa$ stages, using unions at limits. Each stage is essentially small by M1 local smallness, the K6 count of shapes and small diagrams on a small presentation. Limit stages and the final union have small sets of object classes. Each object remains compact by K2. Any diagram on fewer than $\kappa$ cells lands in some stage by the bound on vertices, fullness and regularity. Thus the union is closed. For $z\in D$ the comma category of $b\to z$ with $b\in B$ is essentially small by local smallness and the elements construction. It is $\kappa$-filtered, since a diagram in it gives a cone to $z$ that extends through the colimit of its sources in $B$. Map its tautological colimit to $z$. Testing with $b'\in B$ gives the equivalence

$$
\mathrm{colim}_{(b\to z)}\mathrm{Map}_B(b',b)\longrightarrow\mathrm{Map}_D(b',z)
$$

by compactness and K3 density for the restricted mapping presheaf. Hence the cone is colimiting by joint detection. K5 gives the result and identifies the retracts. Neither this proof nor M1 identifies these compact objects with all vertexwise compact sections.

For example assume presentable $\kappa$-accessible fibers, all transports preserving small colimits and marked transports also preserving small limits. Stage 3 S1 and S2 give presentable sections, and S3 gives small limits created by evaluation, since the marked transports preserve them. Evaluation preserves small colimits and is accessible. By the external HTT 5.5.2.4 and 5.5.2.9 it admits a left adjoint. Thus M4 applies, including for unrestricted sections with cocontinuous transports alone. This corollary uses the external adjoint theorem. The construction given adjoints and the K and M3 results are independent of that theorem.

## M5. Eventual rank and the exact size requirement in this application

For any small raw $X$ with accessible fibers and transports, bound the small list of fibers and transports up to equivalence, using vertices and edges in a small presentation. The opposite simplex index has a small presentation by S1. Apply K6, including its size among the extra bounds. At $\tau$ all fibers are accessible at that rank and all transports preserve both the relevant colimits and compacts. Take $\delta=\rho$ from K6. Its ordinal is $\rho$-filtered by regularity, so these chains exist and are preserved even on arbitrary values. M3 applies at $\tau$. This proves a joint rank for generation and the vertex criterion and refines the existence conclusion of S1. It also applies to a small list of preserving family maps with accessible components by including them in K6. They preserve compacts at the common rank by evaluation and the colimits by H3. Pullback along a marked map between two such bases preserves both at the common rank. Ambient use bounds the actual chain restriction $TX$. No assertion about syntax or arbitrary varying internal toposes follows.

### M5 continuation. Compatibility of the presentations with substitution

Fix a common rank $\kappa$ at which both families satisfy M1 and have the accessibility and vertex compactness conclusions of M3. For a composite require these hypotheses also at intermediate families. Let $D$ and $D'$ be the two section categories and choose small presentations $B,B'$ of their full $\kappa$-compact subcategories. Let $T:D\to D'$ be marked restriction, a preserving family map on sections, or their composite. For family maps assume the fiber functors preserve compacts and the specified filtered colimits at this same rank. Write $t:B\to B'$ for the restricted functor under the chosen presentations. The equivalences $E,E'$ of M3 admit a comparison

$$
E'\circ\mathrm{Ind}_{\kappa}(t)\simeq T\circ E .
$$

In fact M1 gives continuity of $T$, and the compact tests of M3 show that it lands on compacts when restricted to $B$. For $t$ the comparison with the inclusions is retained as part of the restriction. On Yoneda objects the displayed comparison is just this given equivalence. Both composites are continuous, so K4 extends it and the space of extensions with that boundary is contractible. For composable substitutions the composite comparison restricts to the composite of the given restrictions. K4 is fully faithful on all transformations, so the same lifting argument on their mapping spaces supplies comparison paths and their higher compatibilities. Equivalently, apply the inverse of the restriction equivalence to the diagrams of transformations with their boundary data. There is no strict equality of the chosen small presentations.

Consequently, for such substitutions $T$ admits a right adjoint exactly when $t$ passes K1's comma test. In that case precomposition in presheaves on the small compact categories computes it by K4 and the displayed square. This is an application of right exactness to the actual marked functor. It requires neither the M4 adjoint hypothesis nor a presentability assumption.

For a concrete application let $f:Y\to X$ be a marked map of small bases, with component marks containing identities and $f$ sending marked edges to marked edges. Take a fully cocartesian family on $X$ with accessible fibers admitting all small colimits and every transport preserving small colimits. Write $T=f^*:D\to D'$ for restriction to the pullback family on $Y$. H2 applied at each small shape gives all small colimits in both section categories and preservation by $T$. Choose $\rho<\tau<\theta_i$ as in K6 for both families, including both opposite simplex index sizes in the bounds for $\tau$. At this one $\tau$, M3 applies to both with $\delta=\rho$, so $T$ preserves $\tau$-compacts by evaluation. M1 gives local smallness.

Take $j:B\to D$ to present the full $\tau$-compact subcategory on $X$. For $z\in D'$ let $E_z$ be the elements of $b\mapsto\mathrm{Map}_{D'}(Tj(b),z)$. This index has a small presentation because $B$ is small and these mapping spaces are small. Every diagram in $E_z$ on fewer than $\tau$ nondegenerate simplices projects to a diagram in $B$. Its colimit in $D$ lies in the image of $j$ by K2, and fullness gives the colimit in $B$. Since $T$ preserves this cone, the coherent maps to $z$ factor through its image apex with the prescribed comparison path. This gives the required cone in $E_z$, including for the empty diagram. Thus $E_z$ is $\tau$-filtered. K5's adjoint comparison gives

$$
Rz\simeq\mathrm{colim}_{(b,Tj(b)\to z)\in E_z}j(b),\qquad T\dashv R.
$$

Restriction takes this colimit to the colimit of the restricted sections, so the labels induce the counit. Testing the continuity comparison for $R$ against $j(b)$ gives the compactness comparison for $Tj(b)$ as in K5. Hence $R$ preserves small $\tau$-filtered colimits. This proof is independent of the external adjoint theorem in M4.

## M6. Failures and sharp uniform bounds

Use ordinary categories via their nerves. For filtered comparisons one may reduce by K6's bounded poset theorem to directed posets of the relevant rank. Colimits in posets are suprema when these exist. Mapping spaces in the examples are discrete. For a directed system of sets the homotopy colimit is discrete up to equivalence with the ordinary colimit. Indeed each element class has a filtered category of representatives, since any finite collection of equal representatives becomes equal at a common stage. Its nerve is contractible, and the simplicial replacement is the nerve of the category of representatives, split over classes. Equivalently use Kerodon 9.1.6.1 and 9.1.6.2. In particular a subset in a powerset poset is $\kappa$-compact exactly for size below $\kappa$, by taking upper bounds for the membership witnesses, and conversely using the union of its own subsets of size below $\kappa$. These subsets generate by regularity.

**Failure at the prescribed rank even with compact-preserving transports.** Use two parallel arrows with both marked and both fibers the powerset of the ordinal $\kappa$. For $S\subseteq\kappa$ let $F(S)$ be its downward closure. Let $G(\emptyset)=\emptyset$ and for nonempty $S$ put

$$
G(S)=[0,\mathrm{sup}(S)+1]\cap\kappa .
$$

Both transports preserve compact objects by regularity. Both preserve $\kappa$-directed unions. For a bounded union its size is below $\kappa$ and all members occur together at some stage. For an unbounded union even the union of the downward closures fills $\kappa$. Here the supremum of an unbounded set is $\kappa$, so the displayed interval is cut back to the whole ordinal. The fibers are $\kappa$-accessible by the preceding calculation. Marked sections form the equalizer poset, since the target value must equal both images. It consists of the empty set and the unbounded subsets. A bounded nonempty subset misses $\mathrm{sup}(S)+1$ in its downward closure.

No unbounded $S$ is compact here. Partition it into two unbounded parts $P,Q$, possible since its cardinality is $\kappa$ by regularity. The $\kappa$-directed diagram of $P\cup R$ for $R\subseteq Q$ of size below $\kappa$ has union $S$ and never contains $S$ at one stage. Thus only the bottom is compact and cannot generate. This disproves uniform fixed rank accessibility even on a finite marked base, at every infinite regular $\kappa$. For uncountable $\kappa$ the missing M3 condition is explicit. For every infinite regular $\delta<\kappa$ take the chain of nonempty initial segments ending at $\alpha<\delta$. The union of their $G$-images misses $\delta$ but $G$ of the union contains it. For $\omega$ there is no smaller infinite regular cardinal. M5 remains applicable.

**Failure of either direction of a vertex criterion without compact transport.** Take an unmarked arrow from the terminal category to small sets picking a set $S$ of size $\kappa$. This constant transport preserves filtered colimits since the indices have contractible realization. Sections are arrows out of $S$. The initial identity is compact but its end is not, by the diagram of subsets of size below $\kappa$. Conversely $S\to 1$ has compact values and is not compact. Collapse a subset $R\subseteq S$ of size below $\kappa$ to one equivalence class, using the equivalence relation generated by all pairs in $R$. The resulting quotient arrows over the directed poset of such subsets have colimit $S\to 1$. No stage receives a map from that arrow under $S$ because its quotient is nonconstant. Thus its identity cannot factor.

**Failure of transport continuity.** Take the marked arrow from the ordinal $\kappa+1$ to the two-element chain detecting the top as in K1. Colimits of the increasing diagram of all smaller ordinals exist in both fibers. The source colimit is the top while the target diagram is constantly bottom. There can be no section with these two endpoint values, even if the mark is dropped, since that would require an arrow from top to bottom. In the marked case the section colimit exists by source evaluation and target evaluation loses it.

**Existence without the pointwise premise of M2.** Mark both legs of a cospan. Use the diagram of posets

$$
\kappa+2\longrightarrow [2]\longleftarrow [1].
$$

The left functor sends ordinals below $\kappa$ to $0$, $\kappa$ to $1$ and $\kappa+1$ to $2$. The right functor includes the endpoints. Marked sections identify with the suborder of $\kappa+2$ obtained by deleting $\kappa$, since agreement in $[2]$ uniquely determines the other values. Each fiber and the section poset admit all small joins. The top section has compact values and compact transported values at rank $\kappa$. Indeed a supremum reaching a successor in a chain must attain it, and directed diagrams in the finite chains attain their suprema. Yet the increasing diagram indexed by $\kappa$ of ordinals below $\kappa$ is small and $\kappa$-filtered and has the top section as supremum without attaining it. Its evaluated colimit at the middle vertex is $0$ while the top section evaluates to $2$. Mapping out of $2$ there sends the comparison $0\to 2$ to the map from the empty space to a point. This is the failed second arrow of M2. In sections the identity of the top cannot come from any stage, proving noncompactness.

**Two different bounds on the base.** For a discrete set $J$ of vertices and constant fiber the two-element chain, sections are the powerset of $J$. For any size of $J$ in the working room, compactness at $\kappa$ means support of size below $\kappa$. The positive argument uses one stage for each element as above. For support $S$ of size at least $\kappa$ choose a surjection $q:S\to\kappa$ and use the small diagram of inverse images of initial segments $[0,\alpha)$ for $\alpha<\kappa$. It has union $S$ without attaining it, even when the full poset of small subsets exceeds the indexing standard. Thus for $|J|\ge\kappa$ the top has compact coordinates but is not compact. The section category is $\kappa$-accessible whenever $J$ is small. For $|J|\ge\theta_i$ it cannot be accessible at standard $i$ at any small rank. All singleton supports are compact at each such rank and are pairwise inequivalent, contradicting K5. This exhibits failure with locally small homs. For constant fiber small sets the maps from the constant singleton to the constant two-element set have $2^{|J|}$ components and local smallness itself fails. In these examples M1 still computes the indicated colimits. Thus smallness is sharp as a uniform cardinal guarantee for discrete bases at the relevant standard. Larger particular bases or special fibers can behave better.
