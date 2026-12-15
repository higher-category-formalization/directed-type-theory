---
type: research-note
title: "Universal arrows, square completions and relative extensions"
---

[Transfer & promotion](../index.md) · [Coherent promotion from mere existence (P1–P14)](index.md) · Next → [promotion-boundaries](promotion-boundaries.md)

# Universal arrows, square completions and relative extensions

**Tags for every result P6–P10, including examples. External choice** — classical background of P1, no selection of local witnesses or internal choice. **Vertex detection** — none assumed, P3 and generalized evaluation in categories only. **Strict pullbacks** — absent. **Universe hierarchy / resizing** — P1 with all input categories small at a common $k$, presheaf calculations at $k+1$ with bookkeeping above, no resizing. Work in the same slices. Each local existence premise allows the equivalent detection methods of P2 on its indicated flat base. Categories are complete Segal objects. We write $\mathrm{Nat}$ for mapping groupoids in functor categories.

## P6. From objectwise universal arrows to a natural cell

Let $L:C\to D$ and $F:P\to D$ be functors. Apply P4 to $\mathrm{Map}_D(Lc,Fx)$. On the entire full eligible domain the result is a functor $R$ with a natural cell $\epsilon:LR\to F$ and

$$
\mathrm{Map}_C(c,Rx)\simeq\mathrm{Map}_D(Lc,Fx),\qquad a\mapsto\epsilon_x\circ La.
$$

For clarity we prove the cell assertion, including its behavior on powers. For any functor $l:C\to D$, restriction $l^*$ on presheaves has a left adjoint $l_!$ taking $y_C$ to $y_D l$ by Martini and Wolf 3.3.3 applied to $l^{\mathrm{op}}$. The identification is the one adjoint to applying $l$ to arrows. Indeed testing against any presheaf gives Yoneda evaluation at $lc$ on both sides and this very map induces the identity by evaluation on $1_c$. The adjunction persists on powers by any allowed parameter. Whisker the unit and counit, and the two inverse hom transposes still compose to identity up to the whiskered triangles. Hence with $K=L^* y_D F$,

$$
\mathrm{Nat}(y_C H,K)\simeq\mathrm{Nat}(y_D LH,y_D F)\simeq\mathrm{Nat}(LH,F).
$$

The last equivalence uses P3 on powers. The same calculation with a larger parameter includes dependence on $F$. Transpose the comparison $y_C R\simeq K$, keeping its identifying path. The resulting cell acts by the displayed formula by the identity calculation. Conversely a cell satisfying that formula transposes to an equivalence by generalized evaluation. The full space of such pairs is therefore contractible. For every $H$ and any diagram in the eligible domain, composing with the comparison and using these transposes proves universality for transformations on that diagram too.

Alternatively form the comma of $L$ and $F$ with triples $(c,x,e:Lc\to Fx)$. Restrict fully to universal triples. Its projection to the eligible parameter is an equivalence. On objects this is P4. Over $a:x\to x'$ the mapping space of triples is the fiber of $b\mapsto e'\circ Lb$ at $F(a)\circ e$, hence contractible. Indeed in an arrow category a square with given sides is a path of composites, by decomposing the square into two triangles along the diagonal and contracting the variable composite with one identification using Segal. This proves full faithfulness, then equivalence in all degrees by Segal. This calculation does not require postcomposition to preserve universality.

Taking $F=1_D$ gives the right adjoint if all objects qualify, with adjunction in the bifunctor sense of Martini and Wolf 3.3.4. The unit is the transpose of the identity on $L$. The first triangle is its transposition equation. Applying the hom equivalence to $R\epsilon\circ\eta R$ gives $\epsilon$ by naturality of $\epsilon$ and that equation, giving the other triangle. This describes the adjunction through one hom comparison. No two independently fixed triangle fillers are being promoted. With $L$ variable the weight is functorial on $[C,D]^{\mathrm{op}}\times D$, by precomposition. P4 gives the coherent contravariant action on right adjoints where they exist. Explicitly $L\to L'$ gives $R'\to R$ by transposing $LR'\to L'R'\to1_D$. One restricts to the full subcategory of functors qualifying at every $d$ by the dependent product of the eligibility mono over $D_0$. This is variation by mates. A natural transformation of forward functors does not by itself give a covariant map of right adjoints.

Dually for $i:D\to C$ use $\mathrm{Map}_C(x,i(d))$. Initial universal arrows $x\to iR x$ assemble to the left adjoint on the qualifying inputs in the relative sense. If $i$ is fully faithful every $i(d)$ qualifies by its identity. The comparison $R i(d)\to d$ is invertible by uniqueness. Thus on the full eligible category we obtain a reflection, with localization map the selected arrow. No reflector is required on the remaining objects.

## P7. Shapes, squares and their markings of zero

