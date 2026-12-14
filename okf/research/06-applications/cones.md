---
type: research-note
title: "Applications, continued. Relative triangles and analytic cones"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [recovery](recovery.md)

# Applications, continued. Relative triangles and analytic cones

## 3. From one relative triangle test to all cone dimensions

Use the cartesian direction. Reversing the whole diagram gives B's direction. Let $p:E\to C$ be a display over a closed complete Segal space with the isoinner judgments of B 4.2.3. These are relative inner two-horn contraction and locality of the fibers for collapse of the free bi-invertible arrow $J$ in context $c:C$. Then $E$ is complete Segal. Absolute inner restriction factors through the relative restriction followed by a pullback of the base restriction, both trivial. Put $Z=E^J\times_{C^J} C$ using constant base diagrams. Evaluation $Z\to E$ at the first vertex is a fibration and an equivalence by locality, since it retracts the constant diagram map. Also $Z\to E^J$ is an equivalence by right properness along $p^J$ and completeness of $C$. Hence evaluation on $E^J$ is a trivial fibration. Apply S A.21 and A.25. Conversely a display between complete objects is a fibration for the complete Segal space model structure by JT 4.1. The two relative tests then follow by its power axiom as in Cartesian §2. In particular $R p$ is a categorical fibration by JT 4.11. This derives the extra analytic hypotheses on the underlying map.

For an edge $r:y\to z$ consider the last outer two-horn comparison with edge $12=r$ fixed. Lower data are an arrow $02$ ending at $z$ and a whole base triangle with the required images on $02,12$. Contractibility of the remaining arrow and triangle in that context means triviality of this comparison.

**Cone lemma.** If this test holds, $r$ in $R E$ is $R p$-cartesian in the sense of L 2.4.1.1. No existence of competing lifts is needed.

**Proof.** Write $E[K]$ for the vertical simplicial set of maps from the vertically constant simplicial set $K$ into $E$. In horizontal degree $n$ use the joins

$$
H_n=\Delta^n\ast\Delta^1,\qquad A_n=(\Delta^n\ast\{z\})\cup\Delta^1\subseteq H_n .
$$

Letters $y,z$ also denote the last two positions. Define a map of bisimplicial sets by

$$
E[H_n]_r\longrightarrow E[A_n]_r\times_{C[A_n]_{p r}} C[H_n]_{p r}.
$$

Subscripts fix the final edge and its degeneracies. The first block gives the simplicial operators. This is a vertical Reedy fibration. In the relative matching problem the prescribed subcomplex in $H_n$ is the union of $A_n$ and all faces omitting one of the first $n+1$ positions. Intersections are the corresponding smaller joins with the common final edge fixed, also when the first block becomes empty. Thus compatible data glue there. For $n=0$ use just $A_0$. Extension over a vertical horn with the given base simplex follows from the display axiom for $p$ by the pushout product of this inclusion with the horn.

Retain the whole first block and put

$$
H'_n=\Delta^n\cup\Delta^{\{n,y,z\}},\qquad A'_n=\Delta^n\cup\Delta^{\{n,z\}}\cup\Delta^{\{y,z\}} .
$$

Here a set of positions specifies a face. Restriction from $H_n$ to $H'_n$ on vertical spaces for either category is a trivial Kan fibration. Both restrict trivially to the same spine by Segal and gluing, and restriction is fibrant by the mono. Likewise for $A_n$ to $A'_n$, using the spine of the block ending at $z$ and gluing on $yz$. For either inclusion the **relative** restriction for $p$ is also trivial. It is a fibration by the mono test and its composite with the projection forgetting the larger base diagram is the absolute restriction for $E$. That projection is a pullback of the trivial restriction for $C$. Fixing the final edge is a pullback.

Keep $C[H_n]_{p r}$ throughout, and compare the displayed map with the version using the primed shapes upstairs over that full base. Both changes are trivial by the relative restrictions just proved. The primed comparison is a pullback of the degree zero outer triangle test on vertical spaces, with the diagram on $\Delta^n$ already given. The overlap is its last vertex, fixed in the horn. Hence the primed comparison is trivial. This proves column equivalence. The primed shapes need no simplicial functoriality. The original map is therefore Reedy trivial, and taking the row gives a trivial Kan fibration by the vertically constant mono test. Its row is exactly restriction from cones at $r$ to cones at $z$ with the specified base cone at $p r$, since the final edge was fixed throughout.

