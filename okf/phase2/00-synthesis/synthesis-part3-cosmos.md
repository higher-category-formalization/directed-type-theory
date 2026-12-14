---
type: research-note
title: "Part III. Categorical transfer in an infinity-cosmos (3a I–IV)"
---

[Phase II](../index.md) · [Unified paper](synthesis.md) · [Section index](index.md) · Prev ← [synthesis-part2c-adjunction](synthesis-part2c-adjunction.md) · Next → [synthesis-part4-bridge](synthesis-part4-bridge.md)

# Part III. Categorical transfer in an infinity-cosmos (3a I–IV)

## Part III. Categorical transfer

Start again with just the enrichment and the cosmological limits. Replace a test at a generalized internal element by a test in a hom quasicategory. The crucial additional issue is that changing cosmos may introduce new competitors. This part proves the categorical inferences used in Part IV without invoking an internal classifier.

### 3a I. Categorical export in a cosmos

#### 1. The theorem and the tests

Fix nested universes $U\in V\in W$. Use an infinity-cosmos $\mathcal K$ in the sense of Elements 1.2.1 (E in the source map). Fix the working size, say $V$, for its hom quasicategories, small enriched limits and cotensors. Quantify externally over objects, e.g. in $W$ for the examples. Only individual homs and small diagram constructions need be small at the working size. A collection of tests need not be an object. Use $U$ for indices whose colimits are to remain small in a universe of values. All results allow raising the bounds together.

**Assumption ledger.** No Phase I external selection of pointwise witnesses or vertex detection. Strict enriched pullbacks along specified isofibrations are used, as axiomatized in a cosmos. No correctness of arbitrary strict pullbacks is assumed. Ordinary external mathematics of simplicial sets, including choice in the model category background and A2, is understood. Special point criteria and choices of presentations are labeled below. No internal choice, directed classifier, cartesian closure or tensors of objects with simplicial sets are implicit.

**Export and transfer theorem.** With just these axioms the following operations and implications are valid.

* In any slice, equivalences are detected by diagram tests. Cartesian transport, identity evaluation for Yoneda, representation by a given functor and adjunction have the comparisons of sections 2–4. A cosmological functor preserves this data including the distinguished maps.
* For an individual right extension, the comma comparisons of II.1 are necessary and sufficient. They work both on classes and for an enriched module universal property. II.2 constructs the cell from a single module calculation, with an exact representability criterion. II.3–4 give the tests for transfer, including along squares, and prove stability in arbitrary changes of slice. III gives the finality theorem with its additional reflection and existence conditions. IV realizes the theorem and its limits.
* All statements on reversing arrows have the corresponding duals. Use the co-dual enrichment (reverse each hom quasicategory, with correspondingly reversed cotensor shapes). Limits and the isofibration axioms are preserved by reversal. This exchanges left and right without assuming a functor taking objects of the cosmos to opposite objects.

Write $K(X,Y)$ for the hom quasicategory, $\mathrm{Nat}_X(d,e)$ for its mapping space with the indicated endpoints, calculated as the fiber of the arrow projection, and $hK$ for the homotopy 2-category. Composition on mapping spaces uses triangles. Restriction from triangles to their two-edge spines has contractible choices of extension, also in simplicial families by the inner horn lifting property and the cartesian Joyal model. Longer compatible strings work by spine inclusion (attach inner horns). Thus statements about maps given by pastes refer to these maps with their natural comparisons, and taking components gives ordinary 2-cell calculations. Arrow fibers are Kan since all their edges are equivalences, detected at the two constant ends. A comma $d\downarrow e$ uses the arrow cotensor pulled back at both ends. Mapping into it gives pairs and a specified arrow, including higher data. In particular maps over a specified pair of projections are the indicated space of transformations. The arrow projection is an isofibration by Leibniz cotensor. These pullbacks compute homotopy pullbacks on each hom by the isofibration property (equivalently use the fibrant cospan calculation with one fibrational leg). They are invariant under compatible equivalences. We use E 1.2.19, 1.2.22, 1.4.7 and 3.3.3–4 for factorization, slices, equivalence and pullback invariance.

For $a:H\to H'$ between isofibrations over $T$ equivalence in the slice is equivalent to equivalence below and to equivalence on $K_T(X,-)$ for all $X\to T$, even allowing nonisofibrations. Indeed each such hom is a strict fiber of an isofibration, so the forward implication follows by pullback invariance. Conversely on $X=H'$ lift the identity up to isomorphism, and on $X=H$ cancel $a$ to give the second inverse isomorphism. This even suffices on core components. The same proof in the unsliced category recovers the underlying criterion. Testing only the terminal object requires further detection. For example in the slice of quasicategories over two discrete points the inclusion of the empty family into the family with a point only at the first index induces an equivalence on global sections (both empty) but fails the test at the second family. More generally restriction along an underlying equivalence $X\to Y$ over $T$ induces an equivalence $K_T(Y,D)\to K_T(X,D)$ whenever $D\to T$ is an isofibration, by the same fiber argument.

#### 2. Transport and identity evaluation

Let $p:D\to B$ be an isofibration. Its gap functor

$$
g:D^{\Delta^1}\to B\downarrow p
$$

keeps the projected arrow and its upstairs target. It is an isofibration by Leibniz cotensor at the final endpoint. Cartesian transport exists precisely when $g$ has a right adjoint right inverse (identity counit), by E 5.2.8. A cartesian arrow is understood in the parametrized sense of E 5.1.1, equivalently the absolute lifting test of 5.1.7. In this criterion the right adjoint gives the generic cartesian arrow, and the source map of the lift gives transport. In the discrete cartesian case $g$ is a trivial fibration and conversely (5.5.8). These are the input criteria from the literature.

Here is how to use the comparison, with no choice of lifts indexed by vertices. Apply $K(X,-)$ to the section and adjunction. It gives the same adjunction in quasicategories and supplies a lift of every datum $(\alpha:b\to pd,d)$, by evaluation. For any competing arrow $z$, the map from arrows $z\to s(\alpha,d)$ to arrows $gz\to(\alpha,d)$ is an equivalence of spaces. The inverse applies the right adjoint $s$ and precomposes the unit at $z$. Naturality of unit and counit and the two triangle paths give the two inverse homotopies, also on families by composition. Thus the lift is terminal among arrows with this image, taking maps over identity by homotopy fiber. Conversely the usual cartesian lifting property gives this terminality for any other cartesian lift, by E 5.2.8 applied to the generic lift and uniqueness of cartesian lifts (or the factorization argument below). Terminal objects with the comparison data have contractible core when inhabited, since maps between any two are contractible and invertible by the reverse maps. Pullback retains the **new** base edge and the lift at its image. Cartesian arrows are preserved and reflected there by E 5.2.4.

