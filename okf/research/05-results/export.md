---
type: research-note
title: "When a comparison survives passage to analytic diagrams"
---

[Research](../index.md) · [Soundness and analytic export](index.md)

# When a comparison survives passage to analytic diagrams

This appendix supplies the integration argument. The added result is a test in both directions on the same family map, followed by a comparison of the two constructions of extensions. The general calculus needs only the first test when a theorem is to be exported. Neither construction of extensions uses their agreement.

## 1. A test on a whole comparison

Use Soundness §1, with $R$ the row of vertical degree zero. Write CSS for the complete Segal space model structure. Let $T$ be complete Segal, let $H,H'$ be CSS fibrations over it and let $a:H\to H'$ be a map over $T$. Take a size containing the three totals and allow tests of that size. The following conditions are equivalent.

1. There is a term witnessing $\mathrm{isEquiv}(a)$ over $T$.
2. For every simplicial set $X$ over $RT$, the map

$$
\mathrm{Fun}_{RT}(X,RH)\longrightarrow\mathrm{Fun}_{RT}(X,RH')
$$

given by $Ra$ is a categorical equivalence. The objects on both sides are the strict fibers of restriction to the given structural map.
3. On isomorphism classes, this map is surjective for $X=RH'$ and injective for $X=RH$ with their projections.

For the forward implication Soundness §4 gives column equivalence. Both totals are complete, so $Ra$ is a categorical equivalence between fibrant objects of the Joyal slice by Joyal and Tierney 4.1, 4.11. At a fixed $x:X\to RT$ the displayed operation on a slice object is right adjoint to sending $Z$ to $Z\times X$ over $x$. This left adjoint preserves cofibrations and trivial cofibrations by the cartesian axiom, Joyal and Tierney 1.9. Thus the right adjoint preserves equivalences between fibrant objects. Concretely factor the graph into the product in the slice by a trivial cofibration followed by a fibration. Both projections from the middle object are trivial fibrations by two out of three and fibrancy. The right adjoint preserves those, hence preserves the comparison by the common section argument. This proves 2, which implies 3. Here the section of the first projection is the graph factor's first map, and its composite with the second projection is the original map.

For the reverse use the target identity to find $b$ with $(Ra)b$ isomorphic to identity. Apply injectivity to $b(Ra)$ and identity. The two isomorphisms live in the actual mapping fibers. Relative §4 lifts $b$ and the isomorphisms with the other map fixed at $a$. For clarity the comparison for maps is restriction from the complete object of maps over $T$, a fiber of a power fibration. Relative §2 makes this restriction trivial by extending the total vertical degeneracies relative to a parameter mono. Lift the inverse edges with both endpoints fixed. Lift their bi-invertible shapes relative to those edges. Completeness contracts each such shape to a constant with its source fixed, supplying vertical homotopies in the fibers. Thus $a$ is a column equivalence, giving 1. This is the detection argument of Transfer §1. Only 3 uses the size of the two totals as a lower bound on the allowed tests.

For displays obtained by pulling back the endpoint fibration of a complete category, the simplicial set of sections on the row over $X$ identifies with an arrow fiber of a functor quasicategory, by interchange of product coordinates. Such spaces are Kan by Kerodon 4.6.1.10. Categorical equivalence here is ordinary weak equivalence of spaces by Joyal and Tierney 1.15, since the classical structure is a localization and both objects are Kan. A map formed by applying a functor and then composing with a specified cell uses a family of triangles. Restriction to rows preserves the two short edges and the family. Any other choice of triangles in the target power has homotopic diagonals on the **entire** space of inputs. Lift along the product of that space with the two-end inclusion into the interval against the trivial inner restriction, keeping both short edges fixed. The same argument treats precomposition. Hence this test concerns the specified action, and applies to the transpose in Recovery §5, the strict projection in §6 and the comparison in Choices §4 on closed complete inputs. It also applies in each strict complete fiber after flat change. It says nothing about sending the whole flat base to a complete category.

## 2. Identifying the limit test

Let $J,C$ be small complete Segal spaces, $F:J\to C$, $z$ a vertex and $\lambda:\mathrm{const}\,z\to F$ a cone. Its terminality in Comma §5 is equivalent to the analytic limit property of its image on $RJ$ in $RC$, in the sense of Kerodon 7.1.1.1.

Indeed test each vertex $c$ separately. The comparison from arrows $c\to z$ to arrows $\mathrm{const}\,c\to F$ is induced by the constant functor and composition with $\lambda$. Its two objects are fibers of CSS endpoint fibrations. They are complete, since $C^J$ is complete by the power axiom. Their vertical spaces in horizontal degree zero are the ones used in Comma §2. For each of these objects its row is a Kan complex by the arrow fiber calculation. To see directly why the degree-zero test suffices, each is also a left display over a point. For the corresponding underobject the initial lift comparison is trivial by Sections §2. Pull back along the fixed target. Hence all columns project trivially to degree zero, by Soundness §6. Thus equivalence of the vertical spaces is equivalent to column equivalence. By Joyal and Tierney 4.11 on complete objects this is equivalent to categorical equivalence on rows.

The remaining map $R(C^J)\to (RC)^{RJ}$ is a trivial Kan fibration by Relative §2 applied to $J$ over a point and the constant value $C$. Its map of arrow fibers at the specified ends is also trivial. A lifting problem against a mono transposes to one against its pushout product with the inclusion of the two endpoints, still monic. Evaluation commutes with constants, and the triangle comparison of §1 identifies the composite with composition by the restricted cone. Two out of three proves the assertion, since the vertices $c$ are exactly those of $RC$. Conversely given an analytic cone at those ends one can lift it with both ends prescribed by the same trivial fibration. Thus the existence conditions agree too, including when $J$ is empty. This proof does not assume restriction preserves arbitrary limits.

## 3. Common extent and agreement of the two Kan constructions

Take closed complete $A,B,C$ small at $i<h$, $u:A\to B$. Write $D=C^A$, $L=C^B$, $r:L\to D$ for restriction. Use $D_0=(RC)^{RA}$ and $L_0=(RC)^{RB}$ with restriction $r_0$. Put $d:RD\to D_0$ and $l:RL\to L_0$. These are trivial Kan fibrations and $d(Rr)=r_0l$ by evaluation. Write $i_M:M\to D$ for the eligible part in Comma §4, and $i_0:M_0\to D_0$ for the analytic one in Assembly.

The arrow comma $J_b$ is complete by pullback of the endpoint fibration. Its row is exactly the simplicial arrow comma since $R$ preserves limits and takes power by the horizontal interval to power by the simplex. The projections and the comma cell restrict to the indicated ones. Section 2 applied to $F p_b$ shows that $F$ belongs to $M$ exactly when $dF$ belongs to $M_0$. Both restrictions are full, so $m:RM\to M_0$ is the pullback of $d$ and is trivial. This proves agreement of the two eligible domains used in Comma and Transfer, without identifying the two categories of space codes.

For the output $K,e$ of Comma §4, choose a section $s$ of $m$. Use

$$
k=l(RK)s,\qquad e_0=d(Re)s:r_0k\to i_0 .
$$

At any vertex the pasted cone is the restriction of the internal paste up to the triangle comparison, hence limiting by §2. Given **any** simplicial set $X$ of the test size, $P:X\to M_0$ and $G:X\to L_0$, lift $G$ along $l$ and use $sP$ for the other variable. Apply §1 to the comparison on $L\times M$ of Comma §4. Both displays are CSS fibrations by endpoint restriction and pullback. Project the two resulting arrow fibers along $l$ and $d$. These projections are trivial, since exponentiation by $X$ preserves trivial fibrations and the fixed-end argument of §2 applies. The square commutes up to the triangle homotopy with the bottom map

$$
\mathrm{Map}(G,kP)\longrightarrow\mathrm{Map}(r_0G,i_0P),\qquad a\longmapsto(e_0P)\circ r_0(a).
$$

Thus this map is an equivalence. No lift of $X$ to an internal category is required. In particular the small quasicategory tests of Assembly are recovered. Conversely Transfer §§2–3 lift the analytic answer and its exact row endpoints to the same internal domain, with an internal hom comparison by §1.

Compare $k,e_0$ with any answer $k',e'$ of Assembly. At $X=M_0,P=1,G=k$ take the homotopy preimage of $e_0$ under the comparison for $k',e'$. This space is contractible and gives $w:k\to k'$ with $e'\circ r_0(w)$ connected to $e_0$. Reversing roles gives an inverse in the homotopy category by injectivity on components applied to the composites. Thus the agreement is by an equivalence with a path on the counit, including on every restricted family. The same argument internally compares a lifted answer with the given one using Comma §4 on $M$. It neither makes fresh choices equal by conversion nor requires identifying arbitrary higher triangle data.

One can also compare on **all** of $RM$ before choosing $s$. For $X\to RM$ use that map directly in §1 in place of $sP$, lifting only the competitor along $l$. The projected pair $l(RK),d(Re)$ therefore satisfies the same comparison over $m$. At $X=RM$ compare it with $k'm,e'm$ by the two preimages above. This avoids any strict equation $sm=1$.

Here the analytic proof can use the two enlargements in Analytic model, taking the outer metatheory for the last when necessary. Its comparison with the cylinder definition is the independent Comparison argument. Sections §§1–3 and Cartesian supply the required input presentations for small quasicategories via core powers. The common-scope result gives no equivalence between the two general foundations.
