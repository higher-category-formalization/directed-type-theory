---
type: research-note
title: "V.3. Localization over the category of grounds"
---

[Phase III](../index.md) · [Relative and global directed internal language (3d)](index.md) · Next → [elementary](elementary.md)

# V.3. Localization over the category of grounds

## 1. Theorem B3

Use the grounds and arrows of B2 and either of the two conventions of grounds §1 for signature maps. The total ordinary presentations below, localized at the specified weak equivalences, give the infinity-categories of intrinsic models and their maps over all pointed grounds. This holds for strict names with strong comparisons, for commuting records with strong comparisons and for commuting records with all data transformations. It holds also with the first parameter omitted. The comparison is by the given models, including the strict map of a named record to the same data in the commuting convention when defined. In particular there is no new rule of C1 and no choice of an inverse to localization on objects in the definition of a presentation.

Use the ordinary index category $\mathcal I$ of allowed indices and discrete fibrations. Over an arrow $u:J\to I$ restriction is written $u^*$. For $X$ over $J$ write its underlying flat diagram $A_X\to S_X$. Its signature is over $C A_X$. At $I$ use $Y$. The intrinsic mapping space is a sum over $u$ with the following successive base and fibers. In these formulas all pullbacks of spaces are homotopy pullbacks. Use

$$
B_u(X,Y)=\mathrm{Map}(S_X,u^*S_Y)\times_{\mathrm{Map}(A_X,u^*S_Y)}\mathrm{Map}(A_X,u^*A_Y).
$$

Over $(f,g,\theta)$ in this space use

$$
\mathrm{Map}_{\mathcal A(A_X)}(X_{\mathrm{sig}},g^*u^*Y_{\mathrm{sig}})
$$

or its subspace of equivalences. Here $\mathcal A$ is recognition §4 and $\theta$ is the triangle path. These are families of spaces over $B_u$, with transport, not coproducts indexed by its vertices. B1–2 and the two diagonal-section calculations prove the formulas. The same categories can be formed by taking categories of elements, first over the parameter diagrams and then over $\mathcal I$. Over each $u$ the arrow from the restricted object is cartesian by the displayed formulas and pullback pasting. For a precise construction use coherent presheaf diagrams on the indices, with triangles, arrows and marked subobjects as in R4 §6. Restriction precomposes these diagrams strictly. The maps of marked objects are the passing components, and in the strong version one further takes the indicated components of equivalences to the pulled signature. The weakly equivalent choices of pullback diagrams can equally be retained by including their limit cones. The relative nerve for this contravariant diagram, using opposites in HTT 3.2.5.21, supplies the total category. Thus higher composition is the one on diagrams. Equivalently compute over arbitrary grounds by B2 §4. In particular if the pointed grounds are held as the base of the comparison, one takes homotopy fibers over $(u,f)$, retaining the path in $B_u$.

## 2. Ordinary presentations

At each $I$ fix the split system of R3. At a flat arrow $a:A\to S$ take its actual model at $A$ with the retained map to $S$. The slices of slices have the same tables, by retaining the triangle, so presentations §§1–1.1 apply. Include the marks, line, second display and generic operations as there. Make the following ordinary categories.

* For names allow any $a$ and write the name as $k:A\to K_I$ using R3a. For a map over $u$ take a strict square of flat arrows to the restriction and require $k_X=(u^* k_Y)g$ using the isomorphism in grounds §4. Take the actual reindexing of tables and entries. Equivalently use the diagram $A\to S\times K_I$ with $K_I$ fixed at this index.
* For records take $S$ fibrant and $A\to S$ an injective fibration. A map over $u$ is a strict flat square to the restriction and the actual commuting maps of R4 §4 to that restriction. In the strong convention impose the two weak equivalences to the pulled displays and reflection of the marks there. There is no added restriction on the flat square.

