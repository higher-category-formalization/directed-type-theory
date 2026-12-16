---
type: research-note
title: "Marked straightening with two parameter tests"
---

[Cat_infty universe](../index.md) · [Marked cocartesian transfer and frozen C1 integration (Z1–Z5, Y1–Y5, Q1–Q6, A1–A6)](index.md) · Next → [promotion](promotion.md)

# Marked straightening with two parameter tests

**Tags for Z1 through Z5 and all subsidiary claims. External choice** uses classical spaces and small presentations, no selected lifts. **Vertex detection** uses R2 through R6 and D4 only in their proved domains. **Strict pullbacks** are absent. **Universe hierarchy / resizing** uses the bottom-small sites of 08, strongly inaccessible levels, relative size $i$, codes and universal totals at $i+1$, a working level $j\ge i+1$ for bases and further collection room. No resizing. Use chain presheaves alone or, for the comparison, ambient space presheaves on a bottom-small full site of finite posets with least elements containing every Boolean cube and all monotone maps. Use relative locality in the ambient family condition. There is no interval-product retract assumption unless using T2 through T4.

Write $F_d=J_d$ or $D_d$ respectively, $I=F_1$, $V=\mathrm{Cat}'_i$ or $E\mathrm{Cat}'_i$, and $v:U\to V$ for the projection of D1 or its reconstruction. All identifications include paths. Use $M_p$ for the ordinary mark of $p:Y\to X$ and $C_p$ for the subobject of generalized lines in R1.

## Z1. Decoding the mark

Mark the edge of $U$ over $f:A\to B$ from $a$ to $b$ represented by $d:f(a)\to b$ precisely when $d$ is invertible. By D3 this is the universal triangle predicate. Indeed over the edge the transport lift has $d$ identity, and the given lift factors through it by $d$. Precomposition on targets in $B$ tests invertibility of $d$ by testing the identity and then uniqueness of the resulting inverse. Conversely postcomposing the transport lift by an equivalence gives the outer comparison, and R3 reads it on this edge. R4 identifies the ambient ordinary predicate. It contains identities and is invariant under paths. For a code $c:X\to V$ the decoded family satisfies

$$
M_{c^*v}\simeq (c^*U)_1\times_{U_1}M_v,\qquad C_{c^*v}\simeq (c^*U)^I\times_{U^I}C_v .
$$

Pulling back a universal lift preserves every test since each new triangle maps to a tested triangle. Conversely the pulled lifts exhaust the new universal lifts by R1 uniqueness at each start. This also proves the equations for any base change of a decoded family. Under equivalence of decodings the tests correspond on their lift spaces. R3 and R4 identify $C_p$ with the full restriction of $Y^I$ whose vertex lines lie in $M_p$. More precisely for $K\times I\to Y$ test every vertex of $K$. Under $T$ the ordinary spaces and degeneracy are the common probes, and transposed generalized lines with their base lines fixed have exactly these tests. This works over a nonlocal $X$. Increasing the level uses the cartesian squares of D1.

For an observer $o:Y\to O$ with mark $N$ containing identities, write $L=o_1^*N$, or start with a supplied ordinary subobject $L$ containing identities. Equality to the canonical mark is equivalent to both of the following.

* Each passing edge is universal, tested by the actual precomposition maps over every base triangle of R3, or by the invertibility test just given in the edge decoding.
* The map from $L$ to ordinary starts $X_1\times_{X_0}Y_0$ hits every component.

Indeed the first gives inclusion and $M_p$ maps equivalently to starts, so the second gives equality of components. Equivalently check both inclusions after decoding on each edge. For a supplied generalized subobject of $Y^I$, require additionally that membership be exactly membership at every vertex, or compare directly at all stages. For example on chains with $Y=J_1$ over a point retain only the constant-in-parameter simplices of the canonical mark. Its vertices are unchanged but the line of identities indexed by the nonconstant arrow is missing. For proof data over edges one also needs equivalence of the witness fibers with the empty or contractible canonical ones.

The core of families with an ordinary mark satisfying the two tests is equivalent to the undecorated core by forgetting. The inverse is the formula above and the fiber of eligible subobjects is contractible. This holds naturally, including on arrows of the base of indexing. For unrestricted marks one can instead form the presheaf of pairs on representables as in Transfer C2. After descent of the family its total is the colimit of the pulled totals, hence so are degrees one and zero. Maps of degree one to the discrete truth values restricting to true on identities therefore descend, proving representation over all bases. Level $i+1$ suffices by the subset count on each small test. The canonical section selects exactly the stated locus. Unrestricted pairs need not be Segal. On the identity family of $J_2$ mark identities and consecutive edges and vary the long edge. The spine restrictions agree and no equivalence over the base can change that edge.

