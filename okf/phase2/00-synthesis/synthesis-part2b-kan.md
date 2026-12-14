---
type: research-note
title: "Part IIb. Relative Kan extensions and base change (A5)"
---

[Phase II](../index.md) · [Unified paper](synthesis.md) · [Section index](index.md) · Prev ← [synthesis-part2a-cofinality](synthesis-part2a-cofinality.md) · Next → [synthesis-part2c-adjunction](synthesis-part2c-adjunction.md)

# Part IIb. Relative Kan extensions and base change (A5)

### A5 Kan. Relative right extensions from individual limits

#### 1. The base and the assertion

Phase I concrete assumptions throughout the construction, square theorem and directed-base calculations are **external choice absent, vertex detection absent, strict pullbacks absent**. All pullbacks, fibers, and spaces of solutions are derived. The final comparison with the split presentation is tagged separately. The proof is on paper. It uses ordinary background universe mathematics, without choice of witnesses from a family of inhabited types.

Take a Grothendieck $\infty$-topos $\mathcal E$ as in S6 §1, and fix $S\in\mathcal E$. Work in $\mathcal E_{/S}$ and its further slices. Categories are complete Segal objects, diagrams internal functors, cells internal natural transformations. A parameter change $T\to S$ restricts everything, including the target and the cone problem. Arrows of a category over this base are vertical, with their comparison over the base retained. Section problems use the category of sections of the pulled display. Fix small, large and bookkeeping universes $U\in V\in W$ at inaccessible heights, a small site and the associated enlargements. Take $S,A,B$ small, $u:A\to B$, and $C$ large and locally small, allowing small $C$. Write $\Omega$ for the large category of small groupoids in context. Contexts for tests are small, with all their further changes. For presheaves on large $C$ one may use the full presheaf construction one level up and restrict values to $\Omega$. Equivalently work throughout that calculation with $V$-groupoids and $V$-small $C$, enlarging bookkeeping again as needed. The weights and the displayed cone groupoids remain $U$-small by the formulas below. There is no downward resizing.

Put $D=[A,C]$, $L=[B,C]$ and $r=u^*:L\to D$. Write $J_b=b\downarrow u$ with projection $p_b$ to $A$. This is the pullback of the outgoing slice of $B$ in the slice of the topos at the context of $b$. For a diagram $G:A\to C$ require for every generalized $b$ that $Gp_b$ have a limit there. This means that locally there is a cone from $z$ for which composition

$$
\mathrm{Map}_C(c,z)\longrightarrow\mathrm{Map}_{[J_b,C]}(\Delta c,Gp_b)
$$

is an equivalence for variable $c$, including all further contexts. Local means after an effective epimorphic cover. No coherent family is supplied. A single ordinary external limit of the diagram of global objects does not give this hypothesis.

**Theorem.** This condition defines a full internal subcategory $i:M\to D$. There is a functor $R:M\to L$ and a counit $\epsilon:rR\to i$ such that the cone at $(G,b)$ with leg at $\alpha:b\to ua$ given by $\epsilon_{G,a}\circ RG(\alpha)$ is limiting. For every $H:B\to C$ the map

$$
\mathrm{Map}_L(H,RG)\longrightarrow\mathrm{Map}_D(rH,G),\qquad h\longmapsto\epsilon_G\circ rh
$$

is an equivalence, jointly in $H,G$. It remains universal on diagrams of any allowed common shape and after parameter change. A proposed cell has this pointwise property exactly when its comparison in §3 is invertible. On that domain, the space of solutions with counit is contractible. If all diagrams qualify, $r\dashv R$. A bare universal cell is pointwise if the diagram qualifies, by uniqueness. The theorem does not infer eligibility from the bare property.

#### 2. A calculation with groupoids

We use Martini's internal Yoneda and straightening theorems and the dual of Martini–Wolf 6.3.5 **only on the complete groupoid target** here. Indeed the class of all small shapes contains all the required comma indices and $\Omega$ admits small limits by their 4.4.4. Thus $u^*:[B,\Omega]\to[A,\Omega]$ has a right adjoint $Q$. The entire adjunction restricts to each slice by restriction of the unit, counit and hom equivalence, since the internal diagram and mapping objects commute with this restriction. Write $W_b(a)=\mathrm{Map}_B(b,ua)$ and $Y_b=\mathrm{Map}_B(b,-)$. For $N:A\to\Omega$ calculate

$$
QN(b)\simeq\mathrm{Map}(Y_b,QN)\simeq\mathrm{Map}(W_b,N)\simeq\lim_{J_b}Np_b .
$$

The first map takes a value to its action on arrows from $b$. The second restricts and applies the counit. For the last, a map of left fibrations out of $J_b$ is a section of the pullback of the target to $J_b$. Sections compute the limit, as in S6 §1. Thus evaluation at $\alpha$ applies the arrow action and then the counit. In particular evaluation at $1_{ua}$ gives the counit itself. This derives the formula for the designated map independently of any pointwise formula for the adjoint.

Postcomposition with $Q$ on any functor category is right adjoint to postcomposition with $u^*$ there. Whisker the unit and counit and their triangles, or use the inverse maps given by the two transpositions. This works also after currying the variables. It is important here that the adjunction used at this step is total. We have not required $C$ to admit any class of limits.

#### 3. Descent to the actual target

Let $y:C\to P(C)$ denote Yoneda. Apply §2 with parameter $c$ contravariant to $N_c(a)=\mathrm{Map}_C(c,Ga)$. Currying yields $K_G:B\to P(C)$ with

$$
K_G(b)(c)=\mathrm{Map}_{[A,\Omega]}(W_b,N_c)\simeq\mathrm{Map}_{[J_b,C]}(\Delta c,Gp_b).
$$

For the last identification, the left fibration of arrows from $c$ pulled to $J_b$ has sections precisely those transformations, by the defining arrow pullback. All equivalences are natural. For $H:B\to C$ there is a natural equivalence

