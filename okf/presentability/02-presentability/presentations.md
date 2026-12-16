---
type: research-note
title: "Presentations by generators and relations"
---

[Presentability & HTT](../index.md) · [Accessible and presentable categories, localizations and AFT (P0–P9)](index.md) · Next → [adjoints](adjoints.md)

# Presentations by generators and relations

P0 through P4 are paper proofs. The evidence register compares them with HTT without using the recognition theorem, either adjoint functor theorem, or the existence of Bousfield localizations as premises. P2 gives the small-object construction needed here. P4 gives a direct reflector formula when the target colimits are already available.

**Tags for every result, construction and example P0 through P4. External choice** uses the classical metatheory of K0, simultaneous small presentations, cardinal arithmetic, and in P2 external transfinite recursion with representatives of components. There is no internal choice operation. **Vertex detection** uses V1 through V3 within their hypotheses, Yoneda, pointwise equivalences and pointwise (co)limits in functor categories. **Strict pullbacks** are absent. All fibers and diagonals are derived and all cone comparisons retain paths. **Universe hierarchy / resizing** uses K0 with small standard $i$, supplied strongly inaccessible cuts $\theta_i$, and no resizing. **Cardinal / accessibility rank** uses small infinite regular cardinals. Each use of a larger rank is specified below.

## P0. Ambient bounds and a rank observation

Small diagrams use the standard $i$ even when objects have larger codes. A category under test has some fixed presentation bound $d\ge i+1$. Accessible categories can subsequently be presented at $i+1$ by K5. Mapping spaces are initially computed at $d$. Whenever locally small, factor the mapping functor through the full essential image of $\mathcal S_i$ in $\mathcal S_d$ and use its inverse equivalence there. This keeps the functorial comparisons. The same convention applies to small categories of elements. It asserts no general downward lift. In particular, the collection of all small spaces itself uses $i+1$. See P9 for the simultaneous bounds.

In an accessible category every small list of objects is compact at a common accessibility rank. Start with a witness $\lambda$. K5 supplies a small $\lambda$-filtered presentation by $\lambda$-compacts for each object. Take $\mu$ small infinite bounding $\lambda$, the cell counts of all these diagrams and any additional small cardinals required. At $\rho=(2^\mu)^+$ K6 gives accessibility, and the old compacts are $\rho$-compact by inclusion of index classes. K2 applied to the displayed presentations proves the claim. For a small list of categories use their respective starting ranks in this argument, bounding all the ranks and diagram sizes together. Smallness of the bound uses regularity of the cut and room for exponentiation and successor. For a finite abstract universe stack require these closure and rank data explicitly.

## P1. What accessibility of a reflection means

Let $C$ be accessible. Take an adjunction $L\dashv J$ with $J$ fully faithful, and put $T=JL$ with unit $\eta$. Here and throughout the two directions of such an adjunction are $L:C\to D$ and $J:D\to C$. Identify $D$ with the replete full image. Call a test object local for an arrow $s:a\to b$ if precomposition gives an equivalence from maps out of $b$ to maps out of $a$ into this object. The following are equivalent.

1. $D$ is accessible.
2. $T$ preserves small $\rho$-filtered colimits for some small regular $\rho$ at which $C$ is accessible.
3. The image is closed in $C$ under such colimits for some such rank.
4. The image is the class of objects local for a small list of arrows of $C$.

A continuity witness on $T$ alone can be enlarged together with the rank of $C$ by K6. For any small diagram in $D$ whose composite with $J$ has colimit $x$, the object $Lx$ is a colimit in $D$. Indeed the cone mapping space into $z$ is the limit of maps into $Jz$, hence is represented by $Lx$. This identifies the actual comparison legs by the counit. Thus $D$ admits in particular the filtered colimits at any rank of accessibility of $C$.

