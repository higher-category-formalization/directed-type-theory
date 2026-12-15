---
type: research-note
title: "Chain reflection and small families of spaces"
---

[Tiny intervals](../index.md) · [Stratified space-valued models and directed gluing (L–W)](index.md) · Next → [stratified-classifiers](stratified-classifiers.md)

# Chain reflection and small families of spaces

This paper and its two continuations give a derived model. Types over a base are objects of its slice infinity-category. Terms are sections, identity types use diagonals, products along maps are right adjoints to base change, and equivalences use the maximal subgroupoids of the slices. All diagrams, limits, fibers, sections and mapping spaces below are derived. In particular a contractible lifting space includes the paths specifying the boundary.

**Tags for every assertion in L through O.** External choice — classical metatheory with choice and a tower of Grothendieck universes, no selection of fillers. Vertex detection — none assumed. Strict pullbacks — none assumed. Universe hierarchy / resizing — no resizing. The tower has strongly inaccessible bounds $\kappa_i$ and room above any finite construction. Sites are in level zero. A space is small at $i$ when equivalent to one presented at $i$. Use a working level $j\ge i+1$ for bases and a further level for their categories. Relative smallness at $i$ means small homotopy fibers at every stage and point. All claims with a fixed smallness bound hold at any such working level.

## L. The two directions

Write $Q$ for the ordinary full category on the finite posets $B_q=[1]^q$ with all monotone maps, and $\Delta$ for the category of nonempty finite ordinals. Write $C,P$ for their respective categories of space-valued presheaves. A simplicial index is a directed test. The spaces already carry the separate homotopy direction. Denote representables by $y$, the cube interval by $L=y B_1$ and the chain interval by $J=y[1]$. Let $D_n$ in $C$ be the discrete presheaf of monotone maps into $[n]$, and $N B$ the ordinary nerve of a poset viewed as a discrete simplicial space. We have

$$
F=(-)^L\dashv R,\qquad T:C\to P,\quad E:P\to C,\qquad T\dashv E,\qquad T E\simeq\mathrm{Id}.
$$

Explicitly

$$
F X(q)=X(q+1),\quad R Z(q)=\mathrm{Map}(F y B_q,Z),\quad T X(n)=\mathrm{Map}(D_n,X),\quad E A(q)=\mathrm{Map}(N B_q,A).
$$

**Proof.** Products of cube representables represent products. This proves the formula for $F$, so it preserves limits and colimits. The displayed formula for $R$ and density give the adjunction, including its enriched mapping spaces. The inclusion of $[n]$ by initial blocks of ones splits by counting ones. Thus $D_n$ is a retract of $y B_n$, with maps to discrete representables computed by monotone maps from $[n]$. Its mapping space functor preserves all limits and colimits, the latter since each colimit comparison is a retract of the one for evaluation. Thus $T$ preserves both and takes $y B_q$ to $N B_q$ and $D_n$ to $y[n]$. Density gives the other adjunction and evaluation on $D_n$ makes its counit the Yoneda equivalence. This is restriction to chains after splitting idempotents. We have $T L=J$, $E J\simeq L$ by the full faithfulness of the ordinary nerve. These identifications respect the points and lattice operations. For every $A$ and $K$ the adjunction and product preservation give

$$
(E A)^K\simeq E(A^{T K}).
$$

The equivalence respects evaluation, hence also endpoint restriction. This formula makes no assertion that $T$ preserves arbitrary exponentials.

All the mapping tests in these formulas are level zero. Over a fixed map from such a test to a base, the fiber on mapping spaces is the space of sections of the pulled back family. It is small at $i$ by the small limit of its fibers over the category of elements of the test. Indeed for a discrete test this is the opposite of its ordinary category of elements as indexing category for the fiber diagram. This proves preservation of relative smallness by $F,R,T,E$ even for large bases. More generally a family over a small presheaf with small stage fibers has small total. Stagewise this follows by summing a small diagram of small spaces. For the diagram itself, the inclusion of level $i$ spaces into larger spaces is fully faithful and equivalent onto its essential image, so the diagram factors up to equivalence through small spaces. This proves equivalence with the small-test definition since the converse uses representables and fibers over points. It also bounds products along relatively small maps by the same section calculation, using the small category of elements of a space-valued test. Sums use composition and identity families use paths of small spaces.

## M. What the reflection allows