Compose by restriction and composition in the receiving fiber. The name isomorphisms compose strictly as maps of records. For both conventions weak equivalences require an isomorphism of indices and weak equivalences of both flat entries to the restricted entries. In the data convention require in addition the strong tests. These classes contain isomorphisms and satisfy two-out-of-three. For records over isomorphisms this follows from the entrywise characterization of R4 §5 applied after restriction. Any two isomorphisms in a composable triangle of indices force the third. In particular naming only vertical weak equivalences for localization would give the same result since changes by index isomorphisms have strict inverses. When omitting the point $S$ take $S=1$ and its identity throughout, dropping it from the diagrams. This is an ordinary total category also in this case.

There is a comparison before localization. Send each strict flat diagram and signature to its entrywise image and form the frame by R1–2. To make naturality in the index explicit, apply one localization of vertical simplicial sets to every value of the presheaves, including the diagrams of maps. The resulting functor on ordinary diagrams is naturally equivalent to L §1 by evaluation on fibrant replacements and their objectwise equivalences. It commutes with precomposition. For the line use the natural product comparison with the discrete interval. For a predicate retain its actual inclusion and the two image triangles. R3a and R4 §6 identify the localized mono and its maps. The diagrams for a square give the two required comparisons to pullbacks by their specified commutations, with display legs computing those pullbacks. The resulting assignment is a functor on the total ordinary nerve. In detail, on a string take at each vertex the suffix of the string restricted to that vertex, apply the entrywise functor to this whole diagram there, and on a subsequence use restriction and the corresponding faces. This is the contravariant relative nerve formula. Natural product and limit comparisons can be included as cone diagrams with their contractible choices. On names one can first use the actual maps on records without fibrancy of the flat entries. Their comparisons are still pullbacks by the display and component tests. On each fixed index this also agrees with pulling the universal record along $k$ by R3a. The comparison inverts the stated weak equivalences. The remainder proves its localization property.

## 3. A calculation for the whole category

We give the argument used twice below. Suppose fiber categories have simplicial homs with composition, restrictions preserve these and compose, and total homs are the disjoint unions

$$
\coprod_{u:J\to I}\mathrm{Hom}_J(X,u^*Y).
$$

First suppose the homs are Kan, interval cotensors exist and commute with restriction, and constant path maps are weak equivalences. The cotensors are total cotensors by connectedness of each vertical simplex times the interval. Higher Algebra 1.3.4.7 on the opposite identifies ordinary localization with localization of the coherent nerve at the same arrows. In applications with Kan homs the weak equivalences will already be the equivalences there. Indeed the projection to indices detects the necessary isomorphism condition. Change by an index isomorphism is invertible. Within one fiber a vertical arrow invertible in the total nerve has a vertical inverse and inverse homotopies, since they lie over the identity in the discrete homs. Thus it suffices to check equivalences within the fibers.

The inclusion of any fiber into this comparison commutes with ordinary localization by the natural ordinary-to-enriched nerve map. Over $u$ the inclusion on maps from $X$ into $u^*Y$ followed by the actual restriction arrow to $Y$ identifies the fiber hom with the entire summand of the total hom, even on simplices. In the intrinsic target composition with this arrow likewise identifies that mapping space with the space over $u$. Consequently if the ordinary comparison is an equivalence on localized fibers and sends restriction arrows to the specified changes, its map on each total hom is an equivalence. Essential surjectivity follows within fibers. This proves the step from fibers to total categories here. It would not follow from equivalences on fibers with unspecified transition maps.

We also need a version with tensors and possibly non-Kan homs. Use the original variance of Higher Algebra 1.3.4.7. Suppose a full enriched fibrant part with Kan homs is closed under restriction and every object has a vertical weak equivalence to this part inducing equivalences of hom complexes into each object of that part, also across indices. In the coherent nerve after simplicial fibrant replacement these are universal arrows into the full part. Indeed homs there are the homotopy types of the original hom complexes, naturally for composition, and the replacement is essentially surjective. Apply restricted Yoneda into the opposite of space-valued functors on the part. Its values are represented by the exhibited targets, giving the left adjoint to inclusion as in presentations §1.1. If weak equivalences induce equivalences of these mapping functors the reflection inverts them. Its unit is inverted under localization since on each original object it agrees up to equivalence with the exhibited arrow. Its counit is invertible. Thus the ordinary localization is equivalent to the full fibrant nerve. The same argument within each fiber identifies the inclusion of the fibrant part there. The comparison with the total inclusion uses the original enriched inclusions followed by replacement, which agree on ordinary arrows. In particular the preceding summand argument on fibrant objects still applies. This calculation does not require an interval cotensor preserving fibrancy of every original object.