For 1 to 2 choose a small full generating presentation $A$ of compact objects of $C$ at a witnessing rank. Apply P0 to their $L$-images, also enlarging for $C$. At the resulting rank, test the comparison from a colimit of $J$-images to $J$ of the colimit by mapping out of each $a\in A$. This gives the compactness comparison for $La$ by adjunction and compactness of $a$. K5 detects equivalences with these tests. Thus $J$ preserves these colimits, and $L$ preserves them by adjunction. For 2 to 3 take the colimit of the units on a diagram of local objects. Continuity identifies this equivalence with the unit at the colimit. In 3 fullness gives creation of the colimits by $J$, hence 2. At this same rank, $L$ takes the small generating compacts of $C$ to compacts of $D$ by the same comparison. Applying $L$ to a presentation of $Jz$ exhibits $z$ as a filtered colimit of these. Their full subcategory is essentially small by K0 and local smallness inherited from $C$. K5 proves 1 at that rank.

Under 2 take the units $\eta_a$ at a small presentation of the rank-$\rho$ compacts. Each $\eta_x$ is a colimit in the arrow category of these tests by K5, naturality and continuity. Mapping into any test object takes this colimit to a limit. Hence locality for the list gives locality for every unit. In particular, $\eta_z$ then has a retraction $r$ by lifting the identity of $z$. Both $\eta_z r$ and the identity restrict along $\eta_z$ to $\eta_z$, so they agree up to path by locality of $Tz$, which follows from the adjunction. Thus $z$ is in the image. The reverse inclusion follows by the same adjunction. Finally for 4 to 3 apply P0 to both endpoints of all tests. The two mapping functors in each test preserve the indicated filtered colimits, so locality is closed under them.

This argument assumes the reflection is given. It neither proves that every reflective inclusion is accessible nor deduces accessibility just from preservation by the left adjoint. Whenever an ambient limit of local objects exists, it is local by the limit property applied to every unit. In particular the inclusion creates those limits.

## P2. Reflection by a small list in a presentable category

Assume $C$ accessible with all small colimits, the definition of presentable. Let $S$ be a small list of arrows. Fix any accessibility rank $\rho$ at which both endpoints of all arrows are compact, available by P0. Define $W$ to be the least class containing $S$ closed under pushouts, small colimits in the arrow category, and two out of three, taken up to equivalence. This is strong saturation. The initial arrow and pushouts give all identities, hence all equivalences. The arrows inverted by mapping into every $S$-local object form such a class, by taking limits of the resulting mapping spaces and using the pullback property. Thus they contain $W$.

For $s_0:a_0\to b$ in $S$ form successive folds

$$
a_{m+1}=b\cup_{a_m} b,\qquad s_{m+1}:a_{m+1}\longrightarrow b .
$$

The restriction of the fold to either coprojection is the identity, and each coprojection is a pushout of $s_m$. Hence all folds belong to $W$. Their domains remain $\rho$-compact by K2, even for $\rho=\omega$, since each step uses only a finite span. The enlarged list is small at $i$.

An object $z$ is local precisely when every map $a_m\to z$ extends along $s_m$ up to path for every original test and every $m\ge 0$. In fact mapping a fold into $z$ gives the diagonal of the previous map of spaces. A map of spaces with all these iterated diagonals, including itself, surjective on components is an equivalence. Its fibers are inhabited. The fibers of its diagonal over pairs in a fiber with the prescribed base comparison are the path spaces between those points. Iteration makes all such path spaces and all higher path spaces inhabited, so each fiber is connected with all homotopy groups trivial. The converse follows from stability of equivalences under diagonals. This checks higher compatibility even though the next construction uses representatives of components.

Starting at $x_0=x$, build a continuous chain up to and including $\rho$. At successor stage for every test on the enlarged list take one map $a_m\to x_\alpha$ per component of its mapping space. Push out the coproduct of these copies of $s_m$ along the joint map to $x_\alpha$. The result is $x_{\alpha+1}$ and the transition is in $W$. All indexing sets are small by local smallness. At a nonzero limit stage use the colimit of the previous chain with its cone. This is external recursion on small ordinal diagrams. At a successor the preceding diagram has a last object, so the specified outgoing map supplies a cone by the universal property of that last object as colimit. At a limit take the union of the coherent initial diagrams before adjoining the cone. In simplicial presentations these extensions can be made on the specified boundary by lifting equivalences along restrictions of functor categories, or by using the cone category on the actual diagram at every stage. Each finite string in the union already lies at one stage. The nerve of every index here is small at $i$, with no requirement that it have fewer than $\rho$ cells.

