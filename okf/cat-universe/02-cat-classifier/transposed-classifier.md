---
type: research-note
title: "A powered construction and comparison with the direct classifier"
---

[Cat_infty universe](../index.md) · [Stratified Cat'_i classifier and straightening (I1–I4, P1–P6, D1–D6, T1–T5)](index.md) · Next → [site-hypotheses](site-hypotheses.md)

# A powered construction and comparison with the direct classifier

**Assumption tags for T1 through T5 and all intermediate claims. External choice** is classical spaces and small presentations only. **Vertex detection** uses only R2 through R6 and I3, with the tests below. **Strict pullbacks** are absent. **Universe hierarchy / resizing** follows L1 and D1, with the further level checks in T2 and T3, no resizing. These are semantic results. The construction reconstructs the predicates of Gratzer, Weinberger and Buchholtz in the indicated presheaves. It assumes no general interpretation theorem for their type theory.

## T1. Ambient representation without powers having right adjoints

For any allowed site take the ordinary ambient universe $U_i$ of all relatively small maps as in Tiny 14 Section 4. On a representable it is the core of small space diagrams on the opposite category of labels. This is the same argument as D1 omitting the family tests, using presheaf descent now on the ambient site. Define the ambient categorical codes by the map

$$
E\mathrm{Cat}'_i\longrightarrow U_i
$$

classifying $E\mathcal U'_i$. By L1 the bound is preserved. For an arbitrary ambient $X$, a map into the domain transposes to $TX\to\mathrm{Cat}'_i$. Its decoding is the reconstruction $R_X$ of the chain decoding by pullback pasting. By R4 and R5 and D1, the map on these spaces is exactly the inclusion of the full core of categorical families among all relatively small maps. In particular the displayed arrow is monic. This proves representation including the subobject structure over the ordinary universe. It makes no identification of ordinary universes across modes.

There is a natural comparison of categories for arbitrary ambient $X$,

$$
\mathrm{Cocart}_i(X\times D_n)\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(X)).
$$

Apply R4 and R5 to the product, D2 at $TX$, then reconstruct pointwise. This uses $T D_n=J_n$ and product preservation. On cores its left side is maps from $X\times D_n$ to $E\mathrm{Cat}'_i$. R4's mark formula identifies transport by the same generalized lift in D2. D3 gives the internal Segal and Rezk assertions with every ambient parameter and L2 gives simpliciality of the code object by locality. Both universal objects are local since they are in the image of $E$. For the mapping categories use R5. Concretely the vertical $D_k$ power of a reconstructed family is the reconstruction of its vertical $J_k$ power. Test this by sections on each parameter over $X$, transpose by L1 with that extra factor and use D4. Thus D4 itself has the ambient version, including its pointwise preservation condition. This proof does not replace $X$ by a local base in the ambient slice.

## T2. Transposition and size

Now impose the additional hypothesis that $B\times[1]$ is a monotone retract of a site object for every site test $B$. By Tiny 14 Section 2 the power $F=(-)^L$ has a right adjoint. For clarity this follows since $F$ at $B$ maps out of $D(B\times[1])$, hence preserves colimits by the retraction. Density gives the right adjoint at a test $A$ by mapping out of $F yA$. Conversely colimit preservation forces the identity of each product probe to factor up to homotopy through a representable by taking components in its density presentation. The probes are discrete, so this is the stated retraction by full faithfulness. In particular all Boolean cubes as the full site suffice. On chains the square $J\times J$ cannot be a retract of an ordinal nerve, since its two crossed vertices are incomparable. The direct construction avoids this obstruction.

For $a=1,2$ put $F_a=(-)^{L^a}$ with right adjoint $R_a$ by iteration. For a map $M\to F_a U_i$ define

$$
A_a(M)=U_i\times_{R_a F_a U_i}R_a M.
$$

The leg from $U_i$ is the unit. Lifts of $h:X\to U_i$ here are lifts of $F_a h$ into $M$, by taking the mapping-space fiber in the adjunction. This is natural on all maps of external presheaves and uses no internal adjunction on an unpowered variable context. In particular the latter lifts test a whole powered context including all generalized lines or squares. The construction can first be made for a closed display and then pulled back by any code.

Each $F_a yB$ has bottom-small values by maps between bottom-small diagrams on a bottom-small site. Thus $R_a$ preserves each needed relative bound by the section argument of L1, including for $M$ with $i$-small fibers over a base at $i+1$. Likewise $F_a$ uses mapping out of bottom-small probes. For a proposition display the resulting $A_a(M)$ is monic by preservation of limits and its proof field has bound $i$ by the same section estimate. This is a bound on actual fibers before any recoding. It also follows by transposing a truth classifier as in Tiny 14 Section 4. If one codes the resulting subtype of $U_i$ in the next ordinary universe, the subtype and its universal total have bound $i+1$ and that universe has bound $i+2$. Quantifying over the codes uses the corresponding higher bound.

## T3. The predicates to transpose

On $U_i$ first require that the decoded type is internally simplicial and satisfies the vertical inverse-shape comparison. The first condition asks for the constant comparison for every pair of bits as in L2. The second asks for invertibility of the constant display into diagrams of the finite two-inverse shape of R1. These conditions are imposed internally, so after substitution along $h$ they test sections over every context over $X$. The second is used with innerness below. Internal equivalence means contractibility of every comparison fiber, stable after all substitutions.

