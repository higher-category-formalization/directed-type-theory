---
type: research-note
title: "Universal solutions in slices and along directed parameters"
---

[Transfer & promotion](../index.md) · [Coherent promotion from mere existence (P1–P14)](index.md) · Next → [universal-constructions](universal-constructions.md)

# Universal solutions in slices and along directed parameters

This paper separates two uses of uniqueness. A subterminal family descends along covers. A fully faithful comparison between complete Segal objects supplies such a family and determines an action on directed parameters as well. We give the proof with the parameter and the identifying equivalence retained. Paper 04 applies it, including a construction over an arbitrary target projection. Paper 05 treats additional observations and sharpness.

**Tags for every statement P1–P5 and each example. External choice** — ordinary classical universe background for the ambient results, no selection of local solutions, no internal choice. **Vertex detection** — none assumed. Full restrictions and explicitly identified tests only. **Strict pullbacks** — absent, including all fibers of spaces of transformations. **Universe hierarchy / resizing** — P1 throughout, no resizing. All statements are semantic.

## P1. Ground and size

Work in a slice of a Grothendieck infinity-topos, writing $\mathcal B$ for that slice. Flat objects are objects of $\mathcal B$. Directed diagrams are simplicial objects of $\mathcal B$. A category means a complete Segal object. Its object space in context is its core. Write $[C,D]$ for the internal functor category and $\mathrm{Map}_C$ for the mapping groupoid bifunctor of $C$. All statements with variables include restriction to every further flat context. An object of $C$ at $U$ means a map $U\to C_0$. For simplicial tests, $U$ as a parameter means the constant simplicial object. In particular a directed parameter $P$ has a flat object $P_0$ of objects, generally different from its realization.

Use nested strongly inaccessible levels. A convenient uniform version takes the site, ground slice base, categories, parameter shapes, mapping groupoids, indexed products in the input and diagrams under consideration small at a common level $k$. Work with the usual universe enlargements of the topos on a small site, with the smaller ground closed under its small limits, colimits and dependent products in the enlargement. Use the groupoid universe $\Omega_k$ for $k$-small values, and room at $k+1$ for that category, presheaf categories on $k$-small sources and their comma categories in 04. Allow $k+2$ for ambient categories and bookkeeping. Equivalently impose these closure and enlargement assumptions on the working presentation. The presheaf case follows directly by computing limits and colimits pointwise and testing products on representables. In the sheaf case use small site presentations admitting the indicated enlargements, as in the conventions of Martini and Wolf §§2.1–2.4. There is no appeal to presentability of a union of stages.

Here are the estimates we use. The simplicial index and the simplices used to evaluate powers are small. A power with small exponent and small codomain is small by the end of the levelwise function objects with the simplex parameter, or by the slice exponential. An arrow fiber and its spaces of inverse witnesses use only small limits. Thus when all inputs are at $k$, cones, their universal tests quantified over objects at $k$ and their full solution families formed directly in those terms are at $k$. For an equivalence test on a map of groupoids one can require contractibility of each fiber by taking its sum of centers with paths from the center to every element. Contractibility is a proposition since a contraction identifies the space with a point. Pointwise equivalence tests below take dependent products of these propositions. For a problem specified instead by a map to an arbitrary category at $k+1$ one may keep the solution object at $k+1$. A smaller bound requires a small description or a separate smallness argument. In particular using $\Omega_i$ itself as a target allows taking $k\ge i+1$ and using $\Omega_k$ for the calculation. No conclusion lowers the bound of a supplied witness. Split implementations additionally retain their own thresholds.

Substitution along $V\to U$ acts on the entire problem in the topos slice. Pullback preserves limits by adjunction to composition and colimits by universality. For a pullback square of indexing maps, the mate on dependent products is invertible. Indeed testing it against an object over the new base, move first by composition across the base change and then by pullback across the index. The other order gives the identical test by the pullback square. This proves the claim by representability. It also treats exponentials. For simplicial exponentials test at $[n]$ times a variable context and use this same argument in simplicial objects. Categories are closed under these powers by Martini 3.2.11. We use internal mapping groupoids, Yoneda, classification and groupoid universes in their slice-compatible form, specified in the evidence register. The homotopies of the comparisons are the ones from the adjunctions and evaluation. Iterated substitutions act by the same tests on composites, coherently, since the represented map and its representing identification form a contractible space.

## P2. Detecting existence

Let $L\to X$ be any map in the ground, or in the topos of simplicial objects. A solution over $x:U\to X$ is a section of $x^*L$, retaining the path to $x$. Write $\mathrm{im}_X(L)$ informally for its image in $X$. A statement of internal mere existence throughout $X$ means this image is terminal over $X$. The statement that the space of global sections is externally nonempty is different. The first allows only local witnesses before applying a uniqueness argument.

**Claim.** Suppose the relative diagonal $L\to L\times_X L$ is invertible. The following are equivalent.

