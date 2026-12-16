---
type: research-note
title: "Shared cocartesian fibration, marked cocartesian edge and T -| E reflection interface"
---

[Cat_infty universe](../index.md) · [Cat_infty universe specification (d0a4379b7c9c3d7f)](index.md) · Next → [classifier](classifier.md)

# Shared cocartesian fibration, marked cocartesian edge and T -| E reflection interface

This is the semantic interface of L1–L4, R1–R7 and N1–N4. Frozen Phase III C1 is unchanged.

**Tags on each clause. External choice** uses classical spaces and small presentations, no internal choice or choice of lifts. **Vertex detection** uses only the reductions stated here. **Strict pullbacks** are absent, including for marks. **Universe hierarchy / resizing** uses bottom-small sites, nested strongly inaccessible heights, stage fibers at $i$, classifiers at $i+1$, working contexts at $j\ge i+1$ with collection room above, no resizing.

## Sites and tests

Use space presheaves on a small full site of finite posets with least elements, containing every Boolean cube with all monotone maps, and on nonempty finite ordinals. Use $D(B)$ and $NB$ for the discrete presheaves of maps into $B$ in the two modes. Write $F_n=D_n=D([n])$ or $F_n=J_n=N[n]$, and $I=F_1$. Take

$$
(TX)_n=\mathrm{Map}(D_n,X),\qquad (EQ)(B)=\mathrm{Map}(NB,Q),\qquad R_XQ=X\times_{ETX}EQ.
$$

An inner map $p:Y\to X$ has invertible lift restriction from $F_2$ to the two consecutive edges for every prescribed base triangle with all parameters. Require in addition vertical completeness for an iso-inner map. Over every $K\to X$ the simplicial space of lifts on $K\times F_n$ constant in the base along $F_n$ is complete Segal. Completeness tests degeneracy into the equivalences with separate left and right inverse laws.

Let $C_p\subseteq Y^I$ consist of edges for which lift restriction from the triangle to edges $01,02$ is invertible with first edge fixed, for all base triangles and after every parameter substitution. The **weak** condition is iso-innerness and invertibility of

$$
C_p\longrightarrow X^I\times_X Y
$$

by projection and source. This is the cocartesian condition on chains. In the ambient mode require also internal simpliciality, meaning extension of sections equivalently across the union of the two comparisons of any two bits in any context over $X$. By L2 this is equivalent to the relative unit $Y\to R_XTY$ being invertible. Use this joint condition for ambient $\mathrm{Cocart}_i(X)$, with relative size as above. Ordinary vertex fibers alone do not enforce internal simpliciality in general.

## Output

For cocartesian families the universal edge subobject reindexes by pullback along the map of edge objects. The ordinary mark is its space at the point, a union of components containing identities. On chains it suffices to check the ordinary outer test and existence at every ordinary start after the relative spine and vertical completeness tests. Generalized universality is detected on vertex components on chains and in reconstructed families. Chain cocartesianness is detected by the pullbacks to all simplices. For a cocartesian family the ordinary mark can be read on each edge pullback.

Use preserving functors as maps. The mapping category is the full complete Segal subspace of the simplicial space of maps over $X$ from $Y\times F_n$ to the target on those vertices preserving $C_p$. Its space at zero supplies the mapping space of the underlying category. Restriction and $R_X$ give inverse indexed equivalences on the categorical families over every base, also on these mapping categories. On weak families they give a reflection, with the same mapping comparison into reconstructed targets. Automatic locality even for inner maps holds on lattice sites. On any other allowed site weak families can fail relative locality even with local categorical vertex fibers over a local categorical base. Tininess is not used.

For any ambient parameter $K$, maps into a reconstructed target with preservation at the vertices of $K$ correspond to maps from $TK$ to the chain mapping category. Requiring preservation on all pairs of a parameter edge and a universal edge selects diagrams taking parameter edges to equivalences. This stronger requirement must be imposed separately for moving observations. Marking only universal input edges does not imply a safety test on all edges. This interface grants no split computation, syntax rule, or straightening equivalence of diagrams.
