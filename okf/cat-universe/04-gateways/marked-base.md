---
type: research-note
title: "Marked bases, relative classification and the Chevalley map"
---

[Cat_infty universe](../index.md) · [HTT Ch. 5–6 presentability and HA Ch. 2 Fin_* envelope gateways (G1–H6, O1–V4, S1–S4)](index.md) · Next → [fiberwise-colimits](fiberwise-colimits.md)

# Marked bases, relative classification and the Chevalley map

**Assumption tags for G1 through G5 and all subsidiary claims. External choice** uses classical spaces and small presentations, no choice of lifts. **Vertex detection** uses R2 through R6 and Y1, with the reductions proved below. **Strict pullbacks** are absent. All fibers retain the comparison path. **Universe hierarchy / resizing** uses bottom-small sites and finite tests, nested strongly inaccessible bounds, stage fibers at $i$, codes at $i+1$, contexts at $j\ge i+1$ and larger room for collections. No resizing. Work on simplicial spaces or with the full finite-poset sites of 08 containing every Boolean cube and having a least element in each object. Require relative locality in the ambient mode. Use $I=J_1$ or $D_1$.

## G1. Partial families and change of base

The input here is A1 of paper 16. G2 uses A2 through A4. We spell out the indexing because G3 uses a different construction from A2. Only G4 and the adjunction form of G5 require categorical bases.

Let $B$ be any base and $M\subseteq B_1$ a union of components containing identities. On an iso-inner $p:A\to B$ require Y1 eligibility at every start above $M$. Write $S_M$ for the full restriction of $B^I\times_B A$ on those starts, testing the base line at all vertices. Mark in $A_1$ exactly the universal edges above $M$, denoted by $L_p$. Then projection and source give

$$
C_p\times_{B^I\times_B A} S_M \simeq S_M .
$$

Indeed Y1 gives precisely this equivalence, with the outer triangle tested against **all** continuations. This also proves the converse and contractibility of the coherent lift operation. In particular no closure of $M$ is needed. The end evaluation gives transport on each marked edge with its source fiber as parameter. A vertical arrow maps by the square of lifts. On a marked composable pair in a categorical base whose composite is marked the two successive lifts give the lift of the composite, by composing precomposition equivalences. This calculation applies to every continuation and the identifications are those of the universal lifting problem.

A marked base map $b:(D,N)\to(B,M)$ sends $N$ into $M$. Pull back $p$ and use $N$ on the new base. The new mark is

$$
L_{b^*p}= (b^*A)_1\times_{A_1}L_p  \cap (b^*p)_1^*N .
$$

Here the first expression means the inverse image in the new edge space. Indeed old universal lifts remain universal and supply lifts over $N$. Any other universal lift there agrees by R1. The same reasoning with the displayed start equivalence gives generalized stability. Outside $N$ there is no claim of reflection. The unit for relative locality pulls back by L1, and the other family conditions pull back by their prescribed-base fibers. These comparisons compose coherently, since all use the pullback diagram and the unique universal answer. For $M=B_1$ the classifying map after substitution is precisely the composite by D1 and T1. In a pullback square the transport mate is consequently invertible. This does not assert a Kan extension formula for arbitrary squares.

Use over-base maps preserving $L$ and the full transformation categories of R5 on these maps. Preservation is stable under composition and the displayed pullbacks. Equivalences over the base automatically preserve in both directions. Restriction $T$ and reconstruction $R_B$ give inverse indexed equivalences with the corresponding partial families on $TB$ with the common ordinary mark. Indeed R2, L1 and relative locality compare iso-innerness as in R4. The fixed-base-line proof of Y1 compares the entire start problem. The slice adjunction compares plain mapping categories in each degree, and the common ordinary test cuts out the same full restriction. No assertion about powering a nonlocal base is needed.

## G2. What marked transfer computes

