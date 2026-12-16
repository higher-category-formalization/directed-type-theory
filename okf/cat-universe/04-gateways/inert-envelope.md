---
type: research-note
title: "Inert transport and the active envelope"
---

[Cat_infty universe](../index.md) · [HTT Ch. 5–6 presentability and HA Ch. 2 Fin_* envelope gateways (G1–H6, O1–V4, S1–S4)](index.md) · Next → [model-comparison](model-comparison.md)

# Inert transport and the active envelope

**Assumption tags for O1 through O7 including examples. External choice** uses classical spaces and small presentations, with no ordering choices required beyond ordinary finite-set representatives and no choice of operations. **Vertex detection** uses G1 through G5 and the pointwise mapping and Segal tests proved here. **Strict pullbacks** are absent. **Universe hierarchy / resizing** uses G1, with finite pointed sets and their category bottom-small. The input is relatively $i$-small in all degrees, including its operation spaces. Its total, the envelope and its fibers are $i$-small, their codes at $i+1$, with room above. No resizing. Use complete Segal spaces, and paper 15 for the comparison with Higher Algebra.

## O1. Two operadic tests

Let $B$ be the complete nerve of the category of finite pointed sets on a small skeleton. Use $n_*$ with nonbase elements $1,\ldots,n$. Its mapping spaces with fixed ends are discrete. Keep all paths of objects, in particular permutations. A map is inert if each nonbase target has a singleton preimage and active if no nonbase element goes to the base point. Mark the inert maps. They contain isomorphisms and are composition closed. Their wide subcategory $B_M$ is complete, since its equivalences agree with those in $B$. Every $f:m_*\to n_*$ factors as inert deletion followed by an active map, by retaining precisely the inputs used. Any other such factorization identifies the intermediate set by the same retained inputs, uniquely compatibly with the two legs.

Take a partial family $p:A\to B$ as in G1. Write $C_n$ for its fiber and $C=C_1$. Restriction to $B_M$ gives a code in $\mathrm{Cat}'_i$ by G1 and D1. Thus the projections $\rho_j:n_*\to 1_*$ give an actual functor $s_n:C_n\to C^n$ with components given by transport. Postcomposition with the selected inert lifts from $y$ defines the mapping test for each $f:m_*\to n_*$,

$$
\mathrm{Map}_{A,f}(x,y)\longrightarrow\prod_{j=1}^n \mathrm{Map}_{A,\rho_j f}(x,y_j).
$$

All lift choices with variable targets form contractible spaces. Require this map to be invertible and require every tuple of colors to be realized by the projections of some object, up to equivalence. These imply $s_n$ is an equivalence. Indeed at $f=1$ on $n_*$ precomposition by the projections of $x$ identifies the right side with the mapping space between tuples. The resulting map is the functor on vertical arrows by its defining squares. Thus $s_n$ is fully faithful, and tuple realization gives essential surjectivity. Conversely equivalence implies tuple realization, with the desired edges obtained by postcomposing lifts with the target identifications. At zero the mapping test gives contractible spaces and tuple realization supplies an object, so $C_0$ is terminal. Throughout, equivalence of complete categories follows from full faithfulness and essential surjectivity since full faithfulness identifies equivalence spaces, hence object paths, and the spine formula then applies.

In these coordinates every inert $\alpha$ acts by selecting the unique inputs. Indeed $\rho_j\alpha$ is the corresponding projection, and successive lifts compose. The comparisons are coherent by G1, or by evaluating the restricted code on the corresponding composable strings.

## O2. Reduction to active maps and a sharp criterion

Write $\mu_r:r_*\to 1_*$ for the active fold, including $r=0$. Put $\mathrm{Mul}(w,z)=\mathrm{Map}_{A,\mu_r}(w,z)$ for $w$ of arity $r$. For $f$ let $x[j]$ be the inert extraction of the inputs over $j$. The mapping test is equivalent to the equivalence, by the specified maps,

$$
\mathrm{Map}_{A,f}(x,y)\simeq\prod_j\mathrm{Mul}(x[j],y_j).
$$

Indeed $\rho_j f$ is extraction followed by the fold and precomposition with that extraction is invertible. It suffices to impose the test of O1 for active $f$. Precompose on both sides with the inert lift of the deletion in the factorization of any $f$. All those maps are equivalences by G1 and the comparison commutes by associativity. In particular a full cocartesian family with $s_n$ equivalences automatically passes. Precompose with the lift of $f$ on the left and its successive projections on the right, obtaining precisely the fully faithful comparison for $s_n$ on $f_!x,y$.

For a partial family satisfying O1, the following gives an exact test for direct classification over all of $B$.

