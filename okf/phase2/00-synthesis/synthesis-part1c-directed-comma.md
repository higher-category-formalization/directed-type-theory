---
type: research-note
title: "Part Ic. Directed interpretation and internal comma products (3b II–III)"
---

[Phase II](../index.md) · [Unified paper](synthesis.md) · [Section index](index.md) · Prev ← [synthesis-part1b-locks](synthesis-part1b-locks.md) · Next → [synthesis-part2a-cofinality](synthesis-part2a-cofinality.md)

# Part Ic. Directed interpretation and internal comma products (3b II–III)

### 3b II. Directed interpretation and representation

The notation and three absence tags of the internal semantics theorem apply throughout. Fix a flat base $S$. Unmarked products of ordinary objects are in $E_S$. A flat object used there is constant. For a small slice use its small topos. On a large slice test the small-family statements by restriction along small absolute tests, with the size convention of I.1. In applications one may first raise the level of $S$.

#### 1. Where the categorical rules apply

Let $I=\Delta[1]$. The ordinary directed hom of a type in any ordinary slice is the fiber of its interval power over the pair of endpoints. The interval here is pulled from the ambient topos. Terms in a hom include the endpoint comparisons. Composition for a Segal type uses inverse restriction from the triangle to its spine with the two edges prescribed. Require the corresponding spine equivalences in every arity. For completeness also impose the separate-inverse test of M 3.2.1, collapsing edges $02,13$ in the tetrahedron and comparing maps from the resulting shape with maps from a point by constancy. Use equivalences of powers in the slice for these rules. This gives the unit and associativity paths by comparing degeneracies and triangles in a simplex over its spine, with coherent compositions recorded by the whole simplicial object. At fixed flat base these types are exactly complete Segal objects in $D_S$. Indeed degree zero of the power tests gives the usual tests in $D_S$. Conversely for any ordinary $Z$ the power $[Z,C]$ of a complete Segal object is complete Segal by M 3.2.11. Applying the usual tests there and transposing gives the power tests against $Z$. This also identifies the indexed interpretation on $T\to S$ with the category whose nerve has degrees $\mathrm{Map}_{D_S}(T,C_n)$, in the sense of M 3.5.1. Limits of these objects are ambient limits by the locality tests. Functors are maps, transformations are interval maps in a power. At flat objects the hom is constant on the mapping groupoid. Indeed an arrow in the power with both ends fixed is a diagram of arrows over constant ends. The outgoing slice is left over the target by M 4.2.7, so its further fiber at the target is constant by the initial comparisons of II.2. Degree zero is exactly the arrow fiber. The assertion is relative to the fixed ends. It does not make a moving hom family constant.

For $q:Y\to X$ and $i:A\to X$ the section and extension objects over a flat base can equivalently be formed by

$$
[Y]^X_{\mathrm{sec}}=[X,Y]\times_{[X,X]}1,\qquad H=[Y]^X_{\mathrm{sec}}\times_{[A,Y]\times_{[A,X]}1}1 .
$$

The points specify identity, $i$ and the prescribed lift respectively. Mapping out and taking fibers proves agreement with I.2 including paths. If $X,Y$ are complete Segal, all these objects are complete Segal, even for arbitrary $A$. This proof works in a further flat slice with $X,Y$ varying there. Marking on fixed parameter edges restricts a section category to the full subcategory on passing objects, by S4 Moving 3 and II.3. All-edge marking can impose additional conditions on arrows, so categorical formation then requires a separate test. For example in the ordinal triangle mark just identities and the two short edges. On sections over a point the all-edge test retains those edges but omits their composite. For general products over *directed* bases even complete totals need not suffice. In spaces take $X=[1]\to[2]$ selecting the long edge and $Y=X\times 2$ with two discrete values. In $\Pi_XY$ over the triangle a lift of the whole triangle assigns one constant value to the long edge. A lift of its spine assigns independent values to the two endpoints since the pulled spine consists of two vertices. These pullbacks are computed degreewise on sets. Hence this product fails the Segal test. In general the exact relative test for a product to satisfy a power restriction is equivalence on sections after pulling the test and its subshape back through the abstracted domain. This follows by mapping into the product with arbitrary parameter and transposing. II.2 and III give positive rules beyond constant domains.

Flat codes for small internal categories can be formed without a category-valued universe axiom. Take $H\mathcal U$ for the ordinary universe with $H$ degree zero. Maps from $T$ into it classify small simplicial objects over $cT$ by $c\dashv H$. Restrict by the proposition of equivalence for each spine and completeness comparison in the flat slice on the universal object. These countably many conditions are stable under restriction by I.2. Their intersection gives the desired subobject and decoding. Maps between two such objects are classified in flat context by degree zero of the ordinary power. Thus generic small triples of categories and a functor exist at the next level. These codes record equivalences as paths. We do not use a directed classifier of arbitrary category-valued cartesian families here.

