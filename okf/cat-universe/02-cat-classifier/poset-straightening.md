---
type: research-note
title: "Straightening by prefixes and cocartesian sections"
---

[Cat_infty universe](../index.md) · [Stratified Cat'_i classifier and straightening (I1–I4, P1–P6, D1–D6, T1–T5)](index.md) · Next → [direct-classifier](direct-classifier.md)

# Straightening by prefixes and cocartesian sections

**Assumption tags for P1 through P6 and every intermediate claim. External choice** is classical background and small presentations only. Inverses of equivalences below come with their contractible comparison data. **Vertex detection** uses R2 through R4 and pointwise equivalences in functor categories, with the additional tests proved below. **Strict pullbacks** are absent. All functors, maps of diagrams and limits are derived. **Universe hierarchy / resizing** follows L1 and R7. Posets here are finite, their nerves and all auxiliary indexing shapes bottom-small. There is no resizing.

Use the category $\mathcal K_i$ of $i$-small complete Segal spaces, the full subcategory of simplicial spaces with this property. It is an external category in bound $i+1$, with mapping spaces in bound $i$. In particular a map in this category is just a map of simplicial spaces. We do not assume a classifying family on it. We prove, covariantly in diagram arrows and contravariantly in monotone maps of posets $B$,

$$
U_B:\mathrm{Fun}(B,\mathcal K_i)\simeq\mathrm{Cocart}_i(NB).
$$

This is an equivalence of categories with the spaces of preserving maps of R5. A functor into $\mathcal K_i$ here is a coherent diagram in a presheaf category satisfying the object condition, so its construction needs no straightening result. Products and currying of functor categories use the ordinary cartesian closed structure of categories. In the complete Segal convention, powers of a complete object by a simplicial space are complete Segal by R2 and density, which gives this structure directly.

## P1. The forward construction

Given $F:B\to\mathcal K_i$ and $\sigma:[r]\to B$, put $P_r(k)=J_k$ for $0\le k\le r$ with the initial inclusions as structure maps. In degree $r$ form the sum over $\sigma$ of

$$
U(F)_\sigma=\mathrm{Map}_{\mathrm{Fun}([r],\mathcal K_i)}(P_r,\sigma^*F).
$$

For $\theta:[s]\to[r]$ restrict the diagram and precompose with $P_s\to\theta^*P_r$ given on each prefix by $\theta$. These shape maps compose literally, including for repetitions. The resulting maps are coherent because restriction, composition and mapping spaces are functorial, including on strings of these shape maps. More explicitly one can index all pairs of diagrams by the simplex category of $NB$, restricting along its operators. $P$ is a section with comparison arrows in the indicated direction and $\sigma^*F$ a section with invertible comparisons. Applying the contravariant and covariant mapping pairing gives a space diagram on the opposite simplex category. Taking sums is I2's decomposition in reverse. This works for families of $F$ and gives a functor into the slice. Precomposition by a monotone map of bases just relabels $\sigma$, hence commutes with this construction by pullback on every string. Every summand and the total at this base have bound $i$.

Here is the computation that retains the coherences in the summand. Write $F_k=F(\sigma k)$. For $r>0$ the summand is

$$
U(F)_{\sigma|[r-1]}\times_{\mathrm{Map}(J_{r-1},F_r)}\mathrm{Map}(J_r,F_r).
$$

The left leg takes the last prefix and applies $F_{r-1}\to F_r$. Indeed extend $P_{r-1}$ to $[r]$ by repeating its last value. Maps from this extension to a diagram are maps on $[r-1]$ by restriction. For the inverse use the arrow from the clamped index $\mathrm{min}(k,r-1)$ to $k$ in the target. Naturality for this arrow homotopes the composite back to the original transformation, since clamping acts by identities on the extended source. Now push out along the diagram empty except for $J_{r-1}$ at $r$, replacing that entry by $J_r$. Pointwise this gives $P_r$. Maps from a diagram supported at the final index are maps there, so the pushout proves the formula. It also identifies the restriction to any shorter prefix with the stated projection.

By the Segal comparison of $F_r$, adjoining the last prefix therefore adds just an arrow in $F_r$ starting at the image of the preceding last object. This is exactly restriction to the last edge, giving Segal by induction. The fiber over $b$ is $F(b)$, since into a constant diagram evaluation at the last index suffices by the terminal index, naturally by restriction to prefixes. In particular $U(\mathrm{const}\ A)=NB\times A$. By R2 and the poset base the total is complete and the family iso-inner.

## P2. The mark and the map on transports

Over $u:b\to c$ an arrow with endpoints $x,y$ is an arrow $a:F(u)x\to y$ in $F(c)$. In the triangle with next edge $v:c\to d$ and next arrow $e:F(v)y\to z$ the diagonal is

$$
e\circ F(v)a:F(vu)x\longrightarrow z
$$

using the comparison of the diagram. This follows by restricting the last prefix triangle to its diagonal, with its first side determined by the previous prefix. Hence the R3 test passes if $a$ is invertible. Conversely taking $v$ the identity gives precomposition by $a$ into all $z$, so $a$ has an inverse by testing identities and cancelling. There is always the identity choice. R3 proves cocartesianness with all parameters. A map of diagrams sends the displayed arrow to its image with the naturality equivalence on the source, thus preserves this mark. This proves the claimed functoriality into the preserving category. For a single base edge, the family of identity lifts as $x$ varies realizes the functor $F(u)$ on the whole fiber. Indeed on $[1]$ the natural transformation from the constant source diagram to the given diagram with components identity and $F(u)$ induces by P1 a map from the product with the interval. Its component edges have $a$ the identity. R1 identifies it as the coherent lift. This calculation works with extra parameters.

## P3. The section construction

Write $B_b$ for the principal upper set of $b$. For $p:Y\to NB$ form $S(Y)(b)$, the full subcategory of sections over $NB_b$ carrying every edge to a universal edge. Here sections are the vertical diagram category of R1, with $k$-simplices maps on $J_k\times NB_b$ over $NB_b$. Fullness tests the $k+1$ vertex sections. Restriction along $B_c\subseteq B_b$ for $b\le c$ gives a covariant diagram. Postcomposition by preserving maps defines a functor $S_B$ in $Y$. All section categories have bound $i$ by the section limit calculation of L1, since the total is $i$-small over the finite base.

Evaluation at $b$ is an equivalence

$$
S(Y)(b)\longrightarrow Y_b.
$$

Here and below a useful observation is that given a base transformation $h:f\to g$ on a shape $K$ and a lift of $f$, lifting $h$ with universal components is contractible by pulling back $\lambda_p$ of R1 at this start. R3 identifies the condition on components with membership in $C_p$. Apply this to the transformation on $J_k\times NB_b$ from constant $b$ to the projection, with source the constant extension of a $J_k$ diagram in the fiber. Its lifted target has the required mark on the section edges. In fact in a triangle if the first edge and the composite are universal then so is the second, by cancellation of the two precomposition equivalences into every outgoing target in the complete total over the poset. Apply this to the square for each section edge, since on the source it is an identity. Evaluation of the lifted target at $b$ recovers the input up to equivalence by the vertical identity test of R1 and pointwise detection. In the other direction any marked section diagram already gives such a lift by precomposing it with the contraction from $b$ to the identity on $B_b$. Its target is the original diagram. These comparisons are homotopies of spaces since the lift equivalence is on the entire start space. This proves the assertion in each degree. In particular the restrictions in $S$ act by actual transport.

For $f:A\to B$ one has $f^*S_B(Y)\to S_A(f^*Y)$ by restricting sections along $A_a\to B_{f(a)}$. It is an equivalence by evaluation and R1. All comparisons on strings come from restriction along the composite maps of upper sets and the pullback projections. This proves indexed naturality without choosing inverses to individual evaluations.

## P4. Recovering the diagram

There is a natural equivalence $F\to S_B U_B F$. On $B_b$ use the transformation $\mathrm{const}\ F(b)\to F|B_b$ given by the arrows out of $b$. P1 and P2 give a preserving map from the product with $F(b)$ into $U_B F$ over that upper set. Transpose it to the indicated section category. Evaluation at $b$ is the identity under the fiber computation of P1, so P3 proves equivalence.

For clarity the cones used here are coherent in $b$. Over a string $b_0\le\cdots\le b_l$ restrict all cones to $B_{b_l}$. The arrows from each $b_j$ to the variable $t$ there give a transformation on $[l]\times B_{b_l}$ from the first-coordinate diagram to the second-coordinate diagram in $B$. Applying $F$ gives the compatible cone comparisons for the entire string, with restrictions of upper sets for changes of last index. Equivalently these are the components of $F$ on the natural transformation between the two projections of the poset of pairs $b\le t$. They restrict along every ordinal map. Applying the functor $U$ on this common upper set and transposing gives precisely the same coherences for the section maps. This is natural also in $F$ and in maps of posets.

## P5. Recovering the total

We give an explicit comparison, since the section construction alone could lose mixed arrows. For $\sigma:[r]\to B$ use the poset

$$
H_\sigma=\{(j,t)\in [r]\times B\mid \sigma j\le t\}
$$

with product order and projection to $t$. Let $G(Y)_\sigma$ be the space of diagrams on $NH_\sigma$ over $NB$ in $Y$ taking edges at fixed $j$ to universal edges. Sum over $\sigma$. Precompose using $(j,t)\mapsto(\theta j,t)$ for ordinal maps. For base change use $(j,t)\mapsto(j,f(t))$. These maps compose and respect the indicated edges. The grid is bottom-small and these spaces have bound $i$.

Restriction along $j\mapsto(j,\sigma j)$ gives a degreewise equivalence $G(Y)\to Y$. To invert it on a simplex, first extend by the first projection, lying over $(j,t)\mapsto\sigma j$. Lift the transformation $\sigma j\to t$ with universal components using P3's observation. The target satisfies the grid condition by cancellation exactly as in P3. Restriction to the diagonal returns the original simplex up to a vertical pointwise equivalence. Conversely any grid supplies such a lift on its own diagonal restriction, by the transformation $(j,\sigma j)\to(j,t)$ in the grid. Contractibility over the space of starts proves both homotopies. Consequently $G(Y)$ is Segal.

There is also a restriction $G(Y)\to U_B S_B Y$. On the $k$th prefix read the rectangle $[k]\times B_{\sigma k}$ in the grid. This is a $J_k$ diagram in $S(Y)(\sigma k)$. For $k\le l$ both restrictions to $[k]\times B_{\sigma l}$ agree. To make the coherence explicit, first allow all sections and let $V$ be the diagram sending $k$ to the object $J_k\times NB$ over $NB$. Let $W$ be the opposite-indexed diagram sending $k$ to $NB_{\sigma k}$ over $NB$. The inclusions

$$
V(k)\times_{NB}W(k)\longrightarrow NH_\sigma
$$

are compatible on $V(k)\times_{NB}W(l)$ for $k\le l$. Indeed use the same coordinate inclusion there. For a string of indices this inclusion uses the first prefix and the last upper set and all intermediate factorizations commute as maps of shapes. After composing with the grid diagram, currying these maps gives the coherent transformation of P1 into the diagram of all sections. Concretely one can curry in the slice over $NB$ first on the shape inclusions, giving maps from $V(k)$ to the exponential of the grid by $W(k)$ in that slice. Both sides are then covariant diagrams, and the squares commute by the indicated restrictions. Equivalently use ordinary mapping objects of sections on $W(k)$, which send a parameter $A$ to maps over $NB$ out of $A\times W(k)$. Postcomposition with the diagram into $Y$ is natural on this whole diagram of mapping objects. By fullness it factors through the marked sections since at fixed prefix vertex all upper-set edges pass. The construction is natural for every $\theta$, since each restricted rectangle maps by $\theta$ in the first coordinate. No extension from a union of rectangles to a full nerve is assumed.

Both sides are Segal, so it suffices to check degrees zero and one. In degree zero the restriction is the definition of the section space on objects. In degree one, over $u:b\to c$, the image consists of two sections $s_b,s_c$ and a vertical arrow of sections from $s_b|B_c$ to $s_c$. By evaluation at $b,c$ and full faithfulness in P3 this is equivalently endpoints $x,y$ and a vertical arrow from $s_b(c)$ to $y$, retaining the contractible choice of $s_b$ extending $x$. The grid triangle

$$
(0,b)\le (0,c)\le (1,c)
$$

identifies its diagonal with the precomposition of that vertical arrow by the universal edge $x\to s_b(c)$. This is an equivalence on mapping spaces by R3 over the repeated-end triangle. Thus the map from grids is an equivalence by the diagonal comparison, including when $b=c$. Both maps in the resulting span are equivalences over the base and preserve the mark automatically. Naturality holds on preserving maps by postcomposition, and on all changes of posets by the shape restrictions above. This proves $U_B S_B\simeq\mathrm{id}$, including mapping spaces.

## P6. Product form

P1 through P5 give two inverse functors up to natural equivalence. The proof used neither a model conversion nor a classifier. With $B=[m]$ one obtains

$$
\mathrm{Cocart}_i(J_m\times J_n)\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(J_m))
$$

by $S$ on the product, currying with $[n]$ on the outside, then pointwise $U$ on $[m]$. Reverse with pointwise $S$, uncurrying and $U$ on the product. All equivalences are natural in both ordinal variables, including their degeneracies. In fact only the first factor needs to be replaced by a general finite poset for the same proof.

For an arrow in the outside ordinal, the resulting map of families is transport with the first direction retained. To check this on the entire first family, represent the product by $U(F)$ using P5. Restrict to the arrow. There is a map from the product of the starting family with $J$ into this restriction. It comes from applying P1 to the transformation on $B\times[1]$ induced by $(b,0)\to(b,t)$. The source is the product by the relabeling rule. The map is preserving, its terminal restriction is the arrow given by pointwise $U$, and the edges with first coordinate and object held constant are universal by P2. Thus it solves the generalized lift problem for the whole starting family. R1 proves the identification, naturally on its space of input data. In particular the end map preserves first-direction marks. This calculation fixes the variance of the equivalence.