In the notation of A2, the moving object over $B$ is $H\times_{\Pi_j j^*H}\Pi_j P$. The right factor compares the restricted codes. The pullback compares their evaluation with the plain action on the entire base. The same formula with vertical powers on the marked restriction computes the transformation degrees. For an interval of starts A3 gives the following distinct test, simplified by A4 when its square implication holds.

For a partial source and target over $(B,M)$ use Transfer M with domain the source over $B$ and observer into the target as in Z2. On $Z\to B$ the moving tests pair edges of $Z$ with $L_p$ over $B_1$. By G1 this is precisely preservation after using the inverse image mark on $Z$. The fixed tests here see only vertical equivalences. At a point root instead, fixed parameter testing gives the full preserving mapping category by the R5 formula and density. Moving also requires the parameter transformations to be equivalences. Pairing with identities forces this, and conversely the mixed triangle factors through a vertical equivalence and a marked edge. Precomposition with the former is invertible on every continuation by R1. The diagonal lies over the same marked edge. Pointwise detection follows by the simplex and inverse-law argument of R6 for the iso-inner target. Z5 compares the plain problems and the actual passing subobjects, including any additional boundary with its paths.

For the lift problem over $S_M$ take the full interval test with observer into $A$ marked by $L_p$. Fixed passage is the equivalence of G1. Moving passage on a parameter $K$ additionally requires the source map to carry parameter edges into $L_p$ and the projected square of each edge of $K$ times $I$ to have **every** side and diagonal in $M$. Necessity follows by evaluation. For sufficiency the two time edges and the initial parameter side are universal. The triangle through that side gives a universal diagonal, then cancellation gives the final side. In a raw base do this inside the pulled square, whose total is complete Segal by R2. Every base edge in the square is marked by hypothesis, so G1 identifies universality there with the original mark. Composition and cancellation follow by composing precomposition maps in this square. The three monotone interval endomaps give exactly the two parameter sides and the diagonal. This proves the test without assuming that a marked line of lines has marked transverse edges.

## G3. Relative codes on a marked base

On chains form $P_i(B,M)\to B$ with fiber at $\sigma:J_m\to B$ the core of the $i$-small partial families on $(J_m,\sigma^*M)$. Use pullback for restriction including paths of labels. Over each label this is a union of components in the ordinary universe by invariance, hence bounded at $i+1$ by I2. The total has the working bound. For $d:D\to B$ one has

$$
\mathrm{Map}_B(D,P_i(B,M))\simeq \mathrm{Part}_i(D,d^*M)^{\simeq}.
$$

To prove this resolve $D$ by its simplices. Slice descent as in I1 reconstructs the underlying small arrow, and R2 detects iso-innerness. For a marked edge of $D$ and source, take the universal lift on that edge simplex. For each base triangle with this first edge the given partial family on the triangle supplies a universal lift there. Its restriction agrees on the edge by uniqueness. Thus the first lift passes each original triangle test and Y1 applies. Necessity is G1. This proves the formula by taking cores. Preserving maps also descend since after this object test they are detected on marked edge simplices by G1. The universal family is the decoding of identity, equivalently evaluation at the identity simplex as in I2. The construction commutes with induced markings by the formula. Shrinking a marking gives the forgetful comparison. In ambient mode use $R_B$ of the chain code with L1 and G1.

The classifier D1 maps monomorphically into these relative codes over $B$ by forgetting the extra lift conditions, meaning $B\times\mathrm{Cat}'_i\to P_i(B,M)$ on chains. It is the exact locus where Y2 holds for **all** edges, by Y2 and invariance of equivalences. This is a core assertion. A preserving partial map there need only respect $M$. The relative code need not satisfy a relative spine equivalence. Over $J_2$ marked only by identities take one object at each vertex, no arrows on the two consecutive pairs, and either zero or one arrow on the long pair. The two poset nerves pass and agree on the spine but are inequivalent over the triangle.