$$
\mathrm{Map}_{[B,P(C)]}(yH,K_G)\simeq\mathrm{Map}_{[A,P(C)]}(yHu,yG)\simeq\mathrm{Map}_D(Hu,G).
$$

The second uses full faithfulness on powers. The inverse sends $e:Hu\to G$ to $\Phi_e$. At $b,c$ it acts by the cone of $e$ composed with the test arrow $c\to Hb$. Indeed for the transpose on the left, evaluate on $\alpha$ using §2. Naturality moves the component at $b$ along $\alpha$ and the transpose equation identifies the resulting composite at $ua$ with $y(e_a)$. This is an identity of maps with the entire arrow variable present, so also of sections, including on all simplices. Consequently $\Phi_e$ is an equivalence precisely when the proposed cones are limiting, by generalized evaluation. A representation $yz\simeq K_G(b)$ itself gives a cone by evaluation on $1_z$ and its action on all $c$ is composition with that cone.

Here are details of the full restriction used for descent. In a complete Segal object a fully faithful functor is monic on objects in the topos sense. Paths of objects are equivalences by completeness and full faithfulness identifies those equivalences, including inverse data. Thus the diagonal on objects is invertible. In each degree the source is recovered by restricting all vertices to this subobject, by the arrow pullback and Segal. This also holds on forming diagram objects. Factorization through such a restriction is therefore a property with contractible witnesses when true. Descent for the object mono gives factorization from local factorization. For diagrams one tests the generic object of the domain with its context, then uses the degreewise description.

Apply this to $[B,y]$ and pull it back along $G\mapsto K_G$. The object condition just proved is precisely §1. More explicitly it is the dependent product along the projection from $D_0\times B_0$ of the pullback of the object mono along evaluation. If a larger universe was used, testing at small contexts still detects this subobject by the small site generators, which generate the enlarged sheaf category under enlarged colimits. Subobjects of a $V$-small object stay $V$-small, as is seen by the small subobject classifier on the site. Thus $M$ is full and at most large. If $C$ is small so are $D,L,M$. Mapping objects used in the cone computation are small by smallness of $J_b,A$ and local smallness, including for $C=\Omega$. Commas use finite limits per degree and a countable simplicial index. Enlarged groupoid calculations agree on these small values by the section formula or Martini–Wolf 4.4.7.

The pullback provides $R$ and an equivalence $yR\simeq K_i$ with contractible choice including that comparison. Transpose it in the diagram category with parameter $M$ to get $\epsilon$ with its identifying path. For any $h$ of §1 its image under the asserted map corresponds to $\Phi_\epsilon\circ yh$ by naturality. This proves universality, and the same computation after taking powers proves it for varying diagrams. Contractibility follows by the same pullback and transposition, or by taking the homotopy preimage of one counit under the other comparison. Comparing both ways gives inverse maps by the same equivalence on composites. Only the data with their specified comparisons have this uniqueness.

#### 4. Substitution and specifications

Restriction to a slice preserves internal powers, mapping objects, arrow pullbacks, full restrictions and the universal comparison. For powers in the topos slice this follows by testing the exponential against objects over the new base and using the pullback adjunction. For internal categories use the same calculation on simplicial tests and the full inclusion of complete Segal objects. For the object condition use base change for the dependent product, obtained by testing against a variable object and composing the two pullback adjunctions. Equivalently use the unchanged quantifier over all further contexts in §1. Thus restriction gives the entire new eligible domain and solution up to canonical equivalence. In particular this statement includes new local diagrams.

Coherence here and below can be computed without repeatedly choosing inverses to component maps. For a variable problem, keep the full groupoid of pairs of solution and identifying comparison over each input. Pullback and composition act on the equations defining the comparisons. The resulting diagram of groupoids of lifts is objectwise equivalent to the terminal diagram by §3, so its limit is contractible. For transformations use the natural equivalence of mapping objects before taking fibers. This gives lifts of coherent diagrams of specified images, including their paths, since limits preserve equivalences. This reasoning compares choices compatible with the given images. It asserts no contractibility for unrestricted endomorphisms or independently prescribed higher boundaries. In particular there is no conversion rule equating fresh choices.

The remaining chapters of A5 give a test for varying $u$, the moving cone assertion, two interpretations over directed bases, and the comparison with Phase I.

### A5 Squares. Which squares preserve the extension?

#### 1. A specified diagram

Use Kan §§1–4, with the same sizes and all three Phase I concrete tags absent. Give $u':A'\to B'$, $v:A'\to A$, $w:B'\to B$ and a cell $\theta:wu'\to uv$. In particular $\theta$ need not be invertible. At $x$ in $B'$ there is a functor

$$
k_x:J'_x=x\downarrow u'\longrightarrow J_{wx}=wx\downarrow u,\qquad (d,t)\longmapsto(vd,\theta_d\circ wt).
$$

The arrow comes from whiskering and pasting the tautological transformation, so the formula defines the functor including simplices and a comparison $p k_x\simeq vp'$. Here $p,p'$ denote the corresponding comma projections. All tests below are after arbitrary context change.

Suppose $G$ qualifies along $u$. For $R=R_uG$ paste

$$
Rw u'\longrightarrow Ru v\longrightarrow Gv
$$

by $R\theta$ and $\epsilon v$. The cone at $x$ is the restriction along $k_x$ of the cone at $wx$. Indeed its leg on $t$ is $\epsilon_{vd}\circ R\theta_d\circ Rwt$. Functoriality gives the identifying triangle with the composite defining $k_x$, with all variables free. Thus the paste is pointwise precisely when for all $x,c$ restriction