#### 2. Covariance and dependent evaluation

For $p:Y\to X$ define positivity by equivalence of

$$
Y^I\longrightarrow X^I\times_X Y
$$

using the initial end. Negativity uses the final end. Over an ordinary context $\Gamma$ one can use this definition in its slice, fixing $\Gamma$ during the interval. This relative test is stable under arbitrary substitution by I.2. It differs from the absolute test on the total projection. Over a constant flat parameter the two agree since its interval power is itself, by $|-|\dashv c$ and contraction of each ordinal times the interval. Equivalently compute the interval power of a constant by degreewise mapping from prisms.

Absolutely, by M 4.1.3 the condition says exactly that for every $n$ the comparison

$$
Y_n\longrightarrow X_n\times_{X_0}Y_0
$$

is invertible, using the first vertex, or last in the negative case. Thus left and right displays over categories have categorical totals by M 4.1.5 and duality. A map between displays of the same sign over a fixed base is an equivalence exactly when the degree-zero map is one, by these pullbacks. This is a deduction for these maps. General maps require I.4. For a product over $X\to\Gamma$ of a display positive relative to $\Gamma$ the resulting section type is discrete in that direction, meaning that its initial evaluation from the interval power is invertible. Indeed the lifts of an interval of sections with given start are lifts over the domain held fixed with that start. Transpose and use the relative test. In a flat slice such a type is constant by the endpoint comparisons over the terminal object.

The absolute tests are local for arbitrary colimit presentations of the base by the cancellation in I.4, degreewise universal colimits and descent. Apply I.3 to the full subgroupoids of passing families, giving monic inclusions $\mathcal S^+,\mathcal S^-\to\mathcal U$ and the pulled universal displays. Relative positivity over a varying ordinary $\Gamma$ can always be classified as an ordinary code subject to the relative equivalence proposition on the family in question. More explicitly for a fixed domain $X\to\Gamma$, classify families on $X$ in context by the product over $X$ of the ordinary universe, then restrict over that product by the relative test on its tautological family, universally quantifying the base arrows of $X$ held over the parameter. The slice test and quantification commute with substitution. This last classifier represents *families on the given domain*. It imposes no joint covariance in the free parameter.

Recall the stronger calculation of S1 Codes 2. On $\Delta[n]\otimes T$, with $T$ small flat, positive families are classified by the core of the category of $[n]$-diagrams in $D_T$ at the given level by M 4.5.1 and 3.7.1. These tests identify $\mathcal S^+$ with the complete Segal universe $\Omega$ of small groupoids, with arbitrary maps. On the product with $\Delta[k]$ the same calculation gives diagrams of $k$ composable transformations of such families. Since the internal category of left fibrations uses maps over the base, fixing the two ends at $k=1$ identifies the arrow fiber with maps of the two displays. Descent of maps in slices along presentations by these tests and universality of product extend this to any ordinary base $Z$, including every further parameter. Consequently

$$
M_{\mathcal S^+}(P,Q)\simeq(\mathrm{El}(P)\to\mathrm{El}(Q))
$$

in context, with the action given by transport from the initial end. Indeed on a diagram of pointed objects of M 4.6.3 the lift sends each point to its composite with the arrow. The prism restriction calculation in S1 Codes 2 identifies this operation on a whole diagram with inverse initial evaluation followed by final evaluation. Restriction to $[k]$ gives coherence of composition. Opposite yields the reverse action on negative codes. In particular the classifier arrow need not be an equivalence. Relative and joint signs are kept separate under the tests for locks in S1 Codes 2-3.

For later normalization here is the dependent Yoneda rule. In a slice with parameter fixed let $U_a$ be the total of arrows out of $a$, and $F$ a relatively positive family there. The center $e$ is identity. The maps $h\mapsto(s\mapsto h(\mathrm{min}(s,t)))$ give an interval from constant $e$ to identity on $U_a$ fixing $e$. A lift to $F$ with initial data a value at $e$ pulled constantly over $U_a$ exists with contractible space of choices by the relative test, even with extra parameters. Final evaluation gives a section. On $e$ compare with the constant lift. On input a section compare the lift with its composite with the contraction. Both comparisons follow by taking fibers of initial evaluation with their specified starts. This gives both inverse homotopies for evaluation and proves the internal equivalence by I.4. For a family pulled from the original category the inverse transports along $h$ by the displayed formula. Final evaluation and maximum give the incoming version. Thus a map from the incoming slice to a right family is computed on identity. This argument needs no global objects. For a fixed source and target M 4.2.7 and its dual identify the joined mapping family with these slice models, preserving the middle identity. On maps their endpoint action is composition, by the two triangles with common diagonal, as in M 4.7.7.

#### 3. Assembly on an arbitrary ordinary context

