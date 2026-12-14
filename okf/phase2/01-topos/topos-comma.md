---
type: research-note
title: "III. Internal comma products and the pointwise counit"
---

[Phase II](../index.md) · [Internal infinity-topos semantics (3b)](index.md) · Next → [topos-evidence](topos-evidence.md)

# III. Internal comma products and the pointwise counit

All three Phase I concrete assumptions are absent. Use the flat slice of I and its ordinary simplicial objects. Fix small categories $A,B,C$ and $u:A\to B$. We use the next level for presheaves and outer bookkeeping as in I.1. One may raise all bounds together. Ordinary parameter objects are arbitrary at an allowed working level. In particular they need not be complete Segal. All functor and arrow objects below use II.1.

## 1. Two restrictions

Write $E$ for the pullback of $B^I$ along $u$ at the final vertex, with $q:E\to B$ at the initial vertex, $p:E\to A$ and tautological $\alpha:q\to up$. Let $j:A\to E$ insert the identity. This is the arrow model of the comma. For a fixed generalized $b$ the pullback $J_b$ is the outgoing slice at $b$ restricted along $u$, hence a left fibration over $A$. In calculations with an extra ordinary factor $X$ write $p,q,j$ also for their products with $X$.

**Product lemma.** For any jointly positive $L$ over $X\times A$, the ambient display

$$
N=\Pi_q p^*L
$$

is jointly positive over $X\times B$. For any jointly positive $P$ over $X\times B$ there is a natural equivalence

$$
\mathrm{Map}_{X\times B}(P,N)\simeq\mathrm{Map}_{X\times A}(u^*P,L)
$$

given by transposition and restriction at $j$. Here maps are slice mapping spaces and $u^*$ includes the identity on $X$. Both claims commute with change of $X$.

**Proof of positivity.** By the interval test take $Z\times I\to X\times B$ with components $x(z,t),b(z,t)$. Let $V$ be its pullback of the comma domain and $V_0$ the initial part with inclusion $i$. Elements denote maps in arbitrary parameters. Thus an entry of $V$ includes $a$ and $\alpha:b(z,t)\to ua$. A lift to $N$ is a map from $V$ to $L$ over $(x(z,t),a)$. There is a deformation from $ir$ to identity on $V$ for a retraction $r:V\to V_0$. At time $s$ change $t$ to $\mathrm{min}(s,t)$ and precompose $\alpha$ with

$$
b(z,\mathrm{min}(s,t))\longrightarrow b(z,t).
$$

This arrow itself is obtained with interval coordinate $v$ by evaluating $b$ at $\mathrm{min}(\mathrm{max}(s,v),t)$. For the composition use the inverse spine restriction with the two given edges. On $s=1$ and on $t=0$ the first edge is constant. Use the degenerate triangle there. To justify this simultaneous prescription, the space of fillings over the whole parameter is contractible, and so is the space over the union of these two faces by the same power test. The degeneracies agree on their intersection. The homotopy fiber of restriction over this datum is therefore contractible. This gives the deformation including its comparison to the constant one on $V_0$. The $a$ coordinate stays fixed.

Given a lift on $V_0$, compose with $r$, then lift the projected deformation in $X\times A$ forward through $L$ from this datum. Initial evaluation is an equivalence on such lifts. Read the final end. Restricting to $V_0$ compares with the constant lift. Conversely a lift on $V$ composed with the deformation is a lift from the same start, so final evaluation recovers it up to path. These inverses are on spaces, since one inverts the initial comparison over the space of input data. This proves the interval test for $N$.

