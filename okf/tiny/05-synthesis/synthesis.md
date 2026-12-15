---
type: research-note
title: "Tiny intervals and directed univalence by change of mode"
---

[Tiny intervals](../index.md) · [Unified synthesis and dependency guide](index.md) · Next → [dependency-map](dependency-map.md)

**Key chapters**  [site-adjunctions](../01-obstructions/site-adjunctions.md) · [probes](../01-obstructions/probes.md) · [space-reflection](../02-models/space-reflection.md) · [stratified-classifiers](../02-models/stratified-classifiers.md) · [directed-gluing](../02-models/directed-gluing.md) · [powered-lock](../03-calculus/powered-lock.md) · [split-realization](../03-calculus/split-realization.md) · [triangulated-audit](../04-hcfp/triangulated-audit.md) · [glue-audit](../04-hcfp/glue-audit.md) · [dependency-map](dependency-map.md)

# Tiny intervals and directed univalence by change of mode

## Abstract

A universe of covariant families can be constructed by testing lines of ordinary universe codes and transposing a small proposition. What survives if the line functor has no right adjoint? We prove a comparison theorem for presheaves of spaces on finite poset tests with least elements. The right adjoint exists exactly under a retract condition on interval products. With or without that condition, restriction to chains identifies the full categories of covariant families, even over a nonlocal parameter. This identifies the classifiers with decoding, the conditional directed glue with a diagram of partial lifts, and the arrow comparison with transport. The resulting universe is local and Rezk complete. For full monotone cubes we trace this construction through an annotated calculus and a split interpretation. Computation on a prescribed moving face survives substitution. The comparison of the classifiers is an equivalence of families.

## 1. Scope, conventions and theorem

This paper uses the four preceding papers as proof appendices. Letters A–K refer to sites and set-valued presheaves, L–W to presheaves of spaces, X–AD to the calculus and its realization, and AE–AN to the triangulated audit. Section 8 indexes the exact interfaces and hypotheses. We distinguish a judgmental equality $\equiv$, an ordinary isomorphism $\cong$ and a derived equivalence $\simeq$. The term local always refers to the chain reflection unless explicitly qualified. A parameter in an ambient context need not be local.

**Assumption tags on every assertion, including examples.** The following conventions apply also to proofs and intermediate results. Section 8 distributes them across the dependencies.

| Tag | Sets | Derived spaces | Formal rules and algorithms | Split interpretation and presentation comparisons |
| --- | --- | --- | --- | --- |
| External choice | none | classical background with choice, no chosen fillers | none, classical sets for normalization | as for spaces plus generic choices or presentation choices as specified |
| Vertex detection | only proved instances | only proved instances | no axiom | only the indicated derived or discrete tests |
| Strict pullbacks | no assumption, explicit split families where indicated | none | no semantic assumption | no assumption, specified code actions constructed strictly |
| Universe hierarchy / resizing | nested Grothendieck universes | nested strongly inaccessible bounds | natural levels, finite universe segments for normalization | spaced bounds or common thresholds in Section 7 |
| Resizing policy | none | none | none | none |

Sites, probes and finite shapes are bottom-small. Use level $i$ for small fibers, $i+1$ for their universe, a working level $j\ge i+1$ containing the bases and room above it for categories. A space is small at $i$ if it admits a presentation below $\kappa_i$. Relative smallness tests homotopy fibers at each stage and point. A small diagram of such spaces factors through the full subcategory of small spaces up to equivalence. Thus a small base with small fibers has small total by sums, and conversely pullback to all small tests detects these bounds by taking representables and points. Sections over small tests are small by limits over their elements. We always allow room for the stated successors.

Let $\mathcal A$ be a small full subcategory of finite posets, each with a least element, containing every $B_q=[1]^q$ including the point. Use monotone maps, with no condition at the least element. Let $\mathcal C$ and $\mathcal P$ be space-valued presheaves on $\mathcal A$ and on the nonempty finite ordinals $\Delta$, respectively. Set $L=y[1]$ in $\mathcal C$, $J=y[1]$ in $\mathcal P$, with $y$ denoting Yoneda in the relevant base. For any finite poset $B$ write $D(B)$ for the discrete diagram of monotone maps into $B$ on $\mathcal A$, $D_n=D([n])$ and $NB$ for its nerve on chains. Put

$$
F X=X^L,\qquad (TX)_n=\mathrm{Map}(D_n,X),\qquad (EA)(B)=\mathrm{Map}(NB,A).
$$

For either interval $I$, a map $p:Y\to X$ is **covariant** if the comparison at the initial endpoint

$$
q_p:Y^I\longrightarrow X^I\times_X Y
$$

is invertible. Write $\mathrm{Cov}_i(X)$ for the full category of relatively small covariant maps over $X$. In spaces all limits, section objects, equivalences and diagrams are derived unless a presentation is specified.

**Construction theorem.** Under these hypotheses the following statements hold.

1. The power $F$ has a right adjoint $R$ precisely when each $B\times[1]$ for $B$ in $\mathcal A$ is a monotone retract of a site object. This is also the criterion for representation by counits on all small crisp inputs. In this case dependent transposition sends $M\to FX$ to $X\times_{RFX}RM$. Its input reindexes along $Fg$ for a base change $g$.
2. In either case $T\dashv E$ is a left exact reflection with fully faithful right adjoint. Restriction induces an equivalence of indexed categories $\mathrm{Cov}_i(X)\simeq\mathrm{Cov}_i(TX)$. Both classes have univalent classifiers. Write $S_i,S'_i$ for the ambient and chain classifiers. There is a natural equivalence with decoding $S_i\simeq ES'_i$. Both the ambient base of codes and its universal total are local.
3. When the criterion holds, take the line proposition $M_i\to FU_i$ of Section 4 on the ordinary universe. Then the first equivalence below holds. The diagram comparison on the second line holds independently of the criterion.

$$
S_i\simeq U_i\times_{R F U_i}R M_i .
$$

$$
\mathrm{Map}(X\times D_n,S_i)\simeq\mathrm{Fun}([n],\mathrm{Cov}_i(X))^{\simeq}.
$$

The superscript denotes the core. The second comparison is natural in the base and all ordinal operators. In degree one it reads the transport function, with inverse the conditional fiber glue. In degree two the restriction to the horn is the composable pair comparison. The resulting category is internally Rezk complete. Plain extension problems for relatively local targets transfer with their prescribed boundaries.

4. On the full cube site the powered-context rules of X present the transposition. The classifier expression is open in a comparison of two line presentations. With the split bounds of AA, this parameter and semantic witnesses for the glues and completeness can be supplied together. The rules remain conservative over the old judgments. The syntactic conclusions apply exactly to the rules of X.

Sections 2–7 prove these claims. The finite poset formulation beyond cubes is an additional result here. It gives a place to vary the site without varying the directed category. The split assertion and the triangulated axiom audit concern full cubes only.

## 2. Which tests admit transposition?

### General test and change of context

Take a small functor $u:\mathcal D\to\mathcal B$ and a probe $I$ on $\mathcal B$. For $F_u X=u^*(X^I)$ put $K_d=y(ud)\times I$. In sets the exact condition is that each $K_d$ be a retract of a representable. In spaces use retracts up to homotopy. Indeed evaluation of $F_u$ at $d$ is mapping out of $K_d$. If $F_u$ has a right adjoint it preserves colimits. Apply this to the expression of $K_d$ as the colimit of representables over its elements. In sets the identity then comes from a summand. In spaces apply components to this colimit of mapping spaces. Components preserve colimits to sets, so the identity component is represented by a map into one summand. In both cases the cocone supplies the retraction. Conversely each colimit comparison is a retract of that for evaluation, hence invertible. Density now gives the right adjoint

$$
(R_u Z)(b)=\mathrm{Map}(F_u yb,Z).
$$

Use hom sets in the ordinary version. A map out of $F_uX$ is a compatible cone of maps out of the $F_u yb$ over elements of $X$, exactly a map into $R_u Z$. This proves naturality and gives the unit and counit without choosing a splitting at every test. For spaces we use the presheaf density results of Higher Topos Theory, revision 2017, pp. 338, 343, 345. For discrete probes the splitting is ordinary since the objects in it are discrete. On $\mathcal A$, $D$ is fully faithful on all finite posets. A transformation determines a function on points, monotone by edges, and all its values are forced by evaluation at points of each test. This proves the product criterion of the theorem.

