---
type: research-note
title: "From descent to a left exact presentation and back"
---

[Presentability & HTT](../index.md) · [Giraud axioms, descent and stratified object classifiers (T0–T9)](index.md) · Next → [classifiers](classifiers.md)

# From descent to a left exact presentation and back

T0 through T4 give a paper construction of HTT 6.1.0.6 in the setting of K and P. A shortcut in T3 uses the Čech nerve of a single presheaf cover. It avoids a free groupoid construction. References and the distinction between deductions and inputs are in the T register of the evidence notes.

**Assumption tags on every assertion and example. External choice** is the classical background of K0, space straightening, small models, representatives and cardinal bounds, with no choice of internal lifts. **Vertex detection** uses pointwise operations in presheaves, equivalence tests in diagram categories and the specified Stage 3 comparisons, never points of an arbitrary topos. **Strict pullbacks** are absent. All slice, cone, union and Čech comparisons retain their homotopies. **Universe hierarchy / resizing** uses P0 at small standard $i$, supplied strongly inaccessible cuts and the finite alternatives of T9, without resizing. **Cardinal / accessibility rank** uses small infinite regular witnesses, with the two K6 bounds in T2. Small diagrams and simplicial sets here are small at $i$.

## T0. The comparisons

Write $X[B]$ for the slice of $X$ over $B$. A family on a diagram $B:K\to X$ consists of arrows $D_k\to B_k$ with coherent cartesian squares along all edges. Its morphisms are all transformations over $B$. With pullbacks this is the limit of the slices under restriction, since a compatible object is a section of the codomain family taking every edge to a cartesian edge. Denote the category by $H(B)$. Use the categorical reflection of the shape for indexing if necessary. The same description follows on raw shapes by restriction to simplices. For $b=\mathrm{colim}_K B$ the comparison is

$$
R:X[b]\longrightarrow H(B)\simeq\lim_{K^{\mathrm{op}}} X[B_k],\qquad y\longmapsto (B_k\times_b y).
$$

In a small-cocomplete category with pullbacks it has a left adjoint $G$ given by the colimit of the domains with the induced map to $b$. Indeed a map over $b$ from that colimit to $y$ is the space of coherent maps $D_k\to y$ over $b$, by taking the fiber of the cone formula. The pullback property identifies these with maps to $Ry$ over $B$. This also proves creation of small colimits in slices, using the same fiber formula for an arbitrary slice diagram. The unit compares $D_k$ with $B_k\times_b\mathrm{colim}_K D$. The counit compares the colimit of restrictions with $y$.

Descent means that $R$ is an equivalence for every small colimit. The counit condition for all $B,y$ is equivalent to universality of colimits, meaning that all pullback functors preserve small colimits. One direction pulls the cone in $X[b]$ back along $y\to b$. For the converse start with an arbitrary diagram over $c$ with colimit $b\to c$ and apply the counit to $b\times_c z\to b$ for each $z\to c$. The unit condition says exactly that cartesian families glue with cartesian cone legs. Together they say that a transformation to a colimit cone which is cartesian on its diagram is cartesian everywhere exactly when its source cone is colimiting. Indeed compare that cone with $G$ by the canonical arrow and use either the unit or the counit. Conversely take first the colimit extension and then the pullback extension. This is a comparison on categories, including noninvertible maps.

## T1. Presheaves, reflection and the axioms

Spaces satisfy T0. By the space case of straightening, spaces over $b$ are functors $b\to\mathcal S_i$ with base change given by restriction. The colimit of the $B_k$ as spaces is also their categorical colimit. Mapping to any category factors on cores of functor categories through its maximal subgroupoid because every edge of a space is invertible. Testing also after product with any category proves the functor-category assertion by cartesian closure. Equivalently apply the same core argument with target a functor category. These comparisons work in a larger bound with the original small spaces as values. Thus restriction is an equivalence. In $P_i(A)$ for small $A$, apply the unit and counit pointwise. Pullbacks and colimits are pointwise and evaluations jointly detect equivalences.