$$
\mathrm{Map}_{[J_{wx},C]}(\Delta c,Gp)\longrightarrow\mathrm{Map}_{[J'_x,C]}(\Delta c,Gvp')
$$

is invertible. Sufficiency follows by composition with the old representing equivalence, necessity by cancellation. This already proves existence on the primed side when the test passes.

If $Gv$ qualifies, transpose the paste under its universal comparison. This defines the mate $m:Rw\to R_{u'}(Gv)$ with its path $\epsilon'\circ mu'\simeq(\epsilon v)\circ R\theta$. The map on $\mathrm{Map}_C(c,-)$ at $x$ is the displayed restriction under the two representations. To check it, move $m$ past $t$ by naturality and apply its path at $d$. Thus the mate is invertible exactly under the test, by Yoneda and generalized evaluation. The test concerns the actual cone. Mere equivalence of apex objects is insufficient. If only a bare universal cell is supplied on the primed side, transposition still defines the mate. Its invertibility then says the paste is universal by the same mapping comparison. No pointwise necessity follows from this argument in that case.

#### 2. All diagrams, and why the converse works

Fix $x$, put $J=J_{wx}$, $I=J'_x$, $r=vp'$, $k=k_x$ and $W=W_{wx}$. Form in $[A,\Omega]$

$$
P=\mathrm{colim}_{d\in I^{\mathrm{op}}}\mathrm{Map}_A(rd,-),\qquad \lambda:P\to W.
$$

At $d$ the leg of $\lambda$ is the element of $W(rd)$ specified by $kd$. Coherence is equivalently the lift $k$ to the left fibration of $W$. By pointwise colimits and Yoneda,

$$
\mathrm{Map}(P,N)\simeq\lim_I Nr,\qquad \mathrm{Map}(W,N)\simeq\lim_J Np.
$$

Precomposition with $\lambda$ is restriction along $k$. Evaluation at $1_{rd}$ gives the value of the section on $kd$, including its transport on arrows. These comparisons also identify $P$ with $\mathrm{Lan}_v W'_x$ by applying the section calculation to $Nv$, and $\lambda$ with the transpose of the action of $w,\theta$. This is the composite of weights computed by a colimit, without assuming composition in a virtual equipment.

For $a\in A$ and $\alpha\in W(a)$ there is a natural equivalence

$$
\mathrm{fib}_{\alpha}(\lambda(a))\simeq |k\downarrow(a,\alpha)|.
$$

Indeed $P(a)$ is the realization of the right fibration $D=I\times_A A_{/a}$, using opposite total for the colimit and invariance of realization under opposite. Its map to $W(a)$ takes $(d,h:rd\to a)$ to transport of $kd$ along $h$. The pullback of $D$ along the point $\alpha$ of this constant groupoid is $k\downarrow(a,\alpha)$. To see this, an arrow in $J$ out of $kd$ over $h$ has contractible total choices and final value the transported element. Prescribing the endpoint adds the path to $\alpha$. This works on diagram tests too. For a test shape $Z$, $[Z,J]\to[Z,A]$ is a left fibration, by the initial endpoint lifting property with parameters. Over the constant target $a$ its fiber is maps from $Z$ to $W(a)$. Thus the same endpoint calculation is the pullback on mapping spaces from $Z$. Finally realization commutes with pulling back to $\alpha$ by universality of colimits. This proves the formula even when groupoids have nontrivial loops.

Consequently the following conditions, quantified over $x$ and contexts, are equivalent.

1. Every $\lambda$ is invertible.
2. Every $k_x$ is initial for limits.
3. Restriction gives equivalences of cone tests for arbitrary diagrams on the target comma and all locally small targets.
4. The pointwise right mate is invertible for all diagrams from $A$ into $\Omega$.
5. For every locally small target and diagram from $A$, eligibility along $u$ implies primed eligibility and invertibility of the mate.

Indeed the fiber formula and S6 §§2, 5 give 1 through 3, and §1 gives 3 implies 5 implies 4. For 4 take apex the terminal groupoid, using that both extensions exist. The two mapping formulas give $\mathrm{Map}(\lambda,N)$ invertible for all $N:A\to\Omega$, hence 1. It suffices even to take $N=P,W$ in the context of each $x$. Surjectivity on components for $P$ gives a left inverse, and injectivity for $W$ makes it a right inverse. These variable tests need not descend to single global diagrams. Alternatively 4 can be tested for **one** diagram $A\to [A,\Omega]^{\mathrm{op}}$, the covariant representables regarded oppositely. Its limits are colimits in $[A,\Omega]$. On $J$ the colimit over $J^{\mathrm{op}}$ is $W$ by the two mapping formulas with $k=1$, and on $I$ it is $P$. The mate in the opposite category is $\lambda$.

Thus testing pullbacks from $A$ really recovers the arbitrary comma test under the stated detection hypotheses. The proof uses the left fibration $J\to A$ essentially. For a restricted class of eligible inputs with both extensions, the exact assertion is orthogonality of $\lambda$ to $N=\mathrm{Map}_C(c,G-)$ for all admitted $G,c$. Recovery is valid whenever these tests jointly detect the weight maps in question, for example when they include the two variable tests above up to retract (equivalences are closed under retracts). Constant terminal inputs alone always pass, including the failed square in Applications. No universe of all diagrams inside $U$ is presumed. In the uniform case arbitrary comma limits on either side determine existence on the other for the corresponding restricted diagram, by S6. Globally this reflects eligibility only on the $wx$ tested unless there is additional coverage.

#### 3. Pasting and higher compatibility

In a second square on the primed side write $v',w',\theta'$ for the analogous data. The composite cell is $(\theta v')\circ(w\theta')$. The functor on commas is $k_{w'x''}\circ k'_{x''}$ up to the associativity comparison, by evaluation on the tautological arrow. Restriction of cones composes. Where all three extensions exist the composite mate is $m'\circ(mw')$, with $m'$ taken at $Gv$. Indeed follow with the last counit. The path of $m'$ and naturality of $m$ on $\theta'$ reduce the result to the path of $m$ followed by whiskering, giving the composite paste. Transposition proves the comparison. Identity squares give identity by the unit law.

For pasting along the other axis let $t:B\to D$ and $t':B'\to D'$ with cell $\psi:zt'\to tw$ for $z:D'\to D$. Iterated pointwise extensions, when defined, compute the pointwise extension along $tu$ with counit the successive counits. For the mapping property compose the two universal comparisons. For pointwiseness apply $\mathrm{Map}_C(c,-)$ for each $c$. Each step becomes the groupoid right adjoint of Kan §2 with its counit, by the specified cone formula and uniqueness. Their composite is right adjoint to composite restriction, as is seen by composing the two hom equivalences, hence has the same counit comparison as the groupoid calculation for $tu$. At $d$ this is exactly the cone of the successive counits, by Kan §2. Testing all $c$ proves the assertion. The total mate for $(t\theta)\circ(\psi u')$ is the mate for $\psi$ at $R_uG$ followed by $R_{t'}$ applied to the mate for $\theta$ wherever the indicated partial functors apply. Whisker with $t'u'$ and compose the two primed counits. Naturality of the outer counit moves the second mate past it. Substitution of the two mate paths leaves first the action on $\psi u'$, then the outer counit at $wu'$, then the action on $\theta$ and the inner counit. Naturality of the outer counit on $\theta$ gives precisely the claimed paste. In particular uniform exactness is closed under both pastings by testing groupoids, where intermediate existence is automatic.

These identities use natural maps of spaces. For a whole coherent diagram of cells use the diagram of the pasted images and lift through the equivalence of mapping objects, as in Kan §4. The image coherences are supplied by composition and whiskering in the functor categories, with the original square coherences retained. For instance all bracketings on a composable string come from the same spine, whose space of extensions to a simplex is contractible by Segal. The lift argument applies also to families of such strings with fixed coherent images. It includes naturality in $G$, modifications of the square and substitution of parameters. It imposes no equality of independently fixed coherence data. A target functor $F:C\to E$ has the analogous mate $FR_uG\to R_u(FG)$ from $F\epsilon$. The same leg calculation shows it invertible exactly when $F$ preserves these particular limit cones, assuming the right side pointwise. If preservation holds it also gives existence. Compatibility with square mates follows by transposing both composites, which give the image of the same paste.

#### 4. Commas and moving apices

For $f:X\to B$ take $A'=f\downarrow u$, $u'=q$ projection to $X$, $v=p$ projection to $A$, $w=f$ and $\theta$ tautological. At $x$ the comparison $k$ sends $(h:x\to y,s:fy\to ua)$ to $(a,s\circ fh)$. Insert $1_x$ to get $d$ in the reverse direction. Then $kd\simeq 1$ and there is a transformation $dk\to 1$ over $A$ given by $h$ and the composition triangle. These are maps on whole diagrams. Form the triangle by Segal in the power indexed by $x\downarrow q$, then take the square from its diagonal to $s$ with final side identity. Its restriction to the insertion agrees with the unit triangle up to the contractible comparison over the spine. Restricted cones on any diagram via $A$ therefore have inverse restriction along $d$. Whiskering the transformation supplies the homotopy because both the constant source and the projected target are unchanged along it. This holds in particular for all the groupoid tests of §2, proving initiality of $k$ and exactness.

Now allow a small directed test $T$ (enlarge first for a larger test) with $G:T\to M$, $b:T\to B$, $c:T\to C$. Set $J_T=b\downarrow u$ with projections $q,p$. The moving cone map is

$$
\mathrm{Map}_{[T,C]}(c,RG(b))\longrightarrow\mathrm{Map}_{[J_T,C]}(cq,G(q)(p)).
$$

Here the right target at $(t,a,\alpha)$ is $G(t)(a)$. For fixed $G$ this is exactly the universal comparison for the comma paste. When $G$ moves, an extra argument is needed since $G(q)$ varies.

Apply Kan to $1_T\times u:T\times A\to T\times B$ and the uncurried $G$. The uncurried family $RG$ with its counit is pointwise. At $(t,y)$ the comma is $T_{t/}\times J_y$. Restriction to $1_t$ computes limits along the first factor for arbitrary diagrams. Indeed the inclusion has right adjoint projection since $1_t$ is initial, so the incoming commas have terminal objects, and S6 applies. On restriction the cone is the given limiting cone. Paste with the graph $(1_T,b)$. In this larger comma an object is $(t,h:t\to t',a,\alpha:b(t)\to ua)$. Inclusion of $J_T$ uses $h=1_t$. It has right adjoint dropping $h,t'$ with counit the arrow using $h$ and unit identity. Explicitly maps from an inserted object require a map on $J_T$ and a factorization of the new $h$ after the identity along that map's $T$ coordinate. The required other side of the square and its filling form a contractible space by composition. This works in all contexts, proving the adjunction. Thus inclusion is initial, again by terminal objects in incoming commas. Restriction of the pasted cone comparison along this inclusion gives the displayed map, even for varying $c$. Indeed the comparison before restriction is on transformations with source pulled from $T$. The source can vary, so we need a direct argument for this restriction.

Write $j$ for inclusion, $l$ for dropping, $D$ for the larger target and $H$ for the pulled source. We have $Hjl\simeq H$ with the action on $jl\to 1$ invertible. An inverse to restriction sends $a:Hj\to Dj$ to $H\simeq Hjl\to Djl\to D$. Restricting this formula gives $a$ by the unit and triangle. In the reverse direction naturality of a transformation on the counit gives the homotopy to identity on the whole mapping space. This proves the moving claim. For any supplied family of legs on $J_T$ with apex $z:T\to C$ it yields a unique comparison up to contractible choice from $z$ to $RG(b)$ carrying the universal legs to those legs. If the family is pointwise limiting, evaluation gives equivalences, hence the comparison is invertible. In particular the cone is terminal in the category of such cones, since its incoming mapping spaces are exactly the fibers just proved contractible.

#### 5. Dual

Apply the theorems to the opposite categories, reversing transformations and leaving the topos base unchanged. With $\theta:uv\to wu'$ and incoming indices $u\downarrow wx$, the functor sends $(d,t:u'd\to x)$ to $(vd,wt\circ\theta_d)$. The left mate goes from $\mathrm{Lan}_{u'}(Gv)$ to $(\mathrm{Lan}_uG)w$. The criterion uses restriction of cocones, and the uniform test is finality of this functor, with the groupoid detection statement obtained directly with $\Omega^{\mathrm{op}}$ by opposition. All pasting and existence claims reverse accordingly.

### A5 Indexed. Two calculations over a directed base

#### 1. Indexed diagrams

Use small $\infty$-categories $S$, $I=S^{\mathrm{op}}$. Work first in the presheaf topos on $S$. The universe conventions and all three absent tags of Kan apply. An internal category is an $I$-diagram of categories, since the Segal and completeness limits are computed objectwise. Use the cartesian fibration convention over $S$. A map is coherent, preserving cartesian transport. For $e:i\to j$ in $I$ denote the transition by $A_e$ etc. Objects of $[A,C]$ at $i$ are coherent maps on $i\downarrow I$ between the pulled diagrams. Indeed maps out of the representable at $i$ times $A$ assign a map on each copy indexed by $i\to j$, coherently on further arrows. Equivalently the slice over the representable consists of families over these arrows, by taking fibers of the presheaf maps to the representable and inversely summing the fibers. Use the same calculation with each ordinal parameter to obtain the diagram category. In particular an object at $i$ need not be an arbitrary functor $A_i\to C_i$.

For $b\in B_i$ the **vertical** comma in that context is the entire diagram

$$
J_f=(B_f b\downarrow u_j),\qquad f:i\to j .
$$

The values are ordinary commas inside the fibers. The arrows are transition functors $J_f\to J_{ef}$ induced by $A_e,B_e$ and naturality of $u$. Testing the internal cone problem only at $1_i$ would discard the rest of this diagram.

Here is an exact calculation, including the compatibility needed to use separate ordinary limits. Let $K=i\downarrow I$, $D_f=G_jp_f$ on $J_f$. Write $\mathrm{Tw}^+(K)$ for the twisted arrows with morphisms extending an arrow on both ends, so $f\to g$ maps to $f'\to g'$ by $f'\to f$, $g\to g'$ and the comparison. Denote the target vertex in $I$ of $f$ by $t(f)$. For $z\in C_i$ the space of indexed legs with this apex is

$$
L_i(z)=\lim_{(f\to g)\in\mathrm{Tw}^+(K)}\mathrm{Map}_{[J_f,C_{t(g)}]}(\Delta C_g z,D_g J_{fg}).
$$

Here $C_g$ as a functor means transport from $i$ and $J_{fg}$ is the transition. Structure maps restrict in the first argument of the index and transport in the second.

For proof, the category of coherent maps between diagrams $X,Y$ on $K$ is the limit of $[X_f,Y_g]$ on these twisted arrows. Test by an arbitrary category $P$. Mapping into this limit gives the end of the spaces of functors $P\times X_f\to Y_g$, exactly the mapping space between $P\times X$ and $Y$ by the natural transformation end formula (Gepner–Haugseng–Nikolaus 5.1, with their twisted arrows opposed). Testing with ordinal $P$ also identifies this with the previous internal description. Mapping spaces between fixed points in a limit of categories are limits of the corresponding mapping spaces by the endpoint pullback. This proves the formula. The apex category of coherent objects is $\lim_K C_{t(f)}\simeq C_i$ by initiality of $1_i$. Consequently $L_i$ uses exactly the indicated apex.

**Exact test.** For each $i,b$, a cone with apex $z$ and legs $l\in L_i(z)$ must induce for every $h:i\to j$ and $c\in C_j$

$$
\mathrm{Map}_{C_j}(c,C_h z)\longrightarrow L_j(c)
$$

an equivalence, using the restricted legs and $B_h b$ in the definition on the right. This condition is necessary and sufficient for Kan §1. Indeed the representables and their arrows test equivalence of presheaves in the slice, so this is precisely the internal comparison. For existence it suffices to solve at these representable stages. The subobject of representability in Kan §3 is then full on every stage, so descent supplies all other contexts.

If the answer is to recover the separate fiberwise cones everywhere, additionally require that each identity component of these restrictions be an ordinary limiting cone. There is a useful exact version **before** a coherent cone is given. In the preceding twisted diagram replace each space by the category of cones on $D_gJ_{fg}$ with arbitrary apex in $C_{t(g)}$. Use the same transport and restriction. Its limit is the category of indexed cones. Indeed the apex diagram has limit $C_i$ by the end formula with $X=1$, and the category of arrows from diagonal to diagram is the corresponding pullback of arrow categories, which commutes with limits. Take the core of that limit and require ordinary limiting components on all identity indices. This is a pullback of spaces along the projections to the identity indices, with the full subspaces of ordinary limit cones. It tests assembly, including all higher compatibility. In that pullback require the displayed comparisons. Nonemptiness for each $i,b$ is equivalent to a pointwise indexed solution which also computes all the ordinary fiber answers, by the exact test and Kan §3. An equivalence of objects on overlaps omitting the legs is insufficient. Even the existence of a compatible system does not by this argument imply the comparison on the ends.

#### 2. When the ordinary limits assemble automatically

Suppose the separate ordinary limits exist. For every transition $e:i\to j$ and $b\in B_i$ require both of the following.

* $C_e$ carries the cone for $b$ to a limiting cone on $C_eG_ip_b$ on the **old** index.
* The cone for $B_e b$ restricted along $b\downarrow u_i\to B_e b\downarrow u_j$ is limiting on that same diagram.

The second requirement is exactly Squares §1 for the transition square with target $C_j$ and input $G_j$. Initiality is a uniform sufficient and, for the unrestricted groupoid tests of Squares §2, necessary condition for that part. If the first condition holds, the second is necessary for recovery of all fiberwise cones, by compatibility of legs. Conversely given the second, the first is necessary for that recovery. Without either assumption use §1.

To prove sufficiency, on the twisted diagram of cone categories in §1 take the full spaces of limiting cones at **all** indices. Each is contractible. Indeed at $f\to g$ restrict the limit at $g$, which is limiting by the second test. Transitions preserve this property. Restriction further into the source gives another restriction of the same limit. For transport further out of $g$, first identify the cone with the image of the limit at $f$ by the first test and uniqueness. Its transport is again such an image for the composite. This verifies the restriction of the diagram on all arrows, hence on all simplices by fullness. Its limit is contractible. This constructs the compatible legs and apex. At each later stage apply the end formula. At every mixed index the map from maps of apices to legs is an equivalence by construction. Taking the limit gives the required comparison since the apex diagram computes maps in the category of coherent objects. This proves the exact test with all changes of parameters. Both hypotheses survive arbitrary reindexing of $I$ along functors. The resulting cone systems therefore remain solutions there. For a general indexed solution arbitrary change of indexing category must be checked by §1 on the new cones. It is different from restriction to an object of the presheaf topos.

In a groupoidal base all transitions are equivalences. Both conditions then hold, giving precisely assembly from ordinary fiberwise existence. For directed bases take $I=[1]$, $B=1$, $A_0$ empty, $A_1=1$, $C$ constant the chain $0<1$, $G_1=0$. Ordinary limits are $1,0$ and cannot be a coherent apex because transition in $C$ is identity. In fact the indexed answer is constant $0$. At the first stage the nonempty index at the later stage requires a map to $0$ and nothing else, and the second stage gives the same test. This also shows failure upon arbitrary reindexing to the first stage. Independently, let $A$ be constantly empty and take the same two fibers of $C$ with transition constant $0$. The second condition is automatic but no coherent pair of ordinary terminal objects exists. An indexed terminal object would have to be terminal at the second stage and lie in the image of that transition, which is impossible.

Compatibility of the chosen ordinary cones can itself hold while the end test fails. Keep $A_0$ empty and $A_1=B_0=B_1=1$. Take $C_0=1$, $C_1$ finite sets, transition selecting a two-element set $D$, and $G_1=D$. The unique apex at stage zero and the identity cone of $D$ at stage one are compatible, since the old index is empty. Yet at stage zero the space of maps of apices from the unique object to itself is a point and the space of legs is the discrete set of all four maps $D\to D$. In the end formula only the identity index of stage one contributes a nonterminal space, with all mixed restrictions landing in points. Thus no indexed limit exists. This is why the exact test retains comparison on mixed data.

#### 3. Arbitrary functors over a category

Now let $p:A\to S$, $q:B\to S$ be arbitrary small categories over $S$ and $u:A\to B$ over $S$. Let $C\to S$ be cartesian with locally small fibers and small or large as in Kan. Use all functors over $S$ and transformations over the identity, retaining the specified base comparisons. Unlike §1 these diagrams need not preserve cartesian edges. For $G:A\to C$ over $S$ and $b$ over $s$ the appropriate index and diagram are

$$
J_b=b\downarrow u,\qquad D_b(a,\alpha)=(q\alpha)^*Ga\in C_s .
$$

This comma is in the **total** categories. Restricting $\alpha$ to project to an identity is generally wrong. An arrow in the index acts by the arrow of $G$ factored through cartesian transport and the triangle of base arrows. A cone is a system of legs over $q\alpha$ with fixed apex over $s$, equivalently vertical legs on $D_b$. A relative pointwise cone here means a limit of $D_b$ preserved by pullback along every $\beta:t\to s$. This stronger requirement is the variable-apex mapping test over base arrows. Indeed a map over $\beta$ into the apex factors through its cartesian pullback, and legs over $(q\alpha)\beta$ factor in the same way. The resulting comparison for all apices in $C_t$ is exactly the limit test there. The factorizations are coherent by the cartesian universal property, or by the following explicit construction.

**Theorem.** If each $D_b$ admits such a limit then there is a coherent relative pointwise $R$ with counit $Ru\to G$ over $S$, universal for transformations over $S$, also on the full category of eligible $G$. The cone of any proposed cell is tested by these same transported diagrams. The necessary and sufficient square criterion of Squares §1 uses $D_{wx}$ and its restrictions, tested also after all $\beta^*$ for pointwiseness. If both pointwise extensions exist, invertibility of the mate is detected already at identities.

**Proof.** Replace $A$ by the free cartesian fibration $A^+$ on $p$, with fiber $s\downarrow p$ and transition precomposition, and similarly for $B$. By Gepner–Haugseng–Nikolaus 4.5 the identity insertion induces an equivalence from cartesian maps $A^+\to C$ to all maps $A\to C$ over $S$. It gives the entire diagram categories. Indeed apply the mapping-space equivalence to $P\times A$ for each ordinal $P$. Its free completion is $P\times A^+$ and the cartesian edges have equivalence in $P$ and cartesian second component, as follows from the product mapping test. Thus the condition is precisely cartesian preservation for each parameter. This proves the claim on complete nerves. The inverse sends $(a,\gamma:s\to pa)$ to $\gamma^*Ga$, forced by the cartesian arrow to the identity insertion. Use cartesian straightening to read these as the coherent diagrams of §1. This also constructs the indicated action on $D_b$.

At $(b,\beta:t\to qb)$ the vertical comma of $u^+$ projects equivalently to $b\downarrow u$. The forgotten data at $\alpha$ are an arrow $\gamma:t\to pa$ and a triangle identifying it with $(q\alpha)\beta$. The space of completions is contractible on all diagram tests by composition in the power of $S$ with fixed initial object $t$ in the source of the triangle. In detail a diagram in the undercategory is a diagram with a natural arrow from constant $t$. Giving the remaining arrow from that constant and the triangle is exactly factoring the two-edge spine through the simplex, with long edge free. This proves equivalence by testing all powers. Under this projection the diagram is $\beta^*D_b$ and transitions of comma indices are equivalences. The two tests of §2 now reduce to the stated preservation for all $\beta$ and their composites. Hence the indexed theorem constructs the answer and restriction to identities gives the required universal property, including the partial functor by applying the natural equivalence of diagram categories to the full eligible domain. Conversely the vertical calculation on the free diagrams recovers exactly the transported tests for a proposed cell.

For a square over $S$ with vertical cell, free completion produces the square of §1. At $(x,\beta)$ the restriction functor is $k_x$ on the total commas by the triangle calculation. Transposition restricts to the same counit equation. This proves the square assertions, since equivalence of transformations over $S$ is detected by the components, by the arrow pullback and pointwise evaluation. Uniform exactness over all such targets is again equivalent to initiality of $k_x$. Sufficiency follows by S6 applied also to the transported diagrams. Necessity follows using the constant fibration of groupoids with all maps $A\to\Omega$, so Squares §2 applies in spaces.

For a change $S'\to S$, pulling a cartesian edge back gives the same transport at the new base arrow. The old cone restricts along the comparison of total commas of the pulled indices with the old ones. At each new object test that restriction on $D_b$ transported along every new base arrow into its base. This is necessary and sufficient by the theorem. In particular initiality of those comma comparisons suffices. Under arbitrary changes of additional topos parameters in Kan §4 the whole problem instead reindexes. Opposition gives the over-base left theorem with cocartesian target over $S$ by first working over $S^{\mathrm{op}}$.

For a small illustration take $B=S=[1]$, $q=1$, $A$ the final endpoint, $C$ any cartesian family and $G$ an object there. At the first endpoint the required value is its cartesian pullback, as the total index is a point and all transports preserve this limit. The strictly vertical index there is empty. Even for the constant two-element chain with $G=0$, using the vertical index would return $1$, and there is no leg $1\to 0$. Changing base to the first endpoint alone really does give the empty problem. This explains both the role of the base and the restriction on substitution.

### A5 Applications. Varying products, obstructions and the archived comparison

#### 1. A noninvertible square over a varying base

Use Indexed §§1–2 for $I=[1]$. All three Phase I concrete tags are absent. Take finite sets $E_0=\{a,b,c\}$ and $E_1=E_0\cup\{d\}$, discrete $A_i=E_i$, $B_i$ the poset of subsets of $E_i$ under inclusion, and $u_i(e)=E_i-\{e\}$. Transition includes labels and adjoins $d$ to subsets. These functors commute. Use $C_0=\mathcal S_U$ and $C_1=[\Delta^1,\mathcal S_U]$ with transition the constant arrow. Thus both the indices and the receiving family change nontrivially. The latter is locally small in the indexed sense. Indeed maps on each representable and its restrictions are small spaces and give a small presheaf there.

Choose arbitrary small spaces $X_a,X_b,X_c$ at stage zero. Send old labels to their identity arrows and the new label to an arbitrary arrow $Y\to Z$ at stage one, for instance the fold from two points to one. Write $G_i(e)$ for these entries. The vertical comma at $X\subseteq E_i$ is the discrete set of labels outside $X$. Thus

$$
R_i(X)=\prod_{e\notin X}G_i(e).
$$

Inclusions act by projections. The projection at the complement of $e$ gives the counit. Products of arrows are pointwise by the product universal property on squares, so constant arrow preserves these products. The old missing labels are exactly those missing after transition. Both conditions of Indexed §2 follow. At stage one on the empty subset the answer is the product of the three identity arrows with $Y\to Z$, which need not be invertible.

Here is a square with actual restrictions on the available factorizations. Let $F_i=E_i\times\{0,1\}$, $\pi:F_i\to E_i$ projection. Take $B'_i$ the subsets of $F_i$, $w_i$ direct image. In $A'_i$ put pairs $(e,L)$ with $L\subseteq F_i$ missing both copies of $e$ and satisfying

$$
(h,0)\in L\quad\Rightarrow\quad(h,1)\in L .
$$

Use inclusion for fixed $e$ and no arrows between different labels. Put $u'(e,L)=L$, $v(e,L)=e$. Transitions adjoin both copies of $d$ to subsets, preserving the label in $A'$. The comparisons $\pi L\subseteq E_i-\{e\}$ are natural, often strict, and commute with transition. This is neither a pullback nor the full comma square. For example a singleton of the form $(h,0)$ with $h\ne e$ supplies a comma object omitted from $A'_i$.

At $X'\subseteq F_i$ the functor $k$ maps the posets of admissible $L$ containing $X'$ to their labels outside $\pi X'$. Each such poset has terminal object the full complement of both copies of its label. Thus all incoming comma realizations are points. The same calculation after every transition proves internal initiality. Indeed the generalized incoming test can be checked on representables, and at each further representable the comma and its realization evaluate objectwise. By Squares §2 the mate is invertible uniformly. Concretely the primed product repeats one leg on all admissible supersets for that label. Its cone space from any apex is the product of the original factors' mapping spaces since each label poset has contractible realization and the entry there is constant. Restriction is the diagonal family of those maps. In particular the mate at the empty subset preserves the whole possibly noninvertible arrow computed above. This example derives exactness and compatibility without assuming either in the input.

#### 2. Boundaries of the assertion

For $B=[1]$, $u$ the inclusion of $1$ and $w$ that of $0$, the derived pullback is empty since there is no equivalence between those objects. Take $C=[1]$, $G=0$. Both old indices are points. The new index is empty. The mate at the unique test is $0\to 1$, which fails the map test from $1$. On $G=1$ the same square passes. This separates diagram exactness from uniform exactness.

Even a universal property on all diagrams of competitors need not force pointwiseness without eligibility. Use instead $u$ the inclusion of $0$ in $[1]$ and target the discrete category with two objects. Restriction is an equivalence since the only arrows are identities. Its inverse is right adjoint, also under powers, yet the comma at $1$ is empty and the target has no terminal object. Thus a bare representability assertion cannot replace the comparison of cones.

For a positive pullback case in spaces take $A'=B'\times_B A$. At $(a,\alpha:wx\to ua)$ the incoming comma asks for $t:x\to y$, $a'$ over $wy$, $h:a'\to a$ and $uh\circ wt\simeq\alpha$. We prove two sufficient conditions by contracting this category.

If $u$ is **cartesian**, replace each such factorization by $(t,(uh)^*a,h_{\mathrm{cart}})$ where the base arrow is the given $uh$. There is a map from the original factorization to this one over $1_y$. Moreover the chosen pullback along $\alpha$ at $x$ maps to the replacement over $t$ by the cartesian property. These give a contraction. More explicitly project to factorizations $(t,\rho:wy\to ua,\rho\circ wt\simeq\alpha)$. The section by cartesian lifts is right adjoint since a map to such a lift is determined by the projected map and its triangle, with contractible remaining choices. This follows also in powers by straightening, where cartesian lifts evaluate pointwise. The projected category has initial object $(1_x,\alpha)$ by the undercategory unit law. Its realization, and hence that of the original, is contractible.

If $w$ is **cocartesian**, project instead to $(a',h:a'\to a,\tau:wx\to ua',uh\circ\tau\simeq\alpha)$ forgetting the lift of $\tau$. The section using cocartesian lifting from $x$ is left adjoint by the dual mapping test. The projected category has terminal object $(a,1,\alpha)$. This again gives contractibility. In both cases the square comes with the pullback identification, not an arbitrary new endomorphism of its composite. Thus these hypotheses imply the sharp uniform criterion. They are not required by that criterion.

#### 3. Recovering the specified Phase I cell

Take spaces and a small space of parameters $S$. Categories in its slice are families with invertible transition, by the fiber description of spaces over $S$ applied degreewise. Hence Indexed §2 removes any extra compatibility premise on individual limits. In particular for the closed small comparison take $S=1$. Write $E=B\downarrow u$ using identity on $B$, with projections $q,p$, tautological arrow $\alpha$ and $j:A\to E$ insertion at identities. For a proposed $H$ the space of legs $Hq\to Gp$ restricts equivalently to that of $Hu\to G$. Indeed $pj=1$ and $1_E\to jp$ acts by $\alpha$ on $q$ and identity on $p$. Whisker by that transformation to obtain the homotopy from a leg to the extension of its restriction. The extension sends $e$ to $(ep)\circ H\alpha$ and the unit gives the other homotopy. All operations allow a diagram parameter. This recovers the identity leg and the entire comparison with the paste for supplied legs, not only its components.

The groupoid formula of Kan §2 is mapping out of the restricted covariant representable of Phase I Assembly. At $1_{ua}$ it gives exactly the component of the counit. Kan §3 therefore compares the same cone on competing apices. Squares §4 gives the terminal family with both variables free and the further comma paste. For the comparison with Assembly on the eligible subcategory, take the homotopy preimage of our counit under its universal comparison with our functor as competitor. This gives an equivalence with a path on counits, by applying the two comparisons to the two composites. No comparison of independently chosen classifiers is used. If $u$ is fully faithful on arrows out of $a$, then $W_{ua}$ is the covariant representable at $a$ by action of $u$. Evaluating on $1_a$ identifies the comparison with postcomposition by the counit component at $a$. Thus that component is invertible. The action calculation also gives the preservation mate of Integrated §8 by Squares §3.

For small quasicategories the arrow pullback is the coslice diagonal test with the cone just described. The comparison to the cylinder definition retains Phase I Comparison. Its essential additional step is to compare the relative join with the cylinder by a categorical equivalence relative to the two ends. A path of cells at fixed ends preserves the cone test. For the literal cylinder, factor the comparison as a trivial cofibration followed by a trivial fibration. Lift the given map to the target along the former. Its restriction to the zero fiber and the correspondence itself compare by equivalences to the join data via the latter, so invariance of the full-inclusion test gives the cylinder witness. Conversely the cylinder test on this replacement returns the join test. This use is confined to the scope proved there.

#### 4. Retained concrete comparison

Only here retain **external choice** for presentations and generic lifts, **vertex detection** for the split fibrations and **strict pullbacks** for endpoint and relative row formulas. Do not transfer these tags to the general construction. At small level $i<h$ use the archived complete Segal presentations. The joint left product in Comma §§1–3 has at fixed $b,c$ the sections of the arrow family on $J_b$. The action there is composition by $(ep)\circ H\alpha$, checked on the whole comma by the identity restriction of §3. Thus the cone test and the counit normalization agree. To pass to rows use Export §§1–3. Both fixed-end objects for the test apex are complete left objects over a point, so their columns compare to degree zero. Row equivalence detects that comparison. The power comparison restricts trivially on the required endpoint fibers by the endpoint lifting test, giving also the converse by lifting the cone with prescribed ends. Therefore the eligible row is precisely the full pullback along the diagram comparison, including the empty index case.

For any allowed row parameter, lift the competitor and the eligible input along the two trivial power comparisons. Compare the two hom fibers by the same fixed-end argument. Evaluation carries the chosen triangle to a composition triangle up to the relative comparison, so the induced bottom map is composition with the projected counit. This gives the same universal map. Taking the preimage as in §3 on the full eligible row gives the comparison there even before choosing an inverse on objects. A square with a specified presentation likewise restricts to the same mate because its counit equation transports to the defining one and the space of transposes with that identification is contractible. The extra enlargements and external quantifiers of Integrated §9 remain in force. No new strict stability or translation of arbitrary syntax follows.
