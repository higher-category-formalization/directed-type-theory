---
type: research-note
title: "Filtered shapes, elements and compact generation"
---

[Presentability & HTT](../index.md) · [Kappa-smallness, Ind_kappa and marked section ranks (K0–K6, M1–M6)](index.md) · Next → [marked-ranks](marked-ranks.md)

# Filtered shapes, elements and compact generation

This is a paper reconstruction of HTT with additional comparison arguments. The evidence register identifies the external theorems. In particular K3 below gives a mapping-space proof of closure in place of a strict diagram calculation. K6 makes the change of rank explicit.

**Tags for every statement and proof K0 through K6, including examples. External choice** means classical external cardinal arithmetic, representatives of small equivalence classes, and the approved model comparisons. No internal choice of cones or of representatives. **Vertex detection** uses pointwise functor equivalences and pointwise colimits (HTT 5.1.2.3), Yoneda, and the specific V1 through V3 comparisons for the Stage 3 reading. No global points principle. **Strict pullbacks** are absent. Use derived comma categories and spaces of lifts with boundary paths. **Universe hierarchy / resizing** and **cardinal / accessibility rank** are as in K0 throughout. No resizing.

## K0. Accounts for size

Write $U_i$ for the small standard and $\theta_i$ for its external cardinal cut in a tower of nested strongly inaccessible bounds supplied as parameters. Fix a small infinite regular $\kappa<\theta_i$. All small diagrams, including filtered indices, use this same standard. Use small simplicial presentations or specified equivalences to them. Local smallness means small mapping spaces. An essentially small category has a small presentation, a stronger condition than a small set of object classes alone. In applying this criterion one can restrict to representatives in a complete Segal presentation. The object space on those components is small up to equivalence since each component is the delooping of its small automorphism space (the bar construction is countable in degrees). The arrow space is then small by its fibers and all higher spaces by Segal. Recoding these spaces coherently is possible by the equivalence with the full category of essentially small spaces, using external presentations. Equivalently use HTT 5.4.1.2 at the cut.

Use the direct classifier of Stage 3. A small $C$ has a code in $\mathrm{Cat}'_i$. The category $\mathcal S_i$ of small spaces, the presheaves $P_i(C)=\mathrm{Fun}(C^{\mathrm{op}},\mathcal S_i)$ and their replete full Ind subcategory admit presentations at $i+1$, with codes in $\mathrm{Cat}'_{i+1}$ at $i+2$. For example there are at most $\theta_i$ isomorphism types of small simplicial presentations by recoding on ordinals below $\theta_i$. Small inputs and outputs give small spaces of transformations by the small diagram of mapping spaces, or directly by maps of small right fibrations and their simplicial homotopies. Replacement on small inputs stays small by the tower bounds. A full subcategory selected by an external predicate retains the ambient bound. This does not assert a new C1 predicate. A target $D$ can have any fixed presentation bound $d\ge i+1$. Use $d$ also for functors into $D$ from these sources, $d+1$ for their classifier and $d+2$ if coding that classifier. Collections require room above the actual inputs. Use $\mathcal S_d$ for large mapping spaces, without enlarging the colimit standard. The embedding of small spaces preserves small limits and colimits. The same constructions of derived limits and colimits on small presentations, by small diagram replacements and realization, compute them in either bound.

A finite stack of Lean levels parametrizes these size roles separately. For a simplicial set with simplices in Type $u$ count the dependent sum over natural degrees of the subtypes of nondegenerate simplices. For a cardinal at level $v$ compare both cardinal lifts to one common level $w\ge\mathrm{max}(u,v)$. A lift keeps cardinality by the equivalence on underlying elements and is order reflecting by transporting injections back. Supply a representative type of size $\kappa$ at the indexing level. A higher-level inequality alone provides no judgmental lowering. A family of all small shape codes lives one level higher. A predicate valued in Prop does not lower the data it quantifies over. The abstract stack version needs closure and comparison theorems for the stated small diagram operations and any rank witnesses used. It proves no existence of an inaccessible in a fixed Type. The inaccessible interpretation is the model assumption in the archived split construction. For a split application take $n$ to include all expression levels, $p$ all proof trees actually used, and $h\ge\mathrm{max}(n+1,p)$. For example including the second classifier as a value charges level $i+2$. Coding that value as a type charges $i+3$. Keep the frozen bottom frame, safety, certified deduction and dependent realization requirements separately. This numerical bound grants no derivation.