Let $L:P_i(A)\to X$ be an accessible reflection with fully faithful inclusion $J$, and suppose $L$ preserves finite limits. P1 and P3 give presentability. For $B$ in $X$ form $b'=\mathrm{colim}_K JB$ in presheaves, so $Lb'\simeq b$. A cartesian family stays cartesian under $J$. Apply presheaf descent to its colimit extension over $b'$ and then apply $L$. The cone legs remain cartesian, which proves the unit condition. For $y\to b$ first pull $Jy$ back to $b'$ along $b'\to Jb$. Its restrictions are $J(B_k\times_b y)$. Applying $L$ to the presheaf counit gives the required counit, since $L(b'\times_{Jb}Jy)\simeq y$. This avoids assuming that $J$ preserves the colimit.

Suppose conversely that a presentable $X$ has descent. Universality follows by T0. For a coproduct, glue the identity on one summand and the initial arrows on the others. The resulting map is that summand inclusion. The unit proves its self-intersection is the summand and every other intersection initial. In particular the binary coproduct square over the initial object is cartesian. Conversely this binary disjointness with universality suffices for the entire intersection rule. An object mapping to the initial object is initial by pulling back its identity as the empty colimit. Group one summand against the remaining sum and use binary disjointness to get the mixed intersections. Pull back the entire decomposition along that inclusion to get the self-intersection by universality.

Use the HTT 6.1.2.6 test for a groupoid object $U$ on $\Delta^{\mathrm{op}}$. Splitting the vertices of an ordinal as two subsets covering it with one common vertex gives a pullback over $U_0$. Effectiveness means the augmentation to its realization is the Čech nerve of $U_0\to |U|$. It suffices that $U_1\to U_0\times_{|U|}U_0$ be invertible since successive consecutive splits then identify the canonical maps to every fiber power. To prove this, append a last vertex and forget it to obtain $U_{n+1}\to U_n$. The shifted object realizes to $U_0$ by the split augmentation (duplicate the extra last vertex, HTT 6.1.3.17). For restriction to a vertex the naturality square is cartesian by splitting off the pair of that vertex and the extra vertex. For any ordinal operator compose with a vertex of its domain and use pullback cancellation. The unit now gives exactly the required square in degree zero. The realizations are small colimits, since the ordinal category is countable. These arguments prove all four Giraud axioms, including for presheaves.

## T2. Choosing the generators before descent is known

Start with a presentable $X$, with no exactness assumption. We need a small full dense subcategory closed under finite limits. Choose the compact part at a rank where the following argument applies. For the finite cospan shape $I$ the category $\mathrm{Fun}(I,X)$ is presentable by P7 for a constant family. Its limit functor is accessible by P6 applied to the diagonal and its right adjoint, or directly by testing with compact generators of $X$ and K2's commutation in spaces. Indeed at an accessibility witness the mapping spaces out of these generators commute with filtered colimits of that rank and with all limits. The comparisons become the finite commutations and the generators detect equivalences.

Apply K6 to this functor and both categories. Include the presentation size of the terminal object from P0 in the final bound. Explicitly use $\rho=(2^\mu)^+$ above all initial witnesses and then $\tau=(2^\nu)^+$ with $\nu$ bounding $\rho$, the presentation sizes of the images of representatives of the $\rho$-compacts and the terminal presentation at $\rho$. A cospan with $\tau$-compact vertices is $\tau$-compact by M2 for the finite shape, so its pullback is $\tau$-compact. This and terminal closure give finite-limit closure, using the finite-limit criterion by terminal objects and pullbacks. That criterion follows by attaching each nondegenerate simplex along its boundary, taking the pullback of cone spaces, and using the first vertex for a simplex. Induct on dimension and number of cells, beginning with the empty diagram.