**Proof of the map formula.** After transposition it remains to restrict maps $q^*P\to p^*L$ over $X\times E$ to $j$. There is a transformation from identity on $E$ to $jp$ over $A$, constant on $j$, obtained by replacing $\alpha(v)$ by $\alpha(\mathrm{max}(s,v))$ at time $s$. Transport in $P$ along its projection gives $q^*P\to p^*u^*P$ over $X\times E$. Compose with the pullback of the given map on $j$. Restriction gives the original map since transport over an identity compares with identity. For a map on all of $E$, evaluate it along the lifted deformation in $P$. Its image in $L$ is a lift over a constant base interval with the original map as start. Compare this with the constant lift by initial evaluation. The final comparison gives the other inverse homotopy on the whole mapping space. The forward operation is canonical. Pulling back along a new parameter preserves evaluation by I.2, and preserves $j$ and restriction. This proves the asserted naturality including for the inverse with its comparisons.

In particular for $X=1$ and small $L$ this constructs the right extension of its groupoid diagram. Indeed by II.2 interval maps of codes are maps of displays. The map formula tested with additional flat parameters gives the natural mapping groupoid equivalence into the classified result. Applying the construction to the evaluation family with $X=[A,\Omega]$ gives its functorial dependence. At $b$ its value is sections over $J_b$, and its counit reads the section at the identity. Consequently it identifies, with this counit, with the right adjoint in A5 Kan 2. The formula over a general $X$ is stronger than just identifying individual values.

## 2. Limits as a proposition of eligibility

Put $D=[A,C]$ and $K=[B,C]$. For $F:T\to D$ let $X=T\times C^{\mathrm{op}}$ and apply section 1 to the pullback of $L_C$ at $(c,F(t,a))$. Denote the result by $N_F$ and its classifying transpose by $k_F:T\times B\to P(C)$. Smallness follows by the product bound. The joining uses ordinal restriction, the comma uses an interval power and pullbacks, and $q$ has small fibers on small tests even when the parameter is large. Classification of $N_F$ uses one larger level. Construction at identity on $D$ gives all $k_F$ by restriction.

For flat generalized $t,b,c$, $k_F(t,b)(c)$ is the groupoid of sections on $J_b$ of the outgoing family from $c$ at $F(t,p-)$. By II.1-2 this is precisely the mapping groupoid

$$
\mathrm{Map}_{[J_b,C]}(\Delta c,F(t,p-)).
$$

Here $\Delta c$ denotes the constant diagram. Indeed a section in any further flat context is a map of the comma into the arrow object with both endpoint maps prescribed. The groupoid description follows also by MW 4.4.4. The presheaf action is precomposition by II.2 and the evaluation defining the product. It follows that $yz\simeq k_F(t,b)$ is equivalent data to a limiting cone from $z$. For clarity a map out of $yz$ gives the cone at identity by II.2. Its inverse construction sends an arrow into $z$ to that cone composed with the arrow, since the inverse to identity evaluation is transport. The map is invertible precisely when these maps are equivalences for all generalized $c$, by the endpoint comparison for the two classified families. This is also the ordinary type-theoretic cone test in the whole apex variable, by the moving calculation in section 3 below, applied to a single cone. No global-section limit suffices in place of this condition.

Define $M_0\to D_0$ by pulling the object mono of $y$ back along $(k_{1_D})_0$ and universally quantifying along $D_0\times B_0\to D_0$. It is a small subobject by I.1. Take the full restriction $i:M\to D$ of II.3. A diagram qualifies just when for every generalized $b$, locally in its flat context there exists a cone with the above universal property. In fact the mono at that pair is a proposition whose local inhabitants descend. Conversely its section gives the cone. This criterion includes arbitrary further changes of parameter. To state it internally one may take the image of the projection from pairs of apex and cone satisfying the equivalence predicate, then quantify over $b$. The calculation identifies this image with the mono just used. No coherent choice of cones occurs in the hypothesis. The full restriction calculation now gives

$$
R:M\to K,\qquad \beta:yR\simeq k_i
$$

with contractible space of pairs, writing uncurried diagrams on the right. In particular if $F:T\to D$ has all generalized objects eligible it factors through $M$ even for noncategorical $T$.

## 3. The specified cell and moving comparisons