Use the inclusion $\iota:D_2\to L^2$ of the sorted pairs with first coordinate at least the second. It admits a monotone retraction by sorting with maximum and minimum. For a square of codes restrict along $\iota$ to a triangle. The following are displays, with all section spaces and boundary comparisons in the current context.

1. Over $F_2 U_i$ require that sections on this triangle restrict equivalently to sections on its consecutive edges.
2. Over $F_1 U_i$, for a line $z$ and a section $e$ on it, test the triangle over the repeated-end map $D_2\to L$ with values $0,1,1$. Use the section family pulled back from $z$. With first edge fixed at $e$, require that restriction from triangular sections to the edges $01,02$ is invertible. Call this the local predicate on $e$. For each start require contractibility of the space of sections with that start satisfying the local predicate, with target varying.
3. Over $F_2 U_i$ require for each section on the sorted triangle that if its first two consecutive edges pass the local predicate on their respective lines then its diagonal passes that predicate.

In item 2 the triangle compares fillers for every other section of the same line with a specified source identification, exactly the local outer test. By R1's inner comparison on this triangle it becomes the repeated-end precomposition test of I3 when innerness holds. Each of the three requirements is a proposition even before imposing innerness. All shapes, comparison unions and the inverse shape are bottom-small. On a representable with a specified code arrangement each section calculation uses a bottom-small domain with $i$-small fibers. Products over starts, sections, bit pairs and further substitutions preserve the bound by the same estimate on their categories of elements, now of size at most $i$. The only input of larger bound is the arrangement of codes itself. This proves the relative $i$ bound on each display and on the unpowered predicates.

Apply $A_2,A_1,A_2$ to the respective displays and intersect over $U_i$ with the unpowered requirements. Denote the result by $\mathrm{Cat}_i$ and restrict the ordinary universal family to it. This is a subtype at $i+1$. All dimensions here refer to powers by the cube, including the two tests using the sorted triangle. No right adjoint for a general horn power was used.

## T4. Identification on decoded families

Fix $h:X\to U_i$ with decoding $p$. The unpowered conditions give L2 and the vertical comparison. Transposition of item 1 supplies the missing relative inner comparison. Indeed a generalized triangle in $X$ extends to a square by the sorting retraction, and the converse is restriction. Thus these requirements together are precisely internal simpliciality and iso-innerness. For this assertion the inverse shape detects completeness by R1 once the spines have been obtained.

At this stage the space of locally passing lifts at each generalized start is subterminal. The R1 uniqueness argument uses only precomposition into targets in the last vertical fiber over the repeated-end triangle, associativity and the vertical inverse test. It applies to these sections after each substitution, and all conditions on the sections are propositions. Thus existence and contractibility are equivalent here. This explains why one can also use the local lift type itself in the powered pullback, taking its product with the other fields. Over a fixed code satisfying those fields the spaces of sections of the two versions agree by the subterminal argument at each generalized start. There is no assumption that unqualified lift data on an arbitrary line of the ordinary universe form a proposition.

Transpose items 2 and 3. They give coherent local lifts over each line of $X$ and composition on every triangle, again using the sorting retraction. To see sufficiency, restrict to ordinary chain tests. Every supplied local lift is locally universal there by item 2. Any ordinary chain lift passing the repeated-end test is identified with the supplied one by I3 uniqueness, since ordinary line, triangle and vertical mapping spaces agree under $T$. Thus such lifts are eligible for item 3, and their composite over any ordinary triangle passes the chain test. I3 gives chain cocartesianness, then R4 gives ambient cocartesianness using L2. For necessity the universal lift supplies the local one by specialization. A generalized locally passing edge has locally passing vertices, hence good vertices by comparison with universal lifts. R4 detects its universality in the relatively local family. Diagonals of composable such edges pass on vertices by I3 and are universal by the same detection. This verifies item 3 internally. The two directions compare propositions over the entire mapping space of $h$.

It follows by T1 and Yoneda over $U_i$ that

$$
(\mathcal U_i\to\mathrm{Cat}_i)\simeq(E\mathcal U'_i\to E\mathrm{Cat}'_i).
$$

More explicitly the map of bases classifies the restriction by $T$ of the transposed decoding, then uses $T\dashv E$. The relative unit compares the displays and the opposite code comes from $E\mathcal U'_i$. Both composites agree over $U_i$ since both subobjects express the same tests. This also proves compatibility under increasing the bound, since the inclusions retain the same decodings and the tests evaluate on the same small sections. T1 identifies the actual transports, diagrams and transformation categories of the transposed construction, on arbitrary ambient parameters.

## T5. Extent of the comparison

The sorted tests and the unpowered predicates reconstruct the four fields over the simplicial subtype of the ordinary universe in Gratzer, Weinberger and Buchholtz Section 4. The repeated-end calculation and composition are the semantic version of their Lemma 3.8, Theorem 3.9 and Lemma 3.10. T2 uses the external adjunction to implement the transposition on closed predicates as in Lemma 2.9. The comparison of decoded predicates and the density argument are given here, so neither the crisp classification statement nor their categorical-base embedding is applied to raw bases by assumption. No internal total order of the ambient bits is needed.

Only T2 through T4 require the root for this recipe. Even at a site without it, T1 represents the same intrinsic class. On nonlattice sites it cannot represent every weak family since its decodings are relatively local, while N1 through N3 exhibit weak nonlocal families. This separates the hypothesis on representation by powers from the family condition. Nothing here asserts split substitution for a chosen code, a new syntax rule, preservation on every edge by a marked functor, or a coherent choice theorem for general marked solution objects.