## K1. Cells, cones and the three predicate contracts

These are intended mathematical contracts for IsKappaSmall, IsKappaFiltered and IsKappaRightExact. No claim about declaration names in any library.

1. For a simplicial set $K$ require $|\mathrm{nd}(K)|<\kappa$ summed over all dimensions. Each simplex is a degeneracy of a unique nondegenerate one along a unique ordinal surjection. Indeed strip degeneracies by decreasing dimension. For uniqueness, the adjacent pairs collapsed by a minimal presentation are precisely the indices of possible single degeneracies. If a presentation misses such a collapse, choose a section of its surjection through both adjacent entries. Restricting the competing degeneracy along it would degenerate the minimal simplex. The collapsed pairs determine the surjection and any section recovers the simplex. There are countably many possible degeneracies per generator. Thus for uncountable regular $\kappa$ the test is equivalent to counting all simplices, and to the separate degree bounds by regularity. At $\omega$ even a point has infinitely many simplices and the nerve of a nontrivial finite group has finite degrees but infinitely many nondegenerates. Use finite cell count. A face closure of a single generator needs only finitely many generators. A union of fewer than $\kappa$ small cell sets is still below $\kappa$ by regularity. Opposites preserve the count. Joins have at most the product of the two counts each increased by one, since a nondegenerate join simplex has nondegenerate pieces, allowing the empty piece. Products also stay below the bound. Over generators of dimensions $a,b$ the two surjections in a nondegenerate pair cannot collapse a common adjacent pair, hence the dimension is at most $a+b$ with finitely many possibilities per pair. No countable closure at $\omega$ is used.
2. For an infinity-category $I$ require that every $K\to I$ as in (1) extend to the right cone, including $K=\emptyset$. Use existence, without a specified selection. Equivalently the category of cones is inhabited. This is invariant under categorical equivalence by the comma comparison (HTT 5.3.1.11), so a presentation with literal extensions tests the derived problem. A diagram on another such shape into the cone category amounts to a diagram out of a join, so the cone category itself is $\kappa$-filtered. Its realization is contractible by HTT 5.3.1.20. This last assertion concerns groupoid completion, not uniqueness of cone objects. For posets the criterion says exactly that every subset of size below $\kappa$ has an upper bound, by testing discrete sets and then bounding the vertex images. Thus the ordinal $\kappa$ is a small filtered index of this rank but fails (1), and a discrete pair passes (1) but fails (2).
3. For $f:A\to B$ require that base change of every right fibration over $B$ with $\kappa$-filtered total have $\kappa$-filtered total over $A$. The test can be restricted to representable right fibrations, by HTT 5.3.2.5. Thus it suffices to test the comma categories of pairs $(a,f(a)\to b)$, at any common presentation level containing the inputs. This also compares larger test universes, since the comma test and (2) are absolute under the given lifts. In detail every shape of size below $\kappa$ recodes on small ordinals, using also countably many degeneracies, and the diagrams and extensions for fixed small presentations are unchanged. Right exactness implies preservation of existing $\kappa$-small colimits by HTT 5.3.2.9. When $A$ has all of them the converse holds. Indeed take the colimit of the projected comma diagram. Preservation factors its given cone to $b$ through the image apex with its full compatibility, giving a comma cone. With no existence hypothesis the empty category mapping to a point preserves every existing colimit but fails the comma test.

These tests differ from continuity, meaning preservation of small $\kappa$-filtered colimits. For example the constant functor at the top of the two-element chain preserves such colimits by nonemptiness, but loses the initial object. Conversely the map from the ordinal $\kappa+1$ to the two-element chain detecting its top preserves every join of fewer than $\kappa$ elements by regularity but loses the supremum of $\kappa$ itself.

For synthetic use feed the discrete horizontal shape to V1 and V3 and keep the cone comparison on the given diagram. Do not count simplices after completion. The categorical family of test shapes given by the categorical reflections of all shapes in (1) gives the same commutation test as K2, since diagrams, cones and their comparisons into categories are unchanged by reflection. This matches the role of a family of strict tests in Synthetic Category Theory 17.2.3. No equality of the literal cell predicate with the class saturated by commutation is needed.