Let $C$ be small complete Segal. The joined family $L_C$ uses $C_{2n+1}$ with its two blocks projected to $C^{\mathrm{op}}_n,C_n$. It is positive by M 4.2.5. Its transpose is

$$
y:C\longrightarrow P(C)=[C^{\mathrm{op}},\Omega].
$$

This presheaf category is large, locally small by M 4.7.6. M 4.7.8 and 4.7.16 give Yoneda and full faithfulness with the preceding normalization. Equivalently for a presheaf $P$ evaluation at identity computes maps $yc\to P$ by II.2 and classification. For $P=yd$ the action of $y$ followed by evaluation is identity up to the unit comparison.

We give the argument that upgrades the object condition. For a fully faithful map $j:C\to D$ of complete Segal objects its arrow square over the pairs of objects is cartesian by M 3.8.6. Hence all squares over tuples of vertices are cartesian by the spine formulas. Also $j_0$ is mono. Indeed a path between images corresponds by completeness to an equivalence arrow. The arrow comparison lifts it and its inverse with their composition paths, since composition agrees and the relevant hom maps are equivalences. Equivalently use the separate-inverse shape and the same pullbacks with its endpoints fixed. Thus the relative diagonal in degree zero is an equivalence. Consequently $j$ is a degreewise mono and

$$
C_n\simeq D_n\times_{D_0^{n+1}}C_0^{n+1}.
$$

Conversely the full restriction to a subobject of $D_0$ given by this formula is complete Segal. The spine test follows by pasting. Invertible arrows with source in the subobject have target there too, since completeness gives a path and subobjects are closed under paths. More explicitly, in a map from the separate-inverse shape both vertices are connected by this path, so lifting the shape amounts to lifting one vertex. This proves completeness. A map $k:T\to D$ from any simplicial object thus lifts through $j$ iff $k_0$ does. Indeed the formula is the pullback along the list of vertices $D\to KD_0$ of $Kj_0$ with $K$ right adjoint to degree zero. The fiber of the lifting problem is a proposition.

A positive small family on $T\times C^{\mathrm{op}}$ classifies such a $k:T\to P(C)$. Apply the last result to $y$. Its object condition means precisely local existence of $c$ with $yc$ equivalent to the given presheaf, as equivalences in $P(C)$ give paths by completeness. It suffices to check over the generic $T_0$, or over a covering family there, or locally on every reflected representable mapping there. In the last case the pulled mono has a section over each tested element so is an equivalence on their mapping spaces. This uses a working-small space of tests as in I.4. Thus

$$
\sum_{G:T\to C}(yG=k)
$$

is contractible when eligible. The comparison can also be read as an invertible transformation in $[T,P(C)]$ by completeness of this power. The same argument over a prescribed restriction computes the space of compatible pairs by taking the fiber between solution spaces. Arbitrary prescriptions on extra data are a further fiber problem. The construction and eligibility mono commute with flat changes by the vertex formula and the product comparisons. Ordinary maps pull solutions back, even though restriction to a smaller domain may remove an obstruction.

#### 4. A universal arrow with its actual action

Let $f:C\to B$ be between small categories and $b:T\to B$. Put $k=f^*y_B b$. The functor $f$ on joined simplices gives a transformation $\delta:y_C\to f^*y_B f$ sending identity to identity. We claim that for any ordinary $Z$ and $H:Z\to C$, $d:Z\to B$, the following map is invertible between mapping spaces in the indicated powers.

$$
\theta(v)=f^*y_B(v)\circ\delta H,\qquad v:fH\to d .
$$

Here is a way to prove the moving-source assertion without point tests on transformations. Restriction $f^*:P(B)\to P(C)$ has a left adjoint $F$ by MW 4.4.1 and 6.3.5 for all small shapes along $f^{\mathrm{op}}$. Indeed the slice comma shapes are small in every small context. Take the mate $d_f:Fy_C\to y_B f$ of $\delta$. For every generalized $x$ and presheaf $N$ the map on arrows into $N$ induced by $d_f(x)$ becomes, by adjunction, restriction followed by precomposition with $\delta_x$. Both mapping groupoids evaluate to $N(fx)$ by II.2, and the operation is identity there by the identity calculation. Thus $d_f(x)$ is invertible by mapping into both ends, and $d_f$ is invertible by M 4.7.17. For large contexts the same conclusion follows by the small dense tests. All of this can be read in the next level. The adjunction acts on $Z$-powers by postcomposition, since its unit, counit and triangles whisker with evaluation and transpose. Full faithfulness of $[Z,y_B]$ follows from M 3.8.4. Its hom comparison followed by precomposition with $d_f H$ and adjunction is exactly $\theta$, proving the claim.

For eligible $k$, take the pair of II.3 and let $\beta:y_C G\to k$ be the associated equivalence. Take the homotopy preimage $\epsilon:fG\to b$ under $\theta$, including the path to $\beta$. For $\sigma:Z\to T$ one has