K5 and P4 give a small presentation $j:A\to X$ of this compact part and the accessible reflection

$$
Q:P_i(A)\longrightarrow X,\qquad Q(F)=\mathrm{colim}_{(a,t)\in E_F}ja,\qquad N(x)(a)=\mathrm{Map}_X(ja,x).
$$

Here $E_F$ is the small right fibration of elements. In particular $QN\simeq\mathrm{id}$ and $Q$ extends $j$ along Yoneda. The generators now preserve finite limits by construction. Nothing about preservation by $Q$ has been assumed.

## T3. Extending finite-limit preservation

More generally let $A$ be small with finite limits, $X$ presentable with universal colimits, disjoint coproducts and effective groupoid objects, and $F:P_i(A)\to X$ cocontinuous with $F$ left exact on Yoneda, meaning its restriction preserves finite limits. The representable of the terminal object is terminal, so $F$ preserves it. Fix a presheaf $Z$. The comparison

$$
F(D\times_Z E)\longrightarrow FD\times_{FZ} FE
$$

preserves colimits separately in each variable over $Z$ on both sides. This uses T0 for creation and universality in both categories. Every object over $Z$ is the colimit of representables with their composite maps to $Z$ by K3 density. Thus it suffices to test representable $D,E$. For representable $Z$ the assertion follows from fullness of Yoneda, preservation of existing limits by Yoneda and the restriction hypothesis.

It holds also for $W$ any small sum of representables. Each map from a representable to $W$ factors through one summand by evaluation. In both categories the intersection rule of T1 reduces the pullback to one over that summand or to an initial object, by pullback pasting and strictness of the initial object in the categorical sense proved in T1. This proves the comparison for all objects over $W$, including the empty sum by the same generation test.

For arbitrary $Z$, take $W$ to be the sum of one representable for every object $a$ of the chosen small model and every component of $Z(a)$ with a representative point. This is a small sum. The resulting $w:W\to Z$ is surjective on components at each evaluation. Its Čech nerve $C$ realizes to $Z$. Indeed, in spaces universality allows testing the augmentation on each homotopy fiber. There the Čech nerve is the sequence of nonempty-space powers $T^{n+1}$, contractible on realization by adjoining a chosen point as extra degeneracy. A choice for one fiber in this proof requires no section of $w$. Pullbacks and realization are pointwise.

The intersections defining the groupoid condition for $C$ are all over $C_0=W$. The preceding result over $W$ therefore makes $FC$ a groupoid object. Its realization is $FZ$ by cocontinuity, so effectiveness gives the canonical equivalence

$$
F(W\times_Z W)\simeq FW\times_{FZ}FW.
$$

Each representable leg to $Z$ lifts up to path to $W$ by construction. For two such legs the required pullback is $D\times_W(W\times_Z W)\times_W E$ using the two projections and those lifts. Apply the result over $W$ twice and the displayed comparison. The pasted map is the original comparison by the projections and their commutativity homotopy. The separate colimit test finishes the proof. In particular T2 gives a left exact $Q$. This proves Giraud implies presentation, completing the cycle with T1. This argument uses no prior descent in $X$.

## T4. Testing an alternative presentation

For a reflection from a category with finite limits, preservation of finite limits is equivalent to stability of the entire inverted class under pullback (HTT 6.2.1.1). Necessity is immediate. Conversely the terminal object is local by P1 or the mapping test. Write $T=JL$. For $D\to B\leftarrow E$ first change the middle to $TB$, then change each end by its unit. The first map on pullbacks is a pullback of $B\to B\times_{TB} B$. This diagonal is inverted because its retraction is a base change of the unit, hence inverted. The other two maps are base changes of units. Their composite is therefore inverted and the last pullback is local by closure under limits. This proves the assertion. For P2 apply the test to the saturated class. Testing just the original list without a saturation argument is not licensed. We do not infer an ordinary topology or hypercompleteness from this criterion.