For precision on uniqueness, two cartesian lifts at this datum admit vertical factorizations through each other by induction in E 5.1.13 (equivalently the cartesian arrow test). Each composite is invertible by conservativity there, so both are invertible. One can take the comparisons over the fixed gap in the arrow category. Indeed in $K(X,D)$ the cartesian edge test gives the pullback of spaces of arrows into source and target over the corresponding base mapping spaces. Its fiber at the competing edge and the given base triangle is contractible. This is the space of squares over the prescribed identity square with target identity, by splitting at the diagonal, with the target identity triangle degenerate up to contractible choice. The test applies since representable cosmological functors preserve cartesian arrows (E 5.3.5, F.4.1). Composition of cartesian lifts is cartesian by pasting these mapping pullbacks after every test, equivalently by the absolute lifting criterion. A section supplies simultaneous dependence, and comparison with iterated lifts uses the same terminal objects. No strict equality of cleavages is deduced.

For $b:X\to B$, E 5.7.19 gives

$$
K_B^{\mathrm{cart}}(B\downarrow b,D)\longrightarrow K_B(X,D)
$$

as an equivalence by evaluation at identities. On the left take the full subcategory on functors preserving cartesian arrows over $B$. For discrete cartesian $p$ all functors qualify and these are spaces. To see the inverse on data, from $d$ over $b$ use the source of the lift into $d$ along the generic arrow. For an arrow in the comma cartesian over $B$ its $X$ component is invertible by E 7.4.3(iii). The square between generic lifts then has invertible target side, hence cartesian source side by composition and cancellation of the mapping pullbacks. Restriction returns $d$ by the identity lift. By the stated equivalence this determines the inverse including its comparisons. Dualize to outgoing arrows.

A module $M:A\to B$ in horizontal notation is an isofibration over $A\times B$, cocartesian in $A$ over $B$, cartesian in $B$ over $A$, discrete in the product slice (E 7.4.1–2). Its maps from any span with fixed ends are Kan complexes. Write $f_*$ for the right representation of $f:A\to B$, with entries $b\to fa$, and $f^*$ for its left representation from $B$ to $A$, with entries $fa\to b$. These and all comma modules exist by 7.4.5–7. Strings mean pullbacks over intermediate objects, with no claim that their totals are modules. For $a:X\to A,b:X\to B$ the string $a^*,b_*$ is freely tested against $M$ by evaluation on the two identities, giving the space of maps $X\to M$ over $(a,b)$ by 7.4.8. We use also its one-sided versions. In particular maps $f_*\to g_*$ are exactly $\mathrm{Nat}_A(f,g)$ up to equivalence, by evaluation at identity. The map back postcomposes an incoming arrow, as follows by restricting at identity. This identifies the normalized action, not just the objects represented.

#### 3. Adjunctions and change of cosmos

Let $f:A\to B,r:B\to A$. A unit $\eta:1_A\to rf$ gives transposition

$$
\mathrm{Nat}_X(fa,b)\longrightarrow\mathrm{Nat}_X(a,rb),\qquad t\longmapsto rt\circ\eta a .
$$

An adjunction in $hK$ makes this an equivalence for every $X,a,b$. Postcompose $fs$ by $\epsilon b$ for the inverse at $s$. The inverse homotopies are the two naturality squares followed by triangle paths, just as for transport. Conversely even bijections on classes give a counit by transposing $1_r$ back. This gives the triangle at $r$. For the other, transpose $\epsilon f\circ f\eta$ and use naturality of $\eta$ and the first triangle to get $\eta$. Injectivity gives the claim. In module language the map is between the commas for $fa\to b$ and $a\to rb$ over $B\times A$. It exists by pasting their universal arrows and is an equivalence by section 1. Conversely a fibered equivalence gives the unit at the identity of $f$ by one-sided evaluation and acts by this very transposition by module Yoneda. This recovers E 4.1.1 including the specified unit. For constructing $f$ from $r$ this asks for representation of the whole module $r_*$ by $f^*$, equivalently a left adjoint of its right leg by E 8.4.10. A general vertex criterion has not been used.

A cosmological functor $F$ preserves isofibrations and cosmological limits by definition. It carries all the above commas, gap maps, products and slice constructions to the corresponding ones up to canonical isomorphism. It acts by a 2-functor and preserves adjunctions and equivalences, hence the chosen transport and module data (E 5.3.5, 10.1.2–4). In each identity evaluation square the two horizontal maps are equivalences and the vertical maps are induced on homs by $F$. The square commutes by restriction. The same holds for transposition by simplicial composition. Thus even competing diagrams outside the image satisfy the target theorem. Equivalence of the vertical maps is a separate question. For a cosmological biequivalence the hom actions are equivalences. The same is true on slice homs between image data by the fiber calculation, and on cartesian Yoneda homs by identity evaluation. Module equivalences, units, counits and triangle equations on given functors are reflected by local equivalence.

#### 4. Higher prescriptions

Use the small walking adjunction and icon spaces of A2 Lifts 1–3 in the four homs at $A,B$, with fixed $f,r$. This requires only quasicategory enrichment and the indicated bound. Postcomposition by $F$ acts on the entire restriction diagram, including the two triangles and their parents. Thus a lift gives a lift at the image prescription. Over one valid counit, or that counit and the full boundary and filler of $\beta$ at $f$, both full lift fibers are contractible by A2. For a valid unit and the corresponding prescription of $\alpha$ at $r$ apply this in the reversed enrichment. Over a pair of valid unit and counit representatives the fiber is the space of paths from the matched counit to the specified one inside the valid counit space. Indeed restriction to the unit is a trivial fibration and restriction to the pair is therefore the graph up to equivalence. This description is functorial by using the span through full data. Two fixed triangles require the further homotopy fiber of their joint restriction, as in A2. No independent uniqueness of both paths follows.