* Each $\mathrm{Mul}(w,-)$ is represented by a specified kind of element $h:w\to t$ over the fold, meaning postcomposition from maps $t\to z$ is invertible for every color $z$. Only existence is required.
* For every active $f:m_*\to n_*$, take any edge $e:x\to y$ whose output operations under the preceding comparison represent in this sense. For each active $g:n_*\to l_*$ and $z$ in $C_l$, precomposition must induce an equivalence

$$
\prod_k\mathrm{Mul}(y[k],z_k)\longrightarrow \prod_k\mathrm{Mul}(x[k],z_k)
$$

where extraction on the left uses $g$ and on the right $gf$. The map is composition by $e$ transported through the two mapping tests. It tests substitution including empty inputs.

To prove sufficiency, the first clause and O1 supply a tuple $y$ and edge $e$ at every active start. All edges with representing components represent the end-fiber problem by the product formula and $s_n$. For an arbitrary continuation factor it into inert $\beta$ followed by active $g$. Project $y$ along $\beta$. The composite of $e$ with this projection factors through extraction from $x$ keeping exactly the inputs mapping to the retained outputs of $y$. The remaining arrow $e'$ is over an active map. Its components represent, because projecting to each retained output gives the corresponding component of $e$ after the same extraction, by associativity and uniqueness of factorization through inert lifts. Precompose on both sides of the desired comparison with the two inert extractions. This identifies it with the test for $e'$ and $g$. Thus $e$ is universal against every continuation. Inert deletion followed by an active lift now supplies all lifts, by composition. Conversely a global lift over a fold represents. Any active $e$ as tested represents the end-fiber problem, hence agrees with a global lift by the repeated-end uniqueness of Y2. Its precomposition passes. This proves necessity and sufficiency, including coherence by Y1.

On this locus D1 supplies the code and its canonical full mark. A map preserving inert edges is represented by a map of these codes precisely when it also preserves active universal lifts, since every lift factors up to equivalence by the same two legs. The test is G5 on the missing active legs. The distinction is between preserving all transport and preserving the specified inert transport.

Here are smaller tests for maps. Suppose the source and target satisfy O1 and $H$ is a plain functor over $B$. To preserve the inert mark it suffices to preserve lifts over the projections $\rho_j$. Indeed for inert $\alpha:m_*\to n_*$ test the comparison $\alpha_!Hx\to H(\alpha_!x)$ after every target projection. By G5 pasting, its composite with the invertible mate for that projection is the mate for $\rho_j\alpha$, itself a projection. Thus all its coordinates are invertible and $s_n$ in the target detects this, even for $n=0$. Necessity is immediate. This gives the projection test of HA Remark 2.1.2.9 in these models.

If both families are fully cocartesian and $H$ passes the inert test, it suffices further to test the active folds, including the nullary one. For an active $f$, paste its comparison with that of each target projection. The composite corresponds to extraction of the appropriate input block followed by its fold. Both comparisons are invertible by assumption and the projection comparison is invertible. Thus each coordinate of the comparison at $f$ is invertible. Again $s_n$ detects it. This proves necessity and sufficiency together with the inert-active factorization. In both reductions the transformations remain unrestricted, since one cuts down only the objects of the functor category.

## O3. A larger classified family for every partial input

Even without O1's two tests there is a fully faithful realization retaining operations. Let $\mathrm{Act}(B)$ be the full arrow subcategory on active maps. Define

$$
W(A)= A\times_{B,\mathrm{ev}_0}\mathrm{Act}(B),\qquad q=\mathrm{ev}_1:W(A)\to B .
$$

The map out of $A$ in this pullback is $p$. An object over $n_*$ is $(x,a:p x\to n_*)$. The map space to $(y,b)$ over $u$ is

$$
\sum_{h: b h=u a}\mathrm{Map}_{A,h}(x,y).
$$

The index denotes pointed maps $h:p x\to p y$ satisfying the equation. This follows from the square formula and discreteness with fixed endpoints, retaining all the endpoint identifications. Both total and base are complete. Hence the map is iso-inner by relative spines and the completeness of fibers. Its smallness follows from the small total of $A$ and the countable finite-set data in each degree.