## Z2. Indexed mapping object

For codes $c,d$ of $p:Y\to X,q:W\to X$ define $H_X$ over $X$ by the unprescribed problem with domain $Y$, body $Y\times_X W$, observer the projection to $W$, domain mark $M_p$ and output mark $M_q$. Use Transfer M2 through M4. This domain mark is semantic. Write $H_X^m$ for its moving test. Then

$$
H_X^m\simeq X\times_{V\times V} V^I
$$

with the pair $(c,d)$ and both endpoint evaluations. In fact on $z:Z\to X$ the test of a plain map $Z\times_X Y\to W$ uses $Z_1\times_{X_1}M_p$. By Z1 this is the entire ordinary mark of $z^*p$. Factoring into $z^*q$ preserves precisely when the indicated edges go into $M_q$. Ordinary preservation suffices for generalized preservation by R3 and R4. D2 and D3, or T1, identify the space of such maps with the fiber of the ordinal-one comparison at these two restricted codes. The comparison takes an edge to transport in the interval direction with the source total as parameter. Its inverse classifies the family of the preserving arrow. Both commute with pullback, proving the formula by slice Yoneda. The object is relatively $i$-small by the section count on each small representable. The ambient formula agrees with $R_X$ of its chain counterpart by L1 on these same tests. Applying the diagram equivalence of D2 with Z1 on each family gives

$$
\mathrm{Map}(X\times F_n,V)\simeq\mathrm{Fun}([n],\mathrm{Cocart}^{\mathrm{can}}_i(X))^{\simeq}
$$

where objects have the specified canonical mark and maps preserve it. Composition follows from D2 on the triangle. Every equivalence preserves in both directions, so the core has exactly the required paths.

Keeping this same root $X$ but using the fixed test instead would only see universal edges over identities of $X$, including paths to those identities. These are vertical equivalences by R1 and every map over the base preserves them. Thus $H_X^f\simeq H_X$. For instance a section of $J_1\times J_1\to J_1$ given by the diagonal passes this fixed test as a map from the identity family but fails preservation on the generating edge.

There is an equivalent check on a proposed map $g:Y\to W$ over $X$. Over $u:x\to y$ at $a$ over $x$, apply $g$ to the transport edge. By the repeated-end comparison for $q$ it specifies a vertical arrow

$$
u_!^q(g_x a)\longrightarrow g_y(u_!^p a).
$$

The arrow includes its identification after precomposition with the transport edge of $q$. The comparison is invertible at every such input iff $g$ preserves. Indeed the images of these edges exhaust the edges to be tested up to paths by uniqueness in $p$, and the factor is precisely the invertibility test of Z1 for $q$. The construction is coherent. On the entire start object take the universal lifts of $p$ and $q$ via R1, with the second start obtained using $g$. Use the repeated-end triangle in $X$ there. The outer comparison produces the factor with its triangle by taking the first edge to be the second lift and the diagonal to be the image of the first lift. The solution space with these restrictions is contractible, also after each substitution. This yields the comparison on parameters without postulating chosen strictly commuting transports.

## Z3. Transformations and a change of the parameter problem

Use Z2 with target $q^{[k]}$ of D4, the vertical diagram family obtained from $W^{F_k}$ by pulling back along constant base diagrams. Denote the result by $H_{X,k}^m$. Its sections on $Z$ form

$$
\mathrm{Map}_X(Z,H_{X,k}^m)\simeq\mathcal F_Z^c(z^*p,z^*q)_k .
$$

Indeed power formation commutes with base change and its mark means that each of the $k+1$ components is marked. The lift is computed with $F_k$ in the parameter by R1, which gives this criterion by vertex detection and uniqueness. Transposition thus puts the preservation test on each vertex functor and leaves the intervening transformations unrestricted. Ordinal operators are restrictions of those diagrams, and composition evaluates the two diagrams at the same $F_k$ coordinate. This proves the equivalence of the complete mapping categories on every test and its compatibility with mode change. No claim turns noninvertible transformations into paths of codes.

For comparison take the domain $Y$ now over the point, the same body over $Y$ and the same marks. A parameter $K$ now gives maps $K\times Y\to W$ over $X$. Fixed testing means preservation at each vertex of $K$, hence the represented object is $\mathcal F_X^c(p,q)$ on chains, and $E\mathcal F_{TX}^c(Tp,Tq)$ in the ambient mode. Moving testing here pairs every parameter edge with every marked edge. It gives the maximal subgroupoid of that category, reconstructed in ambient mode. Indeed pairing with identities forces the parameter transformation components to be vertical equivalences. Conversely factor a mixed edge by a parameter edge at the source and the marked edge at the final parameter. Their images compose to a universal edge. The equivalence criterion for transformations is pointwise by R6. A terminal source and $[1]$ as target over a point already give a noninvertible transformation lost by this second moving test. The difference from Z2 comes from changing which parameter varies over the base.