For a local equivalence on these homs every comparison at fixed generators, including at a prescribed subcomputad, is an equivalence on lift spaces. Filter the computad by free attachments. For each new simplex the space of data with old data given uses restriction from its simplex to its boundary in the corresponding hom, on cores. These are fibrations, and the spaces on both sides compare by equivalences since powers preserve equivalences. Take homotopy pullbacks, products and inverse limits of the fibrational towers. This proves the assertion also relative to a prescription by taking fibers. For the eligibility condition use local equivalence on the homs to reflect the triangle equations, and lift a missing unit or counit in its mapping space. General homotopy constraints compare when their parameter and evaluation diagrams compare by equivalences. This argument gives a sufficient condition. Exactly for any given restriction the test is that the induced square be a homotopy pullback over the prescribed data (fiberwise if just one datum is in question).

For failure take the cosmological functor to the terminal cosmos. In quasicategories let both adjoints be identity on the nerve of the one-object group of order two. Units and counits are central group elements, discrete since the functor quasicategory is an ordinary nerve. Each is valid separately and the match is group inversion. Prescribe the identity and the nonidentity. The source fiber is empty and the target fiber contractible. Even with just the functors fixed the two components coalesce. This loss is compatible with preservation of every supplied coherent adjunction.

### 3a II. Constructing and transporting the universal cell

#### 1. The two levels of the theorem

Use I throughout, with identical size and concrete assumption tags. Fix $u:A\to B,G:A\to C$. For $b:X\to B$ let $J_b=b\downarrow u$ with projections $q:J_b\to X,p:J_b\to A$ and arrow $\alpha:bq\to up$. For $R:B\to C$ and a specified $\epsilon:Ru\to G$ use the comparison

$$
P_{b,h}:\mathrm{Nat}_X(h,Rb)\longrightarrow\mathrm{Nat}_{J_b}(hq,Gp),\qquad z\longmapsto(\epsilon p)(R\alpha)(zq)
$$

for every $X$, $b:X\to B$ and $h:X\to C$. Call the cell enriched pointwise if these are equivalences. On components this is exactly pointwiseness in $hK$ in E 9.3.3. Indeed the comparisons give stability under comma pasting, and the unpasted comparison follows as below. The left-handed version uses the reversed transformation enrichment.

For $b=1_B$ write $E=J_b$ (also the span of $u_*$) and $j:A\to E$ for identity insertion. Restriction at $j$ gives

$$
\mathrm{Nat}_E(Hq,Gp)\simeq\mathrm{Nat}_A(Hu,G).
$$

The left side is maps of spans from $u_*$ to the comma module with entries $Hb\to Ga$. Apply one-sided module Yoneda, I.2. The inverse is $e\mapsto(ep)(H\alpha)$, by restriction and the unit path. Consequently the unpasted comparison is precisely $z\mapsto\epsilon(zu)$ on every competing $H$, including all its higher homotopies at the enriched level. The space of enriched solutions with their cells, if inhabited, is contractible. Indeed the space of maps between two solutions respecting the cell is the fiber of the second comparison at the first counit, and similarly backwards. Composition preserves the comparison by associativity, so all such maps are equivalences. This is the full core of solutions in the comma of precomposition with $u$ into $G$ between hom quasicategories.

Here and below a cell out of a string of modules into a module means a map over the outside pair of objects, from the string total. Denote its space by $\mathrm{Cell}(L;M)$, reading inputs in traversal order. The empty string uses the identity span. For any representative $e:Ru\to G$ define

$$
d_e:(u_*,R_*)\to G_*
$$

by sending $b\to ua,c\to Rb$ to $c\to Rb\to Rua\to Ga$. The map of total objects exists by composing the universal transformations in the hom out of that total. The choices of composites with their triangles form contractible spaces.

**Module test.** The enriched condition is equivalent to $d_\epsilon$ inducing equivalences

$$
\mathrm{Cell}(L;R_*)\longrightarrow\mathrm{Cell}(u_*,L;G_*)
$$

for every finite string $L$ from $B$ to $C$. Replacing equivalences by component bijections gives the ordinary module extension of E 9.1.2. The component equivalence of criteria is also E 9.3.3.

**Proof.** Given $L$, take $X$ its total and $b,h$ its two legs. The two spaces are exactly the two in $P_{b,h}$, since $E\times_B X$ is $J_b$. Conversely test with $b^*,h_*$. The source reduces by two-sided Yoneda at the identities to the left side of $P_{b,h}$. In the target, $u_*,b^*$ strongly compose to the comma module with entries $bx\to ua$ by E 8.4.8. Strong means equivalence on maps into any module even with surrounding strings (E 8.3.5). The inverse to precomposition here reads at the identity at $bx$, since inserting that identity in the pair of arrows splits composition up to the unit triangle. The resulting space consists of maps out of $J_b\times_X(C\downarrow h)$ into $G_*$ over $A\times C$. Over $J_b$ the extra factor supplies an arrow into $hq$. Apply one-sided Yoneda to $hq$ and the restriction of $G_*$ along $p$. This gives the right side of $P_{b,h}$. At the inserted identities the action of $d_\epsilon$ is precisely the displayed paste for $P$. These are equivalences of spaces before taking components. This argument specifies which enriched assertion is being used.

#### 2. Existence and the counit

Suppose first that the single module extension of $G_*$ along $u_*$ exists, say $d:(u_*,M)\to G_*$. Use either the class or the enriched test of section 1 for $d$, replacing $R_*$ by $M$. This is a calculation with an arbitrary module as output and does not presuppose a representing object. A construction from products is given below. With $l:M\to B,k:M\to C$ the two legs, the following conditions are equivalent at the chosen level.

* There is a pointwise solution at that level.
* $M$ is right represented.
* $l$ admits a right adjoint $s$.

For the last equivalence use E 8.4.10, which yields $R=ks$ and a fibered equivalence $\rho:R_*\simeq M$. In particular a right adjoint right inverse suffices. For necessity use the module test. Universal outputs compare by applying each bijection to the other's cell and canceling on the composite. This gives inverse maps in the slice homotopy category, thus a fibered equivalence. In particular where an enriched module extension exists **every** class-level pointwise solution is enriched. Its comparison is precomposition on inputs with that equivalence followed by $d$, up to the homotopy given by equality of the cells on components.

For sufficiency paste $\rho$ into $d$. For any $R$ there is an equivalence

$$
\mathrm{Cell}(u_*,R_*;G_*)\simeq\mathrm{Nat}_E(Rq,Gp)\simeq\mathrm{Nat}_A(Ru,G).
$$

Indeed use one-sided Yoneda over $E$ at $Rq$, then section 1. The inverse sends $e$ to $d_e$ by evaluation on identities. Apply this equivalence to the paste, retaining its path back to the paste. Thus $\epsilon$ is computed at the two identities and its action over the whole comma is the one proved universal. Even if only components were tested, the displayed equivalence of cell spaces is available. Only universality of that action may still be at the level of classes. This proves the three assertions.

