---
type: research-note
title: "Final functors, sections and the colimit comparison"
---

[Phase II](../index.md) · [Cofinality and Quillen A (S6)](index.md) · Next → [cofinality-recovery](cofinality-recovery.md)

# Final functors, sections and the colimit comparison

## 1. Scope, bounds and inputs

Phase I tags for §§1–7 and the recovery paper are **external choice absent, vertex detection absent, strict pullbacks absent**. These tags concern dependence on the concrete model. We work in ordinary universe-based mathematics, with no internal choice principle. All pullbacks are derived. An optional comparison with the split presentation has its own tags in the application paper.

Take a Grothendieck $\infty$-topos $\mathcal E$, including spaces, and allow replacement by any slice at the outset. Use small, large and bookkeeping universes $U\in V\in W'$ of inaccessible heights. Use a $U$-small site or a $U$-small presentation by accessible left exact localization, and the corresponding enlargements as in M and MW of the evidence note. A small object belongs to $\mathcal E$ at $U$, a small category is a complete Segal object there, and a large category may use the $V$ enlargement. Tests in the base are at small objects. A locally small target has small mapping objects on such contexts. The universe $\Omega$ of small groupoids is a large, locally small **category**. Its objects in context $T$ are objects of the slice at $T$, with arbitrary maps. In spaces this is $\mathcal S_U$. Presheaves $P(B)=\mathrm{Fun}(B^{\mathrm{op}},\Omega)$ on small $B$ are large and locally small. Quantification over large categories is external in $W'$. There is no code for the top universe at that level.

All statements below on $u:A\to B$ take $A,B$ small. Families of tests can be large. Their individual domains, comma objects and values in $\Omega$ are small. Indeed the simplicial diagram operations for the comma use finite limits in each degree (the prism has a finite decomposition), and realization uses a countable index. Small limits, colimits, exponentials and slice products stay in the small topos. Smallness of transformations out of a small shape into a locally small category follows from M 4.7.6. One can raise all levels before starting. In particular the criterion will be unchanged for larger section tests by MW 4.4.7 and the small comma calculation. For a target with larger homs use this enlargement. No resizing of arbitrary colimits is implicit.

Here and below a formula for a groupoid or an equivalence in context $T$ is in the slice at $T$, including after every further restriction. Write $\mathrm{Map}$ for the mapping groupoid and $|D|$ for the geometric realization of the simplicial object of $D$. It represents maps to groupoids since maps to a constant simplicial object are exactly maps from the colimit. Thus this is reflection into groupoids. Universality of colimits makes it commute with parameter pullback. Reversal of ordinal order acts by an automorphism on the simplex category, so reindexing gives $|D^{\mathrm{op}}|\simeq |D|$, naturally and over the terminal object. This does not identify $D$ with its opposite.

We use internal straightening for left and right fibrations, Yoneda, and the small limits and colimits of $\Omega$ (M 4.5.1, 4.5.10, 4.7.8 and MW 4.3.1–2, 4.4.1, 4.4.4–6). The following descriptions fix the maps in these inputs.

* A functor $D:J\to\Omega$ has left fibration $E\to J$. The limit is the groupoid of sections. Indeed transformations from the constant terminal functor are maps from $J$ to $E$ over $J$. Replacing the terminal value by a groupoid $K$ gives maps over $J$ from $K\times J$, hence maps from $K$ to the section object. Likewise transformations to constant $K$ are maps over $J$ to $J\times K$, hence maps $|E|\to K$. This identifies the colimit cocone with the unit $E\to |E|$. In both calculations the mapping spaces are those of the full subcategory of left fibrations in the slice. Testing after all changes of context gives the internal identities. For a presheaf on $J$, take opposites on the total and base of its right fibration to apply these formulas.
* $\mathrm{Map}_B(b,-)$ classifies $B_{b/}\to B$ by M 4.2.7 and the definition by twisted arrows. The fiber over $x$ consists of arrows $b\to x$. Dually $y_B(x)=\mathrm{Map}_B(-,x)$ classifies $B_{/x}$. Yoneda evaluates a map out of $y_B(x)$ on the identity. In the fibration description its inverse extends the given value by contravariant transport. This normalization follows by pulling the universal evaluation to the identity section, or by the contraction of §6 below.
* Equivalence of maps between left fibrations on the same base is tested on all generalized fibers, and similarly on the right. In fact degree $n$ of the total is the pullback of degree zero along the first vertex, respectively last vertex, of the base (M 4.1.3). The generic object in degree zero suffices. This proof uses an object of the topos, without testing on global points.