There are two distinct restrictions in this calculation. A map of tests over $B$ uses the marking induced from $B$. If $N$ is smaller on $D$, the map from the pulled code to $P_i(D,N)$ forgets conditions. On decoding it retains the underlying arrow and intersects the mark as in G1. For maps between the resulting families, A2 then computes the answer using the plain map on the entire test and the classifier arrow on $D[N]$. It does not suffice to give only that classifier arrow. For a direct code on the entire test the Y2 criterion must hold in the family there, including comparison on triangles. Equivalently it must hold on every simplex restriction, by R3. In particular the locus in the preceding paragraph is a subobject of codes, not generally a full restriction on vertices.

## G4. Chevalley criterion with competitors

Now take a complete Segal base on chains. The total of an iso-inner family here is complete Segal. Relative spines give Segalness. For completeness take equivalences over base equivalences. By completeness of the base the latter deform to identities. At identity the equivalence test is exactly vertical. Indeed inverse data project to the contractible inverse data of the identity, and the fiber over the degenerate data is the vertical inverse test. Thus vertical completeness gives completeness by summation. All full restrictions below are complete.

Let $H_M$ be the full subcategory of $A^I$ on edges over $M$, and let $r:H_M\to S_M$ be projection and source. Then partial cocartesianness is equivalent to a left adjoint $\lambda$ to $r$ with invertible unit. More precisely for $e$ in $H_M$, universality is equivalent to invertibility for every $g$ in $H_M$ of

$$
\mathrm{Map}_{H_M}(e,g)\longrightarrow \mathrm{Map}_{S_M}(re,rg).
$$

Given a projected square and its source leg, the missing target leg with the diagonal comparison is the fiber of precomposition by $e$ over the composite through $g$, by R2. The fixed base square includes its two triangles. Hence universality suffices. Conversely test $g$ the identity of any object $z$. Take any base triangle beginning at $pe$ and turn it into a square by adjoining the identity at the last vertex. Varying the source leg over every arrow to $z$ above the diagonal gives exactly all fibers of the precomposition in Y1. The two marked rows are $pe$ and an identity. Thus the test includes unmarked continuations.

Under G1, inversion of projection on the full universal subcategory followed by inclusion gives $\lambda$. The displayed equivalence is natural by application of $r$, hence is the adjunction with the indicated unit. Conversely adjunction and the unit make the display invertible for $e=\lambda s$, giving existence at every start up to its specified identification. This argument also gives the relative version against all targets of $A^I$, using the unrestricted start category on the right. For noncategorical bases use G1, without asserting an adjunction of categories there.

## G5. Functors and the mate

For the adjunction calculation take both bases complete Segal, both families iso-inner with the G1 lifts, and a commuting square with its comparison path. The base map must preserve the specified mark. There is no such premise on the total map. Pullback comparisons on a marked subdomain are tested only on that subdomain.

Given a square of partial families $p,q$ over a marked map $b$ with total map $F$, let $F_S,F_H$ be its induced functors. The mate

$$
\lambda_q F_S\longrightarrow F_H\lambda_p
$$

is adjoint to the composite of the unit identification for $p$ with the comparison of projections, in the direction $F_S\to r_q F_H\lambda_p$. Its source leg and projected square are identities up to those paths. The target leg at $(u,x)$ is the factor of $F$ of the lift through the new lift,

$$
(bu)_! F x\longrightarrow F(u_! x).
$$

This follows by taking the square fiber in G4. The mate is invertible exactly when all these legs are, by R2 and pointwise inversion. That is exactly preservation by R1 uniqueness and invariance under vertical equivalence. For arbitrary bases the same factor and law exist coherently by the repeated-end construction of Z2 on $S_M$, with no categorical adjunction assumed. The laws for pasted squares follow by composing the factorizations. Each resulting factor with its full triangle is the same universal answer up to contractible choice on the parameter of composable data. This is the Chevalley and transport comparison used below.