Here is a local sufficient construction. Write $p:E\to A,q:E\to B$ for the legs as above. Form

$$
M=\Pi_{q\times 1_C}(p\times 1_C)^*G_* .
$$

It suffices to have the indicated enriched right adjoint value on isofibrations, i.e. a representing object and evaluation for maps after pullback, naturally up to equivalence on slice homs, and to verify the two actions and discreteness of I.2 for this output. Only this product is needed. Indeed the left adjoint on probes pulls back along $q\times 1_C$, then postcomposes along $p\times 1_C$. All projections are isofibrations. Applied to string totals with the outside map an isofibration it gives the right sides of the module test by transposition. Nonempty strings have this property by taking products and pulling back along intermediate diagonals first, then projecting away the intervening objects. For an arbitrary probe into $B\times C$ factor it by Brown factorization and use I.1 on both sides. The induced equivalence of pulled probes follows from pullback along the isofibration $q\times 1_C$. This includes the empty string. Evaluation gives $d$. A class-level adjunction with the same evaluation on classes suffices at that level. Thus a method to obtain the result is to construct one dependent product and find an adjoint of its projection. Neither all slice exponentials nor a presheaf universe are required.

#### 3. Exact squares and preservation

For a square with $u':A'\to B'$, $v:A'\to A,w:B'\to B$ and $\theta:wu'\to uv$, form $\epsilon'=(\epsilon v)(R\theta)$. For $x:X\to B'$ there is a comma map

$$
k_x:J'_x\to J_{wx},\qquad t:x\to u'a'\longmapsto\theta_{a'}\circ wt
$$

with $X$ fixed and $A$ component $va'$. It is induced by the universal transformation so includes all parameters. The new comparison is the old $P_{wx,h}$ followed by restriction along $k_x$, by functoriality and associativity. Thus if the old cell is pointwise, the exact criterion for this diagram at either level is that restriction on these cone tests be invertible at that level. This requires no primed solution in advance.

In module terms exactness is that the pair $v^*,u'_*$ exhibits the module $N$ of arrows $wb'\to ua$ as composite via $\theta$. The action on inputs $va'\to a,b'\to u'a'$ pastes $w$, then $\theta$, then $u$. Use E 9.2.2 for classes and E 8.3.5 for strong exactness. Either version implies the corresponding criterion. In fact compute maps from $N,x^*,h_*$ to $G_*$. By strong composition with $x^*$ this amounts to using the comma at $wx$, then the $h$ identity evaluation of section 1. Here composition is restriction by E 8.4.7 with the other side an identity, removing a unit by E 8.3.8–10. Equivalently substitute the strong pair $u_*,w^*$ for $N$ and compose $w^*,x^*$. Replacing $N$ by $v^*,u'_*$ gives the primed space. First combine $u'_*,x^*$ to obtain $J'_x$. The outside arrows now freely adjoin $vp'\to a$ and $c\to hq'$ to this span, so two-sided Yoneda gives precisely the primed transformations. Inserting identities in these descriptions shows the map is restriction along $k_x$. In the first restriction calculation an inverse likewise inserts the identity at $x$ in the $B'$ component, since composition with that identity recovers the given arrow. In particular comma squares work at both levels by E 9.2.6. Strong composites paste by successive substitution and cancellation of equivalences on each outside test, as in E 8.3.8. For exact squares on classes see also E 9.2.9 and 9.3.4.

For a cosmological $F:\mathcal K\to\mathcal L$ the precise condition is that the comparison of section 1 formed with $F\epsilon$ work on **all target probes**, equivalently that the image binary module cell remain universal. The comma identifications are automatic by I.3. For squares it is enough to preserve the original pointwise cell and have exactness of the image square at the indicated level. This last property follows for comma squares, or use just the restriction test above. Nothing about the image of all exact squares is needed. If a target pointwise solution $(R',e')$ already exists, form

$$
m:FR\to R',\qquad e'\circ m(Fu)\simeq F\epsilon
$$

by its unpasted comparison. Its invertibility is necessary and sufficient. Sufficiency follows by replacing $R'$ along $m$. Conversely if the image works use both comparisons to get inverse arrows with inverse equations by cancellation. The same proof applies to a square with $Rw$ and $\epsilon'$ in place of the image pair. At the enriched level the space of mates **with** the specified path is contractible. The map on incoming arrows under $m$ is the map of cones just calculated, by sliding $m$ past the indexing arrow and using its path. Under successive transfers the composite has the pasted path, hence is identified with the direct mate. More generally all parenthesizations with those leg data compare coherently by the same contractible fibers. At the class level we assert uniqueness of the class only.

For a change of target by a single functor $a:C\to D$ inside the cosmos, keep $u$ fixed. The criterion instead uses every $h:X\to D$ and the pasted cone $a((\epsilon p)R\alpha)$ at $b$. This is necessary and sufficient by section 1, with the same counit-mate proof. For example if $a$ has left adjoint $l$, transpose on both sides. The comparison becomes $P_{b,lh}$ by naturality of transposition and restriction of the unit along $q$, proving preservation at both levels. In quasicategories IV.1 reduces the criterion to preservation of the given limiting cones. This recovers the target-functor case of A5 without conflating it with a change of ambient cosmos.

Independent sufficient hypotheses for a change of cosmos include the following.

1. If both product constructions of section 2 exist with module outputs, apply $F$ to the source evaluation and transpose it to $FM\to M'$. Equivalence of this product comparison suffices since $F$ preserves representation and evaluation at identity. In fact for a represented source it is necessary by uniqueness of the target module extension whenever $F\epsilon$ works. The comparison uses products of the original hom displays before choosing $R$. In particular a functor preserving these slice adjunction values with evaluation passes this test.
2. A cosmological biequivalence preserves, reflects and creates solutions up to equivalence. This is E 10.3.8 on classes. For spaces, first take probes in the image. Both sides of $P$ compare by equivalences on homs and preservation of comma. Every probe is equivalent to one of these by essential surjectivity and local equivalence, transporting $b,h$ along equivalences. In detail, changing $X$ by an equivalence and the two arrows by invertible transformations gives equivalent comma domains by pullback invariance, and equivalent mapping spaces by composing with the equivalences. The universal arrows compare by the given transformations. This proves preservation and reflection. Lift a target $R'$ up to equivalence by local equivalence, then lift its transported counit on the fixed mapping space and reflect. Exactness likewise transfers by E 11.1.6, and strong exactness by lifting the outside modules up to equivalence (E 11.1.4), then comparing the cell spaces by I.1 and local equivalence on the pulled spans. An equivalence of intermediate objects transports spans by pullback along either endpoint equivalence. Their string totals compare by pullback invariance, so the test includes arbitrary target strings.
3. Suppose $l:B\to A$ is left adjoint to $u:A\to B$, with unit $\eta:1_B\to ul$ and counit $e:lu\to 1_A$. Put $R=Gl$ and $\epsilon=Ge:Glu\to G$. For $b:X\to B$ and $h:X\to C$, the cone assigned to $z:h\to Glb$ is