## 2. Comparison theorem

The following conditions are equivalent. We call their common property **finality**, or cofinality for colimits.

1. For every generalized $b:T\to B_0$, $|b\downarrow u|\to 1_T$ is an equivalence. The comma in this formula has objects $(a,\alpha:b\to ua)$.
2. The augmentation $e:W\to 1_B$ of $W=\mathrm{Lan}_{u^{\mathrm{op}}}1_A$ in $P(B)$ is invertible. Here $1_J$ denotes the terminal presheaf.
3. For every small right fibration $R\to B$, the restriction of sections $\Gamma_B R\to\Gamma_A u^*R$ is invertible. Equivalently this holds for maps to any small right fibration over any small $D$ above any assigned $v:B\to D$, with the domain maps over $v$ and $vu$ respectively.
4. For every locally small target $C$ and $F:B\to C$, restriction is an equivalence of cocone categories over $C$. Equivalently the induced maps on cocone groupoids with prescribed apex $c$ are equivalences for all $c$.
5. For all such $F$, restriction takes each colimit cocone to a colimit cocone. Equivalently for all diagrams for which both colimits exist the canonical map is invertible,

$$
\mathrm{colim}_A Fu\longrightarrow\mathrm{colim}_B F .
$$

6. The comparison in 5 is invertible for $C=\Omega$ and just the diagrams $\mathrm{Map}_B(b,-)$.

These quantifiers allow every small parameter context, with the data pulled to that context. For 3 alone even equivalences of **external mapping spaces** for all right fibrations on the original $B$ suffice. For 6 one can instead test the single diagram $y_B$ into $P(B)$ with its colimits there. Under these conditions either individual colimit exists if the other does. All comparisons concern the indicated restrictions or their mates.

## 3. Constructing the weight and its unit

Form the colimit in $P(B)$

$$
W=\mathrm{colim}_{a\in A} y_B(ua).
$$

It exists and is evaluated pointwise by MW 4.3.1–2, 4.4.1. For $H\in P(B)$ we have natural equivalences

$$
\mathrm{Map}_{P(B)}(W,H)\simeq\lim_{a\in A^{\mathrm{op}}}\mathrm{Map}_{P(B)}(y_B(ua),H)\simeq\lim_{A^{\mathrm{op}}}u^*H\simeq\mathrm{Map}_{P(A)}(1_A,u^*H).
$$

For the first equivalence, mapping from a diagram into a constant apex is the section problem for the pullback of the incoming slice at that apex. Explicitly a map into the slice over the diagram is a transformation with its target fixed, by the arrow pullback definition of comma. The slice is the right fibration of maps to that apex. The preceding section calculation proves the limit formula. This argument also works with a moving apex and introduces no assumption about final functors.

The image of the identity of $W$ is the section $\eta:1_A\to u^*W$ given by evaluating the colimit legs on $1_{ua}$. The displayed equivalence acts by $k\mapsto u^*k\circ\eta$, by naturality. Thus this is the left Kan extension at the indicated input, and $e$ corresponds to the unique map $1_A\to u^*1_B$. No functorial choice of comma colimits is required.

Pointwise evaluation and the left fibration of arrows out of $b$ give

$$
W(b)\simeq\mathrm{colim}_{a\in A}\mathrm{Map}_B(b,ua)\simeq |A\times_B B_{b/}|=|b\downarrow u|.
$$

