---
type: research-note
title: "3c III. Assembly from stable cones"
---

[Phase II](../index.md) · [Internal-external comparison and proof extraction (3c)](index.md) · Next → [bridge-tests](bridge-tests.md)

# 3c III. Assembly from stable cones

This is the main derived rule of II. Use I's levels and tags. Write $F:A\to C$, $u:A\to B$, $E=B\downarrow u$, $q:E\to B,p:E\to A$ and $\alpha:q\to up$. At $b:X\to B$ denote the pulled comma by $J_b$, using $q,p$ also for its projections to $X,A$. All products of displays in this chapter mean specified dependent products, with evaluation. We will only need one value. We give a categorical deduction first to specify exactly what structure is extracted.

## 1. A density lemma for modules

In any cosmos let $\mathcal D$ denote its underlying infinity-category (take cores of homs and the coherent nerve). Use a small diagram of probes $G_i$ such that

$$
N:\mathcal D\to\mathrm{Fun}(I^{\mathrm{op}},\mathrm{Cat}_V),\qquad N(X)_i=K(G_i,X)
$$

is fully faithful. Take the probe diagram in $\mathcal D$, so that restrictions are coherent by composition. Equivalently one may supply this diagram of represented functors with its indicated action. Only fullness and faithfulness on the spaces used below and detection of equivalence are needed. Work one level up for this statement. For a module $M$ from $B$ to $C$ write $l,r$ for its projections. At $i,b:G_i\to B$ take the category of lifts in $K(G_i,M)$ over $b$. Call a terminal object there stable if its restrictions along every arrow $j\to i$ are terminal for the restricted problem, including identity.

**Lemma.** Given the fully faithful probe nerve above, $M$ is right represented if and only if the following existence condition holds. For every $i$ and every $b$ in $K(G_i,B)$ there exists an object $m$ of the fiber of $K(G_i,l)$ over $b$ such that for every $v:j\to i$ in $I$, the restriction $v^*m$ is terminal in the fiber over $v^*b$. The identity restriction includes terminality of $m$. No section or compatible selection is part of the condition.

Indeed on a right representation the lifts form the incoming slice at $Rb$, with stable identity. Conversely in $N(M)_i$ take the full subcategory $Z_i$ of all stable terminals in their respective fibers. The condition is invariant under equivalences. Transport along a base equivalence induces equivalence of fibers by cocartesian transport, and a lifted equivalence realizes that transport by the mapping test. This also holds after restriction. Stability and composition therefore define a subdiagram $Z$ (full restrictions on invariant collections are functorial, by the vertex pullback formula of 3b II.3 in spaces).

**Essential surjectivity.** For each $i$ and each $b$ the existence condition supplies an object of $Z_i$ over $b$. This is the only input needed for essential surjectivity of $Z_i\to N(B)_i$. Full faithfulness of $N$ alone gives no such object.

**Full faithfulness.** Fix $m,m'$ in $Z_i$ above $b,b'$. For each edge $a:b\to b'$ the homotopy fiber at $a$ of the map on mapping spaces is