## 4. Names, including nonfibrant parameters

Enrich the strict squares by the vertical simplicial structure with the name held fixed on a cylinder. Tensor both flat entries with the interval, retaining the name by projection. This is a total tensor by connectedness, with weak equivalence projection. Use the full part

$$
S\ \mathrm{fibrant},\qquad A\longrightarrow S\times K_I\ \mathrm{a\ fibration}.
$$

It is stable under restriction by grounds §4. For any source the hom into such a target, writing it at the receiving index, is

$$
\mathrm{Map}(S_X,S_Y)\times_{\mathrm{Map}(A_X,S_Y)\times \mathrm{Map}(A_X,K_I)}\mathrm{Map}(A_X,A_Y)
$$

where the first map uses $a_X$ and $k_X$. The second is a Kan fibration, and all three complexes are Kan by R3a and fibrancy. This is the coherent flat square with the path identifying names, including both its commutation paths. For any object replace $S$ by a fibrant object by a trivial mono, then factor $A\to S^{\mathrm{new}}\times K_I$ by a trivial mono and fibration. The two maps give a vertical weak equivalence, still a strict name arrow. The hom formula proves its required universality on every summand and invariance for every weak equivalence of §2, using the bijection on summands for an isomorphism of indices. Thus §3 applies.

At a fixed index these comparisons really compute the functor of §2. On the fibrant part the two flat entries are fibrant, and evaluation to the diagram of both projections and the name gives the enriched square with constant comparison paths. The displayed pullback computes the derived map of this diagram since its second leg is a fibration. The enriched interpretation agrees on the ordinary subcategory with entrywise localization by L §1. The full fibrant part itself has interval cotensors by using $S^V$ and paths in $A$ constant on $K_I$, where $V$ is the vertical interval. The induced projection to $S^V\times K_I$ is the pullback of the powered fibration, and the cotensor comparison is by adjunction. Evaluation and constant paths are weak equivalences by contraction. Thus its ordinary-to-enriched map is a localization by §3, since the computed coherent diagrams detect equivalences entrywise. This identifies the enriched calculation with the ordinary comparison even on higher maps. Every coherent diagram $A\to S\times\bar K_I$ is represented by taking fibrant $S$, an actual map to the fibrant product and the same factorization. R3a takes the second path of the hom calculation to the required signature equivalence, naturally on the whole first factor. The fixed-index comparison is therefore an equivalence. The actual changes in §2 send the record to its restriction with the universal identification. Section 3 proves B3 for names.

## 5. Commuting records

First reduce to monic lines. This step needs a simultaneous replacement. At index $I$, for an object $i$ of $I\times\Delta$ let $D[1]{}(i)$ be the nonempty set of ordinal labels of the interval. Let $Z_i$ be the nerve of the groupoid on this set with exactly one arrow between each pair. It is contractible Kan, since any object is terminal and every arrow invertible. Put

$$
J_I(c)=\prod_{i\to c} Z_i .
$$

Restriction selects factors by postcomposition. This is the product of the right adjoints to evaluation applied to $Z_i$. Hence its map to terminal is an injective trivial fibration, by testing any mono at all $i$. Send an interval label to the tuple of its restrictions. The identity factor proves monicity. The product is bottom-small by the index bound. Unique lifting for $u\times 1$ identifies $u^*J_I$ with $J_J$, with the same inclusion and composable isomorphisms. Replace the first total by its product with $J_I$, use this extra coordinate on the line and pull the rest back as in R4 §4. Projection is a natural weak equivalence over the entire index category, also on monic objects. One may work with ordinary small-fiber displays throughout this proof. Forgetting table bijections is fully faithful on commuting maps and essentially surjective by recoding. Alternatively carry the product entries by pairing and use the indicated reindexing isomorphisms on maps. This proves the reduction in both conventions.