Factor $ua=a' m$ with $m$ inert and $a'$ active. Lift $m$ universally at $x$ to obtain the arrow to $(m_!x,a')$ over $u$. Write $I(c,d)$ for the set of pointed maps $k$ satisfying $c k=d$. For any continuation $v$ and target $(z,c)$ the index map on precomposition is

$$
I(c,v a')\longrightarrow I(c,v a' m),\qquad k\longmapsto k m .
$$

It is bijective. Since $c$ is active, $h$ must kill the inputs killed by $m$, and $m$ identifies the others bijectively with the intermediate nonbase elements. On corresponding summands the comparison is precomposition with the inert lift in $A$, an equivalence. Thus $q$ is cocartesian by G1 with all edges marked, so D1 classifies $W(A)$ over all $B$. This calculation also characterizes its universal arrows. They are precisely those with inert $h$ and $p$-universal source arrow over $h$. Indeed such a square is an inert-active factorization. Conversely compare with the constructed lift by a vertical equivalence. Its projection at the source is an isomorphism and its $A$-leg an equivalence, preserving both conditions under composition.

The inclusion $j:A\to W(A)$ at identity active maps is fully faithful over $B$ by the summand formula. Its replete full image consists of pairs with active map invertible, since such a pair is identified with an identity pair by the base isomorphism. The image is closed under inert transport by the construction, and $j$ preserves and detects the inert mark. Thus the code with this specified full restriction recovers the original family and its marks. The decoder on the enlarged fibers has added objects even in examples where no active transport was possible inside the restriction.

## O4. The envelope has the Segal fibers

Assume O1. In the fiber over $n_*$ a pair $(x,a)$ projects to the blocks of $x$ over each $j$ with the active fold on that block. Every tuple of one-output pairs arises this way by taking the disjoint union of their nonbase inputs with its map to the outputs, using $s_m$ to realize the concatenated tuple of colors and using the equivalences for the block sizes to identify each extracted object. The empty tuple uses $C_0$. For full faithfulness the indices $h$ of the fiber mapping formula are exactly independent functions from each input block to the corresponding target block. This follows from $b h=a$ and activity, and includes empty blocks. For fixed $h$, postcompose with the inert target block projections and factor through the corresponding source block projections. The resulting comparison from $\mathrm{Map}_{A,h}(x,y)$ to the product of the block mapping spaces is invertible. Applying O1 to each block identifies its further single-output projections with the single-output projections for $h$, by associativity and the defining inert factorizations. Applying O1 to $h$ therefore proves the assertion by cancellation. The projection functors on maps give exactly these factorizations by the squares in O3. Summing over independent indices proves full faithfulness. Thus $W(A)$ satisfies the Segal equivalences, and O2 gives its entire mapping test. This verifies the symmetric monoidal envelope construction here without a global transport premise on $A$.

Conversely, suppose the projection functors $W(A)_n\to W(A)_1^n$ are equivalences, with only G1 assumed on $A$. Their restrictions to identity images are exactly $s_n$. An object $(x,a)$ projects to identity images in every coordinate exactly when each input block has size one. Indeed the coordinate active map is the fold on that block, and O3 detects membership by invertibility of that map. Thus $a$ is a bijection, including at zero since an active map into $0_*$ has no nonbase inputs. In each fiber every such pair is equivalent over the identity to an identity pair, by transporting $x$ over the bijection using its inert lift. This lift is an equivalence by composing with the lift of the inverse and applying uniqueness to both identities. Essential surjectivity and full faithfulness of the envelope projections therefore restrict to the same assertions for $s_n$. This proves tuple realization.

For active $f:m_*\to n_*$ apply full faithfulness in $W(A)_n$ to $(x,f)$ and $(y,1)$. The summand formula O3 has only the index $h=f$. After projecting to $j$ the target has identity active map and the source has the fold on the $j$th input block. The induced map on these spaces is

$$
\mathrm{Map}_{A,f}(x,y)\longrightarrow\prod_j\mathrm{Mul}(x[j],y_j).
$$

Indeed projection postcomposes with target extraction and factors through source extraction, by the very square defining transport in O3. The equivalence of this map gives the original projection test for active $f$ by O2, which then gives it for every $f$. Consequently the Segal condition on the classified envelope is equivalent to the two tests of O1 on the original partial family. No active lift in $A$ was used in either direction.

## O5. Maps out of the envelope

Let $Z\to B$ be any cocartesian family. Use full transformation categories of over-base functors, superscript $c$ for preservation of all universal arrows and $M$ for preservation only over inert arrows. Then

$$
j^*:\mathrm{Fun}_B^c(W(A),Z)\simeq\mathrm{Fun}_B^M(A,Z).
$$

Indeed given $H$ on the right, lift the active line $a$ in $Z$ starting at $Hx$ with the whole of $W(A)$ as parameter. End evaluation gives $\bar H(x,a)=a_! Hx$. This is functorial also on transformations, by adding the whole parameter of the diagram of $H$ to the lift. More explicitly the evaluation on $W(A)$ times the complete right-hand functor category has a start and base line, so G1 produces the extension with all ordinal restrictions. For a universal edge as in O3 its starting leg under $H$ is universal. Both time sides are universal, hence composition and cancellation make the end leg universal. This proves preservation. At identity lines the lift identifies with the constant lift. In reverse, the arrow from $(x,1)$ to $(x,a)$ over $a$ with identity source leg is universal by O3 and is natural in the pair by the tautological square. Applying any preserving functor gives exactly a solution of the extension lift problem for its restriction. Uniqueness with that functor category as parameter identifies the composite with identity, naturally. Both comparisons use evaluation and retain all transformations.

Consequently partial maps from $A$ to $A'$ are equivalently the full subcategory of preserving functors $W(A)\to W(A')$ carrying the identity image into the identity image up to equivalence. Indeed restrict by the formula. Factoring through the replete full image is precisely the vertex condition, and that inclusion detects the specified mark by O3. This gives an indexed classifier calculation of the mapping categories by Z2 and Z3 with the stated further restriction. The construction is functorial for inert-preserving maps since the defining pullback acts on the $A$ coordinate and O3 tests preservation there. The general partial classifier over varying marked bases is G3. No commutation of the active envelope with arbitrary changes of the finite-set base is required.