### K1 continuation. What the cone observer sees

For a diagram $a:K\to I$ in a complete target, use the category of cones given by the pullback of the arrow category of $\mathrm{Fun}(K,I)$ along the pair consisting of $a$ and the constant-diagram functor. For a proposed apex $b$ the space of choices is

$$
\mathrm{Map}_{\mathrm{Fun}(K,I)}(a,\mathrm{const}(b)).
$$

The V1 power comparison on $K$ times an ordinal carries this object and its fixed boundary to the corresponding analytic arrow object. V3 compares the resulting transformations with join cones. Thus K1(2) tests nonemptiness after allowing $b$ to vary. A colimit instead tests whether a particular choice induces the mapping equivalence from its apex to each competitor. These tests have different quantifiers. For example both identity and the nonidentity arrow are cones on the bottom vertex in the two-element chain. Only the identity is a colimit.

For a varying parameter the same pullback describes the family of choices because the power comparison is natural also in the parameter. Existence separately on closed diagrams does not supply a section of that family. Even the cone choices in the example form a category with two inequivalent objects. Passing to the contractible realization of the cone category in the filtered case would forget this distinction. The K results use the external existence test and transfer the specified cone and its map when supplied. Any promotion in the internal language still needs the approved terminal-image or descent argument in its proper domain.

## K2. The analytic input and its diagrammatic consequence

For small $I$ import HTT 5.3.3.3. Condition K1(2) is equivalent to the colimit functor on $I$-diagrams of spaces preserving all limits of K1(1) shapes. Apply this also at a larger mapping bound with the same $\kappa$ and $I$. The poset reduction and homotopical commutation are analytic inputs. Counting simplices alone would only give a factorization argument for sets.

In any $D$ admitting these filtered colimits define $x$ compact at $\kappa$ by continuity of $\mathrm{Map}_D(x,-)$. Retracts preserve the condition since the comparison arrow is a retract of the original comparison. For an existing colimit of compact objects $x_k$ over $K$ as in K1(1), the comparison is the composite

$$
\mathrm{colim}_a\lim_{k\in K^{\mathrm{op}}}\mathrm{Map}(x_k,z_a)\simeq\lim_{k\in K^{\mathrm{op}}}\mathrm{colim}_a\mathrm{Map}(x_k,z_a)\simeq\lim_{k\in K^{\mathrm{op}}}\mathrm{Map}(x_k,\mathrm{colim}_a z_a).
$$

The universal cone identifies the ends with the two tests for the apex. Projection to $k$ is precomposition with that leg, so this is the required arrow. This proves closure even when other colimits of that shape are unavailable.

## K3. Elements and the filtering test inside presheaves

Take an arbitrary small infinity-category $C$, without any colimits assumed. Write $y$ for Yoneda. For $F\in P_i(C)$ let $E_F$ be the right fibration of elements. A small representative exists by straightening at the small bound (HTT 5.1.1.1). Yoneda identifies it over $C$ with the comma category of arrows $yc\to F$, since the classifying fiber is naturally $F(c)$. Its tautological cone exhibits

$$
F\simeq\mathrm{colim}_{(c,x)\in E_F}yc .
$$

Indeed mapping the proposed colimit into $G$ gives the limit of $G(c)$ on the opposite category of elements. This is the space of sections of the pulled back right fibration of $G$, equivalently maps of right fibrations from $E_F$ to $E_G$, since every edge is cartesian. The equivalence evaluates a transformation at the very elements of the cone, proving density with the specified map.

Define $\mathrm{Ind}_\kappa(C)$ by requiring $E_F$ to be $\kappa$-filtered. Representables qualify by the terminal identity in their slice. We prove that the inclusion creates small filtered colimits of rank $\kappa$. Fix $a:K\to C$ of size K1(1) and put $W_a=\mathrm{colim}_K ya$. A lift to $E_F$ is a point of

$$
\lim_{K^{\mathrm{op}}} F(a_k)\simeq\mathrm{Map}(W_a,F).
$$