## Z4. A start and the exact moving obstruction

Put $B_p=X^I\times_X Y$ using initial evaluation. On $B_p\times I$ use the family pulled back along evaluation of the base line, the start prescription, observer into $Y$ and full domain test with $M_p$. For $s:K\to B_p$ write $a:K\to Y$ for the start. In the fixed test a section is precisely a lift line with each vertex line universal. The only monotone interval endomaps are the identity and two constants. Therefore Z1 identifies the fixed solution object with $C_p\to B_p$, an equivalence. The moving solution object is the subobject of starts on which $a$ sends every parameter edge to $M_p$.

For necessity evaluate at time zero. Conversely restrict the fixed lift to a parameter edge times the line. The bottom parameter side and both time sides are universal. In the triangle formed by bottom then time, the diagonal is universal by composition. In the other triangle cancellation of the first time side shows the top parameter side universal. To justify cancellation even on an arbitrary base, pull back to the projected triangle. The total is complete Segal by R2. For every outgoing base arrow there, precomposition with the composite is precomposition with the second side followed by that with the first, by associativity with the prescribed triangle. Two equivalences imply the third when the first and composite are universal. The resulting mark agrees with the original mark by Z1. The same argument gives composition, and on ambient squares use the common chain tests. These are all paired edges, including the mixed diagonal. Thus the moving locus is exactly as asserted. In particular on all of $B_p$ the moving section exists iff all edges of $Y$ are marked, by testing constant base lines at arbitrary sources. The source test is semantic safety for this observer.

End evaluation of the fixed solution gives transport $\tau$. With both ends prescribed one must additionally take the path fiber from $\tau(a)$ to the given end in the end family, retaining its base comparison. With just an end the fiber of transport includes the varying start. For moving include the same source test. This follows by taking the endpoint fiber of the equivalence over starts, hence holds also over varying lines. For an arbitrary additional observer mark test the actual universal answer. Substituting a different mark for the canonical one without keeping universality requires Z1 or a fresh comparison of the solution spaces.

## Z5. Other prescriptions and positive families

On a domain $D\to X$ mapping to the code base, pull back the decoded projection. Include a boundary mono and a section there with all overlap paths. The represented plain object $H$ compares to $R_XH'$ for the translated problem by L1, since the body over $D$ is relatively local. This compares section spaces on the domain and boundary separately and then takes the restriction fiber. In the more general case let $H\to R_XH'$ be just the mate. For either observation $r$ the same tests on $Z$ and $TZ$ give

$$
H^r\simeq H\times_{R_XH'}R_X((H')^r).
$$

Indeed the domain of observation is $Z_1\times_{X_1}A$ or $Z_0\times_{X_1}A$ with the degeneracy for fixed, where $A\subseteq D_1$ is the test mark. These diagrams including evaluation agree on the common probes. This proves the pullback on mapping spaces, also for matched evidence spaces. A comparison is invertible precisely for contractible plain refinements on every translated passing test. One requested assignment only needs its own refinement. For independently given tests with the plain problem identified, the exact forward condition is passage of the universal first passing evaluation in the second test, by pulling that evaluation back. Reverse it too for equivalence. This applies over dependent prefixes by pullback pasting. No locality of the observer is required for matched predicates. To lift a separately specified observer map one needs its own mapping comparison.

Transfer C1 through C7 give a useful restriction check. On chains the ordinal initial comparison for positive families identifies the spine lift and the total lift by their common start, and the same holds for the outer comparison. Vertical fibers are constant up to equivalence by initial evaluation and degeneracies, hence complete. Thus positivity implies cocartesianness with every edge marked. Conversely that mark on a cocartesian family gives the initial comparison by R1 and vertex detection. Ambient positivity brings relative locality by Transfer C1 and the converse uses R4. Equivalently the vertex categories are groupoids, since the vertical factor after transport is then always invertible and conversely the vertical mark detects equivalences. The resulting subuniverse has the positive decoding of $S'_i$ by classification and transport is the same final evaluation. The positive fixed lift therefore agrees with the localized J2 choice with comparison at its source. Arbitrary marks, imposed ends, and the separate cartesian tests of Transfer C3 through C5 and P13 retain their hypotheses, including any final-direction unit test. A general cocartesian family need not have contractible plain lifts, even over a point with fiber $[1]$ and start zero.
