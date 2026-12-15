---
type: research-note
title: "J2. A simultaneous diagram comparison for signed tables"
---

[Phase III](../index.md) · [Split strictification and joint model (S I.1–4)](index.md) · Next → [joint-actions](joint-actions.md)

# J2. A simultaneous diagram comparison for signed tables

## 1. Result

Continue J1. Let $\mathcal L_k(T)$ be the full infinity-category of relatively small positive arrows over $T$ in $\mathcal E$, with all maps in the slice. Positivity is absolute, including the motion in $T$. Use the core superscript $\simeq$. The simplicial variable below is horizontal and $\mathrm{Map}$ is a derived space.

**Theorem J2.** For every directed parameter, with no fibrancy or category assumption on its presentation, there is a natural equivalence of simplicial spaces

$$
\mathrm{Map}(T\times D[n],S_k^+)\simeq\mathrm{Fun}([n],\mathcal L_k(T))^{\simeq}.
$$

The forward arrow comparison is final evaluation of a lift starting at the given input. This holds for the single generic lift chosen in §5, with comparison also on families of inputs. For negative codes use the opposite of the full category of negative arrows over $T$. In particular both classifiers are complete Segal objects. This conclusion and J1 are realized in the same split model. The inverse direction of the displayed equivalence will be constructed first.

## 2. The first vertex construction and its adjoint

Here are formulas on strict diagrams, initially of arbitrary size in the working bound. Write $A_0\to\cdots\to A_n$ for a strict diagram over $T$. Form $G_n A$ over $T\times D[n]$. In horizontal degree $d$ the part over $\alpha:[d]\to[n]$ is $(A_{\alpha(0)})_d$ with its map to $T_d$. For $\rho:[e]\to[d]$ restrict first along $\rho$ and apply the diagram map from $\alpha(0)$ to $\alpha(\rho(0))$. This defines a presheaf by naturality and the diagram laws. The map to $T\times D[n]$ need not be a display. Each column is a fibration over the corresponding base if all $A_i$ are displays. This last condition suffices for derived base change, by S' §1. Over any simplex the initial comparison then uses precisely that of $A_{\alpha(0)}$.

For $L$ over $T\times D[n]$ define $B_iL$ over $T$ by sections of $L$ on the tail $D[i,n]$, with the ordinal coordinate fixed by the inclusion. More explicitly, maps from $Z$ over $T$ into this object are maps from $Z\times D[i,n]$ into $L$ over $T\times D[n]$. Restrict to shorter tails to obtain the diagram $B_n^\ast L$ (the star distinguishes the diagram from its last entry). Then

$$
G_n\dashv B_n^\ast .
$$

Indeed a map on $G_n A$ supplies on each tail a map from $A_i$ times that tail by first applying $A_i\to A_{\alpha(0)}$ on the part $\alpha$ there. These maps agree on shorter tails after applying the diagram arrows. Conversely on the part $\alpha$ evaluate the map from $A_{\alpha(0)}$ at $\alpha$. When restricting by $\rho$, compatibility on the shorter tail starting at $\alpha(\rho(0))$ gives exactly the diagram arrow of the first vertex formula. Evaluating the first construction at the first vertex index uses an identity arrow. Starting with the tail maps the other composite recovers each by their compatibility. These formulas work with vertical tensors and give an enriched adjunction.

Use the injective diagram structure over the slice, with monic cofibrations and objectwise weak equivalences. The left adjoint preserves both by disjoint summation. The right adjoint carries displays to fibrant diagrams, in particular to objectwise displays (or test each entry using product with the tail). For a positive display $L$ evaluation at the start of the tail gives a trivial fibration

$$
e_i:B_iL\longrightarrow L|_i
$$

over $T$, by the last parameter test of J1 §5 with base diagram the given inclusion of the tail. Hence all $B_i L$ are positive by invariance. They stay relatively small when $L$ is. For literal small tables the same bound follows directly by the arrays on cells times a finite ordinal.

## 3. Proof on all mapping spaces

First ignore sizes. Take an injectively fibrant diagram $A$ of positive displays. Factor $G_n A\to T\times D[n]$ by a trivial mono into a display $L$. Its initial comparisons are equivalences. Indeed the columns before replacement are fibrations over the base columns, and on each summand their initial comparison is the one in §2. The change of the target of this comparison is the pullback of the weak equivalence in degree zero between fibrations. Hence cancellation proves the claim. Restriction of the replacement to vertex $i$ is a weak equivalence as well, since in every column it restricts a map over discrete ordinal labels to a summand. The adjoint map $A_i\to B_iL$ followed by $e_i$ is precisely this vertex restriction. Thus the derived unit is an equivalence entrywise.

