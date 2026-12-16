---
type: research-note
title: "The boundary of automatic locality"
---

[Cat_infty universe](../index.md) · [Cocartesian reflection and lattice criterion (L1–L4, R1–R7, N1–N4)](index.md) · Next → [classifier-input](classifier-input.md)

# The boundary of automatic locality

**Tags for N1–N4 and their proofs. External choice** uses at most L1's background, and the examples have finite discrete values. **Vertex detection** is proved for the particular mark below, never postulated. **Strict pullbacks** are absent, with set calculations valid because the diagrams are discrete. **Universe hierarchy / resizing** is L1, the examples already have bottom-small fibers, no resizing.

We show that the hypothesis on the site in L3 is sharp even for weakly cocartesian maps with local categorical vertex fibers and local categorical base. L2's stronger internal fiber condition is thus significant. Write $B_*$ for a site object which is not a lattice. There are two cases.

## N1. A finite diagram

If $B_*$ has no greatest element, take distinct maximal elements $c,d$. Use the base poset $P$ with bottom $o$ and two incomparable elements $C,D$ above it. Over $o$ take the singleton. Over each of $C,D$ take a two-element chain with a new greatest element $C^+,D^+$ respectively. Transport from $o$ selects the least element. The forbidden configuration is the simultaneous occurrence of $C^+,D^+$ at $c,d$, respectively.

Otherwise $B_*$ has a greatest element. There must be two elements $a,b$ with no join, since finite joins and bottom give every meet by joining all lower bounds. Choose two distinct minimal common upper bounds $c,d$. Thus $a,b$ are incomparable, both are below $c,d$, and there is no element simultaneously above $a,b$ and below $c,d$. Use the same base $P$ now with a greatest element $t$ adjoined. Over $o$ take the poset $V$ consisting of a least element with two incomparable maxima $A,B$. Over $C,D$ take copies of $V$ each with a new greatest element $C^+,D^+$ respectively. Use the inclusions for transport, and the unique maps to the singleton over $t$. The forbidden configuration is the simultaneous occurrence of

$$
A,\quad B,\quad C^+,\quad D^+
$$

at $a,b,c,d$ respectively, where the first two values are in the fiber over $o$.

In either case let $Q$ be the ordered sum along these transports. Its elements are pairs of base point and fiber point. One pair is below another precisely if the base points are ordered and transport of the first fiber point is below the second. Let $Y\subset D(Q)$ consist at a test $S$ of those maps $S\to Q$ for which **no** monotone map $B_*\to S$ displays the forbidden configuration after composition. This is a subpresheaf by precomposition. Let

$$
p:Y\longrightarrow X=D(P)
$$

be induced by the projection. A map from any presheaf to $D(Q)$ factors through $Y$ exactly when its composite with every $D(B_*)$ probe avoids the specified configuration, by the definition and representability of $D(B_*)$. For a domain $D(H)$ this tests all monotone maps $B_*\to H$, even when $H$ is off site.

All chains pass because $C^+,D^+$ are incomparable, so $Tp=NQ\to NP$. Over any single base vertex the entire fiber is retained, hence is $D$ of the corresponding fiber poset and is local. The base and these fibers are embedded complete Segal spaces. But $u_p$ is the inclusion $Y\to D(Q)$ by L1. In the first case send $c,d$ to the two new maxima and all other points to the unique object over $o$. In the second case send points above neither lower point to the least object over $o$, points above exactly one to the corresponding $A$ or $B$, and points above both to $C^+$ if below $c$, to $D^+$ if below $d$, and otherwise to the top over $t$. The two middle upper cases are disjoint since there is no interpolant. The assignment is monotone by the ordering of the pairs and realizes the forbidden configuration. Thus the unit fails at $B_*$.

## N2. Innerness and completeness

For innerness it suffices to multiply the two-edge inclusion by each representable $D(S)$. In $D(Q)$ the unique extension exists since compatible adjacent monotone diagrams determine a monotone map on $S\times[2]$, projecting to the given base. Suppose a probe $B_*\to S\times[2]$ witnesses a forbidden pattern. Write $r$ for its time coordinate. In the first case move every time up to at least 1. The two distinguished values are maximal in $Q$ and remain unchanged. Thus the last adjacent pair already fails.