On the full site, representation by a counit inducing equivalences on all external maps from powered small inputs gives the adjunction at that level by Yoneda, including functoriality in the target. In detail, $Z\mapsto(A\mapsto\mathrm{Map}(FA,Z))$ then lands in the essential image of Yoneda on small objects. Its factorization through this fully faithful embedding gives the functor $R$. The representable tests and their product density diagrams lie at the small level, so necessity of the retract test still follows.

For a crisp space parameter $K$ use the constant diagram $cK$. Families there are $K$-diagrams of presheaves by taking fibers with transport, or by descent over the points of $K$. Assume the product criterion on $\mathcal A$. Then $cK\to F cK$ is invertible. At $B$ the constant-map comparison for $D(B\times[1])$ is a retract of that for a representable, which is evaluation. Thus $F$ acts pointwise on the diagrams by preservation of fibers. Its right adjoint on this slice acts pointwise by $R$. In terms of totals this means pulling back $RZ$ along the unit from $cK$ to $RF cK$. Applying this to the family of all small global types gives a uniform representative with counit. Global sections $\Gamma$ evaluate at the terminal test. Applying $c$ to the mapping equivalence gives the boxed comparison.

The set-indexed case uses disjoint unions. Testing just $\Gamma(X^I)$ would ask only about mapping out of $I$. A natural unguarded equivalence $B^{A^I}\simeq(RB)^A$ would give $R\simeq\mathrm{Id}$ at $A=1$, hence power and then its left adjoint product would be identity. Evaluating product at $1$ forces $I\simeq 1$.

Write $\nu$ for the unit of the power adjunction. For $Z\to FX$ form

$$
\mathrm{rar}_X Z=X\times_{RFX}RZ,\qquad \mathrm{Map}_X(A,\mathrm{rar}_X Z)\simeq\mathrm{Map}_{FX}(FA,Z).
$$

Take fibers of the adjunction along $A\to X$ to prove the formula. Evaluation at $x:yB\to X$ gives sections over $F yB$ along $Fx$, so small fibers remain small. For $g:X'\to X$ preservation of pullbacks by $R$ and naturality of $\nu$ identify $g^*\mathrm{rar}_X Z$ with $\mathrm{rar}_{X'}((Fg)^*Z)$. The same proof works with $F_u$. Iteration uses the pullback on the entire string of maps.

There is a distinction from taking a further right adjoint to dependent product along $X\times I\to X$ or to power in the slice. In sets, C2 tests only $d$ with $X(ud)$ inhabited, since representables in a slice carry a specified element and any retraction lifts using the composite structure map. Assuming all tests pass, C3 gives the exact additional condition for those right adjoints to commute with substitution along $g$. Every $a:K_d\to X'$ with $ga=x\pi_1$ must factor uniquely as $b\pi_1$ with $gb=x$. Indeed the mate on the product side forgets precisely that choice of $b$ from a section with lifted base, and the terminal family tests necessity. For $I\to1$ at the terminal test the identity of a nonterminal interval cannot so factor. With an endpoint, monos pass by restriction to the endpoint and cancellation. This explains the choice of powered context for unrestricted substitution.

### Worked site tests

**Chains.** In sets any nonempty collection of tested ordinals forces $I$ itself to be a retract of a simplex, by fixing a vertex. A monotone idempotent splits through its image chain, so $I\cong y[k]$. For $m,k>0$ the product has crossed vertices $(0,1),(1,0)$ with no edge either way. Any pair in a simplex retract has an edge in some direction by section and retraction. Thus full simplicial tininess forces terminality. At degree zero alone every simplex works. For $J$ this restricted power reads $X_1$, with right adjoint sending $Z$ to the diagram $m\mapsto Z^{\Delta([1],[m])}$. This restriction loses covariance information. The boundary inclusion of the two-simplex has all the edges, but the square given by addition $[1]\times[1]\to[2]$ has its bottom edge there and no lift because a chain passes through all three values. The discrete square argument also blocks a full $J$ root in spaces by the density test.

**Cubes.** In a cartesian term theory, concatenate and split tuples to obtain $y_m\times y_n\cong y_{m+n}$. For the bounded distributive theory the join of the meets of minimal true supports expresses every monotone Boolean function. Distribution and absorption prove uniqueness of the resulting antichain description. Thus the full cube site has $(FX)(q)=X(q+1)$. For example $RZ$ at $B_1$ is maps from $F L$ into $Z$. A monotone function on a cube times a bit is a pair of ordered endpoint functions, so $F L\cong D_2$. Consequently this value is $\mathrm{Map}(D_2,Z)$, and the dependent version takes sections over that triangle. A join-only cartesian theory still has the shift, although a join of variables and constants cannot represent binary meet.

For reference the complete dimension test of E for $y_n$, $n>0$, uses the six signatures with endpoints of Buchholtz and Morehouse v2 pp. 4–6, with reversal alone or with both connections when present. Contraction includes exchange.

| Structure | Connections | Good dimensions |
| --- | --- | --- |
| weakening and contraction | any | all |
| weakening without contraction | any | zero |
| neither | any | none |
| contraction without weakening | both | positive |
| contraction without weakening | zero or one | none |

Here is how the exclusions enter the criterion. If a splitting uses $y_k$, the first projection is a tuple $k\to m$ whose fiber at **each** vertex contains an injection of the probe vertices. Without weakening, $m=0$ forces $k=0$, and without connections $k\le m$ by leaf counting. With one connection and no weakening every input occurs somewhere, so the preimage of the all-unit vertex, if present, consists only of the all-unit input. Without contraction, edges change at most one bit and cannot form a triangle by parity. When weakening or both connections give constant loops, simultaneous and separate changes of one bit in each positive factor make such a triangle in the product. In the remaining positive case a tuple can consume an unused $x$ by joining its first output with $x\cap0$, so positive products exist. E gives the arbitrary-probe refinements. Fresh dimension addition still induces a restriction functor with right adjoint by density where cartesian power fails. Its left extension sends $y_m$ to $y_{m+1}$ and hence has a different product law in those cases.

**Independent probes.** For sets on $\Delta\times\mathcal B$, split the two idempotents of a product representable separately. At a test $([m],b)$ this makes the exact test for a general $I$ as follows. The component presheaf $P_I(a)=\pi_0 I(-,a)$ must have $yb\times P_I$ a representable retract. Over all $a\to b$, the components must be simplices of one common dimension, zero if $m>0$, carried isomorphically onto components by restrictions. Indeed a split product has form $y[l]\otimes H$. Its components over $a$ are indexed by $H(a)$, also by pairs of an arrow to $b$ and a component of $I(-,a)$ since multiplication by a simplex preserves components. At positive $m$ each original component retracts off the product component and the crossed-vertex argument applies. Conversely simplex identifications are unique since chains have no nontrivial automorphisms, so the component conditions reconstruct the split product. Thus full tiny probes are precisely $1\otimes P$ with $P$ tiny.

In particular with the cube factor the lattice $1\otimes L$ is tiny, while $J\otimes1$ is total and lacks a full root. Maps between them are constant by Yoneda. At the identity two-cube the projections are incomparable. More generally in sets with a terminal test a tiny $I$ has $I^2$ a representable retract by multiplying a splitting by $I$ and applying the criterion again. Any two projections followed by a map into a total poset are comparable on that representing stage, hence one inequality holds on the product. Swapping arguments forces equality. A pointed tiny total order is therefore terminal. Totality here means a union of subobjects. Choosing a tag for the two inequalities even on chains would give a constant-valued function on the connected square taking opposite tags at the crossed vertices. The correction in Section 3 changes mode and restricts elimination to suitable targets. With an additional independent simplicial parameter this leaves two chain indices.

**Varying the hypothesis.** Let $V$ be the three-element poset with a least element below two incomparable maxima. Adjoin just $V$ to all cubes, taking the full subcategory. The six-element $V\times[1]$ cannot retract off $V$ by size or off any cube since the image of a greatest element under a monotone retraction is greatest. Consequently the power has no right adjoint. Adjoin also all $V\times B_q$ and it succeeds by closure under product with the bit. Both sites satisfy the remaining hypotheses. The next sections prove the same comparison over both of them.