The cocone sends $\alpha$ to the image of $(a,\alpha)$. Precomposition in $b$ acts on that arrow. For clarity, the direct pointwise Kan index at $b$ in $B^{\mathrm{op}}$ is $(u^{\mathrm{op}}\downarrow b)$, equivalent to $(b\downarrow u)^{\mathrm{op}}$. Its arrows reverse the triangles in the latter category. The colimit of the constant point on that index is its realization by §1. The order reversal equivalence sends each generating object to the same pair, reversing the parameter on its connecting edges. In particular the canonical comparison from this pointwise colimit to $W(b)$ agrees with the formula above. Indeed the leg at $(a,\alpha)$ is the action of $W$ on $\alpha$ applied to $\eta_a$, hence is precisely the image of $\alpha$ by the leg $y_B(ua)\to W$. On the entire comma these are the maps obtained by pulling the colimit transformation back to the universal arrow and evaluating. Equivalently a map $W(b)\to K$ is a compatible family of maps $\mathrm{Map}_B(b,ua)\to K$, i.e. a map over $A$ from the pulled left fibration to $A\times K$. This is the whole cocone on the pair category with groupoidal target, including its higher compatibilities, and reversal gives the corresponding cocone on the opposite. This proves the pointwise formula with its unit.

Thus 1 and 2 agree by generalized fiber detection. In particular $W$ for the identity functor is terminal, also immediate by its representing property. The augmentation at $b$ is the map to that terminal value induced by forgetting down to the identity diagram on $B$.

## 4. Restriction and colimits

For the right fibration classified by $H$, restriction, after §3, is exactly precomposition with $e$,

$$
\mathrm{Map}_{P(B)}(1_B,H)\longrightarrow\mathrm{Map}_{P(B)}(W,H).
$$

Indeed the transpose of $s e$ is $(u^*s)(u^*e)\eta=u^*s$. This proves 2 implies 3. For the reverse even the external test at $H=W$ gives a preimage $s$ of the identity up to homotopy. Then $se\simeq 1_W$ and $es\simeq 1_{1_B}$ by terminality. Here identities have object subscripts. This inverse proves 2. The test over $v$ follows by pulling the given right fibration back along $v$ and using the pullback property on maps. Conversely take $v$ to be the identity. Taking fibers over every $v$ also gives the orthogonality formulation by the criterion for a square of spaces to be cartesian. This explains why an existence assertion for unrelated fillers would be insufficient.

For $c$ in $C$, put $H_c(x)=\mathrm{Map}_C(Fx,c)$. It is a small-valued presheaf. By the incoming slice calculation of §3,

$$
\mathrm{Map}_{\mathrm{Fun}(B,C)}(F,\Delta c)\simeq\Gamma_B(F^*C_{/c}).
$$

The restricted diagram uses the pulled fibration and the actual restriction of a lift. The two cocone categories over $C$ are the left fibrations given by pulling the outgoing slice at the diagram back along the diagonal functor. Their fibers are these groupoids. Thus 3 implies 4, including the equivalence between both versions of 4. Local smallness suffices even when $C$ is large, by applying the outgoing slice construction one level higher and testing on generalized objects.

For a cocone $\lambda:F\to\Delta z$, the space of arrows from it to a cocone $\mu$ with apex $c$ is the fiber at $\mu$ of $k\mapsto(\Delta k)\lambda$ on $\mathrm{Map}_C(z,c)$. This follows from the left fibration description by lifting with initial point fixed. Therefore initiality in the cocone category is equivalent to this map being invertible for all generalized $c$ (M 4.3.20). Condition 4 preserves and reflects this test and transports an initial object back through an inverse. This proves the existence statement, even for eligible individual diagrams. If both colimits are given, the arrow from the restricted diagram's colimit to the original one is defined by the restricted universal cocone. Precomposition with it is precisely restriction under the two representing equivalences, by composing the legs. Its invertibility is equivalent to the restricted cocone being universal. This proves the forward claims of 5.

Either version of 5 implies 6 since $\Omega$ has these colimits. For 6 the source is $W(b)$, the target is the value of the identity weight, and the comparison uses the legs at $ua$, so is $e_b$ under its terminal identification. This proves 2. Evaluating the single Yoneda diagram comparison gives these very maps, proving the alternative. In particular testing colimit objects up to unspecified equivalence has not been used to identify an arbitrary comparison.

## 5. Initiality and variance

Apply §§2–4 to $u^{\mathrm{op}}$. Its outgoing pair category at $b$ is $(u\downarrow b)^{\mathrm{op}}$, with $u\downarrow b$ indexed by $ua\to b$. The weight is the covariant functor

$$
V(b)=(\mathrm{Lan}_u 1)(b)\simeq\mathrm{colim}_{a\in A^{\mathrm{op}}}\mathrm{Map}_B(ua,b)\simeq |u\downarrow b|.
$$