For any positive display $L$, the counit

$$
G_n B_n^\ast L\longrightarrow L
$$

is evaluation on the graph of $\alpha$ on its summand. Compare initial maps over that summand. On the left the comparison is the one for $B_{\alpha(0)}L$ and on the right it is the one for $L$ restricted to $\alpha$. In degree zero the map is $e_{\alpha(0)}$ in that degree. Its pullback to the summand is an equivalence, so the counit is a weak equivalence. All diagram inputs are cofibrant. In particular, for diagrams $A$ as above and positive displays $L$ the actual enriched adjunction of §2 computes the two derived mapping spaces, by cofibrancy of $G_n A$ and fibrancy of $B_n^\ast L$. With the unit and counit this proves equivalence on full subcategories. There is no need to impose preservation of chosen lifts on their morphisms.

For the diagram identification use the comparison in evidence I with the combinatorial simplicial slice model of S and the finite ordinary category $[n]$. Its comparison takes a strict fibrant diagram to the corresponding diagram of slice objects. In particular it restricts to the indicated full subcategories since the conditions are invariant and objectwise. For smallness, restriction of a relatively small $L$ to a vertex is relatively small by pullback. Conversely represent a diagram of relatively small positive objects by an injectively fibrant diagram, with no bound on the representatives except the ambient one. Pull $G_n A$ back to a cell in the base. Its total over that cell has small presentation. Indeed on each column and at each flat index its value splits over the finitely many ordinal labels as a pullback of the corresponding $A_i$ along a small test into that column of $T$. The following details justify the size step without choosing compatible small representatives of the diagram.

For an object in the presheaf category with all values equivalent to $V$-small spaces there is a $V$-small presentation. One proof uses the same diagram comparison as S'. The inclusion of the simplicial nerve of small Kan complexes into that of ambient Kan complexes is fully faithful, by the very same mapping complexes. Replace its image by the full subcategory spanned by equivalent objects. This inclusion from the small nerve is an equivalence onto that subcategory. A diagram taking its vertices there factors through the full subcategory and hence, up to equivalence, through the small nerve. Apply the diagram comparison inside $V$ to the small index. To justify the assertion on values in the preceding paragraph, a map from a small space into the value of $T$ at an index is a map from the corresponding representable tensored with that space into $T$. The value of the resulting small total at that index has the required pullback as the identity summand in a disjoint sum over endomorphisms. Any such summand is small up to equivalence since it is a union of components of a small space. Now for **any** small presheaf test mapping into $T\times D[n]$ split its values over the ordinal labels. Each summand is small and the same calculation applies since the columns compute derived pullbacks. This proves relative smallness directly. For an arbitrary derived test one can equally compute in the slice decomposition in §4. This proves the size-restricted equivalence.

## 4. Simplicial naturality

We give details to avoid inferring a coherent map from separate equivalences in each degree. Let $K_n$ be the category of simplices of $\Delta[n]$ with objects $\alpha:[d]\to[n]$ and arrows $\alpha\rho\to\alpha$ labelled by $\rho$. The slice over $D[n]$ identifies with diagrams on $K_n^{\mathrm{op}}$ in $\mathcal B$. Split each horizontal value over the discrete labels and restrict along the labelled arrows. The inverse sums the pieces in each degree. One way to verify this at infinity-category level is to perform that strict inverse pair on strict simplicial presheaves over $D[n]$. It preserves and reflects weak equivalences and monos by disjoint decomposition. The resulting structure is injective on the product index with $I$, so use S' §1 and the small ordinary diagram comparison. The equivalence really is splitting into fibers since the projection to a discrete label set computes derived fibers (a union of summands, or first replace each piece fibrantly). Thus it commutes with pullback in the ordinal by restriction of labels. These identifications are coherent. For a string of ordinal operators each new summand is the fiber at the single composite label, with its projections. Equivalently use the ordinary category of all triples $([n],[d],\alpha)$ with a change $[n]\to[m]$ by postcomposition and a restriction in $[d]$ by precomposition. The fiber formula is evaluation and pullback along the indicated label on this whole diagram. Fiber and sum are inverse there by the same disjoint decomposition at each object.