## 3. Relative locality without a root

The ordinary chain inclusion after splitting idempotents has a precedent in Streicher and Weinberger, Section 2, pp. 277–278. Here we prove the relative statement for the sites of Section 1.

### Reflection and comparison unions

The chain $[n]$ embeds in $B_n$ by initial blocks of ones, split by counting ones. Hence mapping from $D_n$ preserves colimits as a retract of evaluation. It preserves limits as well. By full faithfulness of $D$, $T yB=NB$ and $TD_n=y[n]$. Density gives $T\dashv E$, and evaluation on $D_n$ identifies the counit with Yoneda. In particular $TL=J$, $EJ\simeq L$ and $E y[n]\simeq D_n$ by full faithfulness of the poset nerve. Product preservation and adjunction give $(EA)^K\simeq E(A^{TK})$, compatibly with evaluation. Write $H=ET$, with unit $\eta$. Taking fibers in the adjunction gives on slices

$$
E_X A=X\times_{HX}EA,\qquad H_X Y=E_X TY .
$$

Here $A$ is over $TX$ and $Y$ over $X$. The slice counit is invertible by left exactness. Pullback pasting gives stability under every change of base. The tests defining $T,E$ are bottom-small, so the section estimate of Section 1 preserves relative bounds.

Let $W\subset L^2$ be the union of the two weak comparisons. A family over $X$ is relatively local, meaning its map to $H_X Y$ is invertible, exactly when sections extend equivalently across every pullback of $W\to L^2$ in a diagram over $X$. Indeed $TW=J^2$ since cuts of a chain are comparable and $T$ preserves finite limits and unions. The unions of these discrete subobjects compute homotopy pushouts over intersections stagewise. The slice adjunction proves extension for $E_X A$.

Conversely, test the relative unit on $D(B)$ with any prescribed map to $X$, now allowing **all** finite posets $B$ in this induction. For an empty poset both section spaces are terminal. For a chain the comparison holds by the triangle identity. If $x,y$ are incomparable use the two characteristic functions of their principal upper sets as the map to $L^2$. Each of the subposets on which one function is below the other omits at least one of $x,y$. The corresponding subdiagrams of $D(B)$ are exactly the two comparison subobjects since a monotone map lands in the indicated full subposet precisely under that inequality. Their intersection likewise comes from a smaller poset. Extension into source and target reduces the comparison to the pullback of the three smaller comparisons. Induction proves the result, in particular on every representable over $X$. This proves the assertion without assuming any closure of $\mathcal A$ under subposets. In the mixed example this is the promised correction. In the ambient mode $L$ itself is local but still fails totality. Even when $R$ exists it cannot carry every local object to a local one, since restriction of the power adjunction along $E$ would then give a root for $J$.

### Initial lifts and the relative unit

For $B$ a finite poset with least point $b$, the inclusion of $b$ in $D(B)$ is an arrow retract of $D(B)\times\{0\}\to D(B)\times L$. To see this, use the graph of the monotone bit $r$ which is zero exactly at $b$. The return map sends $(x,0)$ to $b$ and $(x,1)$ to $x$. These maps commute with the domain maps picking $b$ and collapsing to a point because $r(b)=0$. Their composite is identity. The same construction works for $NB$ with $J$, and with any parameter by multiplication. Orthogonality to all initial interval inclusions is precisely invertibility of $q_p$ by mapping in. Thus for a covariant map all the corresponding restrictions are equivalences

$$
\mathrm{Map}(D(B),Y)\simeq\mathrm{Map}(D(B),X)\times_{X(0)} Y(0).
$$

Here $0$ denotes the terminal test. This is a statement about the actual spaces of lifts including boundary paths.

On chains the initial comparisons for the representables suffice for covariance. For a fixed base diagram on a nerve with bottom, its space of lifts is the limit of the diagram of simplex lifts on the opposite category of simplices. This is density followed by taking fibers. Every restriction preserving the first point acts invertibly by cancellation of initial restrictions. Prepend the bottom, allowing repetitions. The resulting functor has maps to identity and to the constant bottom simplex by deleting and selecting the new point. On lifts the second map is an equivalence. Its inverse followed by the first gives a cone from the bottom lift space. This inverts evaluation at bottom. On the bottom simplex both restrictions invert the repeated-point degeneracy, and for any cone its components on prepended simplices recover both the original cone and its evaluation by these natural maps. The argument works for all cone sources. Apply it to $[n]\times[1]$ and cancel the same comparison on the bottom face $[n]\times\{0\}$. This gives the comparison $q_p$ at $[n]$.

Now $T$ takes a covariant map to a covariant map by the $D_n$ tests. The power formula for $E$ takes the chain comparison to the ambient one. For covariant $p$, the natural relative unit

$$
Y\longrightarrow X\times_{HX}HY
$$

is between covariant families by stability under pullback. It is invertible at the point. At any test $B$ both initial restrictions identify the comparison with the pullback of that at the point over the fixed base test. This proves invertibility. In fact the initial tests on representables alone suffice here too. They imply the tests on $D_n$ by the bottom-preserving chain splitting, hence covariance of $Tp$. The same unit argument then identifies the original family with a covariant one. In particular this converse needs no representability of a prism in $\mathcal A$.

It follows that $T$ and $E_X$ give inverse equivalences on the full categories of relatively small covariant families. The proof used least vertices only to verify an already natural comparison. Coherence follows by acting on the cartesian fibrations of slices, since $T,E$ preserve pullbacks and the pullback along $\eta$ is formed on the entire natural transformation. For any simplex of base changes this is the pointwise limit of the same diagram in the functor category. The unit, counit and triangles are the slice ones. Thus this is an indexed equivalence including noninvertible maps. No functorial choice of a least vertex under all monotone maps was made.

## 4. Classifying the whole context

### Ordinary universes and a direct construction

On either site set $U_i(d)=\mathrm{Small}_i(yd)^{\simeq}$, the core of the full category of relatively small maps to the representable. Pull back along representable maps. Splitting over discrete labels gives small-space diagrams on the opposite category of arrows into $d$. The inverse sums the entries over labels. This presents the core at $i+1$. The slices over $X$ are the limit of the slices over its elements by descent (Higher Topos Theory, Theorem 6.1.3.9 and Proposition 6.1.3.10). Smallness is tested on these restrictions. Since cores preserve limits, mapping into $U_i$ classifies that core over every $X$. Decoding is pullback of the family corresponding to identity. Paths of codes are the equivalences of the decoded objects in the slice, proving univalence with parameters.

Covariance is stable under pullback since $q$ pulls back over the base power. It is detected on the same representable restrictions by testing initial comparisons at each element and the identity of its test, using Section 3. Consequently the same descent proof on full covariant subcategories constructs $S_i\subset U_i$ and $S'_i\subset U'_i$ directly. The inclusions are monic since covariance is invariant under equivalences. This direct proof uses no root. The subtype path comparison gives univalence for its decoding as well.

### Transposing a proposition

Now assume the product criterion. In the ambient mode, for $z:L\to U_i$ let $P_z$ be the type of sections of the decoded family along $z$. Define the following internal propositions by products and contractibility of homotopy fibers.

$$
m(z)=\prod_{a:\mathrm{El}(z(0))}\mathrm{isContr}(\sum_{s:P_z}(s(0)=a)).
$$

$$
p_i(z)=\prod_{r:L\to L}m(z\circ r).
$$

In the first expression the fiber consists of a section and a path from its initial value to $a$. This is exactly the lift condition with variable final value. Summing over a prescribed last point and its identification with the actual end removes a contractible choice. Contractibility is a proposition since a center and contraction make both the type and all its path fibers contractible. Products preserve propositions by the section path calculation of Section 6. These expressions are small at $i$, since $L$ and its endomap object are bottom-small. Write $M_i\to FU_i$ for the display of $p_i$.

