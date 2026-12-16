---
type: research-note
title: "The classifier comparison from compact data"
---

[Presentability & HTT](../index.md) · [Unified synthesis, compact comparison and dependency guide](index.md) · Next → [integrated-examples](integrated-examples.md)

# The classifier comparison from compact data

This is the new deduction in the synthesis. Use the standing assumptions of 11, with the following tags for each result, including the examples. **External choice** permits classical small presentations, full replete replacements and the explicit analytic results K to T. No choice of classifying maps compatible on the nose is required. **Vertex detection** uses restricted Yoneda at a proved generation rank, M3 and T8 under their full hypotheses, and covariant representables for posets. **Strict pullbacks** are absent. Even the transition maps below use specified commutative squares. **Universe hierarchy / resizing** uses standard $i$, presentations at $i+1$, with $i+2$ for category codes and $i+3$ for coding their classifier as a type. No resizing. **Cardinal / accessibility rank** uses a common small infinite regular $\kappa$ of accessibility and pullback closure of the compact parts. For marked applications use the common bounds of 11, including the actual simplex resolutions.

## I1. A small diagram for the comparison

Let $F:X\to Y$ be a left exact small-colimit-preserving functor between topoi, preserving $\kappa$-compacts. Write $A,B$ for small presentations of the full parts of $\kappa$-compacts, $f:A\to B$ for the restriction with its identification. Suppress the full inclusions in formulas. Take the local class of all arrows. Use $B[b]$ for the slice of $B$ at $b$. Form the category $I_A$ of arrows $d\to a$ in $A$ and cartesian squares. Equivalently take the right fibration of $a\mapsto A[a]^{\simeq}$, using pullbacks in $A$. Indeed the space of lifts over $v:a\to a'$ with prescribed endpoints is the space of equivalences of the first domain with the pullback of the second over $a$, with projections. Pasting gives composition. The category is small up to presentation by the smallness of $A$ and its slices.

Then $I_A$ is $\kappa$-filtered. The comparison $c_F:F U_X\to U_Y$ at this rank is invertible if and only if for each $b$ in $B$ the following map of small spaces is an equivalence.

$$
\mathrm{colim}_{(d\to a)\in I_A}\mathrm{Map}_B(b,fa)\longrightarrow B[b]^{\simeq},\qquad (d\to a,u)\longmapsto (b\times_{fa}fd\to b).
$$

All terms in this test are determined by $A,B,f$ with their categorical structure. In particular the colimit is a space colimit. Testing surjectivity on objects would miss the identifications between different presentations and the automorphisms. One can also use a smaller jointly conservative set of target mapping probes among the compacts.

**Proof.** Over compact $a$, relative compactness of $d\to a$ implies compactness of $d$ by the identity test. The converse uses pullback closure. T6 identifies the compact nerve of $U_X$ with $a\mapsto A[a]^{\simeq}$, naturally including transport along every arrow. Thus $I_A$ is the elements category of this nerve, filtered by K3 and K5 at $\kappa$. In particular

$$
U_X\simeq\mathrm{colim}_{I_A}a,\qquad F U_X\simeq\mathrm{colim}_{I_A}fa .
$$

These are density cones, with the second obtained by continuity. The first leg at $d\to a$ classifies that arrow. By universality the pullbacks of $p_X$ to these legs also exhibit its domain as the colimit of $d$ in $X$. In particular there is a direct proof of class preservation here. Pull back $Fp_X$ to each $fa$. The result is $fd\to fa$ by left exactness, with compact domain. Every test from a compact object factors through a leg up to path by filteredness, so the pullback has compact domain by pullback closure in $Y$. Thus $Fp_X$ has the code $c_F$ of T7.

Applying $\mathrm{Map}_Y(b,-)$ to the second density cone gives exactly the source of the test by compactness of $b$. T6 identifies the target. The map is evaluation of $c_F$, since the pullback of $Fp_X$ on $u$ followed by the leg is precisely the displayed pullback. A cartesian square in $I_A$ is preserved by $f$, and pasting its image with the test cone gives the transition equivalence. These are the coherent maps obtained from the represented families, including higher cells. Testing all $b$ detects equivalence by K5, proving both directions.

The same test in degree $n$ uses strings $d_0\to\cdots\to d_n$ over $a$ with each $d_j$ compact. Take cartesian squares at **each** vertex for transitions over changes of $a$. The right fibration now has value $\mathrm{Fun}([n],A[a])^{\simeq}$ and is the elements of the compact nerve of $U_{X,n}$ by T6. The preceding proof applies verbatim with the componentwise pullback of the string and target $\mathrm{Fun}([n],B[b])^{\simeq}$. Simplicial operators restrict strings and commute with those pullbacks. Thus degreewise equivalence is tested without identifying an equivalence of object spaces with full faithfulness on noninvertible arrows.