Here $1$ is constant on $A$. Initiality is equivalently $V\to 1$ invertible, restriction of sections for **left** fibrations invertible, or preservation on restriction of limit cones of covariant diagrams on $B$. The canonical limit comparison goes from $\lim_B F$ to $\lim_A Fu$. The fixed source $c$ now uses $\mathrm{Map}_C(c,F-)$, and existence again goes both ways. Recovery by the dual representable test uses limits in $\Omega^{\mathrm{op}}$ of the opposites of $\mathrm{Map}_B(-,b):B^{\mathrm{op}}\to\Omega$, i.e. colimits on the opposite indexing categories. Alternatively **all** covariant limits in $\Omega$ suffice by the section formula, even just the diagram $V$ by the inverse argument. Substituting covariant representables in the original limit problem without this change of target does not follow from the proof.

## 6. Normalization and parameters

Here is a direct check on evaluation in §1. For $R\to B$ right and $x$ given, a map $B_{/x}\to R$ over $B$ is a section on the incoming comma. It evaluates at $1_x$. The comma has a transformation from its identity to the constant $1_x$, with component the triangle from $h$ to $1_x$. In the arrow model it is induced by maximum on the two interval variables, holding the endpoint fixed. Its projection runs from the varying source to $x$. Pull back the right fibration along this projection homotopy. Evaluation of lifts at the final end is an equivalence by right orthogonality to the final vertex times the comma, also after any base parameter. To see the product assertion, exponentiation by the comma preserves right fibrations by the dual of M 4.1.8, and transposition gives the claim. Lift the constant value at the final end and read at the start. At $1_x$ the homotopy is constant, so the constant lift compares this composite with the given value. Starting instead with a section, its composite with the contraction is a lift with that same final datum, giving the other inverse homotopy. These comparisons are in mapping spaces, with parameters included by taking the relevant fiber of the restriction equivalence. This recovers the identity evaluation used in §3.

Every construction commutes with passage to a slice. For finite limits and realization this follows from universality. For relative functor and section objects the test on a further context is the same mapping problem by transposition (MW 2.14, 4.1.3, 4.1.9). Classification is natural, and the legs and unit were obtained by evaluation and transposition. Equivalently the pulled representing object with its transformation represents the pulled problem. Comparisons preserving a *fixed* universal transformation form a contractible space, being a fiber over that transformation of the representing equivalence. For chains of changes the composites preserve that same transformation with the induced identification. Coherence follows by using the full groupoid of universal solutions, which is contractible when inhabited by this mapping-space argument, so compatible boundaries there extend with contractible filler spaces. This statement concerns choices over the given problems. It does not contract the automorphisms of an object with forgotten legs. For directed diagram parameters with $u$ fixed, restriction is a transformation on full functor categories by precomposition. The formulas on cones use the hom bifunctor in the diagram and apex, hence are natural on these categories, including noninvertible transformations. On the full domain of diagrams admitting colimits, represent the cocone functors by the fully faithful co-Yoneda embedding of $C$ in the opposite functor category (increase bounds if necessary). Factoring through its full essential image gives the colimit functor and the restriction mate on that domain. In detail, the image consists of the representable functors, the embedding onto it is an equivalence, and the space of lifts with a specified identification is contractible by applying the functor category construction to that equivalence. Internally take the local essential image, where local universal solutions descend by uniqueness with legs. We make no claim about arbitrary pullbacks changing the indexing category $B$.

## 7. Local tests

For 1 it suffices to test at the generic $B_0$ or after a small jointly effective epimorphic cover of it. Indeed all other tests are pullbacks, and pullback along such a cover detects equivalence. For the latter assertion the augmented Čech nerve realizes to the covered object and remains so after pullback. An equivalence over the cover gives one at each higher intersection by pullback, hence one on the two realizations. Equivalently use a small generating family for the base that jointly detects equivalence by mapping spaces, and test every $b$ from such domains. For the map over $B_0$ the fibers of the maps on these mapping spaces are exactly sections over such $b$. Contractibility of those fibers suffices. The same argument applies to 6. This keeps the parameter quantifiers explicit even when global objects do not detect equivalences.