Use R4 §5's enrichment, allowing both flat maps and their strict commutation to vary on a vertical simplex. At fixed index the space of flat squares is

$$
\mathrm{Map}(S_X,S_Y)\times_{\mathrm{Map}(A_X,S_Y)}\mathrm{Map}(A_X,A_Y).
$$

It computes $B_1$ because $A_Y\to S_Y$ is a fibration and the flat objects are fibrant. The complex of records is the pullback along projection to $\mathrm{Map}(A_X,A_Y)$ of R4 §5's complex at moving root $A$. This last complex projects by a Kan fibration, including after the component tests, by the monic line and the two display lifts. Thus these homs are Kan. The new interval cotensor adds $S^V$ and $A^V\to S^V$ to R4's construction at $A$. This projection is still a fibration. The line uses the varying $A$ and the constant horizontal argument, and the predicate is pulled back at zero. R4 §5 proves monicity, size, the cotensor law on the tested components and the constant-path weak equivalence. These cotensors commute with restrictions objectwise. Equivalences in this enriched nerve at a fixed index are exactly the weak equivalences. To see it directly, a weak equivalence compares flat diagrams by an equivalence and the signature by an equivalence over $A$. Its image in R4's enriched category is invertible. Mapping out of any object gives the pullback of the flat square complex and the R4 complex over the $A$ map complex, a homotopy pullback as just proved. Postcomposition is an equivalence on all three by the flat diagram calculation and R4, hence also on their pullback. The converse follows by both projections.

For the fixed-index comparison in §2 project to flat diagrams and to R4, with their common $A$. After ordinary localization the maps on these two projections are exactly the previous hom calculations. Indeed both projections are enriched and the ordinary-to-enriched comparison is natural. For the flat arrow category use the same interval cotensor and the flat square computation, with fibrant replacement of the endpoint then factorization of the arrow for essential surjectivity. R4 §6 applies on the other projection. The comparisons agree over the localization of $A$ by the identical forgetful functor. The homotopy pullback calculation therefore proves full faithfulness for the functor in §2. To realize an arbitrary object, present the flat arrow by a fibration between fibrant objects and use R4 at that very domain to present the transported signature. This proves fixed-index essential surjectivity. Now §3 applies since restricting a record gives the actual cartesian comparison over $u$. This proves B3 in both conventions.

## 6. Consequences

The fibrant part of names maps to the original strong records by its actual maps on totals, since $K_I$ is fibrant. This inclusion of map conventions induces an equivalence by the two comparisons. For expansions at $A=S$ alone with identity projection, use the single-root theorem (omit the other root and rename the remaining one). For the full result over pointed grounds, the ordinary base of indices and fibrant $S$ itself presents their category by §3, using vertical cotensor and the Kan homs of flat fibrant objects. With unrestricted $S$ use the tensor and reflection argument. The total comparisons commute with these projections by construction. Thus they are equivalences over the indicated base, including its higher mapping spaces. Taking homotopy fibers is legitimate. Taking strict identity maps of names in advance has the defect of R3 §3.

Since these are equivalences of infinity-categories, applying the functor category construction to any diagram shape in the chosen bounds gives equivalences on coherent diagrams, natural transformations including noninvertible ones, and their mapping spaces. Indeed the inverse and both inverse comparisons can be applied objectwise. No rectification of arbitrary total diagrams to strict diagrams of names is asserted. The actual actions on judgments follow from presentations §§1–1.1 for root changes and grounds §4 for restriction, with L §§1,5 on bounded proofs. Keeping separately chosen generic solutions as record decorations ignored by morphisms has the same forgetful equivalence as R4 §7, now choosing one system per index. A requirement to preserve such choices literally across indices is outside the theorem.