For a composite $GF$ at this rank the diagram map $I_A\to I_B$ is application of $f$ to cartesian squares. At a leg the two successive classifying comparisons classify the arrow $GFd\to GFa$. Pasting includes its identification. Density gives the composite comparison $c_G\circ Gc_F$ on the whole object. Equivalently use the contractible fiber of codes with identification for $GFp_X$. This argument on strings of restrictions also supplies the higher comparisons. At a larger eligible rank use the class inclusions of T5 and T6. Their compatibility follows by classifying the same lower-rank image family at the upper rank, without asserting cofinality of the two elements categories.

## I2. Simplification by an adjoint

If $L\dashv F$, the test at $b$ reduces to

$$
A[Lb]^{\simeq}\longrightarrow B[b]^{\simeq},\qquad (d\to Lb)\longmapsto (b\times_{FLb}Fd\to b)
$$

along the unit $b\to FLb$. Indeed $Lb$ is compact since $F$ preserves the filtered colimits and $b$ is compact. Under adjunction a map $Lb\to U_X$ corresponds to the unit followed by its image. Apply I1 and T6. This proof also works for strings. More generally for a particular compact probe one needs only a representation of $\mathrm{Map}_Y(b,F-)$ by a compact object with its universal point. There is no need for a family left adjoint on the original base. For example, in the situation of P7, preservation of all limits by the marked transports suffices for pointwise limits and thus for a left adjoint to restriction by P6. Finite limits alone do not give that argument.

## I3. Exact criterion for a class of marked restrictions

Take small posets $P,Q$ with monotone idempotents $r,s$ satisfying $x\le rx$ and $y\le sy$. Mark the edges on which the corresponding endofunctor is constant. Let $v:Q\to P$ be monotone carrying marks into marks. Use constant fibers $\mathcal S_i$ and identity transports. Write $P',Q'$ for the fixed subposets and $w:Q'\to P'$ for $rv$ on fixed objects. Choose one small uncountable regular rank as in 11 for all four posets, also bounding the simplex resolutions of their principal upper sets. Then the degree-zero comparison for marked restriction is invertible **exactly** when for every $q\in Q'$ the map

$$
w_q:Q'_{\ge q}\longrightarrow P'_{\ge wq}
$$

is an order isomorphism. In this case every simplicial degree compares invertibly. The criterion does not require $w$ to be an equivalence of the whole bases.

**Proof.** Restriction to $P'$ has inverse precomposition by $r$. The comparison from each marked diagram to its extension after restriction is supplied by the natural transformation from the identity to $r$, which is inverted by every marked diagram since each component is marked. Restriction after extension is the identity. This proves equivalence including all transformations. Do the same for $Q$. Since $y\to sy$ is marked, $rv(y)=rv(sy)$, and the correspondence intertwines restriction with precomposition by $w$. Equivalences preserve the chosen small colimits and compactness in both directions, hence also relative compactness and the representing comparison by pullback. We can work on the fixed subposets.

In covariant diagrams on a poset the functor $h_q$ taking value a point on the upper set of $q$ and empty elsewhere represents evaluation at $q$. This follows by Yoneda or by extending a point along the unique arrows from $q$ with the coherent action of the diagram. It is compact since evaluation preserves all small colimits. These probes jointly detect equivalences. Evaluation after restriction is represented by $h_{wq}$, with universal map $h_q\to w^\ast h_{wq}$ given by the inclusion of supports. An object over $h_{wq}$ is exactly a diagram on that upper set, extended by the empty space elsewhere. There are no arrows from the support to its complement. All remaining maps from empty values and their compatibilities have contractible choices. This also follows by left Kan extension along the full inclusion, whose indexing category off the upper set is empty and on it has a terminal object. The compact domains correspond exactly to diagrams with compact values by M3, since the empty space is compact. The identical calculation applies at $q$.

Consequently I2 at $h_q$ is restriction along $w_q$ on cores of compact-valued diagrams. If $w_q$ is an isomorphism this is an equivalence, also for strings with arbitrary maps over the probe. For necessity, if a point $x$ of the target upper set is missed, the diagrams supported on the weak and strict upper sets of $x$ with point values there and empty elsewhere restrict identically. They are inequivalent at $x$. If $w_q(a)\le w_q(b)$ but $\neg(a\le b)$, the point diagram supported on the upper set of $a$ cannot be equivalent to any restriction. That would require a map from a contractible space to an empty one. All these diagrams have compact values. Thus equivalence forces surjectivity and order reflection, which with monotonicity imply an order isomorphism. This proves the exact test even for empty bases by the vacuous detection criterion.

In particular the inclusion of an upper set passes on every probe, though it can discard many objects. The criterion also permits several disjoint copies of the same upper set over a single target. It fails for restriction to a nonmaximal single point. The proof derives these outcomes on the actual classifier comparison, independent of the choice of its representative.