This holds for arbitrary simplicial shapes, since maps from the terminal presheaf compute both the limit and, by straightening, the space of coherent sections of the classified right fibration (compare HTT 3.3.3.4 on the opposite). Existence of a cone on this lift amounts to factorization up to path through some $yc\to F$. Indeed a map to $yc$ out of $W_a$ is a cone on $a$ with apex $c$ by Yoneda. The path gives the compatibility of the lift with the element at $c$. More explicitly, sections on a cone over that base cone are determined by their value at its apex, initial in the opposite, and restriction sends it to the pulled back family. Taking the fiber at the prescribed section retains exactly the comparison path. In a simplicial model restriction of right-fibration sections along a monomorphism is a Kan fibration by the contravariant simplicial model structure, so this also tests actual extensions.

For $F=\mathrm{colim}_I F_j$ of Ind objects with $I$ small $\kappa$-filtered, the test $W_a$ is $\kappa$-compact by K2, evaluation and pointwise colimits. Every point therefore comes up to path from a stage, since components preserve colimits and a colimit of sets is covered by the summands. At that stage factor through a representable and compose. This proves closure, hence creation by fullness. Combining with density proves the exact criterion of a single small $\kappa$-filtered presentation by representables.

If $C$ has all $\kappa$-small colimits the criterion is also preservation of the opposite limits. Representables have it and K2's commutation preserves it. Conversely choose the colimit of $a$ as $c$. Preservation identifies the space of lifts with $F(c)$ by precisely the restriction just used, giving the needed factorization.

## K4. Free extension including transformations and the adjoint test

For any $D$ as in K2 and $f:C\to D$, the left Kan extension $L f$ along $y$ into Ind exists. At $F$ take the colimit over $E_F$ of $f(c)$. Replace $C$ by the fully faithful image for HTT 4.3.2.13 and 4.3.2.15. The comma indices are essentially small by K3. These results assemble the extensions and give an equivalence on the full category of left Kan extensions by restriction, retaining all transformations.

For $z\in D$ form the possibly larger presheaf $H_z(c)=\mathrm{Map}_D(f(c),z)$. This auxiliary presheaf category has presentation bound $d+1$, with codes at $d+2$ if required. No object of it is lowered to $i$ by this argument. In presheaves valued in $\mathcal S_d$ the density cone for $F$ is still colimiting by pointwise computation. Thus naturally

$$
\mathrm{Map}_D(L f(F),z)\simeq\lim_{E_F^{\mathrm{op}}} H_z(c)\simeq\mathrm{Map}_{P_d(C)}(F,H_z).
$$

Here $C$ and $F$ on the right are lifted. By K3 a filtered colimit of rank $\kappa$ in Ind is a colimit there as well. The displayed comparison turns it into a limit, proving continuity of $L f$ by testing all $z$. Conversely every continuous functor takes each density cone to a colimit, hence is the left Kan extension of its restriction. We obtain

$$
\mathrm{Fun}_{\kappa}(\mathrm{Ind}_{\kappa}(C),D)\simeq\mathrm{Fun}(C,D)
$$

where the subscript means continuity alone. This argument needs no unrestricted presheaf colimits in $D$.

For small $A,B$ and $u:A\to B$ extend $y_B u$ to $\mathrm{Ind}_\kappa(u)$. Precomposition by $u^{\mathrm{op}}$ carries Ind objects back precisely under K1(3), by pullback of elements and the representable test. When this holds it is right adjoint by the displayed mapping formula. Conversely any right adjoint has exactly these values after Yoneda evaluation, naturally in $a$ and the target. Thus right exactness is also necessary. This gives an adjoint test before presentability or a general adjoint functor theorem.

## K5. Retracts and recognition at the given rank

Representables are compact in Ind by K3 and evaluation. For compact $F$, apply its mapping functor to the density cone. The identity component lifts to some $F\to yc$ whose composite back is homotopic to the identity. Conversely every such retract in Ind is compact by K2. Even an ambient retract of a representable belongs to Ind, since its maps from each $W_a$ factor through the same representable by the retraction. Thus this description is the full retract closure. It is essentially small. For each $c$ the homotopy classes of endomorphisms of $yc$ are small, and two retracts giving the same class of idempotent are equivalent by composing each inclusion with the other projection. The resulting maps are inverse in the homotopy category. Apply K0 to this bound. HTT 5.4.2.4 also identifies the category with the idempotent completion.