For any $h:X\to U_i$, requiring $m$ on $Fh$ is precisely invertibility of $q$ for the decoding of $h$. Indeed over each line of $X$ this tests the section space with the specified start, and the test includes all generalized parameters. Requiring $p_i$ there is equivalent. Use identity in one direction and precompose the entire line of $X$ with the variable $r$ in the other. This argument compares universal tests. It does not drop the reparametrizations at a single fixed $z$. Merely testing the endpoint types would admit $\{0\}\to L$, which cannot lift the identity line from its start.

For the boxed formulation let $P=\mathrm{Prop}_i$ and $u:\tilde P\to P$ be pointed propositions. This projection is monic and represents truth since pointed propositions are contractibly equivalent to pointed unit by univalence. View $p_i$ as a closed map into $P$. Transposition on global maps sends $k:B\to RA$ to $\epsilon_A\circ Fk$, with inverse $l\mapsto Rl\circ\nu_B$. The two paths are the triangles, also over a space of crisp parameters. Using this operation at $i+1$ and preservation of the defining pullback of $M_i$ gives

$$
U_i\times_{R P} R\tilde P\simeq U_i\times_{R F U_i}R M_i,\qquad U_i\to RP\quad\mathrm{by}\quad R p_i\circ\nu_{U_i}.
$$

Here is the level check. A fiber of $Ru$ over a generalized point at $yB$ is sections over $F yB$ of a relatively $i$-small family. This is small by the section bound before taking a code for it. The proof field of the displayed subtype therefore has level $i$, even though the two root targets and $FU_i$ have level $i+1$. No large identity type is reclassified by fiat. The subtype, its tuples of arrows and its triangles have level $i+1$. A boxed code for the subtype belongs to $c\Gamma U_{i+1}$ whose type has level $i+2$. Quantification over codes and separation on bundles must allow this successor. For base level $j$, sections of level $i$ families use the maximum of $i,j$. Any required common syntactic level uses explicit lifts.

A lift of $h$ into the right-hand pullback is a section of $\mathrm{rar}_{U_i} M_i$ along $h$. By Section 2 it is equivalently a lift of $Fh$ into $M_i$. The equivalence includes the compatibility path by taking fibers in the adjunction. The resulting space is contractible for a covariant decoding and empty otherwise. Over all $h$ this proves the classifier formula of Section 1 over $U_i$ with its actual decoding. In particular apply the comparison first to the projection of the closed subtype with its second projection as witness. Its decoded universal family is covariant. Substituting arbitrary local variables now uses ordinary pullback. This avoids any rule that would make local variables crisp.

### Comparing the classifiers

Let $v_i,v'_i$ be the restricted generic displays. For arbitrary $X$ we have proved the natural chain