For a shape $J$ take $L=\Delta:C\to[J,C]$ and $F$ a parameterized diagram. P6 gives the limit on the full domain of diagrams locally having a cone whose map from each generalized competitor is invertible. The comparison is postcomposition with the actual legs. For colimits apply the result to opposites and $J^{\mathrm{op}}$. The argument works for a small simplicial shape since the power is a category. It also works for weighted limits when the cone presheaf is $\mathrm{Nat}(W,\mathrm{Map}_C(c,F-))$ with a small groupoid weight on $J$, by P4. The variance in the weight is contravariant. For a specified collection of shapes one can take the product of the contractible solution spaces when all qualify, at a level bounding the collection. A morphism of shapes acts by restriction of legs and P5, without any general claim that these maps are equivalences.

For the empty shape we obtain terminal and initial objects. The zero object problem is the terminal object with the additional predicate of being initial, so is subterminal and promotes under mere joint existence. The two existence conditions on separate objects would not suffice, as $[1]$ shows. A chosen zero supplies both natural arrows $0\to 1_C$ and $1_C\to0$ where $0$ denotes the constant functor, by applying P6 in the corresponding powers or by the equivalence from the zero object to each of the chosen empty-shape solutions. More explicitly transformations from the constant initial object to a variable diagram are sections of the left fibration of arrows out of that object along the diagram. Its fibers are terminal, so the initial lift squares in every degree make the projection invertible. Reverse for the terminal case.

For an input $g:X\to Y$ the fiber problem uses the cospan $X\to Y\leftarrow0$. Its competitor groupoid is

$$
\mathrm{Map}_C(Z,X)\times_{\mathrm{Map}_C(Z,Y)}\mathrm{Map}_C(Z,0).
$$

This is the groupoid of pairs of legs and a path of composites. Indeed for a cone the leg to $Y$ is variable with paths to both composites, so it contracts with the first path leaving the second. Equivalently the cone is a square, by the two triangles calculation of P6. These operations are equivalences on diagrams too, using the same calculation in powers. Hence the full space promoted by P6 includes the nullhomotopy, with the comparison to the input edge. The cospan varies on the whole arrow category via evaluation and the natural arrow from zero. We obtain a functor of pullback squares on the eligible arrows. Reversing gives the cofiber with span $Y\leftarrow X\to0$. Equivalently the full categories of such squares project by equivalences to their eligible arrows, by base change of the comma equivalence in P6 and the equivalence of presentations just proved. Allowing the zero to vary gives the same conclusion since its full category has contractible objects and contractible homs. All assertions use the square convention in Higher Algebra 1.1.1.1, 1.1.1.4 and 1.1.1.6.

For a bicartesian answer add the opposite universal predicate on this very square. It is subterminal, detected by the dual competitor test, so its full eligible arrow domain is obtained by restricting again. If every triangle is a pullback precisely when it is a pushout, each construction restricts to the same class of squares. Existence of fibers and cofibers separately does not imply this. In ordinary finite pointed sets take the inclusion of the point into the pointed two-element set. Its fiber is a point, so the associated pullback square has three singleton corners and its pushout corner would be a singleton. Take the complete nerve of this category for the example.

## P8. The presheaf of comma cones

Fix $u:A\to B$ and a target $C$. For $G:A\to C$ construct $K_G:B\to\mathcal P(C)$ where $\mathcal P(C)=[C^{\mathrm{op}},\Omega_k]$. Following the groupoid calculation in Phase II, let $Q$ be right adjoint to restriction on groupoid diagrams along $u$. It exists by the dual of Martini and Wolf 6.3.5 for all small shapes, using 4.4.4. The relevant commas are small by P1. Apply $Q$ with the extra variable $c$ to $a\mapsto\mathrm{Map}_C(c,Ga)$, then curry. Write $J_b=b\downarrow u$ and $r_b:J_b\to A$. We have

$$
K_G(b)(c)\simeq\mathrm{Nat}_A(\mathrm{Map}_B(b,u-),\mathrm{Map}_C(c,G-))\simeq\mathrm{Nat}_{J_b}(\Delta c,G r_b).
$$

For the first equality use covariant Yoneda at $b$ and the adjunction. For the second use classification of left fibrations (Martini 4.2.7 and 4.5.1). The source classifies $J_b$ by pulling the outgoing slice back along $u$. A map of the two left fibrations over $A$ is a section of the second pulled back to the first, with its path over $A$. That section is a lift into the outgoing slice at $c$ over $G r_b$, precisely a transformation as displayed by the arrow pullback. These are natural equivalences, so they apply to families of all legs, including their compatibility. In particular the small expression on the right computes the value even if larger presheaf calculations are used.

By adjunction on powers as in P6, for every $H:B\to C$,