For $H:T\to K$ the natural map from arrows $e:Hu\to F$ to transformations $yH\to k_F$ is an equivalence of spaces. In fact use full faithfulness of $[T\times A,y]$, then the arrow calculation of II.2 to express the result as maps $u^*P\to L$ with $P$ classified by $yH$ in the sense of section 1 and $L$ the display defining $N_F$. Apply the inverse map formula and II.2 again. Write $\Phi_e$ for the resulting transformation. On the whole comma the transpose acts by

$$
(c\to H(t,b))\longmapsto(c\to H(t,b)\to H(t,ua)\to F(t,a)).
$$

The middle action is $H(t,\alpha)$ and the last is $e(t,a)$. To check the formula as a map of displays, apply the joined-family action to the transformation $Hq\to Hup$ induced by $\alpha$, then to $ep$. Restriction along $j$ gives the action of $e$ with its unit path. By the map formula this identifies the entire transpose including its path, without detecting a transformation merely by its values. In particular $\Phi_{e\circ hu}$ identifies with $\Phi_e\circ yh$ by the same restriction and composition on codes.

Take the preimage of $\beta$ including its path to get $\epsilon:Ru\to i$ in uncurried notation, with $u$ acting on the shape coordinate. Thus the counit at $F$ is $R(F)u\to F$. For every ordinary parameter $T$, eligible $F$ there and competitor $H$, restriction of $\beta$ and the preceding computation identify

$$
h\longmapsto\epsilon_F\circ(hu)
$$

with postcomposition by $\beta_F$ after full Yoneda embedding. It is an equivalence. All such tests give equivalence of the ordinary hom displays in the joint context $K\times M$ by I.4. This proves universality also in diagram powers. The pair with pointwise counit is unique up to contractible choice since it corresponds to the representing pair. When $M=D$ it gives the right adjoint to restriction. The preimage construction identifies the actual counit of A5 Kan 3 under the identification of the groupoid extension of section 1. Both comparisons on transformations have inverse given by the same restriction at identity after transposition. This is stronger than having two right adjoints separately.

Here is the moving cone calculation, including the pointwise assertion just used. For $F:T\to D,b:T\to B,z:T\to C$ form $V=T\times_B E$ with projection $v$ to $T$. A transformation $\gamma:yz\to k_F(-,b)$ corresponds to a cone from $zv$ to the diagram $F(v,p)$ on $V$. In detail for every $Z\to T$ and $c:Z\to C$ there is a natural chain

$$
\mathrm{Map}_{[Z,P(C)]}(yc,k_F(-,b)|_Z)\simeq\mathrm{Map}_{[V_Z,P(C)]}(y(cv),yF(v,p))\simeq\mathrm{Map}_{[V_Z,C]}(cv,F(v,p)).
$$

Here $v$ also denotes its base change, and these are spaces of arrows in the powers. First identify transformations with maps of positive displays over $Z\times C^{\mathrm{op}}$ by II.2. The target display is the pulled product by I.2. Transpose, so the source becomes the pulled family for $yc$ on $V_Z\times C^{\mathrm{op}}$. Reapply II.2 and then full faithfulness of the power of $y$. This proves the chain. In particular no covariant map into $C^{\mathrm{op}}$ has been inferred from $c:Z\to C$.

Taking $c=z$ gives the cone of $\gamma$, and precomposition with $y(a)$ for $a:c\to z$ gives precisely composition with that cone. If $\gamma$ is invertible, the chain and full faithfulness identify the ordinary comparison

$$
M_C(c,z)\longrightarrow\Pi_v M_C(cv,F(v,p))
$$

as an equivalence in the joint apex context by I.4. Conversely if that comparison is an equivalence, restrict to each generalized flat parameter, then every flat apex. Section 2's identity evaluation gives invertibility of the corresponding map of presheaves. This detects invertibility of $\gamma$ also for ordinary $T$. Indeed such a transformation is a map of positive displays on $T\times C^{\mathrm{op}}$. Its degree zero map is invertible by the flat tests, hence the whole map is. An invertible display map corresponds to an invertible transformation since II.2 respects composition and identity. This proves the equivalence of the two limit predicates without assuming the conclusion of assembly. For $\beta$ the cone just calculated is $(\epsilon_F p)\circ R(F)(\alpha)$ by the transpose computation. The fibers of its cone comparison give contractible spaces of incoming cone arrows with the triangle homotopy, so it is terminal in the corresponding cone problem. Restriction at identity recovers the counit with the unit path.