$$
\theta((\epsilon\sigma)\circ f(a))\simeq(\beta\sigma)\circ y_C(a),\qquad a:H\to G\sigma .
$$

The square of $\delta$ at $a$ interchanges the two middle composites. The triangles of the square have a common diagonal and the three-simplex on a spine gives reassociation. The remaining comparison is the pulled preimage path. All steps act on the full space of $a$. Thus the map on the left before $\theta$ is an equivalence by full faithfulness of $[Z,y_C]$ and invertibility of $\beta$. Testing all $(H,\sigma)$ is precisely testing the ordinary hom comparison over $C\times T$ on sections, by the interval adjunction. This proves its internal equivalence and the promised rule with no dependent choice. It also proves the pointwise right adjoint criterion by taking $T=B,b=1_B$, and the opposite form by reversing. Conversely the hom comparison at each generalized $b$ gives the representing equivalence by the action on joined families and II.2. The path and preimage constructions commute with substitution in I.4, so this is one operation in the signature, including for generic triples. No strict equality is claimed between different preimages.

### 3b III. Internal comma products and the pointwise counit

All three Phase I concrete assumptions are absent. Use the flat slice of I and its ordinary simplicial objects. Fix small categories $A,B,C$ and $u:A\to B$. We use the next level for presheaves and outer bookkeeping as in I.1. One may raise all bounds together. Ordinary parameter objects are arbitrary at an allowed working level. In particular they need not be complete Segal. All functor and arrow objects below use II.1.

#### 1. Two restrictions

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

#### 2. Limits as a proposition of eligibility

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

#### 3. The specified cell and moving comparisons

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

#### 4. A sheaf calculation with monodromy

Take sheaves of spaces on the open sets of the circle, with small site and ordinary open-cover descent. Use the sheaf $L$ of local square roots of the circle coordinate, a sheaf of sets. It is two disjoint copies of the terminal sheaf locally on proper arcs, with interchange after one turn. There is no global section. Along the path $t\mapsto\mathrm{exp}(2\pi\mathrm{i}t)$ on the unit interval a continuous square root divided by $\mathrm{exp}(\pi\mathrm{i}t)$ takes values in the two signs and hence is constant. The endpoint values of the root would differ. Thus $L\to1$ is effective epic by the open cover but has no section. As another diagnostic, take the discrete internal category $1+L$. The inclusion of its first summand gives a map of constant simplicial objects invertible on global sections but not on an arc. Indeed the circle is connected and only the first summand has a global section. The site opens are a small detecting family by the reflected representable test.

Let $A$ be that discrete category and adjoin a new initial vertex $o$ to obtain $B$, with $u$ the inclusion. Explicitly a string is constant in $A$, constant at $o$, or has an initial string at $o$ followed by a nonempty constant string at one element of $A$. This defines the nerve by restriction, satisfies the spine test by concatenation and has only identity isomorphisms, hence is complete. The outgoing comma at $o$ is $A$ and at an old element it is terminal, in each slice. This follows by specifying the unique arrow out of $o$ or the unique identity at the given old element. The disjoint summands cover every test by pullback.

Take $C=\Omega_U$ of small sheaves in context, regarding it as small at $V$ for sections 1-3 and using a further level for their presheaves. Its values at small flat contexts are the small slice objects by II.2. On the distinguished old singleton take $F$ of value $L$. Over the other summand $L$ take the constant two-element family $2$. The diagram is given by classification of these two families. The cone from a variable small sheaf $Z$ at $o$ is a map to $L$ and a family of maps from $Z$ to $2$ indexed by $L$. In every slice this is represented by

$$
R(F)(o)=L\times 2^L .
$$

Indeed use the exponential adjunction and the disjoint coproduct to compute the cone space. All products are small. Over larger contexts the same universal test follows by restriction to small generators and descent for the mapping objects. At old objects take the original values with identity cones. Thus the general theorem assembles the solution. Its legs out of $o$ are the first projection and evaluation of the second factor at the given local root. On a trivializing arc the value consists of a sign and two bits. Interchanging the sign names on an overlap permutes the bit positions and interchanges the names of the first coordinate, so evaluation glues. There is no global element at $o$ by projection to $L$. Nevertheless the cone and diagram are global. For a map of inputs the action at $o$ is the product of its distinguished component and the dependent product of its other components, since those projections have exactly the transposed legs. In particular the noninvertible endomorphism setting all bits to zero acts by that same reset and retains the root. The counit at old objects identifies with identity. For every competing diagram the comparison restricts its transformation to the old components, with the component at $o$ recovered by the product of the pasted legs. The space of such recoveries with comparison is contractible by the slice product formula. This instantiates both assembly and the specified comparison in a sheaf topos without a selection principle.
