---
type: research-note
title: "Site hypotheses for the classifier comparison"
---

[Cat_infty universe](../index.md) · [Stratified Cat'_i classifier and straightening (I1–I4, P1–P6, D1–D6, T1–T5)](index.md) · Next → [classifier-evidence](classifier-evidence.md)

# Site hypotheses for the classifier comparison

**Tags on every assertion and example. External choice** is classical background for spaces and small presentations, with no choice of lifts. **Vertex detection** uses R2 through R6, I3, P2 and D4 only in their proved settings. **Strict pullbacks** are absent. **Universe hierarchy / resizing** uses bottom-small indices and finite probes, nested strongly inaccessible bounds, stage fibers at $i$, codes and universal totals at $i+1$, and contexts at $j\ge i+1$ with collection room above. A universe coding the classifier itself has bound $i+2$. No resizing.

## Three statements

1. Work in space presheaves on the nonempty finite ordinals with all monotone maps. For $J_n=N[n]$, P1 through P6 and D1 through D4 give the relatively $i$-small universal projection over the internal complete Segal object $\mathrm{Cat}'_i$. Pullback classifies the core of cocartesian families. For arbitrary $X$ the comparison before taking cores is

$$
\mathrm{Cocart}_i(X\times J_n)\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(X)).
$$

The maps preserve universal edges. Taking cores and applying D1 gives the classifier formula. The inverse on posets uses sections on the upper set of a given object $b$. Its initial object is $b$, even when the indexing poset itself has no least element. No ambient site or right adjoint to interval power enters this argument.

2. For the ambient comparison take space presheaves on a **bottom-small full subcategory of finite posets, each having a least element, containing all Boolean cubes** $[1]^q$ for $q\ge 0$. Every monotone map between objects is allowed, including those moving the least element. Write $D(B)$ for the presheaf of monotone maps to $B$, $D_n=D([n])$, and $L=D_1$. By L1 the functor $(TX)_n=\mathrm{Map}(D_n,X)$ has fully faithful right adjoint $(EQ)(B)=\mathrm{Map}(NB,Q)$. Indeed $D_n$ splits off the representable cube by the initial block of ones and counting ones, so $T$ preserves colimits and limits. Mapping out of the representables gives the formula for $E$, and $TD_n=J_n$ gives the counit equivalence. T1 applies $E$ to both members of the direct pair. The diagram statement uses $D_n$ over every ambient $X$ and the ambient categorical families of R4. The decoded family of a transposed code is $R_X Q=X\times_{ETX}EQ$ for its chain decoding $Q$ over $TX$, by pasting pullbacks along the unit. This uses no adjoint to interval power.

3. **In addition to all hypotheses of 2**, require each $B\times[1]$ for $B$ on the site to be a monotone retract of some site object. Then T2 through T4 give a presentation over the ordinary ambient universe by transposition. The comparison identifies both codes and decoding. The extra retract condition is exactly the criterion for the right adjoint used in this recipe. It does not determine the class of families by itself.

In 1 and 2, for families $p,q$ over $X$, use the vertical power of $q$ by the ordinal $[k]$, formed over constant base diagrams. A map to this power is a diagram of maps to $q$. Its preservation requirement is exactly preservation at the $k+1$ vertices by D4, since the lifted diagram has universal components and universality determines it up to contractible choice. Hence the classifier edge fibers from $p$ to these varying targets give all degrees of the full category on preserving maps, including noninvertible transformations. T1 commutes with these powers by the slice adjunction on the parameter times $D_k$. The comparison in 3 inherits this calculation by the equivalence of decoded pairs.

## Where the hypotheses enter

**From simpliciality to reconstruction.** For $p:Y\to X$ let $W\subset L^2$ be the union of the two comparison subobjects. The unpowered simpliciality predicate on the decoded type asks for equivalence on sections across every pullback of $W\to L^2$ in contexts over $X$. Every reconstruction has this property since $TW=J_1^2$ by comparability of cuts on an ordinal and preservation of unions. For the converse, compare sections of $p$ and $R_XTY$ over each prescribed $D(P)\to X$ for finite $P$. For a nonempty chain use the counit. For the empty poset, **every site test has a least element**, so there is no map from any test to the empty poset. Thus $D(\emptyset)$ is initial and the section spaces are contractible. This is the empty case of L2. Only nonemptiness of the tests is used at this particular step.