In the second case if both upper times are at least 1, again move all times up to at least 1, keeping $S$ fixed. Each distinguished lower value moved is still below both upper values and above its original value. The only element in that interval is the original lower value. Indeed its base must be $o$ and it is maximal there. If either upper time is zero, both lower times are zero. Now move every time down to at most 1. Each distinguished upper value moved is still above both lower values and below the old upper value. It must equal that upper value. There is no common bound of $A,B$ over $o$, and only the new greatest point bounds their two images in that upper fiber. In each case the clipped time is monotone and displays the forbidden pattern in an adjacent pair, a contradiction. This proves innerness.

For vertical completeness it suffices to work with parameters $D(S)$ and the finite inverse test in R1. Maps into $D(Q)$ in the interval direction are pointwise inequalities between maps $S\to Q$. Inverse inequalities force equality, and the constant extension of any allowed map is allowed by restriction along projection. The uniqueness of all triangles in the poset proves the inverse test on $Y$. Density gives the result for all parameters.

## N3. Coherent universal lifts

For the original ordered sum the lift at a start is the arrow to its transported point. In a triangle the missing inequality out of that point is exactly the diagonal inequality, by strictly composable transports in this finite diagram. Conversely an ordinary universal edge must be this one, by testing against the transport edge in the repeated-end triangle and using antisymmetry. The same ordinary tests work in $Y$ since all chains pass.

For a start parametrized by $D(S)$ use pointwise transport. This gives a monotone diagram on $S\times[1]$. For instance if two source values are ordered, transporting that inequality to the later target and using the commutative base square gives the target inequality. This rule is natural in $S$. Each distinguished value that occurs at time 1 along a transport edge was already that very value at time 0. For the two upper values this follows since no strict incoming transport hits the new maximum. For the lower values the base is minimal. Consequently any forbidden probe of the proposed edge, on projection to $S$, would be a forbidden probe of the source. The lift lands in $Y$.

For the outer comparison take any parameter $D(S)$ and prescribed triangle whose first edge consists of transport edges. The diagonal inequality supplies the remaining inequality pointwise. The three rows are monotone, so these inequalities give the unique monotone diagram on the product. If a forbidden probe occurs, replace time 1 by 0 and keep times 0 and 2 fixed. This is monotone and retains every distinguished value by the preceding observation. It witnesses failure on the diagonal, which was given in $Y$. Thus the triangle is allowed. By density these arguments apply after every substitution and to every parameter. Every universal edge must be pointwise a transport edge by restriction to points and the ordinary tests. This proves exactly R1's comparison, not merely existence on vertices.

The example even obstructs full faithfulness on maps. From $D(Q)$ over $X$ to $Y$ no map restricts to the identity on $NQ$. Composing with inclusion would give an endomap of $D(Q)$ fixed on vertices, necessarily identity, contradicting N1. The source is reconstructed and weakly cocartesian by R4. In particular the failure occurs before any question about higher transformations. Taking $D(B_*)$ with its exhibited base map gives the corresponding failed refinement of a single chain diagram into a nonlocal target.

## N4. Dependence on hypotheses

Together L3 and N1–N3 prove the site criterion L4. On any failing site the same example over the nonlocal base $X\times W$ is obtained by pullback along projection. It still fails locality by restricting along any constant choice in $W$, a section of that projection. The product base is nonlocal since $W$ is a retract using $o$. Thus neither restricting to local bases nor dropping locality of the base repairs the weak comparison uniformly.

The first case occurs on the site of cubes with $V$ adjoined, and on the site of cubes with every $V\times[1]^q$ adjoined. On the former the interval power has no further right adjoint since $V\times[1]$ is too large to retract off $V$ and lacks a greatest element required of a cube retract. On the latter the site is closed under product with the interval so the power is precomposition and has a right Kan extension. For necessity of the retract test, a right adjoint would imply that mapping from the product test preserves colimits. Express the test as a colimit of representables and take the component of its identity to get a retraction off one summand. Full faithfulness on posets makes this an ordinary monotone retraction. These are the Tiny §2 examples with the additional cocartesian obstruction above. On lattice sites products with the interval retract off cubes, so the power preserves colimits objectwise and has the right adjoint obtained by mapping from powered representables. None of these right adjoints is used in L1–R6.
