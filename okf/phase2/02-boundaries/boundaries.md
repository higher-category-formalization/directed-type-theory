---
type: research-note
title: "Moving extensions and tests on lifts"
---

[Phase II](../index.md) · [Moving boundaries and coercions (S4)](index.md) · Next → [boundaries-strict](boundaries-strict.md)

# Moving extensions and tests on lifts

## 1. The family and the rule

This is a paper construction. External choice, vertex detection and strict pullbacks are absent throughout this file. Use a finitely complete locally cartesian closed infinity-category $E$. For the directed version take $E$ to be simplicial objects in a Grothendieck infinity-topos $B$, with no locality condition on the objects. In fact $E$ is again an infinity-topos. Present $B$ by an accessible left exact localization of presheaves. Applying the localization and inclusion objectwise gives an accessible left exact localization on diagrams, with source presheaves on the product site. Slices are presentable and base change preserves colimits by universality, so has a right adjoint. This also explains why the result needs no exponentiability assumption on an arbitrary functor of internal categories. It forms a type in the ambient semantics. Locality of that type, when desired, is a separate question.

In context $T$ take $p:X\to T$, $i:A\to X$, $q:Y\to X$ and $a:A\to Y$ over $X$. Use a mono for an inclusion, meaning an equivalence on the relative diagonal. Write $U_Z=U\times_T Z$ when the base is clear, and $1_T$ for the terminal object in the slice. Form

$$
S=\Pi_p Y,\qquad R=\Pi_{pi} i^*Y,\qquad H=S\times_R 1_T .
$$

Here $S\to R$ transposes evaluation restricted to $A$, and $1_T\to R$ names $a$. Every map $Z\to H$ over $T$ is equivalently a map $u:X_Z\to Y$ over $X$ together with a path from $u|A_Z$ to $a_Z$ over $X$. This is an equivalence of spaces by two adjunctions and the limit property. It works even for arbitrary $i$. Thus abstraction and evaluation are inverse with their unit and counit and the boundary homotopy built in. Paths of extensions are homotopies of sections with compatible homotopies on the prescribed part, by taking paths in this pullback. The same argument iterates for all cells. Forgetting the boundary comparison need not be monic. If $q$ is an equivalence both products are terminal and so is $H$.