Under this identification $T\times D[n]$ is the diagram $\alpha\mapsto T_d$. There is an ordinary functor

$$
K_n^{\mathrm{op}}\longrightarrow [n]\times\Delta^{\mathrm{op}},\qquad \alpha\longmapsto(\alpha(0),[d]).
$$

On a restriction it uses $\alpha(0)\le\alpha(\rho(0))$ and $\rho$ in the opposite direction. The diagram of arrows to $T$ indexed by $[n]$ can be read as a diagram on the right with map to the diagram constant in $[n]$ at $T$. Precomposition gives exactly the family over $\alpha\mapsto T_d$ of §2. 

First take fibrant $T$. Here is a verification on functors which avoids needing any enriched choice of replacements for $G_n$. On positive displays the enriched right adjoint $B_n^\ast$ is fully faithful after passage to mapping spaces. For $L,L'$ its map on these spaces identifies by adjunction with precomposition by the counit $G_n B_n^\ast L\to L$ on maps to $L'$. This is a weak equivalence by §3 and slice fibrancy. The unit in §3 proves essential surjectivity. Compare its composite with the intrinsic first vertex construction, applying the latter second. All values of $L$ and $B_iL$ at individual presheaf indices are Kan complexes since $T$ is fibrant and $D[n]$ vertically discrete. After splitting labels the counit is an enriched natural map of precisely these diagrams of Kan complexes over the base diagram. Indeed it evaluates each tail section at the specified simplex, and a vertical simplex of maps on $L$ postcomposes that evaluation with the same vertical parameter. The source diagram reads $B_{\alpha(0)}L$ in degree $d$ with exactly the restrictions of the precomposition functor just defined. Thus the counit gives a transformation on coherent diagrams by taking the simplicial nerve of these evaluations, even though the source need not be injectively fibrant. It is an equivalence by §3 on each summand. This proves that the intrinsic functor is inverse to $B_n^\ast$ on the indicated categories, including morphisms. For arbitrary $T$ pull back from a fibrant replacement by trivial mono. This induces equivalences on the relevant slices by S' §1, restricting to the full signed subcategories by J1 §5 and to the size conditions by invariance under equivalences. The intrinsic functor commutes with this pullback by the pointwise description below, so is again an equivalence. The tail formulas and their evaluation maps also pull back, since forming sections with a fixed ordinal factor commutes with substitution and $G_n$ uses summands with fibrant column projections. This retains the identification of the counit.

Postcomposition of $\alpha$ by any ordinal operator commutes with this first vertex functor, on arrows as well as objects. Restriction of a diagram to another ordinal and base change of the resulting family therefore agree, with the projections retained. Base change in $T$ is pointwise pullback and commutes with the same precomposition on diagrams of cospans. This supplies all higher naturality, since the precomposition squares commute for strings and the pullbacks are limits of those cospans on the entire diagram. Taking cores and applying J1 gives the asserted equivalence of simplicial spaces, with inverse to this one natural equivalence. No strict simplicial identity for a system of chosen inverses of $e_i$ is used.



## 5. Which map acts on arrows?

Choose once on the universal positive projection a section of its interval comparison, possible by J1 §5. Over an interval of codes and an initial element this means lifting the whole interval with that start, and the start and the projection are exact by the section equation. Take final evaluation and abstract to give on the generic pair $a,b$ the map of displays

$$
\tau:\mathrm{hom}_{S_k^+}(a,b)\longrightarrow \Pi_{x:\mathrm{El}(a)}\mathrm{El}(b).
$$

The hom on the left is the plain extension with prescribed endpoints, and the displays are over the pair. For a family $L$ on $T\times D[1]$ the arrow in the diagram $B_1^\ast L$ is restriction from sections on the whole interval to the last value. The counit of §3 restricts at its two ends to the maps $e_i$. Hence, with the ends identified, the derived inverse to the first vertex construction takes $L$ to precisely the span

$$
L|_0\ \longleftarrow\ B_0 L\ \longrightarrow\ L|_1
$$