Write $H=ET$ with unit $\eta$. Define $W\subset L^2$ by the union of the two weak comparisons. Then $Z$ is in the image of $E$ precisely if for every $V\to L^2$ one has

$$
\mathrm{Map}(V,Z)\simeq\mathrm{Map}(V\times_{L^2} W,Z)
$$

by restriction. Thus the internal conditional comparison uses propositional disjunction. It does not decide a sum. Indeed $T$ takes the union to all of $J^2$ by comparability of cuts and preservation of pullbacks and pushouts. Unions of these discrete subobjects are homotopy pushouts over intersections, as is seen stagewise. This proves one implication by adjunction. Conversely, if a map between such targets is an equivalence on $D_n$ tests, it is so on cubes with any list of weak order constraints on their coordinates. Close the constraints to a preorder. With no incomparable pairs, the quotient has $r$ ordered blocks and the constrained object is $D_r$ by the cut description. Otherwise choose an incomparable pair. By the assumed condition the mapping spaces are computed on the union of its two further comparisons, hence by a homotopy pullback on the two refinements and their intersection. Each has fewer incomparable pairs. Induction proves the claim. Apply it without constraints to $\eta_Z$, an equivalence on $D_n$ tests by the triangle identity. This proves the characterization. The identity cube of dimension two still fails comparison in $C$.

In the slice at $X$ the reflector is

$$
Y\longmapsto X\times_{H X} H Y .
$$

Indeed $T$ on slices has right adjoint $A\mapsto X\times_{H X} E A$ for $A$ over $TX$, by taking fibers of the adjunction on mapping spaces. The counit is invertible by left exactness and the triangle identity. This reflection is left exact and commutes with base change by pullback pasting. Its locals are precisely maps right orthogonal to all pullbacks of $W\to L^2$ over $X$ (unique extension in spaces of sections for every base diagram). For the converse repeat the preceding induction with a fixed diagram in $X$ on each constrained cube, taking fibers. The relative unit is an equivalence on the chain tests, and the target is local by the slice adjunction. Thus this is also the interpretation of the dependent simplicial predicate. Iterated reflection of a dependent sum means reflecting its base and transporting the inner family to that base by the same slice adjunction. Applying $T$ to the composite proves the sum formula. Diagonals give the identity formula. These statements need no map $X\to HX$ to be invertible.

Explicitly, for $Z\to Y\to X$ write $Y'=X\times_{HX}HY$. The family on $Y'$ is $Y'\times_{HY} HZ$. It pulls back over $Y$ to the reflected inner family $Y\times_{HY} HZ$. Its composite to $X$ has total $X\times_{HX} HZ$, as required. In particular if both original maps are relatively local their composite is. For two sections of $Y$ over $X$, applying the slice reflector to their equalizer diagram computes the identity family between the reflected sections, by left exactness. This gives the relative formulas with their actual base maps.

The chain power lacks a right adjoint even for spaces. If it preserved colimits then $\mathrm{Map}(J^2,-)$ would preserve them by evaluation at $[1]$. Express $J^2$ by density as a colimit of representables. The identity component must come from some summand since components preserve colimits. This makes the square a retract up to homotopy of a simplex. Both are discrete diagrams so the factorization is ordinary, impossible since incomparable crossed vertices cannot occur in a retract of a chain. Consequently $R$ cannot preserve all locals, since otherwise restricting the adjunction using L would supply the missing adjoint. Even a natural internal hom equivalence $(R B)^A\simeq B^{F A}$ for all inputs is impossible. At $A=1$ it would imply $R\simeq\mathrm{Id}$ naturally in $B$, hence $F\simeq\mathrm{Id}$, contradicted by the three global monotone endomorphisms of $L$ versus two points.

## N. Least vertices and covariance

For $p:Y\to X$ in either mode let $I$ be its interval and say covariant when

$$
q_p:Y^I\longrightarrow X^I\times_X Y
$$

is an equivalence, with the endpoint zero used on both sides. This means right orthogonality to $A\times\{0\}\to A\times I$ for every $A$, by mapping in. Its pullback to a new base is computed by pulling back over the new base power, since powers preserve limits. The condition is absolute in all variables.

