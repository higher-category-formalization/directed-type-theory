---
type: research-note
title: "The direct classifier, with parameters and transformation categories"
---

[Cat_infty universe](../index.md) · [Stratified Cat'_i classifier and straightening (I1–I4, P1–P6, D1–D6, T1–T5)](index.md) · Next → [transposed-classifier](transposed-classifier.md)

# The direct classifier, with parameters and transformation categories

**Assumption tags for D1 through D6 and all examples and comparisons. External choice** uses classical spaces and small presentations, with no selection of local lifts. **Vertex detection** uses the proved R2 through R6, P2 and the reductions specified here. **Strict pullbacks** are absent. **Universe hierarchy / resizing** is L1, P1 and D1 below, with no resizing. All limits, slice maps, comparisons and fibers include their paths. Work in space presheaves on the simplex category, equivalently simplicial spaces. A bisimplicial set presentation uses the second simplicial direction for spaces and levelwise space equivalences before imposing the family tests. No additional independent categorical direction is asserted.

## D1. The representing pair and its action

We use I1 and I2 with the following explicit presentation. Define

$$
(\mathrm{Cat}'_i)_m=\mathrm{Cocart}_i(J_m)^{\simeq},\qquad (\mathcal U'_i)_m=\sum_{p:Y\to J_m\quad\mathrm{in}\quad (\mathrm{Cat}'_i)_m}Y_m(\mathrm{id}_{[m]}).
$$

Here the sum runs over the space of families and the last factor means the degree $m$ fiber at the tautological label. The action on the summand over $p$ along $\theta:[l]\to[m]$ restricts its element to the label $\theta$, the tautological label for $\theta^*p$. In the presentation by small space diagrams on simplex labels (I2), the first operation is precomposition on diagrams and the second is a structure map of the diagram. For a string of operators the labels are the composites and the higher comparisons are exactly those of the diagram, functorial also on equivalences of diagrams. Thus the sum uses the full core action. Equivalently it is evaluation of the tautological slice family on each element of the code presheaf.

Pulling this projection back along a code $J_m\to\mathrm{Cat}'_i$ recovers $p$ by the same formula at every label. Hence R3 gives the universal cocartesian family. To recall why descent suffices, write any $X$ as the colimit of its simplices. Slice descent identifies a map over $X$ with its coherent system on simplices. One can use HTT 6.1.3.9(4) and 6.1.3.10 directly here. Given a cartesian system of totals take its colimit, which by (4) makes every projection square cartesian. Conversely a system pulled back from the apex has the given total as colimit. These constructions are functorial on maps of systems by functoriality of colimits and pullbacks. They give inverse equivalences on slices. Smallness is stagewise. The lift on an edge simplex passes every triangle test by comparing to the lift on that triangle using R1 uniqueness. R3 then gives the equivalence on the entire start object, including all parameters. Moreover R1 identifies the marks on overlaps. Inverses to these equivalences with inverse data have contractible spaces and hence also descend. Preservation by maps is a component condition detected on those edges, as proved in I1. There is no separate descent hypothesis on chosen cleavages. Taking cores now gives a natural equivalence

$$
\mathrm{Map}(X,\mathrm{Cat}'_i)\simeq\mathrm{Cocart}_i(X)^{\simeq}
$$

by density. The forward map is the actual pullback just computed. A path between codes corresponds to a slice equivalence, with the same assertion after every base change.

In bound $i$ lie the spaces on each small label diagram, the section and mapping calculations for fixed small families on finite nerves, and the fibers of the universal display. The index of labels is bottom-small. The collection of all such diagrams, its core and subspace of passing objects are at $i+1$. Summing the displayed fibers gives a total at $i+1$. This uses a presentation by small spaces on the label category, hence no resizing of a collection of all large representatives. Inclusions $i\le l$ retain the same diagrams viewed at $l$ and induce cartesian squares of universal families. The tests are invariant by R2 and R3 on these labels. At a working base of bound $j\ge i+1$ every total has bound $j$ by summation, and each mapping and descent calculation on those inputs fits there. In particular use the limit of the $i+1$ presentations indexed by the $j$-small category of elements to present the family category at $j$. Use room above $j$ to discuss all such bases and functors. This does not make the collection of codes $i$-small.

## D2. Diagram equivalence

For every simplicial space $X$ and $n\ge0$ there is a natural equivalence of categories

$$
\mathrm{Cocart}_i(X\times J_n)\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(X)).
$$

Restrict to the resolution by $J_m\times J_n$ indexed by the simplices of $X$. This computes the left category by I1, since every simplex factors through the piece indexed by its first projection. Apply P6 to the restrictions. The resulting diagrams of first-direction families descend by I1, since the functor category in its target preserves limits by currying. For the inverse restrict a diagram to all first-coordinate simplices, apply the inverse of P6, and descend the product families. The homotopies of P4 and P5 give the two comparisons on the limits. P6 respects every operator on either factor and the construction on the resolution uses the map of elements induced by a base map. Equivalently both diagrams are the right Kan extensions of their simplex restrictions by the proved limit formulas. Thus these comparisons are simultaneous in $X$ and $[n]$, with their higher naturality. For $n=0$ the comparison is the identity up to P5. Taking cores and applying D1 gives

$$
\mathrm{Map}(X\times J_n,\mathrm{Cat}'_i)\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(X))^{\simeq}.
$$

At an edge the comparison is transport. Indeed lift the arrow in the second factor from the entire initial family, keeping the first base projection fixed along the arrow. The object of such lifts is contractible by R1 on that parameter. Its final evaluation agrees on each simplex with P6, including the comparison homotopies, since the latter are given in this same lift problem. Preservation of the first marks descends by I1. The converse glues the prefix construction, so this result identifies the actual map in the equivalence. In particular a composable string reads by transport with its composite and unit coherences, without a choice of transport tables.

## D3. Rezk completeness and the universal transport

Use the complete Segal nerve $N_{\mathrm{R}}A$ of a category $A$, with degree $n$ given by the core of the $[n]$ diagram category. In the complete Segal convention this is the representing simplicial space itself by evaluation on $J_n$. D2 identifies the exponential $(\mathrm{Cat}'_i)^X$ with $N_{\mathrm{R}}\mathrm{Cocart}_i(X)$ in every degree. At the point this identifies $\mathrm{Cat}'_i$ with $N_{\mathrm{R}}\mathcal K_i$ by P1 through P5. For every $X$ the restriction to spines is an equivalence. The diagram space for the two-inverse shape of R1 is the space of equivalence edges with contractible choices of inverse laws, thus degeneracy gives an equivalence from the object space by completeness. These are the internal comparisons since they hold after mapping out of every $X$, with shape colimits sent to limits. This proves the internal Segal and Rezk assertions. In particular for a categorical $X$ the external category of families is the category of functors to $\mathcal K_i$.

For endpoints $p,q$ classified on $X$, the fiber of the edge comparison is precisely

$$
\mathrm{Map}_{\mathrm{Cocart}_i(X)}(p,q)=\mathcal F^c_X(p,q)_0.
$$

At the point this is the space of functors $A\to B$ and invertible comparisons. In the presentation $N_{\mathrm{R}}\mathcal K_i$, the universal family on a simplex $F:[m]\to\mathcal K_i$ is P1's $U(F)$ by the inverse comparison at the point. Hence its fiber at $A$ is $A$, its arrow over $f:A\to B$ from $a$ to $b$ is a map $f(a)\to b$, and the universal ones are precisely the equivalences there. The lift represented by the identity transports by $f$ on objects and diagrams. P2 gives composition. This is directed univalence as a statement about the transport map itself.

There is a useful size distinction. For fixed endpoints on $X$ the relative edge object of codes has fibers on a simplex of $X$ given by spaces of preserving maps between the two restricted families. They are $i$-small by R7. Its total over a large parameter may be larger. One may use these presentations for this particular object. No lowering of the classifier follows.

## D4. Where the full functor category is read

The core in D2 admits arbitrary diagram arrows and only invertible comparisons of diagrams. We describe a second calculation using the classifier that includes noninvertible transformations. For $q:Z\to X$ take the vertical power

$$
q^{[k]}:X\times_{X^{J_k}}Z^{J_k}\longrightarrow X
$$

along the constant diagram map. Its sections at a test are maps into $Z$ on the product with $J_k$ over the unchanged base. This also shows that it commutes with arbitrary base change. It is relatively $i$-small by L1's small section argument on each simplex.

We check the family condition. Innerness is the parameter test for $q$ with $J_k$ added. Vertical completeness is the same test for $q$ at the enlarged parameter. A lift from a diagram over a given edge is supplied by the generalized lift of $q$ on $J_k$. Its target is again a vertical diagram. This lift passes the full outer test for the power, since a triangle to test it is a triangle for $q$ with $J_k$ in the parameter and with the prescribed constant-in-$J_k$ base. Conversely by R1 uniqueness every universal lift is so obtained. By R3 the mark on ordinary edges of the power therefore means universality of every component, and R3 applies to the power as well. In particular vertical powers are functorial on preserving maps and the associated codes are natural contravariantly in $[k]$.

Applying D3 to $p,q^{[k]}$ now gives

$$
\mathrm{Map}_{\mathrm{Cocart}_i(X)}(p,q^{[k]})\simeq\mathcal F^c_X(p,q)_k.
$$

Indeed transposition gives maps from the source total times $J_k$ with preservation at every parameter vertex by the mark calculation. These are exactly R5's simplices. Thus the edge fibers of the classifier, with these specified varying targets, recover the complete category of preserving functors, transformations and higher paths. The identification uses evaluation throughout. Composing two diagrams uses the diagonal of $J_k$, giving the R5 composition. At the point it gives the full exponential $B^A$, including natural transformations $J\times A\to B$. With a terminal source and target $[1]$, the arrow between the two choices exists in this category and gives no path between those choices in the functor space. Requiring universality also on mixed edges would lose precisely this distinction by R6. In particular the fixed-endpoint hom of the single Rezk nerve does not by itself contain the noninvertible transformations as paths.

## D5. Categorical bases and the source definitions

For a complete Segal base $C$, iso-innerness is equivalent to the total being complete Segal. In the forward direction the total is Segal by the relative spine test. For completeness take the square on object spaces and on maps out of R1's inverse shape, with horizontal degeneracies. It is cartesian by the vertical test over every base object, and the bottom comparison is invertible. Conversely the relative spine comparison with parameters follows from the absolute comparisons in source and target, which hold by R2. The inverse-shape square with parameters is cartesian by the absolute comparisons in both, proving vertical completeness. This also proves that the universal total of D1 is complete Segal.

For a total $Y$ over $C$ and edge $e:a\to b$, R3 says exactly that the square of precomposition by $e$ and its projection on maps into each $z$ and its projection is cartesian. Indeed take the fiber of its gap over an outgoing base arrow from $pb$ to $pz$. A triangle filling the composable base pair has contractible space including its diagonal, so this fiber comparison is precisely R3 for that triangle. All arrows and all triangles are covered. Thus R3 gives the gap equivalence on universal arrows used in Sattler and Wärn 2.13, with the same functors. On categorical bases D2 and D3 prove the corresponding classification and mapping assertions of their Theorem 8.1 for this universe. If only a full replete collection of the $i$-small fibers is wanted, restrict $\mathrm{Cat}'_i$ to the full subcategory on that union of object components and pull back the universal family. A diagram factors through it exactly when its objects belong, by the vertex pullback defining fullness. This yields the coverage version for any such collection, including the essential collection of fibers of a given small functor. It does not implement their sequential completion construction.

For the comparison with Nuiten, consider the source and projection functor

$$
d:Y^J\longrightarrow Y\times_C C^J.
$$

For a universal $e$, maps from $e$ to any $g$ compare invertibly to maps from $de$ to $dg$ by the R2 square formula and the cartesian mapping square just proved. Explicitly fixing the source leg and projected square leaves the target leg with its diagonal identification, the fiber of the precomposition gap. Conversely if these comparisons are invertible for all $g$, take $g$ the identity of each $z$. Then the upper space is $\mathrm{Map}_Y(b,z)$ and the lower one is the pullback of $\mathrm{Map}_Y(a,z)$ and $\mathrm{Map}_C(pb,pz)$ over $\mathrm{Map}_C(pa,pz)$. This recovers exactly the precomposition test. Consequently a cocartesian family has a fully faithful left adjoint to $d$ by inverting its restriction to the full subcategory of universal edges. The displayed mapping comparisons are natural and supply the adjunction with invertible unit. Conversely such a left adjoint gives these comparisons out of its image by adjunction and the unit. It supplies a lift at every start, so R1 and R3 identify its full essential image with precisely the universal edges.

This is the pre-cocartesian criterion of Definition 5.1 in the ordinary categorical dimension. For maps between 1-categories the homwise zero-cartesian condition in Definition 5.10 is automatic since the homs are spaces with constant complete nerves and all the required zero-level squares are strong. Thus preservation is exactly R5. The relevant ordinary statement is Corollary 4.35, with Theorem 6.1 at $d=1$ giving the indexed comparison. The ordinary source category of diagrams can also be recognized by testing its $r$-simplices. Maps from $[r]\times C$ to the higher category of 1-categories factor through its underlying 1-category by the core adjunction in the higher direction, since the source has only invertible higher arrows. This gives the ordinary diagram nerve. On a small categorical base, relative size is equivalent to small total by L1, with the same $i$ bound. If one starts with only small categorical fibers over this small base, then objects are small by summation over base objects. Each hom is small by summing over base arrows the vertical mapping spaces supplied by precomposition with a lift. Segal and endpoint summation give smallness in all degrees. These are small presentations in the external metatheory. No appeal to higher-dimensional uniqueness on raw bases is used.

## D6. Compatibility of the constructions on finite posets

Here is a more precise comparison than agreement on individual edges. Suppose $W_B$ is an indexed functor from $\mathrm{Fun}(B,\mathcal K_i)$ to our preserving category on finite posets, with an equivalence of functors $W_*\simeq\mathrm{id}$ under the fiber identification. Then $W$ is naturally equivalent there to $U$. Indeed the image of a constant diagram is canonically the product via pullback from the point and that normalization. Repeat P4 with $W$ in place of $U$, using the cones on each $B_b$. A preserving map from the constant product yields the desired functor to sections, since identity edges in the constant category paired with arbitrary base edges are marked. Evaluation at $b$ is the normalization applied to the identity arrow of $F(b)$. The string argument of P4 uses just functoriality on diagrams and base change. Thus $F\simeq S_B W_B F$ naturally, and P5 gives the claim.

In particular, on the ordinary restriction of Nuiten's indexed equivalence, normalization at the point can always be made by precomposition pointwise with the inverse of its value at the point, an autoequivalence of $\mathcal K_i$. The normalized functor then agrees by the preceding proof. Examples 6.14 and 6.15 describe the fiber and transport conventions there. This comparison does not require deriving a natural identification on all maps from a mere calculation on objects. It also does not import that equivalence to prove P1 through D4. Other categorical-model comparisons would need the same checks on actual families, maps, indexing and normalization.
