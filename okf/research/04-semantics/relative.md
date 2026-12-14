---
type: research-note
title: "Computing dependent sections on the first row"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [sections](sections.md)

# Computing dependent sections on the first row

This paper argument uses the conventions of displays §§1–4. Write $R$ for the row of vertical degree zero, $D$ for vertical constants, and CSS for the complete Segal space model structure. Use ordinary small objects at any of the chosen levels. A CSS fibration means a fibration in that model structure, even over a nonfibrant object. It is a vertical Reedy fibration by localization. The following argument computes the **specified restriction** of an ordinary dependent product. It imposes separate conditions on the domain and codomain. In particular it does not contradict sections §2.

## 1. Relative cells

Suppose $X\to T$ is a CSS fibration. For any simplicial $K\to RT$ put $N_K=DK\times_T X$. Write $dN=DRN$ as a subobject of $N$ by total vertical degeneracy. For every mono $L\subseteq K$ the inclusion

$$
N_L\cup dN_K\longrightarrow N_K
$$

is a CSS trivial cofibration.

Indeed $N$ as a functor of $K$ over $RT$ preserves colimits and monos by degreewise calculation, and so does $dN$. The inverse image of $dN_K$ in $N_L$ is $dN_L$, since the simplicial coordinate is already vertically constant and degeneracy has vertex retractions. For a simplex $s:\Delta^n\to RT$, $D\Delta^n$ is complete Segal. It equals the core-power presentation of the nerve of the ordinal since a natural isomorphism of diagrams in a poset is identity. Thus $N_s$ is complete Segal by pullback of the CSS fibration. For any complete Segal $C$, $dC\to C$ is a CSS equivalence by the counit in Joyal and Tierney 4.7, 4.11, since all simplicial sets are cofibrant. It is monic.

Prove the relative assertion first for the boundary of a simplex by induction on dimension. By the lower dimensional statements, attaching the cells of the boundary starting at the empty set gives $dN_{\partial\Delta^n}\to N_{\partial\Delta^n}$ trivial, including the empty case. Push this last map out along the inclusion into $dN_s$. The result followed by the desired relative inclusion is $dN_s\to N_s$, so two out of three proves the step. Here and below use the structural maps into $RT$ even on degenerate faces. More explicitly, when attaching a simplex to a subcomplex $H$ of the final $K$, the stage $N_H\cup dN_K$ advances by pushing out the relative inclusion for that simplex. Its boundary maps to $N_H$, its degenerate part to $dN_K$. In each bidegree the new elements are exactly the pairs on the new simplex outside its boundary with second coordinate outside the degenerate part. The characteristic map identifies none of these because a simplex outside the boundary is a surjection to the indexing ordinal and the new nondegenerate simplex has unique degeneracy expressions. This also proves the claim with simultaneous attachments and noninjective boundary maps. Unions at limit stages are colimits. Closure of trivial cofibrations under these operations proves both the induction used above and the result starting at any $L$.

## 2. Sections with varying boundary

Let $A\subseteq X$ also be a CSS fibration over $T$ (the empty object is allowed). Give $q:Y\to X$ a CSS fibration and a section $a$ on $A$. Write $S\to T$ for the object of sections on $X$ with that boundary, and $S_0\to RT$ for simplicial sections of $Rq$ on $RX$ with boundary $Ra$. Thus a $K$-point over $RT$ on the latter side is an actual map $K\times_{RT} RX\to RY$ over $RX$ extending the prescribed restriction. Then

$$
c:RS\longrightarrow S_0
$$

obtained by restricting evaluation is a trivial Kan fibration, with no fibrancy hypothesis on $T$ or $S_0$.

For a mono $L\to K$ over $RT$ the data prescribe a map to $Y$ on

$$
N_L\cup dN_K\cup (DK\times_T A).
$$

On $dN_K$ use adjunction. Pairwise intersections are the restrictions on $L$, on the boundary there and on its degenerate part, since total degeneracy in a subobject is detected in the larger object by taking a vertex and degenerating again. Thus these maps glue over $X$. The inclusion from the first two pieces to the union is a pushout of §1 applied to $A$. The inclusion of the first two into $N_K$ is trivial by §1 for $X$. Two out of three and monicity make the final inclusion trivial, so $q$ gives the desired extension. Lifting against all monos proves the result. A square without a specified map to $RT$ inherits it from its bottom map.

For display formation alone it suffices that $X,A$ over $T$ and $q$ be Reedy fibrations. Indeed, for any vertical Reedy trivial cofibration $M\to N$ over $T$ the inclusion

$$
(M\times_T X)\cup (N\times_T A)\longrightarrow N\times_T X
$$

is trivial. First push out the pullback of $M\to N$ along $A\to T$, then use two out of three with the pullback along $X\to T$. Right properness applies to both. Thus $S$ is a display by adjunction. This proves formation for varying inclusions between displays. Closure for arbitrary inclusions into displays would require another argument. For trivial $q$, testing all monos proves triviality of $S\to T$. The hypotheses and comparisons commute with arbitrary base substitution by pullback, since the representing maps preserve evaluation, and $R$ preserves limits. Composition follows from the same characterization. Strict table versions are specified in language §2.

## 3. Two restrictions on maps

Give $X$ a set of marked horizontal edges (bidegree $(1,0)$) including identities and invariant under paths in the vertical column $X_{1,*}$. Give $Y$ such a set too. Invariance means a union of path components, allowing zigzags. Pull marks back by inverse image. With or without the boundary, define the following two subobjects of $S$. A map $Z\to S$ over $T$ has evaluation $u:Z\times_T X\to Y$.

