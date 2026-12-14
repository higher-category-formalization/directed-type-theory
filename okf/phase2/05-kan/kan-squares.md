---
type: research-note
title: "Which squares preserve the extension?"
---

[Phase II](../index.md) · [Relative Kan extensions and base change (A5)](index.md) · Next → [kan-indexed](kan-indexed.md)

# Which squares preserve the extension?

## 1. A specified diagram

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

## 2. All diagrams, and why the converse works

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

## 3. Pasting and higher compatibility

In a second square on the primed side write $v',w',\theta'$ for the analogous data. The composite cell is $(\theta v')\circ(w\theta')$. The functor on commas is $k_{w'x''}\circ k'_{x''}$ up to the associativity comparison, by evaluation on the tautological arrow. Restriction of cones composes. Where all three extensions exist the composite mate is $m'\circ(mw')$, with $m'$ taken at $Gv$. Indeed follow with the last counit. The path of $m'$ and naturality of $m$ on $\theta'$ reduce the result to the path of $m$ followed by whiskering, giving the composite paste. Transposition proves the comparison. Identity squares give identity by the unit law.

For pasting along the other axis let $t:B\to D$ and $t':B'\to D'$ with cell $\psi:zt'\to tw$ for $z:D'\to D$. Iterated pointwise extensions, when defined, compute the pointwise extension along $tu$ with counit the successive counits. For the mapping property compose the two universal comparisons. For pointwiseness apply $\mathrm{Map}_C(c,-)$ for each $c$. Each step becomes the groupoid right adjoint of Kan §2 with its counit, by the specified cone formula and uniqueness. Their composite is right adjoint to composite restriction, as is seen by composing the two hom equivalences, hence has the same counit comparison as the groupoid calculation for $tu$. At $d$ this is exactly the cone of the successive counits, by Kan §2. Testing all $c$ proves the assertion. The total mate for $(t\theta)\circ(\psi u')$ is the mate for $\psi$ at $R_uG$ followed by $R_{t'}$ applied to the mate for $\theta$ wherever the indicated partial functors apply. Whisker with $t'u'$ and compose the two primed counits. Naturality of the outer counit moves the second mate past it. Substitution of the two mate paths leaves first the action on $\psi u'$, then the outer counit at $wu'$, then the action on $\theta$ and the inner counit. Naturality of the outer counit on $\theta$ gives precisely the claimed paste. In particular uniform exactness is closed under both pastings by testing groupoids, where intermediate existence is automatic.

These identities use natural maps of spaces. For a whole coherent diagram of cells use the diagram of the pasted images and lift through the equivalence of mapping objects, as in Kan §4. The image coherences are supplied by composition and whiskering in the functor categories, with the original square coherences retained. For instance all bracketings on a composable string come from the same spine, whose space of extensions to a simplex is contractible by Segal. The lift argument applies also to families of such strings with fixed coherent images. It includes naturality in $G$, modifications of the square and substitution of parameters. It imposes no equality of independently fixed coherence data. A target functor $F:C\to E$ has the analogous mate $FR_uG\to R_u(FG)$ from $F\epsilon$. The same leg calculation shows it invertible exactly when $F$ preserves these particular limit cones, assuming the right side pointwise. If preservation holds it also gives existence. Compatibility with square mates follows by transposing both composites, which give the image of the same paste.

## 4. Commas and moving apices

For $f:X\to B$ take $A'=f\downarrow u$, $u'=q$ projection to $X$, $v=p$ projection to $A$, $w=f$ and $\theta$ tautological. At $x$ the comparison $k$ sends $(h:x\to y,s:fy\to ua)$ to $(a,s\circ fh)$. Insert $1_x$ to get $d$ in the reverse direction. Then $kd\simeq 1$ and there is a transformation $dk\to 1$ over $A$ given by $h$ and the composition triangle. These are maps on whole diagrams. Form the triangle by Segal in the power indexed by $x\downarrow q$, then take the square from its diagonal to $s$ with final side identity. Its restriction to the insertion agrees with the unit triangle up to the contractible comparison over the spine. Restricted cones on any diagram via $A$ therefore have inverse restriction along $d$. Whiskering the transformation supplies the homotopy because both the constant source and the projected target are unchanged along it. This holds in particular for all the groupoid tests of §2, proving initiality of $k$ and exactness.

Now allow a small directed test $T$ (enlarge first for a larger test) with $G:T\to M$, $b:T\to B$, $c:T\to C$. Set $J_T=b\downarrow u$ with projections $q,p$. The moving cone map is

$$
\mathrm{Map}_{[T,C]}(c,RG(b))\longrightarrow\mathrm{Map}_{[J_T,C]}(cq,G(q)(p)).
$$

Here the right target at $(t,a,\alpha)$ is $G(t)(a)$. For fixed $G$ this is exactly the universal comparison for the comma paste. When $G$ moves, an extra argument is needed since $G(q)$ varies.

Apply Kan to $1_T\times u:T\times A\to T\times B$ and the uncurried $G$. The uncurried family $RG$ with its counit is pointwise. At $(t,y)$ the comma is $T_{t/}\times J_y$. Restriction to $1_t$ computes limits along the first factor for arbitrary diagrams. Indeed the inclusion has right adjoint projection since $1_t$ is initial, so the incoming commas have terminal objects, and S6 applies. On restriction the cone is the given limiting cone. Paste with the graph $(1_T,b)$. In this larger comma an object is $(t,h:t\to t',a,\alpha:b(t)\to ua)$. Inclusion of $J_T$ uses $h=1_t$. It has right adjoint dropping $h,t'$ with counit the arrow using $h$ and unit identity. Explicitly maps from an inserted object require a map on $J_T$ and a factorization of the new $h$ after the identity along that map's $T$ coordinate. The required other side of the square and its filling form a contractible space by composition. This works in all contexts, proving the adjunction. Thus inclusion is initial, again by terminal objects in incoming commas. Restriction of the pasted cone comparison along this inclusion gives the displayed map, even for varying $c$. Indeed the comparison before restriction is on transformations with source pulled from $T$. The source can vary, so we need a direct argument for this restriction.

Write $j$ for inclusion, $l$ for dropping, $D$ for the larger target and $H$ for the pulled source. We have $Hjl\simeq H$ with the action on $jl\to 1$ invertible. An inverse to restriction sends $a:Hj\to Dj$ to $H\simeq Hjl\to Djl\to D$. Restricting this formula gives $a$ by the unit and triangle. In the reverse direction naturality of a transformation on the counit gives the homotopy to identity on the whole mapping space. This proves the moving claim. For any supplied family of legs on $J_T$ with apex $z:T\to C$ it yields a unique comparison up to contractible choice from $z$ to $RG(b)$ carrying the universal legs to those legs. If the family is pointwise limiting, evaluation gives equivalences, hence the comparison is invertible. In particular the cone is terminal in the category of such cones, since its incoming mapping spaces are exactly the fibers just proved contractible.

## 5. Dual

Apply the theorems to the opposite categories, reversing transformations and leaving the topos base unchanged. With $\theta:uv\to wu'$ and incoming indices $u\downarrow wx$, the functor sends $(d,t:u'd\to x)$ to $(vd,wt\circ\theta_d)$. The left mate goes from $\mathrm{Lan}_{u'}(Gv)$ to $(\mathrm{Lan}_uG)w$. The criterion uses restriction of cocones, and the uniform test is finality of this functor, with the groupoid detection statement obtained directly with $\Omega^{\mathrm{op}}$ by opposition. All pasting and existence claims reverse accordingly.
