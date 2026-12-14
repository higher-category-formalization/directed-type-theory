---
type: research-note
title: "II. Directed interpretation and representation"
---

[Phase II](../index.md) · [Internal infinity-topos semantics (3b)](index.md) · Next → [topos-comma](topos-comma.md)

# II. Directed interpretation and representation

The notation and three absence tags of the internal semantics theorem apply throughout. Fix a flat base $S$. Unmarked products of ordinary objects are in $E_S$. A flat object used there is constant. For a small slice use its small topos. On a large slice test the small-family statements by restriction along small absolute tests, with the size convention of I.1. In applications one may first raise the level of $S$.

## 1. Where the categorical rules apply

Let $I=\Delta[1]$. The ordinary directed hom of a type in any ordinary slice is the fiber of its interval power over the pair of endpoints. The interval here is pulled from the ambient topos. Terms in a hom include the endpoint comparisons. Composition for a Segal type uses inverse restriction from the triangle to its spine with the two edges prescribed. Require the corresponding spine equivalences in every arity. For completeness also impose the separate-inverse test of M 3.2.1, collapsing edges $02,13$ in the tetrahedron and comparing maps from the resulting shape with maps from a point by constancy. Use equivalences of powers in the slice for these rules. This gives the unit and associativity paths by comparing degeneracies and triangles in a simplex over its spine, with coherent compositions recorded by the whole simplicial object. At fixed flat base these types are exactly complete Segal objects in $D_S$. Indeed degree zero of the power tests gives the usual tests in $D_S$. Conversely for any ordinary $Z$ the power $[Z,C]$ of a complete Segal object is complete Segal by M 3.2.11. Applying the usual tests there and transposing gives the power tests against $Z$. This also identifies the indexed interpretation on $T\to S$ with the category whose nerve has degrees $\mathrm{Map}_{D_S}(T,C_n)$, in the sense of M 3.5.1. Limits of these objects are ambient limits by the locality tests. Functors are maps, transformations are interval maps in a power. At flat objects the hom is constant on the mapping groupoid. Indeed an arrow in the power with both ends fixed is a diagram of arrows over constant ends. The outgoing slice is left over the target by M 4.2.7, so its further fiber at the target is constant by the initial comparisons of II.2. Degree zero is exactly the arrow fiber. The assertion is relative to the fixed ends. It does not make a moving hom family constant.

For $q:Y\to X$ and $i:A\to X$ the section and extension objects over a flat base can equivalently be formed by

$$
[Y]^X_{\mathrm{sec}}=[X,Y]\times_{[X,X]}1,\qquad
H=[Y]^X_{\mathrm{sec}}\times_{[A,Y]\times_{[A,X]}1}1 .
$$

The points specify identity, $i$ and the prescribed lift respectively. Mapping out and taking fibers proves agreement with I.2 including paths. If $X,Y$ are complete Segal, all these objects are complete Segal, even for arbitrary $A$. This proof works in a further flat slice with $X,Y$ varying there. Marking on fixed parameter edges restricts a section category to the full subcategory on passing objects, by S4 Moving 3 and II.3. All-edge marking can impose additional conditions on arrows, so categorical formation then requires a separate test. For example in the ordinal triangle mark just identities and the two short edges. On sections over a point the all-edge test retains those edges but omits their composite. For general products over *directed* bases even complete totals need not suffice. In spaces take $X=[1]\to[2]$ selecting the long edge and $Y=X\times 2$ with two discrete values. In $\Pi_XY$ over the triangle a lift of the whole triangle assigns one constant value to the long edge. A lift of its spine assigns independent values to the two endpoints since the pulled spine consists of two vertices. These pullbacks are computed degreewise on sets. Hence this product fails the Segal test. In general the exact relative test for a product to satisfy a power restriction is equivalence on sections after pulling the test and its subshape back through the abstracted domain. This follows by mapping into the product with arbitrary parameter and transposing. II.2 and III give positive rules beyond constant domains.

Flat codes for small internal categories can be formed without a category-valued universe axiom. Take $H\mathcal U$ for the ordinary universe with $H$ degree zero. Maps from $T$ into it classify small simplicial objects over $cT$ by $c\dashv H$. Restrict by the proposition of equivalence for each spine and completeness comparison in the flat slice on the universal object. These countably many conditions are stable under restriction by I.2. Their intersection gives the desired subobject and decoding. Maps between two such objects are classified in flat context by degree zero of the ordinary power. Thus generic small triples of categories and a functor exist at the next level. These codes record equivalences as paths. We do not use a directed classifier of arbitrary category-valued cartesian families here.

## 2. Covariance and dependent evaluation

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

## 3. Assembly on an arbitrary ordinary context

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

## 4. A universal arrow with its actual action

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