$$
\mathrm{Nat}(y_C H,K_G)\simeq\mathrm{Nat}(y_C Hu,y_C G)\simeq\mathrm{Nat}(Hu,G).
$$

The transpose of $e:Hu\to G$ sends $a:c\to Hb$ at $\alpha:b\to u d$ to $e_d\circ H\alpha\circ a$. Indeed the Yoneda map from the outgoing representable at $b$ acts by transport on $\alpha$. Then restriction and the counit apply. Naturality moves the image of $a$ to $ud$ and the counit equation gives $e_d$. This computation occurs on the variable outgoing slice, hence gives the transformation of cones, including on higher simplices. Conversely evaluation on identities of $u d$ reads the counit. The same formulas apply after any powers. After flat change, the restricted unit, counit and triangles still give a right adjoint to restriction on the new groupoid diagrams by P1. The isomorphism of right adjoints that identifies their counits is determined by transposing each counit through the other adjunction. Composites agree by transposition of the same counit, including all comparison paths by the hom equivalence. Thus this use of a total adjoint on groupoids commutes with substitution. P4 now recovers the ordinary pointwise right extension from the local existence of limits of these comma diagrams, with counit and naturality. The next argument keeps a directed base constraint.

## P9. Relative pointwise theorem for an arbitrary projection

Let $p:C\to S$ be **any** functor. Form the input category

$$
D=[B,S]\times_{[A,S]}[A,C],\qquad L:[B,C]\to D,\qquad LH=(pH,Hu).
$$

A datum $d=(q,G,\sigma)$ includes $\sigma:pG\simeq qu$. In the following formulas transport by $\sigma$ is understood. At $b$ write $s=qb$. A relative cone consists of $z$ over $s$ with specified equivalence $pz\simeq s$, legs $\lambda:\Delta z\to G r_b$ and an identification of their projection under $p$ with the tautological legs $q\alpha$ via those two equivalences. Require for every generalized $c$ the equivalence

$$
\mathrm{Map}_C(c,z)\longrightarrow K_G(b)(c)\times_{K_{qu}(b)(pc)}\mathrm{Map}_S(pc,s).
$$

The map sends $h$ to the legs $\lambda h$ and the projected arrow composed with $pz\simeq s$, retaining the comparison path. The right map to the middle term composes with $q\alpha$. This is the variable-base-arrow test, equivalently the comparison in each fiber at $\beta:pc\to s$. Here $K_{qu}$ uses target $S$. No preservation or lifting condition is imposed on $p$.

**Theorem.** The full space of these cones at $(d,b)$ is subterminal. On the full subcategory $M$ of $D$ where they exist locally at every $b$, there are a functor $R:M\to[B,C]$, a natural equivalence $pR\simeq q$ and a cell $\epsilon:Ru\to G$ with its projected compatibility. The cones of this cell satisfy the test. The entire space of these answers on $M$, retaining comparisons, is contractible. Moreover for $d\in M$ the induced map

$$
\mathrm{Nat}(H,Rd)\longrightarrow\mathrm{Map}_D(LH,d)
$$

is an equivalence. It sends $a$ to the pair given by projection and $\epsilon\circ au$, with its square. This includes the universal property for transformations over the identity of $q$ by taking fibers. It holds in powers and after flat substitution. The bare hom property alone is promoted by P6 on its own possibly larger domain.

**Proof.** Use the comma category $E$ of arrows $X\to p^*y_S s$ in $\mathcal P(C)$ with varying $s\in S$. Put

$$
j:C\to E,\qquad z\mapsto (pz,y_C z\to p^* y_S pz).
$$

The map is application of $p$ to arrows. For $(s,X\to p^*y_S s)$, maps from $jc$ are

$$
X(c)\times_{\mathrm{Map}_S(pc,s)}\mathrm{Map}_S(pc,s)
$$

where the second map is identity, by the square description in P6 and Yoneda. Their projection to the base arrow is the structural evaluation of $X$ at $c$. In particular $j$ is fully faithful with the correct action on arrows.

Over $D\times B$ form the object of $E$ given by $s$ and

$$
X_{d,b}=K_G(b)\times_{p^*K_{qu}(b)} p^* y_S s\longrightarrow p^* y_S s.
$$

The first comparison applies $p$ to legs and uses $\sigma$. For the second use the transpose of $1_{qu}$ in P8 for $H=q$ and target $S$. Both are natural, including on maps of $D$ with noninvertible components. Equivalently construct the first by applying the groupoid right adjoint in P8 to the map of hom diagrams induced by $p$. The pullback exists pointwise. For example limits of groupoid-valued diagrams of this finite shape give a functor by Martini and Wolf 4.4.4 and 4.3.1, also on powers, and its projections have the asserted evaluations.