Flat base change preserves the entire eligibility mono, by the product formula with new tests, and carries all transformations above by evaluation. Ordinary substitution pulls the same formulas back. The coherent comparison in I.4 applies since the restriction maps and equivalences were natural before taking fibers. This also identifies the mate for any functor of targets taking these limiting cones to limiting cones. Transpose the image counit into the target solution. Its cone action is the image cone by the just-proved formula, so it is invertible by the two universal properties. The proof asserts no preservation of limits by an arbitrary functor.

## 4. A sheaf calculation with monodromy

Take sheaves of spaces on the open sets of the circle, with small site and ordinary open-cover descent. Use the sheaf $L$ of local square roots of the circle coordinate, a sheaf of sets. It is two disjoint copies of the terminal sheaf locally on proper arcs, with interchange after one turn. There is no global section. Along the path $t\mapsto\mathrm{exp}(2\pi\mathrm{i}t)$ on the unit interval a continuous square root divided by $\mathrm{exp}(\pi\mathrm{i}t)$ takes values in the two signs and hence is constant. The endpoint values of the root would differ. Thus $L\to1$ is effective epic by the open cover but has no section. As another diagnostic, take the discrete internal category $1+L$. The inclusion of its first summand gives a map of constant simplicial objects invertible on global sections but not on an arc. Indeed the circle is connected and only the first summand has a global section. The site opens are a small detecting family by the reflected representable test.

Let $A$ be that discrete category and adjoin a new initial vertex $o$ to obtain $B$, with $u$ the inclusion. Explicitly a string is constant in $A$, constant at $o$, or has an initial string at $o$ followed by a nonempty constant string at one element of $A$. This defines the nerve by restriction, satisfies the spine test by concatenation and has only identity isomorphisms, hence is complete. The outgoing comma at $o$ is $A$ and at an old element it is terminal, in each slice. This follows by specifying the unique arrow out of $o$ or the unique identity at the given old element. The disjoint summands cover every test by pullback.

Take $C=\Omega_U$ of small sheaves in context, regarding it as small at $V$ for sections 1-3 and using a further level for their presheaves. Its values at small flat contexts are the small slice objects by II.2. On the distinguished old singleton take $F$ of value $L$. Over the other summand $L$ take the constant two-element family $2$. The diagram is given by classification of these two families. The cone from a variable small sheaf $Z$ at $o$ is a map to $L$ and a family of maps from $Z$ to $2$ indexed by $L$. In every slice this is represented by

$$
R(F)(o)=L\times 2^L .
$$

Indeed use the exponential adjunction and the disjoint coproduct to compute the cone space. All products are small. Over larger contexts the same universal test follows by restriction to small generators and descent for the mapping objects. At old objects take the original values with identity cones. Thus the general theorem assembles the solution. Its legs out of $o$ are the first projection and evaluation of the second factor at the given local root. On a trivializing arc the value consists of a sign and two bits. Interchanging the sign names on an overlap permutes the bit positions and interchanges the names of the first coordinate, so evaluation glues. There is no global element at $o$ by projection to $L$. Nevertheless the cone and diagram are global. For a map of inputs the action at $o$ is the product of its distinguished component and the dependent product of its other components, since those projections have exactly the transposed legs. In particular the noninvertible endomorphism setting all bits to zero acts by that same reset and retains the root. The counit at old objects identifies with identity. For every competing diagram the comparison restricts its transformation to the old components, with the component at $o$ recovered by the product of the pasted legs. The space of such recoveries with comparison is contractible by the slice product formula. This instantiates both assembly and the specified comparison in a sheaf topos without a selection principle.
