---
type: research-note
title: "3a II. Constructing and transporting the universal cell"
---

[Phase II](../index.md) · [General infinity-cosmos export and transfer (3a)](index.md) · Next → [cosmos-finality](cosmos-finality.md)

# 3a II. Constructing and transporting the universal cell

## 1. The two levels of the theorem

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

## 2. Existence and the counit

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

## 3. Exact squares and preservation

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

## 4. A transfer without fullness

For **any** $t:S\to T$ in any cosmos, pullback from the slice at $T$ to the slice at $S$ preserves pointwise extensions at both levels. The functor is cosmological by E 1.3.4. No adjoint to this change of base is required.

Indeed in the slice at $T$ the comparison extends to every probe $X\to T$, without isofibration condition. To see this, factor its pair $(b,h):X\to B\times_T C$ as an equivalence $X\to Y$ followed by an isofibration. Then $Y\to T$ is an isofibration. Precomposition gives equivalences on the relative homs into $C$ by I.1, hence on the left mapping spaces. On the right the new comma at $X$ is the pullback of the one at $Y$ along the equivalence. Here commas are **relative**, formed from the vertical arrow cotensor. The projection to $Y$ is an isofibration. Thus the map of comma domains is an equivalence, giving the same result on the right mapping spaces. The comparison commutes by restriction of the universal arrow.

Now a target probe $X\to S$ gives exactly such a probe over $T$. Its relative homs into pulled objects are the corresponding relative homs over $T$ by the enriched pullback property. Its comma domain over $X$ is the very same pullback of the original comma span, since a vertical arrow in the pulled object retains the constant $S$ coordinate. The maps $P$ therefore agree. The argument also transfers bare chosen limits when expressed as pointwise extensions along the terminal map and transfers the duals. It only transfers bare extensions along general maps if the additional comparisons needed for the changed parameter hold. Iterated base changes agree via the unique enriched pullback isomorphisms preserving projections, so the proof is compatible with substitution. This is a statement about sliced cosmoi. No identification of arbitrary slices with categories of transport-preserving indexed diagrams has entered it.