An equivalence from $jz$ to this object is precisely a relative cone passing the displayed test. Indeed the comma calculation evaluates the map on $1_z$, giving the legs, base arrow and path. Invertibility in the comma is invertibility in both components by its arrow pullback and pointwise evaluation. The presheaf component at $c$ is exactly the map of the test by Yoneda. This identifies the full space, without forgetting the projected comparison. Apply P3 and quantify its mono over $B_0$ by dependent product along $D_0\times B_0\to D_0$ to define $M_0$. The universal factorization on $M\times B$ now provides $R$ and the comparison in $E$.

We verify the precise transformation represented by this comparison. For a diagram $H$ over the same parameters a map from $jH$ to the constructed diagram in $E$ consists of $t:pH\to q$, a map $y_C H\to K_G$ and a path between the two resulting maps into $p^*K_{qu}$. Here the map into $p^*y_S q$ and its comma square contract against the prescribed composite from $t$, by the pullback universal property. By P6 for $p$ and P8,

$$
\mathrm{Nat}(y_C H,p^*K_{qu})\simeq\mathrm{Nat}(y_S pH,K_{qu})\simeq\mathrm{Nat}(pHu,qu).
$$

The map from $t$ goes to $tu$ by the definition using $1_{qu}$. The other goes to $\sigma\circ p e$ for $e:Hu\to G$, by P8 at identities. Hence the mapping groupoid is exactly the pullback defining $\mathrm{Map}_D(LH,d)$, also for varying $d$ by the same transposes on powers. The universal comparison therefore gives the base equivalence, $\epsilon$ and their compatibility. P8 identifies its legs. Precompose with $j$ on arrows and postcompose with that equivalence to prove the asserted hom property. Conversely the data of any pointwise answer transpose back to an equivalence in the comma by the test. Thus there is no extra choice of counit or projected path outside the contractible factorization space. All quantities reindex by P1, including the eligibility product. This proves the theorem.

With $S=1$ this gives exactly the limit test of P8. For a cartesian target with coherent reindexing, the test over $\beta:t\to s$ can be computed in $C_t$ as the limit comparison for the diagram with entries $((q\alpha)\beta)^*Gd'$ for $(d',\alpha)$ in $J_b$, apex $\beta^*z$. Indeed pull the target back to $J_b$ along $qu r_b$. The natural base transformation from constant $t$ induces the reindexed diagram by the given coherent cartesian action. Composition with its cartesian comparison identifies vertical legs with legs over that transformation. Indeed at each object the maps from any object over $t$ to the reindexed value are the maps over the given base arrow, naturally in the comma variable by coherent reindexing. These groupoid diagrams therefore have equivalent section spaces. Sections on the right are the specified fiber of the space of legs by the outgoing slice calculation of P8. This proves the asserted formula including the apex comparison. Mere vertical limits at $s$ must still pass after each such transport.

## P10. Exactness of changing the extension problem

For $u':A'\to B'$, $v:A'\to A$, $w:B'\to B$, $\theta:wu'\to uv$, use the map

$$
k_x:J'_x\to J_{wx},\qquad (a',t)\mapsto (va',\theta_{a'}\circ wt).
$$

It is defined by pasting the universal comma leg. First work with $S=1$. The pasted answer $Rw u'\to Ru v\to Gv$ has cones obtained by restriction along $k_x$, by the formula in P8. Thus it is pointwise exactly when the map of cone groupoids induced by restriction is invertible at every $x,c$, by cancellation of the old representation. If a new pointwise answer exists the mate $Rw\to R'$ is obtained by transposing this paste. Its action on maps out of $c$ is the restriction just described, by the transposition equation and naturality. Hence it is invertible precisely under that criterion.

For P9 use a square over $S$ with $q'=qw$, specified identification $quv\simeq q' u'$ and $q\theta$ agreeing with its inverse, including the path. Then $G'=Gv$ inherits its base comparison. Restriction gives a map from $X_{d,wx}$ to $X_{d',x}$ over $p^*y_S q'x$, by applying it also to the projected legs with the indicated path. The same calculation on both factors of the pullback shows this map represents the paste. Apply full faithfulness of $j$ and P5, or cancel the old equivalence directly. Invertibility of this map at every generalized $x,c$ is necessary and sufficient for pointwiseness of the paste and, given a new pointwise answer, for invertibility of the mate over the base. This proof retains the actual projected path. Pasting coherent squares composes the maps by restriction of the same legs and paths. The fully faithful transpose therefore supplies their coherent comparison.

For a failure already with $S=1$, take $A$ the last point of $B=[1]$, $G=0$ in $C=[1]$. Its pointwise right extension has both values $0$ since both commas are points. Pull the index along the first point. Now $A'$ is empty, and the new value is $1$. The mate is $0\to1$. Even this pullback of indices changes the competitor problem. Flat substitution as in P1 instead retains the whole internal comma construction.