Let $D$ admit small $\kappa$-filtered colimits. For $f:C\to D$ the extension of K4 is fully faithful if $f$ is fully faithful with compact images. For $X=\mathrm{colim}_a yc_a$ and $Y=\mathrm{colim}_b yc_b$ supplied by K3, the map on mapping spaces identifies with

$$
\lim_a\mathrm{colim}_b\mathrm{Map}_C(c_a,c_b)\longrightarrow\lim_a\mathrm{colim}_b\mathrm{Map}_D(f c_a,f c_b)
$$

where limits use opposite indices. The colimits use compactness on both sides and the map is induced by $f$ because evaluation on each pair of legs gives its map. Hence it is an equivalence. The replete image is closed under the specified colimits, since full faithfulness lifts a whole diagram in the image along the equivalence to that image. Therefore generation in the sense of smallest replete full closed subcategory implies essential surjectivity. Conversely an equivalence forces all three conditions, including generation in one step. For the empty source the same proof gives the empty Ind category.

Consequently the following conditions on $D$ are equivalent.

* It is $\kappa$-accessible, meaning equivalent to Ind of a small category at this rank.
* It admits the specified colimits and contains an essentially small full subcategory of compact objects generating under them.
* It is locally small, admits those colimits, and its full compact subcategory is essentially small and generates under them.

Indeed the first gives the third by the retract count, the third gives the second, and the second gives the first by extension from a small presentation. The second need not assume local smallness separately. It follows from the mapping formula with the small standard. A list of object names with uncontrolled hom spaces does not supply the small full subcategory.

### K5 continuation. An adjoint test on the generators

Keep the tags of K0 through K5. Let $D$ be generated as in K5 by a small full presentation $j:C\to D$ of compact generators. Let $Z$ be locally small at $i$, with a fixed presentation bound as in K0. For $T:D\to Z$ require that it carry small $\kappa$-filtered colimit cones to colimit cones. It suffices here to require preservation of the K3 density cones transported by the equivalence of K5. We do not require all colimits of this class to exist in $Z$.

Then $T$ has a right adjoint if and only if, for every $z\in Z$, the category of pairs $(c,Tj(c)\to z)$ is $\kappa$-filtered. If $C$ admits $\kappa$-small colimits, this is equivalent to $Tj$ preserving those colimits into $Z$. In particular if $D$ is $\kappa$-accessible and has $\kappa$-small colimits we can test on diagrams of compact objects alone, taking $C$ to present all of them. In the last assertion the preservation hypothesis on density cones remains in force.

Indeed write $E:\mathrm{Ind}_\kappa(C)\to D$ for the equivalence extending $j$. By local smallness the functor $z\mapsto H_z$ with $H_z(c)=\mathrm{Map}_Z(Tj(c),z)$ factors through small-valued presheaves. More precisely the mapping functor in the larger space bound lands in the full essential image of the small spaces, and an inverse equivalence on that image gives a coherent factorization. The pairs are the elements of $H_z$. If they pass the test, $H$ thus factors through Ind by fullness. For each Ind object $F$ the specified cone gives

$$
\mathrm{Map}_Z(TE(F),z)\simeq\lim_{E_F^{\mathrm{op}}}H_z(c)\simeq\mathrm{Map}_{\mathrm{Ind}_\kappa(C)}(F,H_z).
$$

The comparison from left to right restricts a map along the density legs, so is natural also in $F$. Thus $EH$ is right adjoint. Conversely for a right adjoint $R$, restriction of the adjunction to $j$ identifies $H_z$ with the presheaf corresponding to $Rz$ under $E$, by Yoneda. This forces the elements test. With the specified colimits in $C$, K3 converts that test into preservation of the opposite limits by every $H_z$. By the cone mapping property this says exactly that $Tj$ takes the chosen cones to colimits. For the full compact subcategory of $D$ the required cones are supplied by K2 and fullness.