$$
\mathrm{Map}(X,S_i)\simeq\mathrm{Cov}_i(X)^{\simeq}\simeq\mathrm{Cov}_i(TX)^{\simeq}\simeq\mathrm{Map}(X,ES'_i).
$$

The middle map is induced by $T$. Yoneda gives $a:S_i\to ES'_i$ classifying $T v_i$ after transposition. The relative unit identifies $v_i$ with $a^*E v'_i$. The code of $E v'_i$ gives the inverse by the counit. This proves locality of the classifier and its universal total. The full subcategory inclusions between levels commute with the comparison since each operation acts on actual families. For maps between classified families, test on each $Z\to X$ and apply the full equivalence of Section 3 to their two pullbacks. The slice adjunction then identifies the map object with $E_X$ of its chain counterpart. The same holds for equivalences since a category equivalence reflects invertibility.

This argument would fail for arbitrary chosen set codes. In I–K the split universe records actual set diagrams. Its line subobject is defined by bijectivity at every restriction and transposes by the same pullback for $F_u$, classifying exactly the tested unique lifts. Over local bases K compares decoded small covariant families up to isomorphism. Two singleton diagrams over $L^2$ can use different singleton sets just at the identity square with all restriction maps unique. They agree on $W$, have isomorphic decodings, and give distinct split codes. Thus K yields no locality of that code object. In spaces the core and all its paths are essential to the argument above.

## 5. A single comparison of diagrams, arrows and glues

### All parameters and all ordinal operators

For a finite poset $B$ and a chain parameter $Z$ construct

$$
G:\mathrm{Fun}(B,\mathrm{Cov}_i(Z))\longrightarrow\mathrm{Cov}_i(Z\times NB).
$$

In degree $d$ over $\alpha:[d]\to B$ use the entry $A_{\alpha(0)}$ in that degree. A restriction $\rho:[e]\to[d]$ uses both the restriction of that entry and the structure map from $\alpha(0)$ to $\alpha(\rho(0))$. This is precomposition by the functor from the opposite simplex category to $B\times\Delta^{\mathrm{op}}$ recording the first vertex and degree. In particular it acts on coherent diagrams. The initial test for each label is the one for that entry. Pullback in $Z$ commutes with this construction by pointwise pullback. Postcomposition of labels commutes with first vertex on objects and arrows.

For $Z=1$ the target consists of small-space diagrams on the opposite simplex category carrying first-preserving restrictions to equivalences. This follows by splitting over labels and using cancellation of initial comparisons. Right Kan extension along first vertex at $b$ takes the limit over simplices in the upper set of $b$. The prepend argument of Section 3 makes its projection to the entry at $b$ an equivalence. For the unit this projection gives identity. For the counit at $\alpha$, the projection to the entry at $\alpha$ followed by initial restriction is the projection to the entry at $\alpha(0)$, so cancellation proves the result. Thus $G$ is an equivalence including mapping spaces. For $Z=y[m]$ apply this case to $[m]$, and to $[m]\times B$. Interchanging the two indices identifies $G$ with the same equivalence, since first vertex commutes with pairing. Finally descend over all representable elements of $Z$. Products with $NB$ preserve colimits, and each test of the product factors through the product over its projected element of $Z$. Hence the same descent works in the full subcategories before taking cores. Functor categories preserve limits in the target. This proves the result on every $Z$.

Apply the indexed equivalence of Section 3 to $X$ and $X\times D_n$, using $T(X\times D_n)\simeq TX\times y[n]$. Apply $G$ at $TX$ with $B=[n]$, pass to cores and use Section 4. This proves the second formula in the theorem. Coherence follows from the one precomposition functor with all changes of labels and the indexed equivalence. Its inverse is taken in the diagram category. For a sequence of base changes and ordinal operators the same label formula applies to the composite. No independently selected inverse in each dimension is required.

### Identifying the maps

A family over $X\times I$ classified by a line has its section object in the interval direction equivalent by initial evaluation to the initial family. Apply the comparison $q$ with parameter held fixed along this particular line. Evaluating the inverse at the other end defines transport. For $G(f)$ the map out of the initial family constant in the interval direction is given over each label by the structure arrow from zero to its first vertex. It has evaluations identity and $f$, so the comparison reads $f$. The same calculation for the tails $[j,n]$ identifies the object of sections over each tail with $A_j$, using the contractible lift space from $j$. Restricting to the next tail acts by the diagram arrow. These operations pass to the ambient mode by $E_X$, since $E$ preserves dependent products along embedded maps. Indeed test the proposed product with a map over the embedded base and transpose. The pullback on the test is sent by $T$ to pullback along the original chain map by left exactness and the counit, precisely the product mapping property. Base change preserves the result by that same property.

To describe the inverse over $Z\times y[n]$, prescribe a partial section of $A_j$ on the initial segment through $j$ for each $j$. Identify its image in $A_{j+1}$ there with the restriction of the next section. Use iterated homotopy pullbacks, or start with the full last value and adjoin preceding partial preimages. There is a canonical map from $G(A)$ to this family. On the $j$th segment the structure arrow from the first vertex to $j$ gives the required section. Its compatibilities are induced by the natural inequalities on the simplex categories. On a test $(z,\alpha)$ with $k=\alpha(0)$ the domains below $k$ are empty. Every other domain is the initial subordinal ending at the last occurrence of a value at most $j$. Restriction of each entry to such an ordinal is an equivalence on these fibers by the common initial point. Thus the partial data reduce to a value of $A_k$ and successive values identified with its images. Projection to the first is an equivalence and our map inverts it. This proves equivalence on all tests. For $\theta:[m]\to[n]$ restrict entry $\theta(j)$ to the new segment through $j$ and compose its compatibilities. The construction commutes with the comparison, including repetitions, by the same first-vertex inequalities. Apply $E$ and pull back along the unit for the ambient formula.

In degree one this gives the inverse to the endpoint and transport map

$$
S_i^L\simeq\sum_{a,b:S_i}(\mathrm{El}(a)\to\mathrm{El}(b)),\qquad G_f(t)=\sum_{b:B}((t=0)\to\mathrm{fib}_f(b)).
$$

Indeed the right side of the equivalence classifies pairs and a map, since over a pair the fiber of the core of the arrow category is its mapping space, acted on by conjugation. The function displayed as $G_f$ denotes the decoded inverse family for $f:A\to B$. The zero condition is the first initial segment. A section on it with a path to the given $b$ is exactly the conditional fiber above. At zero take the total of fibers, at one the empty condition. From $a$ the section with $b=f(a)$ and conditional $(a,\mathrm{refl})$ realizes the stated transport. The second inverse law follows from the full comparison to $G$, including the paths of the endpoint codes. This is the direction of the HCFP operation $\mathrm{dirglue}$, inverse to the forward map in Gratzer, Weinberger and Buchholtz, Theorem 6.13.

For $f:A\to B$, $g:B\to C$ the initial segments on $D_2$ with $s\le t$ are $s=0$ and, within it, $t=0$. We obtain

$$
G_{f,g}(t,s)=\sum_{c:C}((s=0)\to\sum_{v:\mathrm{fib}_g(c)}((t=0)\to\mathrm{fib}_f(\mathrm{fst}(v)))).
$$

At $00,10,11$ extract the innermost, intermediate and outer values respectively. The tuples with successive values $a,f(a),g(f(a))$ and reflexivity witnesses give bottom and diagonal transport $f,gf$. On the right edge use $b,g(b)$ to obtain $g$. This checks the actual functions, including the common identification at $10$. For a direct check of the other inverse, transport a triangle element along $(t\cup r,s)$ and then $(1,s\cup r)$. On $s=0$ the intermediate value is the required preimage, and on $t=0$ there the input supplies the inner preimage. Contractibility of lifts identifies the required boundary paths. The resulting map is an equivalence at the three vertices by constant-line transport. For two covariant families over $X\times D_n$ a given map invertible at the vertices over $X$ is invertible everywhere, since its initial comparison on any test has second component one of those vertices. This proves the claimed inverse again. For a line the single path $t\cup r$ gives the corresponding check. These tests retain $X$.

### Segal and Rezk

The horn is the union of the bottom and right edge along $10$. Mapping it into the classifier gives the pullback of the two endpoint diagrams and hence the space of composable pairs. Restriction of triangles is exactly the map just inverted. Its fiber over a prescribed pair is contractible. This fiber is also the sum over possible diagonals of the three-edge extension fibers by adjoining the diagonal along its endpoints and composing restrictions. Thus the precise horn formulation follows. More generally in the category of infinity-categories the spine is the homotopy colimit of its edges along vertices and maps equivalently to the simplex. To verify this, glue along monomorphisms in the categorical model structure. Inductively fill the first $n-1$ edges to their simplex. For each nonempty subset of $0,\ldots,n-2$ in increasing size attach its simplex together with $n-1,n$ by the horn missing the face opposite $n-1$. The remaining faces are present by the first simplex, last edge or smaller attachments. These are inner horns. Higher Topos Theory, Theorem 2.2.5.1 and Lemma 2.2.5.2 yield the equivalence. Mapping into the category of families and taking cores as above proves the internal spine comparisons.

Identity transports by identity and composition by function composition. For fixed endpoint codes, the space of isomorphisms in the II test therefore gives decoded maps with a left and a right inverse and their laws. Two such inverses agree up to the path given by composing their laws. Conversely for an equivalence each inverse with its own law lies in a contractible fiber of composition on mapping spaces. Thus the decoded isomorphism space is the space of equivalences. The specified map from paths to isomorphisms followed by decoding sends reflexivity to identity. By path induction it is exactly ordinary univalence restricted to the monic subtype, hence an equivalence. This proves the Rezk II assertion. Locality is the separate conclusion of Section 4. No simplicial reflection postulate was needed to compute the two transports.

## 6. Relative boundary transfer and the triangulated assumptions

For $D\to X$, a boundary mono $K\to D$, a family $Y\to D$ and a section $a$ on $K$, write $\mathrm{Ext}_X(D,K,Y,a)$ for the fiber of relative restriction along $a$. Compatible sections on a finite union form a single section with all overlap data by descent. For two extensions a path is a path of sections on $D$ whose restriction agrees with reflexivity of $a$ via the given boundary paths. This follows by taking the diagonal of the fiber. Right adjoints on sections preserve limits, so paths of sections are sections of the path family. This proves extension extensionality with the reflexivity boundary and ordinary function extensionality with empty boundary. Products preserve terminal families, giving weak function extensionality as well.

If $Y$ is relatively local over $D$, there is a natural equivalence

$$
\mathrm{Ext}_X(D,K,Y,a)\simeq E_X\mathrm{Ext}_{TX}(TD,TK,TY,Ta).
$$

Test with $Z\to X$. Maps over $D$ from $Z\times_X D$ to $Y$ transpose into maps over $TD$ from $TZ\times_{TX}TD$ to $TY$ by relative locality. Apply this also to the restriction over $K$. Naturality identifies restriction and the prescription, so taking the fiber gives the assertion. Graphs of tuples give the evaluation comparison by the same argument. Pull back the entire diagram, including the prescribed section, for every substitution. All comparisons are induced on maps of diagrams before taking fibers. Hence a prescribed boundary on the diagram equivalence in Section 5 may be imposed on either side, with coherent results even when positions coincide. This gives no filler for an arbitrary choice of boundary.

Relative locality applies to classified displays, to the classifier and to map and equivalence objects from Section 4. It survives pullback, products with local body by the empty-boundary case, and paths by left exactness. For $Z\to Y\to X$ the reflected base is $Y'=X\times_{HX}HY$ with inner family $Y'\times_{HY}HZ$. Their composite has total $X\times_{HX}HZ$. This gives the sum comparison and closure under composition of relative locals. Thus the whole extension and identity calculation transfers. On cubes $T$ carries the endpoint, lattice and inequality maps to the chain ones and preserves intersections and pushout unions. It therefore translates even moving guards. The result concerns plain extension. No arbitrary safety condition is sent along this equivalence. For a failure with a nonlocal target, take $D=L^2$, $K=W$, fiber constantly $W$, prescription the identity on $W$. An extension would be a retraction. Its composite into $D$ fixes every vertex and is identity by the poset description, impossible on the uncovered square. The chain problem has a solution.

### Which triangulated principles enter?

Specialize now to full cubes. We record the mathematical scope of GWB v2 Axioms 1–10 as interpreted in AE–AG and AH–AN. The assumptions about specific operations in an implementation do not become conversion rules.

* For 1, 2 and 7 use the bounded distributive lattice, reversal by conjugating cube maps with complement and the two global points. The reversed interval exchanges the ends and operations. A total induced suborder containing the ends can only be the constant pair. Any nonconstant function restricts along the diagonal to the identity edge, forcing the whole interval and contradicting the square. The pair has no connecting edge. Use $J$ for the directed binder after $T$.
* For 3 and 4 use Section 4 with the uniform crisp comparison of Section 2. For 5 write $b=c\Gamma$, $s=d\Gamma$ where $dK(q)$ is $K$ raised to the vertex set of $B_q$. Evaluation on representables gives $c\dashv\Gamma\dashv d$ and $b\dashv s$. These operations and reversal preserve the finite limits defining paths, also after the specified pullback along a context map. The comparison on reflexivity is canonical. The composite comparisons follow from $\Gamma c\simeq\Gamma d\simeq\mathrm{Id}$ and permutation of vertices under reversal as in AF. No new equation between words follows.
* For 6, $bA\to A$ is invertible for crisp $A$ precisely when the **constant-line map** $e_A:A\to FA$ is. Evaluation at zero retracts it. The initial test over a point then identifies all stages with $A(0)$ by restriction, inverted by degeneracy. Conversely constant diagrams satisfy the test. Replacing the second map by an arbitrary equivalence fails. Take the union of $F^n L$ under the split monos $F^n(e_L)$. Stagewise each element persists from its first occurrence, so this union computes the homotopy colimit. Power shifts to its cofinal tail, yet the identity edge of $L$ survives with distinct ends. Such an edge cannot occur in a constant diagram. The audited discreteness assertion therefore needs this correction.
* For 8 and 9 the flat maps from cube powers evaluate the diagram by Yoneda and the chain tests of the unit are equivalences. Both statements vary over crisp spaces. General vertex detection is unavailable. For 10 the full finite-presentation duality of AG uses the solution poset inside $B_q\times B_n$ for a presentation with $n$ generators over a parameter cube. Restriction of upsets onto that poset is surjective by upward closure. Distinct quotient elements are separated by a prime filter generated by a join-irreducible below one and not the other in a failed inequality. This is a truth assignment satisfying the equations, proving injectivity of the quotient comparison. Maps from the solution diagram into $L$ are exactly its upsets by points and edges. These identifications compute evaluation also after substituting coefficients. The glue only needs the simpler fact that a monotone bit line starting at one stays one.
* For a separate closure proof, the one-face is therefore covariant and the zero-face has final-endpoint variance by reversal. Products of positive families over negative domains are positive. On a test cube contract from bottom to identity by meet with time. Lift this contraction backwards in the negative domain from each final point. At the initial face the lift is constant up to the unique comparison. Extend a section there by lifting forward in the positive family along these paths. Restriction and extension are inverse by contractibility of lifts, including for variable sections. This proves the initial test. A fixed domain uses the contraction times its identity. Composition and limits of positive families satisfy the initial comparison by pasting and limits. A map between positive families is positive by cancellation. These facts give sums, fibers and the two successive conditional products in Section 5. They avoid treating $t=0$ as positive.
* For reflection the action, local output and unit alone would permit the constant terminal operation. It fails the mapping property on empty input into the empty target. Section 3 supplies that property in slices, so multiplication is inverse to the unit on reflected objects. The cartesian unit for the universal family and Section 4 give the required exchange and locality. These are stronger data than the three fields alone.

## 7. Computation and the limits of presentation

### The powered context

Keep the old context actions $C$ from flat to directed, $H,Q$ from directed to flat and $R$ on directed contexts. They mean constant, zero, diagonal and reversal. The new letters are $c$ from flat to cube, $T$ from cube to directed and $F$ from cube to cube. The old letters $H,R$ are unrelated to the semantic reflector and root denoted by these letters above. Only the final block admits lookup. No word equations are imposed. Each lock uses formation of $M_\mu$ from a type in the fresh child, boxing there and opening a parent term into the child with a local suffix. Opening a matching box computes by suffix weakening. The old diagonal is not the reflector. The two ends of the directed interval have empty homotopy intersection, whereas after diagonal the maps pick points of a contractible space and their homotopy intersection is contractible.

Use the annotated rules of X. Cube entailment tests monotone tuples on whole cubes, and directed entailment keeps the old nonempty chain test. For $k$ coordinates at most $2^k$ input bits suffice in the cube test. Assign one bit per image point, select its first preimage in lexicographic order and send a subset of bits to the join of their preimages, with bottom for the empty subset. Composition with the old tuple retains exactly its image, so preserves the truth of every atomic inequality before forming positive combinations. In particular the comparison union gives no entailed patch at the identity square.

Let $X^+=X.F$ and let $\pi:Y\to X^+$ forget an actual child suffix. For a type $A$ in $X$ the child has $\mathrm{Tr}(A)$ and for $a:A$ a term $\mathrm{tr}_A(a)$. With projection $p:X.x:A\to X$, put

$$
d_A=(p^+,\mathrm{tr}_{A[p]}(x)),\qquad B^\ast=B[d_A]
$$

for $B$ in $X^+.z:\mathrm{Tr}(A)$. The list $d_A$ goes from $(X.x:A)^+$ to that scope. Take $t:M_F B^\ast$ in the extended parent and $s:\mathrm{Tr}(A)$ in $Y$. Then $\mathrm{run}(A,z.B,x.t,s)$ has type $B[\pi,s]$ in $Y$. At $s=\mathrm{tr}_A(a)$ it computes to the opening of $t[a]$ with label $B^\ast[(1,a)^+]$. The list identity $d_A(1,a)^+=(1,\mathrm{tr}_A(a))$ types the equation. For $g:Y'\to Y$ with parent $u$ the necessary equalities are

$$
\pi g=u^+\pi',\qquad d_A(u^x)^+=(u^+)^z d_{A[u]},\qquad u^x(1,a[u])=(1,a)u.
$$

The first drops the same suffix, the second retains the same parent variable and its trace, and the third inserts the same substituted argument. Thus $B$ uses the fresh child lift, $t$ the parent declaration lift and only $s$ the actual child list. The structural induction in Y applies these identities to every field. On a moving patch the restricted list followed by insertion of the new tuple equals insertion of the original tuple followed by substitution, because each retained coordinate and declaration has the same value. This carries both prescriptions and their overlap, then the observed value by variable insertion. Hence cut is strictly associative and unital up to bound names even in this dependent case.

A body $b:B$ gives $\mathrm{box}_F(b[d_A])$ in the extended parent. Running a parent body at $z$ goes the other way. Both composites agree in the external tests by cutting at $d_A$ or opening in the fresh child. Indeed every test at a parent argument factors through the generic parent variable by the second and third squares. Under a flat prefix, opening twice accesses an input of $M_c M_F$ and boxing returns the corresponding crisp operation, with the target specified in the powered child. A code $u:U_j$ there yields $\mathrm{quote}_j(M_F(\mathrm{El}_j u))$ at the parent. This is the dependent operation at its original level.

### Which part of the classifier is a derivation?

Let $W_i$ be the plain, unpatched one-coordinate cube extension of $U_i$ with true guard. In a flat prefix supply

$$
k:M_c M_F(\prod_{z:\mathrm{Tr}(U_i)}W_i).
$$

In the fresh child after the two openings write $l=k'(z)$ for the resulting line. Form

$$
B(z)=\prod_{a:\mathrm{El}_i(l@0)}\mathrm{isContr}(\mathrm{Ext}_t\mathrm{El}_i(l@t)[t=0\mapsto a]),\qquad S_k=\sum_{x:U_i}M_F(B[d_{U_i}]).
$$

On the patch the endpoint codes convert by entailed shape equality, so the prescription is well typed. The extension has level $i$. Expand contraction by a sum of a center and a product of identities. The motive has level $i$ and the sum over codes level $i+1$. This forms the classifier expression using only the declared parameter. A supplied proof body in $B$ boxes after the cut, and running a supplied parent proof gives the child lifting data. Evaluation of its center at zero returns the prescribed start judgmentally. There is no automatic application of a trace variable as an extension. A reader constantly returning the unit line would accept every code, so the value of $k$ matters.

In the split realization of AA–AD the modes are presheaves of simplicial sets with injective fibrations as displays. Take any finite segment with room for successors. Choose each inaccessible sharply above all three Shulman thresholds, above the index and chosen generating sets including their domains and codomains, and each next one above the preceding generic bases and totals as well. Use external choice here. Shulman v2, Theorem 5.22, Definition 6.1, Proposition 6.8 and Corollary 8.29 supply the ordinary generic displays $v_i:W\to V_i$ in each mode. These symbols are local to this paragraph and the next. Choose a code and a display isomorphism once over the parameter object for each constructor. At a cell of the parameter, the conversion between raw entries and code entries is a pair of inverse functions. Substitution precomposes the parameter map, so both conversions use the identical functions at the image cell. This proves strict action without assuming arbitrary pullbacks strict. For extensions the parameters record horizontal subobjects, ordered positions, equalities and observer data, retaining indices even on coincident faces. The acyclic mono lifting argument in AB first extends on the union of old domain and new boundary, then uses invariance on components of the tested edges for the marks.

Specifically $F$ is shift and preserves displays by the exponential lifting test. Classify $Fv_i$ once. This makes the interpretation of $d_A$ the isomorphism $e_A:F(X.A)\cong FX.\mathrm{Tr}(A)$. Run opens $t$, transports through $e_A^{-1}$ and inserts $(\pi,s)$. A trace cancels that inverse, which validates the displayed computation. The equation for $d_A$ holds on entries by the same conversion at the restricted code. The trace of the universe and $W_i$ both present $FV_i$, the latter by uncurry. Compose these isomorphisms and box twice to supply $k$ at the terminal flat prefix. Then $B$ computes the semantic proposition $m$ by the initial restriction fiber, hence the interpreted $S_k$ represents $S_i$ by Section 4. No conversion between the two line codes is needed.

For the comparison to derived semantics AD uses enriched adjunction on tests tensored by vertical simplices and the diagram comparison of Higher Topos Theory, Proposition 4.2.4.4. The code map from a presented universe into $U_i$ is fully faithful on paths by univalence of its display. For essential surjectivity at a horizontal representable present the small total at the smaller bound and factor its map into a trivial mono and a display. A regular length below the inaccessible larger than all generating sizes suffices. Each stage adds fewer than $\kappa_i$ cells by regularity and strong limit. The resulting small display is classified. Thus the comparison holds with decoding, including over large bases by representability. Plain restriction fibers compute derived ones by lifting against boundary monos tensored with vertical horns. As in AN, choose at generic data a section of the proof field of each glue, then a lift over line and start. The latter display is a trivial fibration since its derived fibers are contractible. The base is cofibrant. The endpoint paths and inverse laws apply to these choices by contractibility of lifts and propositionality of covariance. Choose the Segal contraction before forming composition, then the Rezk witness. Each derived section of a fibrant proof display over a cofibrant base has an actual representative. Reindex these generic choices thereafter. This yields simultaneous semantic witnesses without extending the syntax by their constants.

### A moving boundary calculation

In a cube block use classified $A,B$, $f:A\to B$, input $a:A$ and coordinate $u$. On $u\le t$ take the section $h(t)$ of $G_f(t)$ with outer entry $f(a)$ and the conditional section constantly $(a,\mathrm{refl})$ on $t=0$. For a plain problem prescribe $h(u)$ at $t=u$ and $h(1)$ at $t=1$. They agree on the intersection by restriction of one body. This is a section even where the conditional domain is empty. Section 6 transfers the problem with the two prescriptions. At $u=0$, for constant $A$ a point and $B$ two points, the transport is the selected noninvertible function by Section 5.

To see the syntactic computation with a moving observer, pair the body with $w(t):D$ in a product with the marked signature type, observe the second projection and prescribe the corresponding pairs. The type and section data can be written using the guarded plain extension for the zero condition and ordinary sums and identities, with the data supplied as parameters. Safety of the abstraction follows on the entire domain by projection and safety of $w$. If $e$ is **any** term of this moving extension, substitute $u\mapsto r\cap s$ and simultaneously substitute its other parameters by $\sigma$ of the indicated types. Write $h'$ for the instantiated body. Then

$$
e[\sigma]@(r\cap s)\equiv (h'(r\cap s),w(r\cap s)).
$$

This is the arbitrary-section equation at the first patch. On $r=s=1$ both patches prescribe the same pair and their ordered slots persist. At $r=0$ the full interval remains. The observation is safe also for evaluation away from the patches by the moving rule. Only the plain first component has the asserted classifier transfer. The product with $D$ need not be covariant. The judgmental calculation is internal to each block and gives no judgmental equation comparing the two presentations of a glue.

### Conversion and checking

The exact limits follow from Z–Z4. At an old word erase the first outgoing $M_c$ and its box to the appropriately lifted unit and element. No opening back at an old word can be for that erased letter because substitutions preserve the whole word. Erasure commutes with insertion, including into the observer, yielding a derivation retraction on old judgments. For normalization a realized line records a sieve of restrictions where it is a trace and the corresponding parent realizers, with neutral readings elsewhere. On a covered restriction the further data are exactly the full realization of that trace. Thus in the dependent motive the opening of the parent body has the required structure, and off the sieve run is read neutrally. Restriction pulls back the sieve. These are the new cases allowing the reflection, fundamental induction and tightness proofs of Z1–Z2. They give unique computable normal representatives for conversion, live rigid constructor separation and injectivity at the stated heads. At dead stacks parallel judgments collapse. Decoding need not be injective.

The external trace tests forget information. A variable of modal type and the box of its opening have equal openings but different normal forms. For a child line variable $z:\mathrm{Tr}(1)$ the round trip starting at $z$ reads as a neutral run at $z$, distinct from $z$. There is no judgmental eta, equality reflection, lock cancellation or conversion by logical equivalence of guards. Z4 finds normal witnesses on typed inputs by finite-proof enumeration and decides annotated requests by recursion on fields with typed conversion calls. The algorithm requires the indicated safety choices. No efficiency bound, inference of missing witnesses, strong normalization of arbitrary reduction sequences or checking for additional equivalence axioms is obtained.

### Identification with two particular direct classifiers

The comparison so far is intrinsic. For the universe of Cavallo, Riehl and Sattler take the Kan presentation with a common inaccessible sharply above the threshold of Proposition 5.1.4. A Reedy fibration has objectwise fibrations and the left condition of Definition 4.2.3 gives the initial comparison. Relative presentability here means the requisite size on ordinary cell fibers. Indeed a small bisimplicial diagram is presented by its cells and relations, and conversely a presentable diagram retracts off a small subdiagram in the filtered union of those subdiagrams. Pull back to representables and sum over small bases for the relative assertion. The generic left fibration thus gives a code in $S'_i$. Univalence on both sides identifies the path comparison with equivalences between the same decoded families. Every small derived covariant family on $y[n]$ has a small diagram presentation over its discrete labels. Reedy replacement in that slice by horizontal boundaries combined with vertical horns stays small by finite tests and countably many rounds. The new comparison is a fibration and an equivalence by Section 3, so the replacement is a relatively presentable left fibration. Proposition 5.1.4 classifies it. This proves essential surjectivity on every representable and identifies the classifier with its decoding.

Under this identification the universal readout uses tails and the inverse uses initial segments as in Constructions 6.1.2 and 6.1.4. The successive displayed pullbacks compute derived ones. Starting at the last entry, projection to the current first entry is a fibration. Restriction of that section to the smaller segment is a fibration by the boundary lifting argument. Pull back the composite along the image of the new entry. This proves the induction without assuming the arrows of the input diagram fibrations. The tuple of consecutive functions represents the diagram core by the spine argument. Thus the maps agree after decoding in the stated sense. The coherence in Section 5 is proved there independently of the naturality up to homotopy stated in their Theorem 6.2.5.

For the frozen split comparison take the terminal extra presheaf index and an inaccessible admitted by J1–J2 with their presentation choices. Relative smallness agrees by Section 1. J1 classifies the same full positive subcategory by its initial test. Yoneda identifies the derived positive classifier with $S'_i$ and the pullback of the generic family. J2 uses the same first vertex on each ordinal and final evaluation of a generic lift. The comparison of lifts is over their specified starts, so it also identifies that map. Strict table equations remain in their own presentation. With either direct presentation and a fixed comparison of forward equivalences, left inverse data with their law form a contractible fiber of precomposition, and right inverse data with their law one of postcomposition. This compares the two inverse laws separately. It does not force two prescribed laws for a single inverse to satisfy a triangle. These identifications finish the proof of the construction theorem and the two conditional comparisons.

## 8. Dependencies, witnesses and conclusions

### Concordance with the frozen interfaces

The three shared headings remain open topic statements in the frozen text. This paper uses one reading of them by reference to the following already specified definitions. It introduces no new shared rule. The finite poset theorem in Sections 1–5 and the plain comparison in Section 6 specialize to the original sites. Only that specialization is used in the calculus, implementation audit and particular presentation comparisons.

| Interface | Exact interpretation used here | Consumers to check if changed |
| --- | --- | --- |
| Judgments | X transition table and scoped premises, Y substitution, Z–Z4 equality and algorithms over the frozen C1 judgments and equality policy. B and C distinguish the judgments being modeled | obstructions, models, calculus, HCFP, synthesis |
| Models | A–H ordinary sites, I–K split sets, L–S two space modes and sizes, AA–AD extra bounds for a finite split segment | models, calculus, HCFP, synthesis, also obstructions for changes of site or tested mode |
| Comparison | K for sets, O and S–W for spaces and direct presentations, AE–AN for boxed codes, variance, paths and moving faces | HCFP and synthesis, with K and S–W as fixed inputs |

In particular C1's diagonal has no exchange with the chain reflection. The ordered and lattice binders live in different blocks. C1 reversal is distinct from ambient reversal and from the right adjoint of power. The corrected canonical discreteness assumption concerns interpretation of an external statement. It changes no old rule.

### Proof and assumption table

Each row inherits **all four tags** of the corresponding column in Section 1. Here “spaces” always means the derived column. “Split” includes the additional choices and bounds of Section 7. Reflection refers to chain locality unless normalization is explicitly indicated. Extensionality in a semantic row means the displayed map on paths or sections. No row uses judgmental equality reflection or resizing.

| Conclusion and appendix | Inputs and tag column | Reflection, extensionality, detection | Coherence and level |
| --- | --- | --- | --- |
| Site and restricted power A–B, D–G | sets, small categories and probes | density, only the stated edge and term tests | hom bijection at each level, set parameters |
| Two family operations C | sets, A and category of elements | no locality, factorization test for C2 | literal evaluation for C1 of that appendix, C3 for extra adjoints |
| Set comparison H–K | sets, A–G and split codes | comparison unions, unique lifts, local bases in K | decoded isomorphism, codes at successor |
| Space criterion and crisp action L, Q, Section 2 | spaces, density and small tests | powers of test objects, no locality premise | global mapping equivalence over spaces, $Fg$ on inputs, preserves relative bound |
| Relative equivalence M–O, Section 3 | spaces, chain splitting, least elements | slice adjunction, graph retract, prepend, no Segal base | all maps and pullback strings, same fibers bound |
| Ordinary and direct universes P | spaces, descent and initial tests | univalence by cores, independent of root | $i$ fibers and $i+1$ codes, inclusions cartesian |
| Amazing predicate R, AH–AI | spaces, P, Q and Section 4 | paths of sections, pointed truth, no assumption of classified lifts | proof at $i$, root used at $i+1$, boxed subtype code in type at $i+2$ |
| Comparison S and exchange | spaces, O, P, R when using root | relative unit, full map objects and equivalences | Yoneda with decoding and base change, no equivalence of ordinary universes asserted |
| Directed diagrams T–V, AL–AM | spaces, N–P, S, first vertex and descent | spine and horn, function paths and univalence, detection only on maps of positive families | ordinal operators, two inverse laws and path-to-iso, tuples at $i+1$ |
| Triangulated audit AE–AG and AK | spaces, full cubes, V and P–Q | modal paths, canonical discreteness, cube separation, duality and negative products | crisp parameters, bundles at successor, no lock identities |
| Boundary transfer AH and AN | spaces, M, O, S, section limits | relative local target, reflexivity boundary, plain extensions | pullback of whole prescribed diagram, levels by maximum |
| Finite rules X–Y and open AJ | formal, old annotated rules, $k$ for AJ | finite shape tests and entailed patches only | strict lists, no eta, natural levels |
| Conservativity and decision Z–Z4 | formal, X–Y and frozen structural, normalization and checking proofs with new cases | syntactic reflection on sieves, no semantic extensionality | finite segments for normalization, annotated safety choices |
| Realization AA–AD, AJ and AN | split, three generic universes, spaced inaccessibles, generator bounds | plain section fibers, marks checked separately, semantic path witnesses | generic choices once, strict code action, derived classifier comparison |
| Specific comparisons W and AM | presentation choices, Kan example at common sharp bound or J1–J2 at admitted bound | univalence on paths, small replacement and initial comparisons | agreement with decoding, tails and initial segments after interpretation |

### What has been established

**Proved.** The exact retract test controls uniform crisp transposition on the stated full class. The right adjoint realizes $\mathrm{rar}$ and transposes an arbitrary small line predicate on the powered context. For covariance one can independently classify by descent and initial restrictions. The two constructions agree on full cubes with their generic families, transports, $\mathrm{dirglue}$ and the Segal and path-to-isomorphism fields of S-is-rezk-II. Even on the site with $V$ but without its interval product the direct proof works. This distinguishes the use of tininess in the recipe from the hypotheses of directed univalence itself.

**Conditional realizations.** The particular model comparisons require their common size and presentation hypotheses. The split interpretation supplies the line reader by isomorphisms and proof sections by generic choices. The open derivation supplies the types, transposition operations and trace and patch computations. The semantic equivalences and chosen witnesses are additional to that derivation.

**Obstructed.** Full simplicial transposition, totality of the ambient tiny lattice, a natural unrestricted internal hom adjunction for this nonterminal interval, and the arbitrary-equivalence test for discreteness all fail in the indicated settings. The comparison union cannot support arbitrary nonlocal targets. Stronger inverse conversions fail the normal form test for the present rules.

**Open.** A closed syntactic construction replacing the supplied line reader and generic directed witnesses, normalization for a language extended by such operations, and a strict interpretation of the entire external multimodal implementation would require further work. For marked transfer one would need a separate comparison of the observers and their admissibility predicates. The results here neither establish such a comparison nor assert that every alternative synthetic classification needs a root.

### Primary references for the construction

Page locators count PDF pages except where journal pages are indicated. Historical comparisons are distinguished from imports in Sections 2–7.

* Buchholtz and Morehouse, Varieties of Cubical Sets, 1701.08189v2, pp. 4–6, Definitions 1–2 and Proposition 1. Streicher and Weinberger, Simplicial sets inside cubical sets, Theory and Applications of Categories 37(10), 2021, Section 2, journal pp. 277–278.
* Licata, Orton, Pitts and Spitters, Internal Universes in Models of Homotopy Type Theory, 1801.07664v4, pp. 11–13, Theorems 5.1–5.2 and Remark 5.3. Riley, A Type Theory with a Tiny Object, 2403.01939v1, pp. 13–14, Proposition 3.14. Nuyts and Devriese, Transpension, 2008.08533v5, pp. 16:33–35, Theorem 6.31 and Section 6.7. These are precedents for crisp coding and distinctions among adjunctions.
* Lurie, Higher Topos Theory, 9 April 2017 revision, pp. 53, 57, 90, 107, 276, 338, 343, 345, 566–567, 903, 906. Use the core, spine, density, descent and presentation results specified above.
* Gratzer, Weinberger and Buchholtz, Directed univalence in simplicial homotopy type theory, 2407.09146v2, Axioms 1–10 and Proposition 3.2 pp. 12–14, Lemma 3.17 pp. 15–16, Definition 4.8 p. 19, Lemma 4.15 p. 21, Definition 5.2 and Convention 5.3 p. 22, Definition 5.10 and Lemmas 5.11 and 5.13 p. 24, Definition 6.1, Lemma 6.2 and Theorem 6.5 p. 27, Lemma 6.10 p. 29, Theorem 6.13, Definition 6.14 and Lemma 6.15 pp. 30–31, Lemma 6.16, Corollaries 6.17–6.18 and Lemma 6.19 p. 31.
* Cavallo, Riehl and Sattler, Directed univalence for simplicial objects in an infinity-topos, 2607.02420v1, Theorem 2.2.4 and Lemma 2.2.7 p. 9, Definitions 4.2.2–4.2.3 p. 37, Proposition 5.1.4 p. 47, Definition 5.2.4 p. 49, Constructions 6.1.2, 6.1.4, 6.2.1 and 6.2.3 pp. 53–55, Theorem 6.2.5 p. 57 and Corollary 6.3.7 p. 59.
* Shulman, All (infinity,1)-toposes have strict univalent universes, 1904.07004v2, pp. 16, 27–28, 32 and 48, Theorem 5.22, Definition 6.1, Proposition 6.8 and Corollary 8.29. The univalence axiom for elegant Reedy presheaves, 1307.6248v2, p. 15, Lemmas 4.3–4.4.
* For comparison with the normalization results see Gratzer, Normalization for multimodal type theory, 2301.11842v4, pp. 27:34–36, Theorems 6.4 and 6.5, Corollary 6.6, Theorem 6.7 and Corollaries 6.8–6.10. The dependent run and moving computations use the separate proofs of X–Z4.
