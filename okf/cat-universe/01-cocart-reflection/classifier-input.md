---
type: research-note
title: "Direct codes and the remaining diagram theorem"
---

[Cat_infty universe](../index.md) · [Cocartesian reflection and lattice criterion (L1–L4, R1–R7, N1–N4)](index.md) · Next → [evidence](evidence.md)

# Direct codes and the remaining diagram theorem

**Tags on I1–I4, including conditional consequences. External choice** is classical spaces with small presentations, no selection of lifts. **Vertex detection** uses only R2–R5 and the tests proved here. **Strict pullbacks** are absent. **Universe hierarchy / resizing** is L1 with codes and universal totals at $i+1$, no resizing. This paper records the input to the classifier goal. I4 specifies work still required.

## I1. Descent with the specified morphisms

On chains write $\mathrm{Cocart}_i(X)$ for the underlying category in R5 at relative bound $i$. Its maximal groupoid uses all equivalences in the slice between these objects. If $X$ is resolved by representable elements $s:J_m\to X$, then

$$
\mathrm{Cocart}_i(X)\simeq\lim_s\mathrm{Cocart}_i(J_m).
$$

The diagram uses pullback, with arrows reversed from the category of elements. Indeed the slice assertion for all maps is descent in a presheaf infinity-topos, by Higher Topos Theory 6.1.3.9(3) and 6.1.3.10 applied to the colimit resolution. Relative size is detected by stage fibers. R2–R3 detect the object condition on these pullbacks. A map preserves precisely when its restrictions do, by R3 on vertices of the arrow object and the edge pullback test. Explicitly the space of preserving maps is the union of passing components of the full mapping space. Imposing the condition at all elements on the limit gives exactly this subspace, since the fibers of the inclusions are propositions. Identities and composition restrict, so descent is fully faithful as well as essentially surjective. The same proof works for the resolution by $J_m\times K$ over the elements of $X$ when classifying over $X\times K$. Indeed products preserve colimits, and a simplex of the product factors through the product indexed by its projection.

## I2. A stratified code object

Define in simplicial spaces