Induction gives $x\to x_\alpha$ in $W$. At a limit the comparison is a colimit of earlier comparisons in the arrow category since the nonempty initial ordinal segment has contractible realization. The ordinal below $\rho$ is $\rho$-filtered by regularity. Thus every map from a test domain to $x_\rho$ factors up to path through a stage by compactness. The next pushout extends it, so $x_\rho$ is local. This gives a unit candidate in $W$ for every $x$.

Write $J$ for inclusion of the locals. The functor $z\mapsto\mathrm{Map}_C(x,Jz)$ is corepresented by $x_\rho$, since precomposition with the candidate is an equivalence. As $x$ varies, the whole functor from $C^{\mathrm{op}}$ to space-valued functors on the locals factors through the full image of covariant representables. Inverting the fully faithful Yoneda equivalence to that image and taking opposites gives $L\dashv J$. Its unit is equivalent under each $x$ to the candidate by the same mapping property. Thus the construction requires no functorial selection of representatives. P1 gives presentability of the locals and creation of small $\rho$-filtered colimits by $J$.

The arrows inverted by $L$ are exactly the arrows inverted by mapping into locals, by adjunction and Yoneda. Conversely to the earlier inclusion, if $Lf$ is invertible, naturality of the two units at the ends of $f$ and two out of three put $f$ in $W$. For any fixed target $Z$, restriction along $L$ identifies functors out of the locals with the full subcategory of functors out of $C$ inverting $W$. Restriction along $J$ is inverse using the unit and counit, naturally also on transformations. For functors preserving all small colimits it suffices to invert $S$, since the inverted class is then strongly saturated by pointwise colimits and pushouts. The descended functor preserves colimits because a colimit of locals is obtained by reflecting the ambient colimit and the unit is inverted. This proves the universal property including all transformations.

Consequently in a presentable category accessible reflections up to equivalence over the source correspond to strongly saturated classes generated by small lists. Indeed P1 supplies a list for every such reflection, whose local image determines the adjunction by the mapping property. P2 recovers exactly its inverted class. No claim about arbitrary large generating classes is needed.

## P3. The six recognition tests

Use $C^\kappa$ for the full subcategory of $\kappa$-compact objects whenever the requisite filtered colimits exist. The following conditions on $C$ are equivalent.

1. $C$ is accessible and admits all small colimits.
2. $C$ is accessible and $C^\kappa$ admits $\kappa$-small colimits for every small infinite regular $\kappa$, with filtered colimits in $C$ available at these ranks.
3. For one such $\kappa$, $C$ is $\kappa$-accessible and $C^\kappa$ admits $\kappa$-small colimits in its own right.
4. $C$ is equivalent to $\mathrm{Ind}_\kappa(A)$ for a small $A$ with $\kappa$-small colimits.
5. $C$ is an accessible reflection of $P_i(B)$ for some small $B$.
6. $C$ is locally small and cocomplete for small diagrams, and for some small regular $\kappa$ has a small set of $\kappa$-compacts such that every object is a small colimit of a diagram valued in the full subcategory on that set.

From 1, K2 and fullness give 2. Taking an accessibility witness gives 3. Under 3 choose a small presentation $A$ of $C^\kappa$. K5 gives 4, without having to guess whether the inclusion preserves the colimits computed within $C^\kappa$.

For 4 to 5 form the following arrows in $P_i(A)$, one for each diagram $a:K\to A$ with fewer than $\kappa$ nondegenerate cells, using Yoneda $y$ and its colimit cone comparison for $b=\mathrm{colim}_K a$.

$$
r_a:\mathrm{colim}_{k\in K} y(a_k)\longrightarrow y(b).
$$

Choose diagrams up to equivalence and recode the shapes as in K6. There is a small list. The space of colimit cones is contractible, so the tests are independent of the chosen cones. Even when $\kappa=\omega$ the list is only required small at $i$. Both endpoints are $\kappa$-compact by evaluation and K2. Mapping $r_a$ into $F$ gives exactly the map from $F(b)$ to the limit of $F(a_k)$ on the opposite shape. By K3 the simultaneous local objects are precisely $\mathrm{Ind}_\kappa(A)$. K6 and pointwise colimits give presentability of the ambient presheaves at rank $\kappa$. Thus P2 gives the reflection at this same rank. In particular $y$ into the locals preserves these colimits, by mapping into each local object. This proves retrospectively the ambient preservation for the inclusion in 3.