1. The image is all of $X$.
2. $L\to X$ is an equivalence.
3. There is a section, in which case its space is contractible.
4. After an effective epimorphism onto $X$ there is a section.
5. For each member $U\to X$ of any fixed jointly covering family there is locally a section over $U$.

Here a family covers if the coproduct map is an effective epimorphism. One may replace the family by any class of tests on which triviality of subobjects of $X$ is detected. For a family indexed in the working universe the coverage condition is also necessary for that uniform detection property.

**Proof.** The diagonal says precisely that the map is a mono, so it represents its own image. A section splits it and the two maps over $X$ into it from $L$ agree by monicity. An equivalence has contractible inverse data and section space. Along an effective cover the section spaces over the entire Čech nerve are contractible after a section at level zero, by projection and monicity. Mapping the realization into $L$ over $X$ computes the section space as their limit. This proves descent using HTT 6.2.3.4–5. In (5) descend first on each member. Each member therefore factors through the mono. Equivalently its image is contained there. The join of the member images is the image of their coproduct, by the universal property of the image as least containing subobject. This argument uses only inclusions of subobjects, with no selection of lifts. Conversely the image of the test family itself passes all its tests. If these detect the top subobject, that image is top. All claims persist after pullback with the pulled covers, by stability of images, computed by Čech realization and P1. For an abstract detecting class one needs detection afresh or its stability when used anew in a different slice.

For a generating collection whose maps out jointly detect equivalences it suffices to test all its generalized elements of $X$. Indeed the map of mapping spaces from each generator is monic, and meeting every component makes it an equivalence. This applies to site representables after sheafification by the defining fully faithful inclusion into presheaves. Local solutions on such tests suffice, and the proof does not require evaluation of arbitrary sheaf images as pointwise images. In a presheaf ground images are computed pointwise by the Čech formula. Thus it suffices to meet each component at each stage. In a directed presheaf ground the stages include every ordinal. A calculation confined to flat objects of a category will instead use P3.

Without the diagonal condition descent still computes the exact solution space as the limit of the section spaces on the Čech nerve. A point there includes all overlap paths and higher agreements. This observation also applies to multiple extra fields by taking their actual joint homotopy limit, imposing every specified compatibility. If the successive fibers are subterminal, the total over a subterminal base is subterminal by composition of monos. If they are terminal the forgetful maps are equivalences. A compatibility between maps into an unrestricted space need not be subterminal.

## P3. The full factorization theorem

Let $j:C\to D$ be fully faithful between categories, i.e. the arrow square over pairs of objects is cartesian. Take any simplicial parameter $P$ and a morphism $K:P\to D$. For $x$ in $P_0$ use the **full** space

$$
L_x=\sum_{c\in C_0}\mathrm{Eq}_D(jc,Kx).
$$

Here $\mathrm{Eq}$ denotes equivalence arrows as a subspace of maps, with invertibility a property. A path between $(c,e)$ and $(d,f)$ consists equivalently of an equivalence $a:c\to d$ and a path $f\circ ja\simeq e$. Indeed paths in a dependent sum give a path of objects with the transported comparison. Completeness identifies the former with $a$, and the transport formula follows by path induction. Higher paths are those of this same fiber. There is no separate free automorphism or choice of triangle.

**Theorem.** $L\to P_0$ is subterminal. For the full restriction $P_L$ to $L$ the space of pairs

$$
R:P_L\to C,\qquad e:jR\simeq K_{P_L}
$$

is contractible. For any $V\to P$ the corresponding pair over $V$ exists precisely when $V_0\to P_0$ factors through $L$, and then has contractible space. This includes all P2 tests for that mono. If $P$ is a category, $P_L$ is the full category of eligible objects. All results commute with P1 substitution.

**Proof.** Full faithfulness identifies equivalence arrows between images. In fact an inverse lifts by full faithfulness, and the two homotopies lift by the equivalences on homs. Conversely any functor preserves equivalences. Completeness in both categories now identifies their object path spaces along $j$. This is exactly the diagonal criterion for $j_0$ to be monic. Completeness in $D$ identifies $L$ with the pullback of $j_0$ along $K_0$.

In degree $n$ the Segal equivalences and the arrow square give

$$
C_n\simeq D_n\times_{D_0^{n+1}} C_0^{n+1}.
$$

These comparisons are natural by restriction to vertices, including repeated ones. Consequently $P\times_D C$ is $P_L$, with terms $P_n\times_{P_0^{n+1}}L^{n+1}$. If $P$ is complete Segal this pullback is complete Segal by limit closure. For arbitrary $V\to P$ its lift to this object is exactly a lift on vertices. Indeed $n\mapsto L^{n+1}$ is right adjoint in $L$ to degree zero, by the vertex formula for right Kan extension. Mapping into this pullback gives the assertion on lift spaces. The simplicial mapping space into $D$ is the core of the power by the parameter, by P1 and completeness. Thus its paths give the stated natural equivalences and lifting gives exactly the pairs displayed. Projection to $C$ gives the desired solution with its comparison. This proof constructs all coherences at once.