$$
(\mathrm{Cat}'_i)_m=\mathrm{Cocart}_i(J_m)^{\simeq}.
$$

Use the coherent restriction maps of the slices. Over $J_m$ an arbitrary relatively small map splits into small spaces indexed by simplex labels, with restriction along label maps. Conversely take the sums over the discrete labels in each degree. These are inverse by the decomposition over a discrete space, natural in all restrictions. Thus this category before imposing tests has a presentation by diagrams of $i$-small spaces on a bottom-small index. Its core is small at $i+1$, and the passing objects give a union of components. The tests over this base can themselves be performed on small diagrams by R2–R3. This is a subobject of the ordinary universe of such maps, with stratification by taking the same small presentations at higher bounds.

Density, I1 and preservation of limits by cores give

$$
\mathrm{Map}(X,\mathrm{Cat}'_i)\simeq\mathrm{Cocart}_i(X)^{\simeq}.
$$

In particular the identity determines a relatively $i$-small cocartesian family $\mathcal U'_i\to\mathrm{Cat}'_i$ whose total has bound $i+1$ by sums. Every decoding is its pullback by naturality. Paths of maps are equivalences of the decoded families by the core formula. Higher inclusions carry the same family because they retain its decoding over every test. This is ordinary univalence for the classified maps. At the point the classified objects are all small complete Segal spaces, by R1–R3 with identities as lifts.

By L1 and R4–R5, $E\mathrm{Cat}'_i$ with $E\mathcal U'_i$ classifies ambient categorical families. Indeed transposition of the classifying map identifies its pullback with $R_X$ of the chain decoding. The same proof identifies any other representing pair with this pair by Yoneda, compatibly with the universal family. Both code object and total are local. This uses no diagram straightening or tiny root. With the weak class on a nonlattice site it would miss N1.

## I3. What a transposed predicate must detect

For chain iso-inner $p$, call an ordinary edge locally universal if precomposition into every target in its end fiber is invertible over the repeated-end triangle. Equivalently it represents arrows from its source above the given edge, by R1's vertical action. Then chain cocartesianness is equivalent to existence at each start of a locally universal lift and closure of such edges under triangles. Closure means the diagonal of every lifted triangle with the two consecutive edges locally universal is locally universal.

In one direction all good lifts are locally universal. All locally universal lifts at the same start are identified by the exact uniqueness argument of R1, which used only the repeated-end comparisons. Good lifts compose in each given triangle. To see this, pull back to its simplex, where the total is complete Segal. In that pullback composable good edges satisfy successive precomposition equivalences for every outgoing arrow, hence the composite is good there. Its restriction to the diagonal edge is universal by R1, and goodness in the original family follows by R3's edge test. In the reverse direction, given a locally universal first edge and a base triangle choose a locally universal second lift from its endpoint for the purpose of this single test. Innerness gives the composite, locally universal by hypothesis. Evaluating on the second edge and on the diagonal identifies the two precomposition spaces of R3 with maps from the diagonal target in the last vertical fiber. The comparison commutes by associativity over the base triangle with its last vertex repeated. Thus precomposition by the first edge is an equivalence by cancellation. Apply R3. This reconstructs the local-to-global argument of Gratzer, Weinberger and Buchholtz 3.8–3.10 in this model.

By R4 an ambient subtype prescription may therefore be compared by checking internal simpliciality, the iso-inner conditions, and that its remaining predicates enforce exactly these last two chain conditions on every decoded family. For an internally simplicial iso-inner family, such edge and triangle tests can alternatively be imposed on all generalized diagrams if interpreted as the repeated-end comparison on all substitutions, existence of the resulting lifts coherently, and stability on all triangles. Necessity follows from R4 for coherent lifts and R3 on vertex components for closure, since a generalized locally universal edge restricts to ordinary locally universal edges, which coincide with good ones. Sufficiency follows on restricting to ordinary edges and triangles, with the following qualification for closure. Ordinary locally universal edges in the chain sense must be eligible for the generalized test. This follows by comparing at each ordinary start to the furnished generalized lift, using R1 uniqueness for the repeated-end test on chains and equality of ordinary edge spaces. For necessity of the repeated-end comparison in ambient mode simply specialize R1's outer comparison. This criterion concerns decoded predicates. Representing them by powered syntax or by a particular root still requires the corresponding transposition and size proof. In particular there is no claim that a root exists on chains.

## I4. Exact gap for diagram straightening

For $J_n$ the source of the desired formula already computes the core over $X\times J_n$ by I2. It remains to give an ordinal-natural equivalence of that core with

$$
\mathrm{Fun}([n],\mathrm{Cocart}_i(X))^{\simeq}.
$$

It suffices to give it over each $X=J_m$, natural in **both** ordinal variables with the transport comparison on arrows. Indeed I1 handles the product on the first side, and functor categories in their target and cores preserve limits on the second. In particular this reduction requires no theorem on arbitrary noncategorical bases from the literature. At a poset product the total is complete by R2 and R3 gives the precise triangular mapping test in that total. A proposed use of categorical straightening must identify this model, the preserving mapping spaces, product reindexing, and the relative size bound. It must also compare the induced edge map with actual transport. An equivalence only of object classes does not supply this input.

If the displayed comparison is established coherently, the internal Segal and completeness tests follow by mapping out of every $X$. The resulting simplicial space is then the complete Segal nerve of the category on the right. The vertical inverse test uses its core, as in R1. R5 supplies the separate category of transformations between preserving maps. In particular a noninvertible transformation is not a path in the displayed core. Its interval diagram in a mapping category must be compared by R5–R6. No claim that the missing equivalence has already been proved is used upstream.