From 5, P1 gives accessibility and the reflected colimit calculation gives all small colimits, proving 1. Also at a continuity rank of the inclusion, the reflected representables are compact by the mapping test of P1 and evaluation. Applying the reflector to the density presentation of an included object proves 6. Local smallness follows from fullness. From 6, let $A$ present the small full subcategory on the specified set, using K0. Take the full subcategory on the colimits in $C$ of $\kappa$-small diagrams in $A$. Its objects are compact by K2 and its essential smallness follows by the same shape count and K0. Any given small colimit presentation from 6 is the $\kappa$-filtered colimit of its partial colimits over simplicial subsets with fewer than $\kappa$ cells by the union argument of K6. The partial colimits assemble by their universal property. K5 proves accessibility at the stated rank. This completes the cycle.

In fact, starting at any accessibility witness $\lambda$ for a presentable $C$, one gets accessibility at every small regular $\kappa\ge\lambda$ by 6, since the original compact generators are still compact and supply small colimit presentations. Below the witness, closure under existing colimits and accessibility remain distinct. For a general accessible category without cocompleteness keep K6's rank conditions.

## P4. The specified restricted Yoneda adjunction

Suppose now that $C$ is $\kappa$-accessible and cocomplete. Present all its $\kappa$-compacts by $j:A\to C$ as in P3. Define

$$
N(x)(a)=\mathrm{Map}_C(ja,x),\qquad Q(F)=\mathrm{colim}_{(a,t)\in E_F}ja .
$$

Here $E_F$ is the small category of elements. The second formula is the left Kan extension of $j$ along $y$ since $E_F$ is the Yoneda comma index. The full-inclusion extension argument of K4 applies with all small colimits. Directly, mapping $QF$ to $x$ gives the limit of $N(x)(a)$ over the opposite elements, which K3 identifies with $\mathrm{Map}_{P_i(A)}(F,Nx)$. The map takes a competitor to its composites with the legs. On a change of presheaf those legs pull back by the induced map on elements. This is the natural comparison for $Q\dashv N$, and makes $Q$ cocontinuous.

The K5 equivalence $E:\mathrm{Ind}_\kappa(A)\to C$ restricts to $j$. Thus $NE(F)(a)$ is naturally maps from $ya$ to $F$ in Ind, hence $F(a)$, with evaluation on the given leg. This identifies $N$ with the inclusion after the inverse of $E$, proving full faithfulness and identifying the counit with the colimit comparison $QNx\to x$. Its image is cut out by exactly the $r_a$ of P3. In particular $N$ creates small $\kappa$-filtered colimits, and it creates small limits since locality is preserved by limits. Presheaves admit these limits pointwise, so $C$ is complete. Creation here means the specified comparison up to equivalence of cones.

For a cocomplete target $Z$ at any fixed bound, restriction along $j$ identifies small-colimit-preserving functors $C\to Z$ with functors $A\to Z$ preserving $\kappa$-small colimits, with all transformations. Indeed K4's extension argument on all presheaves gives the colimit-preserving extension of any $f:A\to Z$. For clarity, the same formula as for $Q$ has mapping space into $z$ given by maps from the lifted presheaf to $a\mapsto\mathrm{Map}_Z(fa,z)$, evaluated at the larger space bound. This sends small colimits to limits and every colimit-preserving extension is forced on the density cones, including its transformations by the full-inclusion Kan extension theorem. The extension inverts $r_a$ precisely when $f$ preserves that cone. Apply P2. This also proves the functor statement when $A$ in P3(4) is used directly, without closure under retracts.

The proof uses the entire compact part for the colimit relations in the first formula. For an arbitrary small full set of compact generators at the given rank under filtered colimits, K5 still identifies the image of the nerve with Ind, but the displayed relations on that smaller domain require the stated source colimits. For example, a single point generates spaces under arbitrary small colimits. Its full subcategory has an initial object whose image in spaces is not initial. Using the empty relation there would force the value of every presheaf to be contractible. Generation under arbitrary colimits alone does not justify this presentation.