For $\sigma:T'\to T$, test $\sigma^*S$ at any $Z\to T'$. Regarding $Z$ over $T$ identifies its maps into $S$ with sections on $X_Z$, and this domain identifies with the pullback from $X_{T'}$ by its projections. This is precisely the functor represented by the new product. The same calculation for $A$ carries restriction and $a$ to the new data. Taking the pullback gives

$$
\sigma^* H(i,q,a)\simeq H(i_{T'},q_{T'},a_{T'}) .
$$

In dependent notation the lifted substitution keeps the variable and the evidence relating its projection to the base. Repeating it keeps every subsequent variable, also in a motive over the extension and its evaluation. Weakening, simultaneous substitution of a flat parameter and an ordinary context over its image, and restriction of the substituted body all use this same cone. In the flat case take the given map of ordinary contexts with its commuting base triangle and pull that triangle through the tower. There is no need to invert a dependent variable.

For clarity about coherence, consider all finite strings of changes of parameter and their subintervals. A cone on the string of pullback legs represents the space of compatible tuples with all the indicated projection identifications. Computing it in stages represents the same functor by composition of limits. Restriction to any subinterval uses the same projections. Limit extension over a fixed diagram has contractible space of choices, functorially on diagrams since limit is right adjoint to constant diagram. The adjunction calculation above is natural on the entire category of these tests. Yoneda is fully faithful, so lifting the resulting specified natural comparisons with their composites and higher simplices back to representatives has contractible fibers over that data. Equivalently one may perform this calculation on diagrams of tests of any simplex dimension. This proves the unit, iteration and higher laws, with the projections and transposes retained. It says nothing about contractibility of all automorphisms of the bare objects.

## 2. Changes of problem

Over a common base give a square $i'\to i$ with legs $d:A'\to A$, $c:X'\to X$ and its comparison, a map $b:c^*Y\to Y'$ over $X'$ and a path $b(d^*a)\simeq a'$ using the square. Send $u$ to $b(c^*u)$, pasting the pulled boundary path with the specified path. This gives $H\to H'$. The choices included in the input matter. For a second change $(e,k,l)$ on boundary, domain and values, respectively, the composite acts by $l(k^*b)$ on the pullback along $ck$, with the concatenated comparison. These formulas follow by applying the functor taking a span to its limit to the maps on $S,R,1_T$. Composition and interchange with substitution therefore hold coherently by the same diagram argument as in §1. A change over unequal bases factors through reindexing. Restriction to a smaller prescribed part is the case of identity domain and values. For $A\to D\to X$ with $a$ on $A$, the object of intermediate extensions to $D$ is $R_D\times_{R_A}1_T$, with $R_D$ the sections on $D$. Over it form extensions to $X$ with the tautological $D$ data. Their total is

$$
S\times_{R_D}(R_D\times_{R_A}1_T)\simeq S\times_{R_A}1_T .
$$

This proves pasting with intermediate data free, including its compatibility with a prescribed intermediate extension by taking its fiber.

In a topos boundaries can be united. For two subobjects the union is the pushout along their intersection. In presheaves this is objectwise the union of components of a space, with the indicated homotopy pushout. Applying a left exact reflector to the presheaf calculation on included objects preserves the intersection and monicity and gives the pushout in the localization. It is the least upper bound by the mapping property against any subobject. Pullback preserves it. Sections on the union consequently glue by a pullback on sections, with a comparison on the intersection. Iterate, retaining higher intersection data. Equivalently use descent for the cover by the pieces. Pairwise paths alone do not supply a general multiple gluing. A mono remains a mono under arbitrary substitution by the diagonal criterion. An equivalence, including an acyclic mono in this sense, stays an equivalence. Thus the map from the union of the old domain and the new boundary to the new domain against an equivalence of parameters is an equivalence by pushout and cancellation. The assertion about presentations before localization requires a separate proof.

## 3. Marked extensions

Write $U_n$ for degree $n$ of a simplicial object and $s$ for horizontal identity. A marking $M_U\to U_1$ is a subobject through which $s$ factors. Use inverse images for substituted data, including on the prescribed part. For $m$ put $r=1$ and $D=M_X$ over $T_1$. For $f$ put $r=0$ and $D=T_0\times_{T_1}M_X$ via $s$. At a variable $Z\to H$, the marked test is factorization through $M_Y$ of

$$
Z_r\times_{T_r}D\longrightarrow (Z\times_T X)_1\longrightarrow Y_1 .
$$

The first map uses identity edges in $Z$ for $f$, arbitrary edges for $m$. A factorization is a property since the inclusion is monic. In particular the fixed test imposes no extra requirement on transformations between passing objects beyond the tests on their vertices in the horizontal direction.

Here is a representing **subobject** for this rule. On $H_r\times_{T_r}D$ pull back $M_Y$ by evaluation and take dependent product to $H_r$, obtaining $P\to H_r$. It is mono by the adjunction on all mapping spaces. Let $C_r$ denote right adjoint to evaluation in degree $r$. It exists by right Kan extension, with degree $n$ the product indexed by maps $[r]\to[n]$ in the ordinal category. Put

$$
H_j=H\times_{C_r H_r} C_r P .
$$

This is mono and has the stated mapping property, by adjunction. In particular tests occur at every restriction. Under substitution $D$ becomes $T'_r\times_{T_r}D$ even for $f$, by associating pullbacks and naturality of $s$. Evaluation on any new test is the old evaluation at its image with the base coordinate fixed. Thus the factorization property is identical and §1 supplies coherent substitution for $H_j$. A change of problem restricts whenever the **universal** passing evaluation maps to a passing evaluation, which is necessary by testing the identity. For example it suffices for the domain change to carry tested edges into tested edges and the value map to carry the pulled marked outputs to marked outputs there. No extra path choice enters the restriction. This does not remove the boundary path in §2.

For $q$ an equivalence, $H_j\to T$ is an equivalence exactly when $D\times_{X_1}Y_1\to Y_1$ factors through $M_Y$. Indeed $H\simeq T$. Test its inverse, whose evaluation is an inverse of $q$. The projection of this pullback to $D$ is an equivalence, so checking that inverse checks all lifts. Marks on lifts unrelated to the named boundary section are included. More generally $H_j$ is terminal over $T$ precisely when for every $Z\to T$ the space of passing extensions, with its boundary comparisons, is contractible. If $H$ itself is terminal one need only test the universal section. For general $q$ the all-lifts condition need not be necessary. Take $T=1$, $A=X$ the horizontal walking arrow with all edges marked, $Y$ two disjoint copies of $X$ projecting to it, $a$ the first inclusion. Mark all edges there and only identities on the other copy. Restriction is identity, its named fiber terminal and passing, though the other copy has a failing lift.

An invariant marking is different from a specified lifting operation. For example, given $q:Y\to X$ a marked edge lift with prescribed target is a section problem for

$$
M_Y\times_{Y_1}(Y_1\times_{X_1}M_X)\longrightarrow M_X\times_{X_0}Y_0
$$

using target throughout. For specified requests pull this map back to the request object. A section includes a choice of lift with its endpoint comparisons. Under change of parameter use the pulled section. For base change of $q$ along $X'\to X$ with marks pulled back, the request object becomes the old one pulled to $M_{X'}$ and the solution object does too, by cancellation of the endpoint pullbacks. Thus equivalence gives contractible choice in every context. In the converse direction contractible section spaces for all generalized requests characterize equivalence by Yoneda. Two copies of a lift with the same target can give distinct choices, for instance the nerve of a parallel pair mapping to a walking arrow with all arrows marked. Even marking both does not distinguish them. A stronger predicate such as cartesianness needs its own stability and uniqueness argument. No such predicate is inferred from membership.

## 4. Bounds and preservation

Fix universes with inaccessible bounds $\kappa<\lambda$, in a larger metatheory. One unconditional bound uses a site or presheaf presentation small below $\kappa$, with the localization defined on $\lambda$-small presheaves and valued there. Take contexts, inputs, indexing diagrams and all test objects $\lambda$-small there. All constructions stay at that level, with external quantification one level up. Indeed in presheaves, a fiber of a dependent product at a generalized element of a representable is the space of maps over the domain from the pulled domain to the body. Mapping spaces are small by the end formula (a limit over arrows of the small indexing category), as are all indicated limits. In a left exact localization the presheaf dependent product of local maps is already local. Against a localization equivalence over a local base, pullback to the domain is again inverted by left exactness, so maps over the domain into the local body invert it. This proves localness in the slice by adjunction, hence for the total by taking fibers over maps to the local base. Products, finite limits and $C_r$ use local limits. Unions and images may use the reflector.

More sharply in presheaves take pointwise $\kappa$-small fibers, site including the ordinal index of size below $\kappa$. Over a representable the pulled argument has size below $\kappa$, and sections are a limit of spaces of that size over its category of elements, still below $\kappa$. This bounds $S,R,H$, the analogous relative map objects and finite towers. A marking or a subobject adds only propositional fibers. In the local presentation the same bound holds for these operations on inputs satisfying that pointwise bound. For any new colimit or image used as a small argument require the localization to preserve the indicated small bound or count its actual size at $\lambda$. No general resizing or common small universe classifying all contexts is used.

A finite-limit-preserving interpretation comparing the indicated dependent products by invertible evaluation mates carries §1 and §2 to the same operations, by testing their transposes. For unions include preservation of the indicated pushouts. For §3 require also compatibility with degrees and identities, the marking inclusions, the indicated quantifier and the right adjoint comparison (finite products in each degree suffice for the latter under objectwise application). With these comparisons the displayed pullbacks and universal evaluations identify, hence so do all their higher substitution comparisons. Without the product comparison finite limits alone supply no such argument.