For incomparable $x,y$ in $P$, take the characteristic maps of their principal upper sets. The two full subposets defined by the two inequalities omit $x$ and $y$ respectively. Their intersection is also smaller. The union of their $D$-images is the pullback of $W$, a pushout over the intersection since the images are discrete subobjects. Both families have the extension property just described. Sections on the union form the pullback of the three smaller section spaces, so induction proves equivalence for $P$. Taking site representables gives the relative unit equivalence. One can also run this induction just on posets with least elements. In that case both characteristic maps vanish at the least element, which survives in all three smaller posets. Neither proof requires the smaller posets to belong to the site.

This is the step from an intrinsic field to the unit in R4 and T4. L1's adjunction by itself gives no such implication. The result here retains the full site convention. In particular no extension of the reflection interface to arbitrary nonempty tests is inferred from the empty case. The sharp site analysis in N1 also uses the bottom in passing from finite joins to arbitrary meets.

**From a powered predicate to a subtype.** Evaluation of $F=(-)^L$ at $B$ maps out of $D(B\times[1])$. Under 3 this probe splits off a representable. Thus $F$ preserves colimits objectwise and density gives $RZ(A)=\mathrm{Map}(F yA,Z)$ as right adjoint. Conversely, if $F$ has a right adjoint, mapping out of that probe preserves its own density colimit. Taking components shows its identity factors through one representable. Discreteness and full faithfulness of $D$ on finite posets give the monotone retraction. Full faithfulness follows by testing a transformation on points and intervals, then evaluating at every point of each test.

For $a=1,2$ write $F_a=(-)^{L^a}$ and take its iterated right adjoint $R_a$. A display $M\to F_a U_i$ over the powered ordinary universe yields the display

$$
U_i\times_{R_a F_a U_i}R_a M\longrightarrow U_i.
$$

The first leg into the common base is the unit. Applying maps from $X$ and taking the fiber at $h:X\to U_i$ gives exactly lifts of $F_a h$ to $M$ by adjunction. Thus the predicate tests the entire powered context. Mapping out of the bottom-small $F_a yA$ bounds its proof fibers at $i$ by the section estimate. T3 uses sorted squares for innerness and composition, lines for local lifts, and leaves simpliciality and vertical completeness unpowered. Sorting by maximum then minimum splits the triangle inclusion, so every triangle occurs.

Given iso-innerness and two local lifts at the same start, precomposition over the repeated-end triangle gives a contractible space of vertical arrows carrying the first lift to the second. The reverse comparison and uniqueness make these arrows invertible by R1. Vertical completeness makes the space of local lifts at a fixed start subterminal. This justifies the contractibility formulation in T3. I3 uses composition with a second local lift and cancellation to give the full triangle test on chains. R4 then applies using the unit proved above. Conversely the full lift restricts to a local lift, and generalized local edges agree with universal ones by uniqueness and R4, giving composition. The resulting subobject classifies the same decodings as T1. This is the semantic argument for the comparison, independent of a syntax interpretation.

## Checks on sites

* Full monotone cubes satisfy 2 and 3 since adjoining an interval gives the next cube. A bottom-small full site containing the cubes and consisting of finite lattices also satisfies both. Embed the product lattice into the cube of its subsets by principal downsets and retract by taking joins, including the empty join.
* Let $V$ have a bottom and two incomparable maxima. Cubes together with all $V\times[1]^q$ form another full site satisfying both hypotheses by product closure. With just $V$ added to the cubes, 2 still holds. The six-element product cannot retract off $V$ by cardinality or off a cube since a monotone retract of a poset with top has top. Thus T1 applies even in this instance where T2 cannot be used.
* Cubes together with the empty poset fail 2 even though interval products are representable. Here $D(\emptyset)$ is representable and has a point at the empty test. A presheaf $Y$ over the point supported there with two discrete values has empty chain restriction, while $(ETY)(\emptyset)$ is terminal. To see the failure of the intrinsic comparison directly, for any test shape $K$ among the line, triangle, spines, horns and inverse shape, $K(\emptyset)$ is a singleton and $K$ has vertices. Thus $Y^K$ is $Y$ by evaluation, with all shape restrictions acting identically. The vertical, inner, local lift and closure predicates hold. For simpliciality, in a context supported at the empty test the comparison union pulls back to the entire context. Otherwise the context has a vertex at the point, retained in the union since bits there are comparable. Neither domain then admits a map to $Y$. Hence the powered tests accept $Y$ while every reconstruction over the point takes terminal value at the empty test. This excludes the weaker formulation even with product closure.

The site assumptions in 2 and 3 are already those of the shared interfaces. The check adds no hypothesis to the direct simplicial construction, changes no upstream result and gives no split or marked promotion rule.