with left leg trivial and right leg evaluation. The generic lift pulled along the classifying interval is a section of that very left leg. Invert it by this section. This gives exactly $\tau$. The comparison holds in families, since restricting the tail construction in $T$ just restricts its arrays and the natural counit, and the section was taken on the universal problem. For further detail on coherence, use the family decoded over the generic interval parameter $(S_k^+)^{D[1]}$ times $D[1]$. The counit is an equivalence there with its two specified restrictions. It compares the entire diagram, and pulling back that square carries its endpoint identifications to all instances. Inverting the left leg with its comparison has contractible space of choices, including after taking mapping spaces. Thus this argument compares the maps of spaces, beyond agreement on their vertices.

Now take the fiber of J2 over two maps $T\to S_k^+$. On the left this is the section space of the hom display, since restriction to the two endpoints is a fibration by the mono tensor test for horizontal shapes. On the right it is the mapping space of the full subcategory, hence the mapping space between the two decoded displays over $T$. Indeed the core of the arrow category with endpoints fixed gives the space of maps with these endpoints, including the endpoint identifications. It is the section space of the displayed product by S' §2. The comparison just computed is induced by $\tau$. Apply this at all $T$ over the generic pair. By the slice mapping criterion $\tau$ is a weak equivalence of displays. J1 §2 supplies its equivalence proof, including an inverse and evaluation paths by contraction of its fibers. Choose this proof once on the pair. For example the path from the resulting inverse applied to $\tau u$ back to $u$ is first projection of the contraction to $(u,\mathrm{refl})$ in that fiber. No inverse beta for directed transport is needed.

This also specifies the action on longer diagrams. In the tail diagram all longer restrictions compose literally. Its comparisons to the classified vertices are $e_i$. For any selected ordered sublist of vertices, including repetitions, the restriction from the old tail starting at its first chosen index to the tail of the sublist uses the given ordinal operator. It commutes with evaluation at that start, hence is a weak equivalence by the two $e$ maps. These are maps of diagrams by restriction, compose by precomposition, and commute with the counit after restricting labels. Thus the comparison of a long edge to a composite is the one transported from actual restriction maps, with higher comparisons for strings. The choice of generic lift realizes the inverse initial evaluations up to their specified paths. On arbitrary prescribed subdiagrams take homotopy fibers of this comparison of diagrams with the prescriptions included. Their choices need not be contractible.

## 6. Completeness, signs and extra axes

For any parameter $T$ the right side of J2 is the complete Segal nerve by evidence I. In particular take $T=C Z$ for any flat $Z$. Then $\mathrm{Map}(C Z\times D[n],S_k^+)$ is $\mathrm{Map}(Z,(S_k^+)_n)$ by the representable copower adjunction. This holds derivatively since the copower preserves trivial monos and evaluation sends fibrant objects to fibrant ones. Thus the Segal and completeness tests hold on all generalized flat points, proving internal completeness. Explicitly the spine maps become equivalences, and an equivalence edge is detected by two inverse triangles, which computed on these test spaces pick the subspace of invertible arrows. Equivalently use locality for the walking isomorphism nerve mapping to the point, a limit test commuting with mapping out of $Z$.

Conjugating horizontal ordinals by reversal carries the negative problem to the positive problem over $RT$. The interval identification swaps the two endpoints. On $D[n]$ it sends a label to its conjugate, intertwining restrictions with the conjugate ordinal operators. Applying J2 there and undoing reversal on the families gives the nerve with the simplicial operators conjugated, exactly the nerve of the opposite of the negative family category. Hence an edge of negative codes from $a$ to $b$ acts from the decoding of $b$ to that of $a$. For simultaneous signs in J1 on other axes restrict the full categories to the additional tests. A family satisfying them restricts at every vertex to one satisfying them. Conversely in the first vertex formula labels are constant along each additional axis, so each additional comparison is a disjoint sum of the corresponding comparisons for the diagram entries. These are derived comparisons because column pullbacks are computed on the fibrant entries. Equivalently compute them in the summand decomposition of §4, with other axes still present in $\mathcal B$. This proves the same theorem with further independent signs.

This construction gives a strict table classifier, its derived category of families and the comparison for its chosen action. It differs from reusing a derived classifier as a type without a split decoding. The formula of §2 before replacement should not be mistaken for a fibration. Over the interval take the map from a point to a connected Kan complex with a nonconstant path out of the chosen point. The degree-one part over the generating edge is a point mapping into the product of the two endpoint values. The path cannot lift from that point. Fibrant replacement in §3 is essential to the argument, and is used for a derived comparison only.