## O6. Two losses of information

Take the complete nerves of $B_M\to B$ and $B\to B$. Both have terminal fibers, and the inert lifts for the former are universal against all arrows. For inert $m$, a composite $v m$ is inert exactly when $v$ is, by the bijection on retained inputs. Thus the spaces compared on any continuation are both singleton or both empty. The mapping test holds since being inert is precisely being inert on each projected output. For the identity family every comparison is between singletons. Their inert codes agree. But the binary fold has no lift at all in the first family and a universal lift in the second. Therefore even operadic families are not classified by inert restriction, and the first cannot itself decode from a code on all of $B$. In its envelope the fold is available from an identity object by adding the pair with that fold. The result lies outside the identity image.

The mapping test is independent of the fiber decomposition. Take the wide subcategory consisting of inert arrows and all arrows with at most one nonbase output **in the target set**. It is closed under composition since an inert arrow cannot increase arity. For inert $m$ membership of $v m$ is equivalent to that of $v$, by the same argument. Thus the inclusion has inert universal lifts, agrees on equivalences and has terminal fibers. A map from $3_*$ to $2_*$ with block sizes two and one is absent while both its projections exist. The mapping test fails. These are complete nerves with all permutations retained, and all examples have the stated size.

Even two directly coded operadic families can have more inert-preserving maps than maps of their full codes. Take $B\to B$ and the family of tuples in the ordered set $0<1$ with transport sending each output to the maximum of its input block, with empty maximum zero. For composable maps the block maximum of the intermediate maxima is the maximum of the final block, since the contributing blocks are disjoint and zero is neutral. Identities preserve each tuple. This defines a functor on finite pointed sets and hence a full code. Explicitly arrows over $f$ are comparisons from that output tuple to the given target. The projection equivalences hold, so O2 gives O1. The section selecting the all-one tuple has a unique comparison over every map and therefore composes. It preserves all projections. Over the nullary fold its comparison is $0\to1$, which is not invertible. It is thus recovered by O5 but fails the all-transport test of Z2. This example requires no coherence choices since the fibers are posets.

## O7. Transfer boundary

In this case the projected-square requirement of G2 follows from the source test by A4. Indeed the marked initial side and the second inert time edge compose to an inert diagonal. Since the first time edge is inert, cancellation forces the final side inert as well. The moving condition on the source itself remains indispensable. For example, in $B\to B$ the identity time lines with transverse arrow the binary fold have fixed lifts and fail moving passage. A2 applied to the identity image compares plain maps over all of $B$ with preservation on $B_M$. O5 alternatively computes that same functor category from full codes with the additional identity-image condition.

Use G1 and G2 for $A$ with $M$ inert. The fixed universal lift problem has contractible solutions, while mixed moving tests retain the projected-square condition. The mapping comparisons of O1 and O2 use ordinary edge fibers and specified triangles. These agree on common probes under reconstruction, including their projection and composition maps. Products and the full restrictions agree by the limit and vertex tests. Thus the result transports to the reconstructed ambient base, and G1 reindexes its marked family further. For $W(A)$ all universal edges have the classifier test Z1. On the identity image above inert edges it gives precisely the partial test. An observer on the whole small family can therefore test via $j$ together with the base mark. G2 accounts for the difference between that observer and all-edge preservation. This establishes semantic transfer, with no split presentation of operad syntax or derivation of safety. Stage 4b still needs its chosen operadic constructions, such as the relative operadic extension problems and their preservation requirements, and their realizations if used in C1.