It also proves the full faithfulness needed on powers. For simplicial $V$, a simplex of $[V,D]$ in a flat context $A$ is a map from $A\times V\times[n]$. By the degree-zero adjunction just used, lifting this simplex amounts to lifting its map on $A\times V_0\times[n]_0$. This is exactly a separate lift of each vertex in the power, with the prescribed comparisons, since $[n]_0$ is the discrete set of its vertices. Testing the resulting square in degree one on all $A$ proves full faithfulness of $[V,j]$.

In particular on an arrow $a:x\to x'$ the determined map solves

$$
e_{x'}\circ jR(a)\simeq K(a)\circ e_x.
$$

The map on the left from the unknown arrow space to the comparison space is an equivalence by full faithfulness and postcomposition. A simplex of $K$ fixes the compatibility between such equations through the degree formula. Prescribing arbitrary triangles independently would change this problem. Under substitution the displayed pullbacks reindex. Moreover for a coherent diagram of solutions and required comparisons obtained by restricting the same universal problem, taking the limit of the contractible lift spaces supplies coherent identifications. No choice of independent strict representatives is entailed.

## P4. Representations, universal elements and moving tests

Let $W:P\times C^{\mathrm{op}}\to\Omega_k$ be a coherent family, with $C$ small at $k$. Use $D=[C^{\mathrm{op}},\Omega_k]$, $j=y$ the Yoneda embedding and $K$ the transpose of $W$. For a general simplicial parameter evaluation is understood through this transpose. Martini 4.7.8 and 4.7.16 identify the preceding space with

$$
\sum_{c\in C_0}\sum_{w\in W(x,c)}\prod_{d\in C_0}\mathrm{isEquiv}(\mathrm{Map}_C(d,c)\to W(x,d)).
$$

The map sends $a$ to $W(x,a)w$. Indeed evaluating a map $yc\to Kx$ at the identity is the Yoneda equivalence, inverse to this formula by naturality and identity evaluation. Its restriction to equivalences is exactly the displayed predicate by generalized evaluation (4.7.17). The product is internal over $C_0$, so the test at $d$ includes all changes of context. Equivalently the candidate is terminal in the right fibration of elements. A map from $(d,v)$ to $(c,w)$ is the fiber over $v$ of the displayed map, by the lift with fixed end. Contractibility of all those fibers is exactly that test. Opposites give initial universal elements.

Thus one can start with mere universal elements, with local ones, or with external existence on a detecting family of flat probes of $P_0$. The conclusion on all of $P$ includes the natural equivalence $yR\simeq K$. In particular the equation for $R(a)$ asks for the unique map with comparison taking the new universal element back to the image of the old one under $W(a,-)$. This image can fail to be universal. For instance take $P=C=[1]$, $K=y$ and the arrow $0\to1$. The transported identity is the arrow $0\to1$ in the incoming slice at $1$. It is not terminal there since the identity of $1$ has no map to it. The equation still constructs the arrow of the identity functor. A covariant transport of terminal objects in the element fibers is unnecessary.

For a fixed input a flat witness can also be presented as the sum of a candidate, its universal element, a comparison and a path from that comparison to the prescribed Yoneda map. Forgetting the last two entries is an equivalence by contraction of the space of a point with a path to a fixed point. If a separate object of outputs has a map to these presentations, equivalence of that map, or an actual contractible refinement on the passing locus, is required for this identification. Two descriptions of universality with a common name do not supply this comparison.

## P5. Two sorts of restriction

For a universal element problem functorial in inputs, precomposition $V\to P$ pulls the eligibility mono back, by the formula in P3. This holds even on noninvertible arrows of the parameter and includes the constructed comparisons. For a map of problems that changes the competitor or weight there is a different criterion. Suppose $F:C\to C'$ and the map of data sends a universal element $(c,w)$ to an element $(Fc,w')$ in the new problem. Let $(d,v)$ be a new solution. Then there is a contractible space of maps $Fc\to d$ identifying $w'$ with the pullback of $v$, by P4. Such a map is invertible exactly when $(Fc,w')$ is universal. In one direction transport the comparison along the equivalence. In the other direction the two represented presheaves compare by an equivalence and Yoneda reflects that equivalence. Here a natural assignment means a coherent transformation of weights $W(x,c)\to W'(x,Fc)$ in both variables, or directly a coherent map out of the old represented family after transposition. In the first case compose $yR\simeq K$ with $K\to F^*K'$ and transpose by the presheaf adjunction of P6. This gives a map $y'FR\to K'$, followed by inverse of the new comparison. Full faithfulness on powers gives the entire mate. This last assertion follows also by applying the arrow square of P3 to powers, since every simplex lift is determined by the lifts of its vertices. Pasting for coherent assignments respecting composition follows by the same fully faithful lift of the pasted equation. Independent equivalences of values do not ensure invertibility of this particular mate.