Let $B$ be a cube, a $D_n$, or the simplicial nerve of a finite poset with least element $b$. On the underlying poset define $h(x,0)=b$, $h(x,1)=x$, and let $r(x)$ be zero for $x=b$ and one otherwise. Both functions are monotone, the latter because the complement of the least element is upward closed. They induce maps $h:B\times I\to B$ and $r:B\to I$ by postcomposition, evaluated pointwise, including for nonconstant generalized inputs. Then $\{b\}\to B$ is a retract in arrows of $B\times\{0\}\to B\times I$. The section uses the point $b$ on domains and the graph $x\mapsto (x,r(x))$ on codomains. It is a square since $r(b)=0$. The retraction uses the terminal map and $h$, a square since $h(x,0)=b$. The composite on codomains is the identity since $h(x,r(x))=x$, including at $b$. These identities are identities of poset maps and therefore of the induced discrete presheaf maps. The construction can also be multiplied by any parameter. Thus for a covariant map

$$
\mathrm{Map}(B,Y)\longrightarrow\mathrm{Map}(B,X)\times_{X(0)}Y(0)
$$

is an equivalence by retract closure. Here $0$ denotes the terminal test. In particular the space of extensions with prescribed base, initial lift and compatibility is contractible. The graph uses fullness of the poset maps. No general retract statement for an arbitrary pointed contraction is needed.

Conversely the displayed comparison for every representable suffices. On cubes apply it to the cube and its product with $L$, then cancel using the common least vertex. On chains the following detail handles the nonrepresentable prism. For any finite poset with bottom and a fixed base diagram on its nerve, the space of lifts is the limit of the lift spaces on its simplices indexed by restrictions. This is density followed by taking fibers. Each restriction preserving the first vertex gives an equivalence by the simplex hypothesis. Prepending the bottom, even when repeated, defines an endofunctor $s$ of this indexing category, with natural arrows $s\to\mathrm{Id}$ and $s\to\mathrm{const}_{b}$ by dropping the new vertex and selecting it. For the lift diagram $D$, the second gives an equivalence $Ds\to\mathrm{const}_{D(b)}$. Its inverse followed by the first constructs a cone from $D(b)$ to $D$. Evaluation at $b$ is inverse on limits. Indeed both restrictions of the repeated bottom are inverse to degeneracy, and for any cone its components on $s$ recover the cone by the first restriction and give its constant value at $b$ by the second. These are homotopies of cones by naturality, valid with any space as cone source. This proves the comparison on the prism $N([n]\times[1])$. Cancel with the bottom face comparison as for cubes. In particular the simplicial condition is exactly the initial-vertex definition of a left map, with no Segal hypothesis.

## O. Cartesian unit over arbitrary bases

For any $X$ write $\mathrm{Cov}_i(X)$ for the full infinity-category of relatively small covariant maps at bound $i$, including all maps over $X$. Then

$$
\mathrm{Cov}_i(X)\simeq\mathrm{Cov}_i(T X),\qquad p\mapsto T p,\qquad a\mapsto \eta_X^* E a .
$$

**Proof.** On $D_n$ the calculation in N gives the initial comparisons for $T p$. By L the comparison for $E a$ is $E q_a$, so $E$ preserves and reflects covariance. Both functors preserve the size condition. For covariant $p$ the relative unit

$$
Y\longrightarrow X\times_{H X} H Y
$$

is an equivalence at zero, since $D_0$ is terminal. Both sides are covariant over $X$. On each representable cube, N identifies the two evaluations with pullbacks from zero along the same map out of the base cube space. Their comparison is the pullback of the comparison at zero by naturality of restriction. This proves the unit equivalence and hence the theorem by M. Least vertices need not be natural in the cube. They were used only to detect equivalences of already natural maps.

For clarity about coherence, take the cartesian fibrations of slices with cartesian edges the pullback squares. $T$ and $E$ send these edges to cartesian edges. Pulling $E$ back along the entire natural transformation $\eta$ gives the stated inverse on the indexed categories. For a string of base maps the comparison identifies two limits of the same diagram with their projections, by the pullback pasting law. Equivalently the construction is pointwise pullback on functor categories for every indexing simplex. The unit is induced by the naturality squares on the whole arrow category, the counit by that of $T\dashv E$. Their triangles are the slice triangles. Restriction to the full classes preserves all of this, including passage to cores. In particular a covariant map is relatively local even if neither object is local. A local base additionally makes its total local. There is no unrestricted claim for other maps. For example $W\to L^2$ becomes invertible after $T$ and was not invertible, so is not relatively local.
