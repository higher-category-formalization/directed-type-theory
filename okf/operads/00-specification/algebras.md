---
type: research-note
title: "Algebras, colimits and the transfer boundary"
---

[Infinity-operads & HA](../index.md) · [Infinity-operads and HA Ch. 2–4 specification (e6a937e507cedaf8)](index.md)

# Algebras, colimits and the transfer boundary

Use OP1 through OP4 and EN1 through EN4 unchanged. Proofs are A1 through A9 in papers 05 and 06.

**Tags for every clause. External choice** permits classical spaces, presentations and model replacements. There is no internal choice of coherent cones. **Vertex detection** uses K1 through K4, G1 and V1 through V4 on chains or relatively local reconstructions and the universal cone comparisons in A2 and A3. **Strict pullbacks** are absent. Use derived fibers with all paths and OP2 fibrations for strict categorical presentations. **Universe hierarchy / resizing** uses bottom-small sites and pointed base, nested strongly inaccessible bounds and the small standard $i$ for indexing totals and diagrams. Use a common level $l\ge i$ for targets including all operations and degrees, codes at $l+1$, working contexts at least there with collection room, classifier codes at $l+2$. Raise the common level for larger totals. No resizing. **Inert/active** includes empty tuples and operations. **Presentability** applies only in AL4, relative to $i$ with larger presentations allowed.

## AL1. Restriction

For an operad map $b:A\to P$ and OP2 fibration $t:D\to P$, take the category of inert-preserving functors over $P$ with all transformations over $P$. Equivalently take sections of $E=A\times_P D\to A$ universal on the inert mark. Restrict by precomposition, act on targets by postcomposition with operad maps, and evaluate at tuples by the product of color evaluations. Those evaluations jointly reflect equivalences. Let $A^u$ retain every edge of $A$ lying over an inert pointed map, including vertical unary arrows. Restriction along $A^u\to A$ is

$$
U:\mathrm{Alg}_{A/P}(D)\to\mathrm{Fun}_{P_1}(A_1,D_1)
$$

under the equivalence of A1, with subscript $1$ denoting colors and unary maps.

## AL2. Creation at colors

Given a $K$-diagram $H$ of algebras, assume the indicated color fiber limits or colimits exist. Form tuple cones by products. Write $[v,w]_\alpha$ for the space over $\alpha$ in $E$, and $c_x$ for the apex at $x$. Test every operation $\alpha:x\to y$ of $A$ from a tuple to a color, with every competitor over the opposite endpoint. For limits require the first comparison and for colimits the second.

$$
[w,c_y]_\alpha\simeq\lim_{k\in K}[w,H_y(k)]_\alpha,\qquad [c_x,z]_\alpha\simeq\lim_{k\in K^{\mathrm{op}}}[H_x(k),z]_\alpha.
$$

These are the exact respective comparisons against arbitrary incoming or outgoing edge data. Under the indicated test the universal cone exists in algebras and is detected at colors. It is created up to coherent equivalence and preserved by restriction. Inert transport acts by extraction and preserves the tuple cones. With full transport of $E$ the limit test is automatic and the colimit test is preservation of the given simultaneous tuple cocone by each operation. For sifted $K$ separate preservation suffices by finality of all finite diagonals, including zero. The simultaneous condition is necessary for uniform creation on the labeled corollas of A5 with all relevant fiber colimits. It need not be necessary for a single diagram. For $t$ fully cocartesian, evaluation of the corresponding EN1 colimit at a label $a:b x\to Y$ is colimiting exactly when $a_!$ preserves the tuple cocone. No arbitrary envelope base change is used.

## AL3. Free functor and split test

For an input $V$ to the free functor use its AL1 algebra on $A^u$. Apply EN3 along $A^u\to A$ over $P$. When the operadic cones exist at every color this gives a universal map from $V$ to the restriction, functorial on the admitting subcategory. For full $t$ the value at $y$ is the colimit of the transported tuples over $W_A(A^u)_y$ with EN3 continuation tests. The identity label gives the unit. Existence for every $V$ gives a left adjoint to $U$. One may instead apply EN3 over $A$ to the graph family, testing its own continuations.

For any $t$, simplicial diagrams split at each color have realizations created at colors and preserved by restriction. Thus $U$ and more generally restriction along a map essentially surjective on colors are monadic whenever they admit left adjoints. Use the endomorphism monad with the counit action. If $U$ has a left adjoint, collections have $K$-colimits and algebras have all realizations, algebras have $K$-colimits by A8. This last conclusion concerns existence.

## AL4. Size and interpretation

For full $E\to A$ with small $A$, accessible color fibers and accessible operations on products give accessible algebra and collection categories at some rank. Presentable color fibers with operations preserving small colimits separately give presentable categories, the monadic adjunction and creation of small limits and small sifted colimits. The corresponding small colimit existence and separate preservation assumptions alone suffice for the adjunction and all small algebra colimits. For a symmetric monoidal target over the pointed base, check separate preservation on the binary tensor. Uniform compactness and topos claims require separate hypotheses.

For transfer keep the graph, inert mark, active labels, actual cones, unit and comparison maps as semantic data. Use the archived split presentation, safety, substitution and realization requirements with reserve $h\ge\mathrm{max}(n+1,p)$ for full expression bound $n$ including levels and proof bound $p$. No new conversion, safety judgment or split operation is supplied by AL1 through AL4.