* For $S_f$ require that for every vertex $z$ of $Z$ and marked edge $e$ of $X$ above its constant base edge, $u(1_z,e)$ is marked.
* For $S_m$ require that for **every** horizontal edge $v$ of $Z$ and marked edge $e$ above the image of $v$, $u(v,e)$ is marked.

These tests represent subobjects. Apply them to each representable over $S$, retaining just the passing simplices. Restrictions preserve the test. Conversely each tested vertex or edge of $Z$ itself comes from a representable, so factorization is equivalent to the tests. For $S_f$ only vertices of the representing simplex matter, including all vertical vertices. For $S_m$ one must also test horizontal edges, including degeneracies. The same definitions apply to $S_0$ on simplicial parameters. In either case the square of restrictions into $c$ is a pullback. Indeed over $DK$ all tested pairs already lie in the first row and are evaluated by $c$. Therefore both restricted comparisons are trivial Kan fibrations. This last fact needs no invariance condition.

Both restrictions are displays under the Reedy hypotheses of §2. To lift against a Reedy trivial cofibration $M\to N$, lift into $S$ first. Every vertex of $N_{0,*}$ can be connected to one from $M_{0,*}$ by vertical edges. For $S_f$ take horizontal degeneracies of that zigzag. For $S_m$ directly connect any vertex of $N_{1,*}$ to one from $M_{1,*}$ using the column equivalence. Along the image zigzag in $T_{1,*}$ transport the given marked $X$-edge starting at the tested end. This uses both one-horn lifts for the Kan fibration $X_{1,*}\to T_{1,*}$, obtained by testing the display against horizontal representable times vertical horn inclusions. Transported edges stay marked. Evaluation takes the paired zigzag into $Y_{1,*}$, where invariance propagates marking from the prescribed end. This proves the factorization. All tests commute with pullback along $T'\to T$ using inverse image markings on the data, because a test edge paired with the parameter has its new base coordinate fixed. For $Y$ pulled over the new $X$ use inverse image from $Y$ as well.

Explicitly, under the CSS assumptions of §2, for $j=f,m$ the square is

$$
\begin{matrix}
RS_j &\longrightarrow& RS\\
\downarrow c_j &&\downarrow c\\
S_{0,j}&\longrightarrow&S_0 .
\end{matrix}
$$

A pair in the pullback at $K$ consists of the unrestricted lift over $DK$ and its specified passing row. Each vertex or horizontal edge of $DK$ is precisely one of $K$. Pairing with $X$ uses respectively the vertices or edges of $RX$, and the marks in $Y$ are precisely the row marks. Hence the unique lift into the subobject is the given lift itself with its verified test. The boundary is unchanged. This proves the pullback naturally for every $K$. Given a mono lifting problem for $c_j$, forget to $c$ and pair its filler with the bottom map. This proves triviality of the **comparison**, independently of whether the restricted simplicial sections exist over every parameter. Triviality of $S_j\to T$ itself is a different judgment governed, for trivial $q$, by language §2.

When $T$ is terminal, $S_{0,f}$ is the full simplicial subset of sections on the preserving vertices. $S_{0,m}$ imposes an additional condition on transformations. For $X$ a point and $Y$ the walking arrow marked only on identities, the former row contains the nonidentity transformation and the latter does not. Even over varying $T$ a simplex in the first version has the entire map on the pullback over that simplex, with the preservation test applied in each vertex fiber. It need not carry every marked edge over a moving parameter to a marked edge. This distinction also applies to a section over $T$ itself.

## 4. Application to adjunction data

For CSS fibrations $X,Y$ over a complete Segal space $T$, let $H(X,Y)$ be the object of maps over $T$, formed by taking the fiber of $Y^X\to T^X$ at the projection. It is complete Segal by the cartesian axiom. Apply §2 with **terminal** parameter, domain $X$ and target $X\times_T Y$ over $X$. Thus

$$
R H(X,Y)\longrightarrow \mathrm{Fun}_{RT}(RX,RY)
$$

is a trivial fibration, compatible with identities and composition by evaluation. The target is the fiber of the corresponding power map on simplicial sets.

Suppose the row maps in both directions are given with inverse isomorphisms of their composites to identities in the homotopy categories of those fibers. Lift the maps to vertices. In each endomorphism object lift the isomorphism represented by an edge with the prescribed endpoints, using the above trivial fibration. In fact the lifted edge can be equipped with the two triangles of a bi-invertible arrow. In the target choose the triangles by the last and first horn tests over a point for equivalences, with diagonal identities. Lift the entire free bi-invertible shape relative to its middle edge by the same trivial fibration. This gives a horizontal diagram by adjunction. For a complete Segal space $H$ such a diagram gives a **vertical** path between its vertices. Indeed restriction at the first vertex from $H$ powered by that shape is trivial (S A.25). Connect the constant diagram there to the given diagram in that fiber using the two vertical ends, then evaluate at the second vertex. Thus both composites have vertical inverse homotopies with strict projection to the base. The construction retains the chosen row maps. It does not prescribe a comparison of the vertical paths with the original isomorphism representatives.

For $A,B$ complete Segal, $f:A\to B$ and $u:B\to A$, take $T=A\times B$ and the two families of arrows from $fa$ to $b$ and from $a$ to $ub$. They are CSS fibrations by endpoint restriction. Their rows are exactly the arrow comma models. If $Rf$ is left adjoint to $Ru$ in the quasicategory homotopy 2-category, Q 4.4.2 gives the required fibered equivalence, with the interpretation in Q 3.4.13 (reverse one of the two isomorphisms if necessary). The construction gives uniform transposes and both inverse homotopies. Conversely sections §4 gives the adjunction. Hence **existence** is equivalent in this complete setting. An equivalence of spaces of structured choices would require further comparison, especially for the two independent inverse homotopies.