If $Z$ admits small $\kappa$-filtered colimits and $T$ has right adjoint $R$, then $R$ preserves them exactly when each $Tj(c)$ is $\kappa$-compact. For such a diagram $z_a$, testing the comparison

$$
\mathrm{colim}_a Rz_a\longrightarrow R(\mathrm{colim}_a z_a)
$$

against $j(c)$ gives the compactness comparison for $Tj(c)$, by compactness of $j(c)$ and adjunction. The tests jointly detect equivalences since under $E$ they are presheaf evaluations. K5's retract argument then gives preservation of all compact objects by $T$ in this case.

This proves in particular the right adjoint assertion for a functor from an accessible category with all small colimits into any locally small target, provided the functor preserves small colimits. Necessity follows by taking mapping spaces into each target object and applying the adjunction to the legs of each cone. This derivation uses neither a small-object construction nor the converse adjoint assertion about finding a left adjoint.

## K6. Presheaves and a common larger rank

In $P_i(C)$ the compact objects at rank $\kappa$ are exactly retracts of K3's tests $W_a$. To see necessity write $E_F$ as the union of its simplicial subsets with fewer than $\kappa$ nondegenerates. They form a small $\kappa$-filtered poset by regularity. The partial colimits of the Yoneda diagram have colimit $F$. Here and below use the following union calculation. A filtered union of simplicial subsets is a colimit of discrete horizontal shapes degreewise in spaces. For each simplex its poset of occurrences is nonempty filtered and has contractible realization, so the homotopy colimit over that simplex is a point. Mapping into a complete target after product with any test therefore expresses the functor category on the union as a limit. For a diagram on the union the space of cones to any fixed object is consequently the limit of the corresponding cone spaces. These spaces are corepresented by the partial colimits, which assemble with their transition maps by fully faithful Yoneda applied to the cone functors in a larger bound. This proves the assertion by testing maps out. Compactness now splits the identity through one partial colimit, and K2 proves sufficiency. There are only a small set of shapes up to recoding and diagrams on them up to equivalence, since each has a small presentation and the collection of ordinals below $\kappa$ is small. The retract count in K5 applies. K5 now gives $\kappa$-accessibility of presheaves for every such $\kappa$.

For a small collection of accessible categories and accessible functors between them choose a small regular $\rho$ larger than their witnessing ranks, with $\nu^\alpha<\rho$ for $\nu<\rho$ and $\alpha$ below any of those ranks. For instance take $(2^\mu)^+$ with $\mu$ infinite bounding the ranks. Then $(2^\mu)^\mu=2^\mu$, and the strong limit cut leaves room for the successor. HTT 5.4.2.9 gives $\rho$-accessibility, and all functors preserve the new filtered colimits by inclusion of index classes.

For each functor take representatives of the $\rho$-compacts in its source. Present each image by a small $\rho$-filtered diagram of $\rho$-compacts in the target using K5. Pick $\tau=(2^\nu)^+$ with $\nu$ small infinite bounding $\rho$, all these diagram sizes and any additional small size requirements. All these images are $\tau$-compact by K2. We claim each functor now preserves all $\tau$-compacts. Present a source object as a small $\rho$-filtered colimit of $\rho$-compacts and reduce the index to a small $\rho$-filtered poset by HTT 5.3.1.18. The small instance can also be taken from Kerodon's bounded cofinality theorem in the evidence register. Every subset of size below $\tau$ lies in a $\rho$-directed subposet of size below $\tau$. Adjoin upper bounds for all subsets of size below $\rho$, including the empty set, and iterate $\rho$ times. Each step stays below $\tau$ by exponentiation and regularity, and regularity of $\rho$ bounds the stages used by each test subset. These subposets form a small $\tau$-filtered poset under inclusion by applying the construction to unions. Their nerves cover the original nerve and have fewer than $\tau$ cells by finite strings and uncountability. The union calculation exhibits the object as a $\tau$-filtered colimit of partial $\rho$-filtered colimits. If it is $\tau$-compact it is a retract of one of them. Its image is therefore a retract of a $\tau$-small colimit of $\tau$-compacts since the functor preserves the partial colimits. This proves the claim. The categories remain $\tau$-accessible by the same rank theorem. This supplies simultaneous ranks below the cut, with no assertion at every intervening regular cardinal.