$$
(Ge p)(Gl\alpha)(zq)\simeq(G\lambda)(zq),\qquad \lambda=(e p)(l\alpha):lbq\to p .
$$

By I.3 transposition gives an equivalence over $X\times A$ from $J_b$ to $K_b=lb\downarrow 1_A$ under which the pullback of the universal arrow of $K_b$ is $\lambda$. Indeed on each probe with components $x,y$ this is the inverse transposition from arrows $bx\to uy$ to arrows $lbx\to y$. Identity insertion $i:X\to K_b$ corresponds to the entry $(1_X,lb,\eta b)$ in $J_b$ by the triangle at $l$. Keep the equivalence over both legs when pulling back transformations. Write $q',p'$ for the projections of $K_b$ and $\gamma:lbq'\to p'$ for its arrow.

On $K_b$ restrict a cone $w:hq'\to Gp'$ at $i$. Its proposed inverse sends $z$ to $(G\gamma)(zq')$. Restriction of this extension returns $z$ by degeneracy. For the other composite use the monotone minimum on the interval square. At time $s$ the entry $a:lb(x)\to y$ becomes

$$
v\longmapsto a(\mathrm{min}(s,v)).
$$

Its source stays $lb(x)$ and its target is $a(s)$. It goes from the identity at $lb(x)$ to $a$, fixing identity arrows throughout. Formally precompose the edge $\gamma$ of $K(K_b,A)$ with minimum and use the arrow cotensor and comma pullback. This gives $\kappa:iq'\to 1_{K_b}$ over $X$ with $p'\kappa=\gamma$. The naturality square of $w$ at $\kappa$ has constant source side and target side $G\gamma$. Its common diagonal gives $(G\gamma)(wiq')\simeq w$. This calculation with the variable simplex of the mapping space gives a homotopy of maps. Thus the inverse to restriction is exactly $P_{b,h}$ in the new coordinates, including the comparison to the paste with $Ge$. In particular at $b=u$ the identity arrow at $u$ transposes to $e$, recovering the prescribed counit.

All these operations restrict along $X'\to X$ by pulling back the comma and whiskering its arrow. In the reversed enrichment, for $u:A\to B$ left adjoint to $r:B\to A$ with unit $\nu:1_A\to ru$, the left extension is $Gr$ with cell $G\nu$. The comma $u\downarrow b$ becomes $1_A\downarrow rb$ with universal arrow $\gamma:p'\to rbq'$. Now maximum fixes the target and gives $1\to iq'$. The inverse to identity restriction sends $z:Grb\to h$ to $(zq')(G\gamma):Gp'\to hq'$. These enriched conclusions refine E 9.4.3. A cosmological functor preserves the adjunction data and hence the displayed solutions by the same proof on all target probes.

#### 4. A transfer without fullness

For **any** $t:S\to T$ in any cosmos, pullback from the slice at $T$ to the slice at $S$ preserves pointwise extensions at both levels. The functor is cosmological by E 1.3.4. No adjoint to this change of base is required.

Indeed in the slice at $T$ the comparison extends to every probe $X\to T$, without isofibration condition. To see this, factor its pair $(b,h):X\to B\times_T C$ as an equivalence $X\to Y$ followed by an isofibration. Then $Y\to T$ is an isofibration. Precomposition gives equivalences on the relative homs into $C$ by I.1, hence on the left mapping spaces. On the right the new comma at $X$ is the pullback of the one at $Y$ along the equivalence. Here commas are **relative**, formed from the vertical arrow cotensor. The projection to $Y$ is an isofibration. Thus the map of comma domains is an equivalence, giving the same result on the right mapping spaces. The comparison commutes by restriction of the universal arrow.

Now a target probe $X\to S$ gives exactly such a probe over $T$. Its relative homs into pulled objects are the corresponding relative homs over $T$ by the enriched pullback property. Its comma domain over $X$ is the very same pullback of the original comma span, since a vertical arrow in the pulled object retains the constant $S$ coordinate. The maps $P$ therefore agree. The argument also transfers bare chosen limits when expressed as pointwise extensions along the terminal map and transfers the duals. It only transfers bare extensions along general maps if the additional comparisons needed for the changed parameter hold. Iterated base changes agree via the unique enriched pullback isomorphisms preserving projections, so the proof is compatible with substitution. This is a statement about sliced cosmoi. No identification of arbitrary slices with categories of transport-preserving indexed diagrams has entered it.

### 3a III. Finality, restriction and reflection

#### 1. From module exactness to colimits

Use I, with the same tags. The following enhancement applies in every cosmos at the declared size. In testing a proposed composite of modules, bijections on components for all outputs and surrounding strings already give equivalences of the cell spaces in E 8.3.5. Indeed fix the outside objects $D,H$, strings and output $N$. For any working-small simplicial set $Z$, take the cotensor $N^Z$ and restrict its two endpoints along the constant functors $D\to D^Z,H\to H^Z$. This is still a module by cosmologicality of cotensor and restriction of modules. It is exactly the slice cotensor over $D\times H$ by the enriched pullback. Thus if a test is $a:P\to Q$ between Kan complexes, the new test is $a^Z$. Bijectivity on components at $Z=Q$ and injectivity at $Z=P$ give inverse homotopies for $a$. The converse is immediate, using restriction of the output to reduce arbitrary vertical sides to fixed sides. This proves the enhancement for all composites that exist, hence also for exact squares in II.3. It uses the full output quantifier. It gives no such argument for a fixed right extension with fixed output $G_*$. It also works for restriction of sections against all discrete cartesian fibrations, which are modules out of $1$.

For $u:A\to B$ finality in the sense of E 9.4.11 says that the pair of the terminal module $1\to A$ and $u_*$ has composite the terminal module $1\to B$ by the projection $q:E=B\downarrow u\to B$. Thus substitution of $q$ into any string induces equivalences of cell spaces. Without surrounding inputs, testing a discrete cartesian fibration $D\to B$ and then using generalized Yoneda gives

$$
K_B(B,D)\longrightarrow K_B(E,D)\longrightarrow K_B(A,D).
$$

The second arrow evaluates at $j$, so the composite is restriction. In particular the bare section test is necessary.

For $G:B\to C$ and $h:X\to C$, use the terminal module $X\to 1$ before the pair, with output the module of arrows $Gb\to hx$. The resulting comparison, after evaluation at identities, is

$$
\mathrm{Nat}_{X\times B}(G\pi_B,h\pi_X)\longrightarrow\mathrm{Nat}_{X\times A}(Gu\pi_A,h\pi_X).
$$

Indeed after substitution one has maps from $X\times E$ into this module. Over $X$ evaluate by I.2 for $1_X\times u$ in the slice at $X$, using the discrete cartesian fibration there given by the output over $X\times B$ (E 7.4.3). The relative incoming comma is $X\times E$. This identifies the displayed restriction with the cell test. These cocone tests need neither classification nor all the colimits of $C$.

By the dual of II.1 a colimit with apex $z:1\to C$ is tested by the comparison from $\mathrm{Nat}_X(z!,h)$ to the left side, for every $X,h$. We use the enriched version, or take components throughout for the usual pointwise notion. Therefore a given colimit restricts to one. Conversely given a colimit of $Gu$, lift its cocone at the given apex by the comparison at $X=1$. Its pullback to every $X$ restricts to the given pulled cocone, so the representing property follows by cancellation. If both exist, the map

$$
\mathrm{colim}_A Gu\longrightarrow\mathrm{colim}_B G
$$

is the transpose of the restricted cocone and is invertible. Even without finality, for this diagram with both colimits, invertibility of this map is equivalent to the displayed cocone tests by the same computation and Yoneda (already take $X=1$ for detection). The reverse variance uses initiality, incoming commas and limits.

#### 2. Exactly what the converse needs

For a fixed outside string on each side of a slot from $1$ to $B$ and fixed output module, form the functor of a span $Y\to B$ that reads the cell space with $Y$ inserted. Then finality is exactly that each of these functors takes $q$ to an equivalence. A useful reduction is available if these functors on $B$ and $E$ are represented, compatibly with $q$, by maps into discrete cartesian fibrations over $B$. In fact only values and this naturality are used. In that case the bare section tests suffice by the first display. One can derive this condition by peeling off each outside input at the far left or far right. For a module with legs $l,r$ on the left, pull the output back along $l$ times the identity, then take the dependent product along $r$ times the identity. The analogous right operation interchanges legs and factors. If these products exist with module outputs as in II.2, enriched adjunction identifies the cell functor before and after peeling. Induction gives the desired discrete cartesian fibration. In quasicategories E 12.3.2, 12.3.6 and its proof give these products on slice isofibrations in both orientations, using cartesianness of $r$ and cocartesianness of $l$. The intermediate probes are spans with isofibrational outside maps, or are replaced as in II.2. Thus the reduction is instantiated. Biequivalence transfers finality and all section tests, by II.3 and equivalence of slice homs with lifting of modules. This includes the cosmoi of E 1.3.10.

For a second, independent reduction suppose $q$ has a reflection $E\to W$ over $B$ into discrete cartesian fibrations, meaning it induces equivalences on mapping spaces into every such fibration. Then the bare test is equivalent to invertibility of $W\to B$. Indeed it is precisely precomposition with this augmentation on maps into all such fibrations, so test at $W$ and $B$. For any selected family the exact requirement is detection of terminality of $W$ by these tests. If the allowed $u$ include all discrete cartesian fibrations of the chosen size then **every** such object occurs as $W$. For $u:D\to B$ discrete cartesian, $K_B(E,N)\simeq K_B(D,N)$ by identity insertion for every discrete cartesian $N$. Inverting this equivalence for $N=D$ at identity supplies the reflection map, with its universal property by naturality. This proves necessity of uniform detection. Restricted cocone tests at $X=1$ use just the incoming modules with entries $Gb\to c$. If the indicated colimits exist they have exactly the force given by their joint detection, by section 1. For variable $X$ use the corresponding outside cell functors. Any section test realized already by an incoming module is recovered. No general family of all groupoids is part of the axioms.

For a comma criterion one further needs to compute this reflection and detect its terminality. For example suppose a family of parameter tests sees the pullbacks of $W$ as the groupoid reflections of the corresponding outgoing commas, compatibly with augmentation, and jointly detects terminality of these weights. Then contractibility of those reflections is equivalent to the bare section condition. This can be limited to the given weights. A further reflector on groupoids preserving the terminal object detects the same answer precisely if it reflects terminality there. Indeed mapping to its local objects tests the reflected object by adjunction and Yoneda. With arbitrary groupoids occurring, e.g. by $D\to 1$, reflection of terminality is necessary uniformly. A point-set test after zero truncation misses a nontrivial connected groupoid, for instance the one-object group of order two. This is a loss about arrows even for ordinary nerves.

#### 3. Derivation in the space case

Here is the explicit computation for $U$-small quasicategories in the $V$ cosmos. We use the space instance of S6 Comparison 1–5 and Applications 3, including right fibration classification and the normalized slice identification. In this paragraph vertex detection for space-valued diagrams is valid. The full mapping spaces, including ones into larger values, can be calculated after enlargement. By E F.4.9 discrete cartesian fibrations here are right fibrations. For small $u$ put

$$
W=\mathrm{colim}_{a\in A}y_B(ua),\qquad W(b)\simeq |b\downarrow u|.
$$

Indeed evaluation preserves this presheaf colimit. The left fibration of $a\mapsto\mathrm{Map}_B(b,ua)$ is the outgoing comma, whose total realizes to that colimit by testing maps into constant groupoids. For any presheaf $N$, maps from $W$ to $N$ are the limit over $A^{\mathrm{op}}$ of $N(ua)$ by evaluation at identities. This is exactly sections of the restricted right fibration, and the augmentation to the terminal presheaf acts by restriction, since its legs are the terminal maps. It gives the reflection of section 2 by the $j$ formula. Equivalences of presheaves are evaluated at vertices, giving the stated groupoid criterion. The same computation at the larger size shows sufficiency of small tests for arbitrary working-size right fibrations. For a map with arbitrary small simplicial source and quasicategory target use the raw outgoing slice criterion of HTT 4.1.3.1 as in S6. The general cosmos theorem only concerns objects and functors.

For the reverse implication from colimits it suffices to include the category of $U$-small spaces as a target in $V$ and the diagrams $\mathrm{Map}_B(b,-)$. Their comparisons compute $|b\downarrow u|\to |b\downarrow 1_B|$ by the same left total formula. The target contracts by identity insertion at $b$. These are the pointwise colimits of section 1 as well. For an ordinary colimit, testing at $X$ compares transformations into $h$ with transformations on $X\times B$. Currying to the functor quasicategory out of $B$ identifies this with applying the constant-diagram functor to $h$ and precomposing with the colimit cone. The equivalence follows from mapping out of a constant object into a varying diagram being the limit of the individual mapping spaces. Indeed a transformation is a section of the pulled outgoing representable left fibration, computed by that limit. Thus all the criteria agree. The sections, reflection and comma calculation in an internal topos instead use the generalized tests of S6, with the same maps. Identifying the full internal cosmos and its modules is a separate bridge obligation.

#### 4. Transfer

Every right adjoint $u$ is final in any cosmos and remains so under every cosmological functor. Indeed if $l$ is left adjoint, $u_*$ is equivalent to $l^*$ by I.3. The preceding terminal module is the left representation of $A\to 1$. These left representations compose strongly to the left representation of $B\to 1$ by E 8.4.9. The cell into this terminal module is forced over its endpoints, so this gives exactly the projection of section 1. The same argument applies to the image adjunction. Dually left adjoints are initial.

In general the exactness to carry is precisely the terminal square of section 1. Cosmological functors carry its defining cell, by preservation of the comma projection. They carry its universality under biequivalence or when the target outside tests reduce as in section 2 and the image passes its bare tests. For a useful independent condition in this latter case suppose the source reflection exists and its reflection map is preserved as such, with no need for preservation of a classifier. Terminality then transfers since equivalences do. Equivalently in the comma computation it suffices to carry the groupoidification comparisons on a detecting family covering the target tests, e.g. the generic one with its reindexings in S6. Reflection back uses conservativity on the augmentations. Once finality holds in both places the cocone restriction squares on image data commute by enriched composition. To identify the two actual colimit arrows one also needs the colimit cells preserved, tested by dual II. The image comparison and the new comparison then have the same restriction path up to the unique comparison in the contractible fiber of the colimit property. This last assertion is for enriched colimits. IV gives a failure of unconditional transfer.

### 3a IV. Realization, relative applications and sharpness

#### 1. A single eligible diagram

Take the cosmos of $V$-small quasicategories with categorical fibrations. Use the sizes of I and $U$-small $A,B$. The following specialization uses vertex detection, confined to quasicategories and their genuine change-of-model equivalents, and the strict isofibrational models of I. No section of a set of chosen limits indexed by vertices is an input. The external classical model theory behind E and S6 is retained.

The projection $q:B\downarrow u\to B$ is cartesian and $p$ is cocartesian by E 7.4.3. E 12.3.2 and the proof of 12.3.6 give precisely the product of II.2 as a module. To clarify its applicability, $q\times 1_C$ is cartesian, by the product of the gap adjunctions. Pulling back $G_*$ along $p$ gives a module from $E$ to $C$. Pushforward along the cartesian leg times identity preserves the module conditions by the argument of 12.3.6 (use the orientation with that leg on the first factor, equivalently take opposites and interchange the two factors). Thus the adjunction on slice isofibrations, not just existence on formal cells, is available. The simplicial product is computed by sections on simplex preimages, so stays $V$-small. No assertion that it stays $U$-small for a large target is needed.

The fiber at $(b,c)$ of the resulting $M$ is

$$
\mathrm{Nat}_{J_b}(\Delta c,Gp).
$$

This follows from product adjunction evaluated on the point probe by II.2. Equivalently it is immediate on the strict simplicial product by maps from simplices over that point. Over $b$ a proposed cone at $z$ gives a map from the incoming representable at $z$ into the right fibration $M_b$ by I.2. At $c$ it precomposes the cone by the arrow into $z$. To see this without identifying straightening conventions, transpose the map out of the representable by product evaluation. Over $J_b$ the resulting family on arrows into $z$ restricts at identity to the given cone. Precomposition is another such family and one-sided Yoneda over $J_b$ identifies them with their restrictions. Thus the map is an equivalence exactly for a limiting cone by E 12.2.14. By E 12.2.8 right representation of $M$ is equivalent to representation at every $b$. This proves existence for an individual $G$ exactly when $Gp$ admits each indicated limit. Necessity also follows by taking point probes in II.1. For an **existing cell**, passing at the vertices $b,c$ suffices, since the comparison $R_*\to M$ transposed from $d_\epsilon$ has exactly these maps on fibers, and 12.2.14 applies again. This proves the asserted comparison on arbitrary moving apices, not only vertices. It recovers the existence direction of E 12.3.9 for a target having all the required shapes and adds the calculation for the eligible part.

#### 2. Functoriality, the earlier constructions and transfer

For the optional comparison via the archived split presentations below, retain external choice for presentations and lifts, vertex detection and strict pullbacks along fibrations as in A5 Applications 4. The functorial assembly itself uses the tags of section 1.

Take the full subcategory $D$ of $[A,C]$ on eligible diagrams, and extend evaluation along $1_D\times u$. This is still at working size. At $(d,b)$ the comma is $(d\downarrow D)\times J_b$. Restriction to identity in the first factor preserves and detects the cone comparison. Indeed the projection to $J_b$ has that section, and the section followed after projection has a transformation to identity given by the displayed arrow from $d$, constant on the section up to the unit path. In the arrow model it is the minimum contraction with source fixed (at time $s$ restrict $t$ to $\mathrm{min}(s,t)$, starting at the identity at $d$). A cone on the section extends by projection and then the diagram action of this transformation. The two inverse homotopies follow by the unit and naturality on that transformation, since the apex is constant. Thus extension exists by section 1.

Curry the answer to $D\to[B,C]$. The restricted cone at each $d,b$ is limiting, and the leg at identity is the component of the curried counit by II.1. More generally pull back the evaluation problem to any $T\to D$. For $1_T\times u$ the same restriction to identity at $t$ gives exactly the old restricted cone at its image. By the existing-cell test the pulled solution is enriched pointwise. In particular for every $H:T\times B\to C$ the map of transformation spaces is composition with that family of counits after restriction. For an input arrow $a:d\to d'$ the resulting arrow of answers is the transpose of $a\epsilon_d$ by naturality of the curried counit. If every diagram qualifies, the unit at a competitor is the transpose of identity for its restriction. The counit equation gives one triangle and cancellation by transposition gives the other. The universal family comparison gives the adjunction on diagram categories, including noninvertible transformations. This proves functoriality without pointwise choice.

In the space case of 3b III the product on the hom display has sections of the same comma as its value. Under the complete nerve comparison retained in S6 Applications 3 and A5 Applications 4, its test on $(b,c)$ is the arrow fiber of the same functor category. Explicitly a section assigns an arrow from constant $c$ to $Gp$ with both ends fixed. Restriction to identity is evaluation at the same degenerate arrow. The map of section spaces induced by the given cell is precomposition into $Rb$ followed by $(\epsilon p)R\alpha$, by 3b III.3. Hence the eligible full subcategories correspond, and the transported 3b cell passes the existing-cell test of section 1. To compare the two answers on $D$, apply the mapping-space comparison of II.1 at the transported answer with its counit. The resulting arrow with its path is an equivalence by the reverse comparison, and lies in a contractible space of such pairs. This is also the A5 Kan 3 comparison since its transpose has the same identity restriction. The same argument after $T\to D$ compares the moving transformations, by precomposing the counit path. For a general topos 3b III.1–3 supply directly the two formulas of II.1 (moving apices and identity restriction) in internal notation. Presenting those mapping objects as the actual homs of an internal cosmos still belongs to 3c.

Here is an actual transfer to other cosmoi. Pull the quasicategory answer to the slice at an arbitrary quasicategory $S$ along $S\to 1$. The functor takes each object to its product over $S$ and preserves the cell by II.4, although it need not be locally full. For example over two discrete points transformations over the base are independent pairs. The resulting unpasted test is the relative comparison

$$
\mathrm{Nat}_{S\times B,S}(H,S\times R)\simeq\mathrm{Nat}_{S\times A,S}(H(1_S\times u),S\times G).
$$

Here the last subscript fixes the projection to $S$. Competitors need not be constant along $S$. For the whole eligible family use the solution along $1_D\times u$ and the parameter calculation above, allowing any $S\to D$. In the slice, the latter family is pointwise as well. For $X\to S$ its probe is $b:X\to B,h:X\to C$ together with the index $X\to S$. The relative comma is $b\downarrow u$, with $G$ evaluated at that index pulled along $q$. To verify its comparison take the probe $(X\to S,b)$ in the total extension along $1_S\times u$. The total comma adds an arrow out of the varying index to a new index. Identity insertion and the same minimum contraction over $X$ remove this arrow, with $hq$ fixed, exactly as above. The restricted paste is the relative one. Thus the comparison also recovers the ordinary parameter version of A5, with the specified counit and arbitrary substitutions.

#### 3. A varying index over a directed base

In the slice of quasicategories at the ordinary arrow $S$, take $B=S$ and let $A$ have two objects $a,b$ over zero and $d,e$ over one. The only nonidentity arrows are $a\to d,a\to e$ over the base arrow. Take $u$ the projection. Use ordinary nerves, and $C=S\times\mathcal D$ for any small ordinary category with binary products, for instance finite sets in a skeleton. The projections are categorical fibrations since ordinary isomorphisms in the base are identities and ordinary functor nerves lift inner horns. Put $G=(P,Q,L,N)$ with structure maps $f:P\to L,g:P\to N$. The answer over $S$ is

$$
P\times Q\longrightarrow L\times N,\qquad (f\pi_P,g\pi_P).
$$

The counit consists of the four projections, which are natural by this formula.

Indeed for every $X\to S$ the vertical comma with $u$ is $X\times_S A$. For an apex diagram $h:X\to\mathcal D$ all transformation spaces in the test are discrete. A functor into an ordinary nerve amounts to a functor on the homotopy category, as also for $X\times\Delta^n$ since its homotopy category is the product with $[n]$ by the mapping space product. Thus transformations are component maps satisfying exactly the edge equations. The legs on $X\times_S A$ pair uniquely to a component into the product at every vertex. On vertical edges the two component equations give naturality. For an edge crossing the base the equations at $a\to d,a\to e$ give precisely the two projections of the required naturality equation. There is no condition from $b$ on a crossing. Conversely projecting any natural transformation gives all these equations. This proves II.1 directly, even without the isofibration condition on $X$. Hence any change $S'\to S$ carries the relative product with its universal transformation by II.4. Restriction to either endpoint recovers the two distinct comma products. For example when $P,Q$ are two-element sets, $L=P,N=1$ and $f$ is identity the new transition forgets the $Q$ coordinate.

This theorem uses vertical arrows throughout. A5 Indexed 3 instead imposes limits on the **total** outgoing comma followed by transport and its preservation. These are different hypotheses. In that chapter's example with $A$ supported at the final point of $[1]$ and constant two-element chain target with value zero there, the total comma at zero forces zero. The vertical one would force the top element, incapable of mapping to zero. Thus II.4 makes no false assertion of arbitrary base-change stability for that total construction.

#### 4. Why the preservation test cannot be omitted

Take the countable poset $D$ on the nonnegative integers with each even number below its adjacent odd numbers and no other strict relations. Its nerve realizes to a ray, hence $D\to 1$ is both final and initial by III.3. The cotensor by its nerve is cosmological by E 1.3.4. But $[D,D]$ is the nerve of the monotone-map poset. Two comparable endomaps differ by at most one at each integer. A finite zigzag from a constant therefore has bounded image, excluding the identity. So the new indexing category is disconnected. This destroys both exactness tests by III.3.

For explicit failure of a right extension use $G$ constant on the two-element set in the ordinary category of finite sets and $u:D\to 1$. Its limit cone is the identity constant cone since $D$ is connected and nonempty. It is enriched pointwise by section 1. Its image has constant value the constant two-element diagram in $[D,\mathcal D]$, with $\mathcal D$ finite sets. At the constant singleton apex the restriction on maps produces the same choice on every component of $[D,D]$. Two different choices on the components of identity and a constant define a compatible family of legs outside the image (assign the first choice elsewhere). Thus even ordinary universality fails. This functor preserves the relevant comma objects. It preserves limits with a fixed external simplicial shape in the absolute lifting formulation of E 10.1.4. Here it changes the **object** serving as index. The same example shows why a preserved presentation of a comma does not imply preservation of its groupoid reflection.