**Family consequence.** B's dual lift judgment gives a chosen edge for every base edge and target with the outer contraction. The cone lemma gives all required row lifts. Conversely when the row is cartesian, mark the cartesian edges. Cartesian §§1–2 prove triviality of the comparison from the full marked arrow object to base edges with targets, and of the outer comparison on marked horns. The row problems use the pushout product of a minimally marked parameter mono with the marked final vertex inclusion and last outer two-horn inclusion respectively. L 3.1.1.1, 3.1.1.6 and 3.1.2.3 supply the lifts. The marking is invariant and the comparisons are fibrations between complete objects, so detection by JT applies. This gives the uniform B data, including contractions. Thus in a cartesian family an edge satisfies B's dual test precisely when it is row cartesian. For a variable edge the predicate is factorization into the full marked object. The test implies membership on vertices and the converse is pullback of the uniform marked comparison.

**Change of base.** Let $k:C'\to C$ be any map of complete Segal spaces. In split tables a target $z$ above the end of $v$ in $C'$ lies above the end of $kv$ in $C$. Read the original chosen lift at $(kv,z)$, retaining $v$ as its new base coordinate. Each base triangle similarly fixes its entire extra coordinate. The remaining data are precisely the old filler data at its image. This proves the pullback formula for the contracted outer test, and the identical argument handles the relative inner test. Fiber locality substitutes with its contraction. Reversal gives B 5.2.14 including its computation on the given transport. Two changes read the original table at the composite, even when an edge becomes degenerate. The cone comparison itself pulls back by pairing a given new base cone with the old lift, valid for arbitrary simplicial bases as in L 2.4.1.3 and 2.4.2.3. On complete bases the new marks agree with inverse images by Cartesian §3, using cancellation through a pulled cartesian lift. There is no equation identifying a fresh lift choice with the pulled one.

## 4. The Chevalley comparison with its counit

For that display put

$$
W=C^I\times_C E,\qquad q:E^I\to W,\qquad h\mapsto(ph,h(1)).
$$

The pullback uses final evaluation. This $q$ is a display by power restriction. The alternative cartesian input is $q\dashv r$ with invertible counit. We prove equivalence of existence with the structured lift condition, specifying the use of the dual of B 5.2.6 in G 2.18.

Suppose $r$ chooses the lifts. Then $qr$ computes to the identity. For arbitrary $h:x\to x'$ and $w=(v,d)$ consider

$$
M_{E^I}(h,rw)\longrightarrow M_W(qh,w).
$$

The map applies $q$. Its fiber problem specifies a base square, left and right edges $h,rw$ and bottom edge $x'\to d$, with top edge $x\to rw(0)$ missing. Split along the diagonal $x\to d$. The half using $h$ and the bottom edge has trivial extension by the relative inner comparison. The half using that diagonal and $rw$ has trivial extension by the outer comparison. They glue with their common diagonal, also for every prescribed parameter side. Thus the displayed map is trivial in the joint context. Its inverse and homotopies give the adjunction with counit the image of the identity at $rw$, hence identity.

Conversely use the transpose of $q\dashv r$ in the displayed direction. It is homotopic to applying $q$ followed by the counit. Indeed evaluate both at $1_{rw}$ with $w$ fixed, compare by the unit law and extend with both ends by reversed evaluation in Applications §1. An invertible counit in $[W,W]$ gives a vertical path $qr=1_W$ by completeness. Lift this path starting at $r$ through $q^W$, a display. Its endpoint $r'$ satisfies $qr'=1_W$ strictly. Applying $q$ on homs into $r'w$ is an equivalence. At the old endpoint this holds since composition with the invertible counit is an equivalence by its inverse and the composition paths. Transport along the lifted path gives the result at the new endpoint. Explicitly the assertion for variable $t$ is that applying $q$ from $M_{E^I}(h,t)$ to $M_W(qh,qt)$ is an equivalence. This is a type over $h,t$. The map is fibrant by boundary restriction for $q$, hence trivial at the selected targets.

Take $h=1_x$. Given a base triangle, long lifted edge $k:x\to d$ and selected last edge $r'w$, complete the data downstairs to a square using a degenerate triangle on the other half, with bottom $pk$ and left identity. Specify bottom $k$ upstairs. The type of whole squares over these data is trivial by the hom comparison. Its restriction to the half containing the left and bottom edges has trivial target by relative inner filling, and is a fibration by restriction along the inclusion of that half together with the right edge. Thus this restriction is trivial by two out of three. Pull back along the degenerate half on $k$. The remaining half is precisely the required outer extension. This justifies fixing the diagonal. Contractibility of all squares alone would leave it variable. The argument is relative to the whole input context. Reversal gives the left adjoint right inverse formulation.