$$
\mathrm{Map}_{K(G_i,M)_{b'}}(a_!m,m').
$$

Indeed $Z_i$ is full, and $K(G_i,l)$ is cocartesian by 3a I.2 and E 7.4.3. Factor through a cocartesian lift in the ambient category of lifts. Its target $a_!m$ need not belong to $Z_i$. Terminality of $m'$ in the entire fiber makes this space contractible. Thus the map on mapping spaces is an equivalence.

Together these facts give an objectwise equivalence $Z\to N(B)$, hence an equivalence of diagrams. Its inverse with comparison followed by inclusion lifts by full faithfulness of $N$ to a section $s$ of $l$ up to identification. The lift with the comparisons has contractible choices by taking fibers on mapping spaces. If necessary realize a section strictly by lifting the invertible comparison along $K(B,l)$.

Set $R=rs$. One-sided module Yoneda evaluates maps $R_*\to M$ at identity to give lifts of $(1_B,R)$, hence gives a map $\rho$ from $s$. In every probe it maps an incoming arrow to its contravariant transport from $s b$, by 3a I.2. It induces an equivalence over each $(b,c)$. In fact the fiber of $M$ at $b$ in that probe is a right fibration over $K(G_i,C)$ by E 7.4.3, and the map from the incoming slice at $Rb$ to it is evaluation by transport from a terminal object above $Rb$. For a lift $m$ over $c$, the fiber of this transport map at $m$ is the space of arrows $m\to s b$ in the category over $b$. This follows by first lifting with fixed target and then fixing the source by a path. Terminality proves the assertion. To pass to total equivalence, the map between the two modules of quasicategories is over the same product. It preserves transport in the two separate directions by E 7.4.3(iii). For an explicit mapping-space check, fix projected arrows in both coordinates. Push the source forward in the first and pull the target back in the second. The fiber of the mapping space is the space of vertical arrows between the resulting objects, by the two universal lift properties. These spaces compare by the fiber equivalence. Essential surjectivity holds already fiberwise. Hence $N(\rho)$ is an equivalence, and density and I's general slice criterion (3a I.1) finish the proof. The argument proves representability without supposing external vertices detect maps.

## 2. Extracted construction

Use the lemma with the following structural operation. Take the single value

$$
M=\Pi_{q\times 1_C}(p\times 1_C)^*F_*
$$

as a module. Precisely, evaluation from the pullback is to represent maps of spans into the indicated right representation, naturally on the spaces of maps from arbitrary probes over $B\times C$. Equivalently one can use the enriched slice product of 3a II.2. For fixed $b,h:X\to B,C$ respectively the fiber of lifted maps is thus

$$
\mathrm{Nat}_{J_b}(hq,Fp).
$$

This is an operation on a hom display with no limit premise or solution in $C$. Its evaluation induces the right action by precomposing cones. To check this for an arrow $a:h'\to h$, lift it backward in the $C$ leg over fixed $b$. Evaluation carries that lift to a square of arrows into $Fp$ over $J_b$ with target side identity. Splitting the square identifies its new source with precomposition by $a q$. The same evaluation on simplices gives the paths for this assertion.

At $G_i,b$ the terminality test for $(z,\lambda)$ is exactly that for every $h:G_i\to C$

$$
\mathrm{Nat}_{G_i}(h,z)\longrightarrow\mathrm{Nat}_{J_b}(hq,Fp),\qquad a\longmapsto\lambda(aq)
$$

be an equivalence. Indeed the fiber over a competing cone is its mapping space to the proposed object of the right fibration, by the calculation in section 1. For every $i$ and every $b:G_i\to B$ require a cone $(z,\lambda)$ for which the displayed test holds on every restriction $v:j\to i$, including identity, with every apex $h:G_j\to C$ there. In a general cosmos this existence is an additional hypothesis, separate from density and existence of the module product. This is the extracted pointwise premise. It is necessary and sufficient for enriched pointwise extension under the specified structure. Sufficiency follows by section 1, then pasting $\rho$ into the product evaluation. By 3a II.1-2 this yields the cell $\epsilon:Ru\to F$ by reading at the identity into $Rb$ and at $1_{ua}$. More explicitly the probe comparison is

$$
z\longmapsto(\epsilon p)(R\alpha)(zq)
$$

with $\alpha$ pulled to $J_b$. One-sided Yoneda and restriction at identity identify the pasted cell with this formula, including the path from the preimage. For every string $L$ from $B$ to $C$ it induces

$$
\mathrm{Cell}(L;R_*)\simeq\mathrm{Cell}(u_*,L;F_*)
$$

by evaluation on the total probe of $L$. This is the enriched module comparison, and the reverse implication follows by taking the representable tests in 3a II.1. Necessity of the pointwise premise now follows by restriction of the cone formula. If only a module extension is available, the right representation or right adjoint to its first leg of 3a II.2 suffices instead of this density argument. If a proposed cell is given, the all-probe comparison alone is necessary and sufficient in any cosmos.

## 3. Derivation of the structure and agreement with internal limits

In I take $G_i$ the reflected representables of the presentation. The entire diagram $N$ is fully faithful. Indeed its complete nerves are precisely the simplicial presheaves of values of internal categories, by I.1. Natural maps of these diagrams are the same space as maps of simplicial presheaves by interchange of diagram indices and fullness of complete Segal spaces. The localization inclusion is fully faithful on such maps. For a flat slice take the analogous density system, e.g. the reflected representables over $S$ indexed by the category of elements of the presheaf $S$. To see fullness, a presheaf over $S$ is recovered by taking fibers at its generalized elements and conversely dependent sums over $S(i)$ with their restriction maps recover the presheaf. This is the space family equivalence on every value, with the restriction maps and all their compositions. Apply in each degree. The probe diagram need not consist of projectives.

Use 3b III.1 to form the positive product on $C^{\mathrm{op}}\times B$ with value the sections of the joined hom into $Fp$. It classifies $k:B\to P(C)$. The product needed in section 2 is a priori different. Its base has the unreversed $C$ leg. In fact it is represented by the comma with entries

$$
yc\to kb .
$$

For every ordinary $X$ over $B\times C$, with coordinates $b,h$, maps into this comma over the product are transformations $yh\to kb$ in $[X,P(C)]$. Use the classifier arrow comparison of 3b II.2 and transpose the positive product. One obtains maps of displays on $J_b\times C^{\mathrm{op}}$ from the family of $y(hq)$ to the family of $y(Fp)$. Reversing classification on these maps and using full faithfulness of $[J_b,y]$ gives exactly transformations $hq\to Fp$. These are sections of the pulled arrow display with the prescribed ends. This is 3b III.3 with the parameter $X$ retained. It is natural on the whole slice by transposition. Thus even the ambient dependent product of the unreversed displays is this categorical comma by Yoneda. Its projections are a module by 3a I.2. Applying the formula also to $X\times\Delta[n]$ with fixed structure map gives the enriched slice assertion of section 2. Evaluation on the tautological input gives its evaluation morphism. The argument requires the extra level for presheaves only in deriving the structure. If $A,B,C$ are at the working bound, the ambient product of the hom display stays at that bound by 3b I.1-2, and its identification in an enlargement proves categoricity and the gap tests there and below.

For a generalized flat $b$, the internal test on a cone is invertibility of the map from $yz$ to $kb$ that it classifies. On an arbitrary generalized $c$ this says exactly that precomposition into the cone is an equivalence of spaces after every further restriction, by 3b III.2-3. At a probe $G_i$ the same condition is obtained by using just all probe restrictions and all their apices. Indeed to check the map of presheaves use the positive display comparison at degree zero on $G_i\times(C^{\mathrm{op}})_0$, testing all reflected representables there. In making this assertion the probe system must include **all maps of probes into $G_i$ in the topos**, or use the following correction for localized representables. For the density diagram on the original $J$, arrows from $j$ to $i$ need not exhaust these maps. Take the full small infinity-subcategory on the reflected probes, adding all such arrows. Full faithfulness persists. To prove this, let $d:J\to I$ be the enlargement map. For a local object $Y$ its restricted presheaf on $I$ is right Kan extended from $J$ since at $G$ the extension reads maps from the restricted Yoneda presheaf of $G$ to that of $Y$, exactly $\mathrm{Map}(G,Y)$ by fullness on $J$. Apply degreewise and use limit closure of complete Segal spaces. Restriction on maps between these extensions is fully faithful. This proves the needed density with all arrows and the same argument works in flat slices. In detail, for the presheaf calculation the counit on $J$ is the identity under the mapping-space identification at the reflected representable by Yoneda. The same counit is therefore invertible degreewise on each restricted complete nerve. The adjunction then identifies maps between the extensions with maps between their restrictions. No density assertion about global objects is used.

For an eligible internal $F$, apply 3b III.2 at each $b:G_i\to B$. Local limiting cones give local pairs $(z,yz\simeq kb)$. The space of such pairs is a proposition in the slice by full faithfulness of $y$ (3b II.3). The pairs therefore agree with all descent data up to contractible choice and descend to a pair over $G_i$. Its cone passes the test after every restriction by pullback of the presheaf equivalence. This proves the existence required for essential surjectivity in section 1, without a simultaneous choice of cones or an assumption that $C$ admits other limits. Conversely a stable terminal cone at each $i,b$ gives a presheaf equivalence there by the preceding test. Thus the representability mono over $B_0$ pulls back to an equivalence at every such $b$ and is an equivalence by joint detection. This proves equivalence of the premises.

In the direct interpretation the pair $(R,\beta:yR\simeq k)$ gives a section of this very comma. Its cone is terminal on every restriction by the moving calculation. In the extracted interpretation the section constructed by density has the same characterization. Both land in $Z$ and compare in the contractible fiber over identity of maps into $Z$. On the module this comparison identifies transport with precomposition by the incoming arrow by section 2. Hence the pasted evaluation acts on $c\to Rb$ by first applying $R\alpha$ and then $\epsilon p$ after that arrow. Restriction at the two identities is exactly the inverse to 3b III.3's transpose, by evaluation of the pulled product on the identity section $A\to E$. In particular this comparison preserves the **given counit**. Neither a choice of unrelated isomorphisms on objects nor agreement of components of the legs is used.

## 4. Assembly in the diagram and changes of base

Take the full eligible $D\subset[A,C]$ of 3b III.2, cut out on objects by the universal quantification of the above local representability mono over $B_0$, then pulled back on tuples of vertices. Use evaluation $F:D\times A\to C$. For the family version of section 2 replace the first output leg $B$ by $D\times B$, use $D\times E$ and pull the incoming hom of $C$ to $(d,a,c)$ with entries $c\to F(d,a)$. This is a module by restriction. The product and comma calculation in section 3 applies with the extra coordinate throughout, by 3b III.1-3. Thus its probe tests at $(d,b)$ use just $J_b$ with $d$ pulled along $q$. For each $i$ and $(d,b):G_i\to D\times B$ the defining condition on $D$ gives local limiting cones at $(d,b)$. Section 3 descends the pair and supplies a terminal lift stable on every restriction, now restricting both coordinates together. Thus section 1 gives a single $R:D\times B\to C$. Identity restriction gives $\epsilon:R(1_D\times u)\to F$. To check this last step with parameters, the cone at the generic $(d,b)$ reads $R(d,b)\to F(d,a)$ on $D\times E$. Restriction to $D\times A$ is invertible on these transformation spaces by 3a II.1 **in the slice at $D$**, applied to the constant shape maps and the variable functors into $D\times C$. Indeed a vertical transformation there is exactly a transformation of the $C$ components. Thus the inverse pastes $R(d,\alpha)$.

On every $X$ with index $d:X\to D$, variable $b,h$, the product test gives the enriched comparison of section 2 with $F(dq,p)$ on the right. This is exactly the slice test in 3a II.4 and it survives every parameter substitution. It also proves the total pointwise assertion along $1_D\times u$. Its larger comma adds an arrow $d(x)\to d'$ to each entry. Restrict to identity in that coordinate. The projection forgetting this arrow has that section and a transformation from section times projection to identity given by the arrow (the minimum contraction), fixed on the section. The apex is constant in this extra coordinate. Inverting restriction extends by applying $F$ to that transformation. The two homotopies are the unit at identity and naturality of a cone along the contraction. Thus the larger comparison reduces to the same one. For general cosmoi this family rule records the family product, the module and density, the indexing object with existence of a restriction-stable terminal lift at every $i,(d,b)$ and, only for currying, the indicated functor objects. One can take any supplied family of eligible inputs. No general comprehension axiom is imposed.

**Naturality of the designated cell.** The direct and extracted sections compare over the whole $D\times B$ by section 3. Apply module evaluation to this comparison and restrict first to the incoming identity and then along $1_D\times j$, where $j:A\to E$ inserts $1_{ua}$. The result is a path of counits after identifying the two $R$'s. Both restrictions commute with pulling the parameter back along $D'\to D$. The pulled section is still universal by the moving comparison above, so a newly assembled section, when constructed there, compares with it by the same universal property. The comparison of solutions with its counit path is unique up to contractible choice by 3a II.1 in the parameter slice. This also gives compatible paths on composites. For a transformation $a:d\to d'$ the square is

$$
\epsilon_{d'}\circ (R(a,-)u)\simeq F(a,-)\circ\epsilon_d .
$$

It is obtained by restricting the single cell over $D$ to that edge. Restricting to any simplex supplies the compatible higher squares. Thus currying, when available, gives the functor from $D$ to $[B,C]$ with action on $a$ the transpose of the right side. The unpasted comparison in every parameter gives the unit when all diagrams qualify and agrees with the adjunction of II. For a comparison square the map on each apex is restriction along the functor sending $t:x\to u'a'$ to $\theta_{a'}\circ wt$, since both pastes use that composite. Thus exactly the indicated cone restrictions of 3a II.3 are needed, or strong exactness suffices. For change of cosmos require the image paste universal on target probes, equivalently invertibility of the counit mate when a target solution is supplied. Product preservation with evaluation suffices by 3a II.3, even without preservation of the probe diagram if the image representation is used. Slice changes preserve the pointwise answer by 3a II.4. Preserving the *whole eligible domain* additionally requires that the image domain exhibit the target full restriction with its eligibility predicate. An action just on the qualifying image needs no such hypothesis.

## 5. Example without global choices

In sheaves of spaces on the circle the small open site gives the density and size hypotheses of section 3. Take $L$ the double cover of square roots, $A=1+L$ flat discrete, $B$ obtained by adjoining a new initial $o$ and $u$ the inclusion, as in 3b III.4. The category of small groupoids $\Omega_U$ is used one level up. The diagram is $L$ at the singleton and constant $2$ on $L$. In the probe at an open, $J_o$ is the pulled $A$, and at an old object the comma has just its identity locally. Restriction preserves these descriptions even on a disconnected open by decomposition over the disjoint summands. A cone from $h$ at $o$ is a map to $L$ and a map $h\times L\to 2$, so the stable terminal is $L\times 2^L$ with projection and evaluation. The old terminals are the given values. Restriction preserves the exponential by slice adjunction. Thus the density section glues precisely these evaluations. On overlapping trivializations the two bit positions are exchanged with the two names of the roots. The transformation resetting both bits to zero transposes to identity on the first factor and reset on the second by the two projections. The extracted counit is identity on old objects and its paste on each new arrow is the corresponding projection or evaluation. Projection to $L$ precludes a global element at $o$ by the interval sign argument of 3b III.4. Likewise $1\to1+L$ induces a global sections equivalence but fails locally. This exhibits the actual comparison on a nonconstant input and a noninvertible transformation.
