---
type: research-note
title: "Representability, adjoints and categories of presentable categories"
---

[Presentability & HTT](../index.md) · [Accessible and presentable categories, localizations and AFT (P0–P9)](index.md)

# Representability, adjoints and categories of presentable categories

P5 through P9 continue the paper proofs of P0 through P4. P5 proves the covariant representation test with just the one small solution diagram needed for each functor. This also gives a route to completeness and cocompleteness results for categories of sections.

**Tags on every statement, proof and example P5 through P9. External choice** retains K0 and P0 and external presentations of the small solution diagrams. The only use of P2 recursion here is through the indicated presentation and localization results. No choice of adjoints internal to the object language. **Vertex detection** uses Yoneda, K5 on generators, V1 through V3 and the specific Stage 3 relative spine, H2 and S1 through S3 tests. **Strict pullbacks** are absent, including for the fibers and comparison squares of adjunctions. **Universe hierarchy / resizing** uses the supplied K0 tower and P9 accounts, with no resizing. **Cardinal / accessibility rank** uses $i$-small infinite regular witnesses and P0 enlargement. All limits and colimits called small use $i$.

## P5. Representing the two variances

For presentable $C$, a small-valued $B:C^{\mathrm{op}}\to\mathcal S_i$ is representable if and only if it sends small colimits in $C$ to limits. Necessity is the cone property. Choose $j:A\to C$ and $N$ from P4. The restriction $Bj^{\mathrm{op}}$ belongs to Ind by K3 and preservation of the compact colimit cones. Write it as $Nz$. On each $x$ the density legs of $Nx$ give

$$
B(x)\simeq\lim_{(a,t)\in E_{Nx}^{\mathrm{op}}} B(ja)\simeq\mathrm{Map}_{P_i(A)}(Nx,Nz)\simeq\mathrm{Map}_C(x,z).
$$

Naturality follows by sending each density leg along the given map of $x$'s. The first equivalence already suffices if preservation is only known for these density cones and for the colimits within the compact part.

Here is a separate covariant argument, valid for an accessible $C$ without assuming presentability. Let $H:C\to\mathcal S_i$ preserve small $\kappa$-filtered colimits at an accessibility rank $\kappa$ of $C$. Choose $j:A\to C$ presenting the compact part. Write $p:E\to A$ for the left fibration of elements of $Hj$, with tautological points $t_e$ in $H(jp(e))$. This is a **small** diagram by the small bound on $A$ and the values. Assume $jp$ has a limit $l$ in $C$ and that the point $(t_e)$ in the limit of $Hjp$ lifts up to path to $t\in H(l)$. In particular it suffices that $C$ be complete and $H$ preserve small limits. Then $H$ is corepresented by $l$, which is $\kappa$-compact.

Write $h_z=\mathrm{Map}_C(z,-)$ and use $\mathrm{Nat}$ for the space of transformations. K3 applied on $A^{\mathrm{op}}$ gives, for every $z$,

$$
\mathrm{Nat}(Hj,h_zj)\simeq\lim_{e\in E}\mathrm{Map}_C(z,jp(e))\simeq\mathrm{Map}_C(z,l).
$$

The element for the identity of $l$ gives $\sigma_A:Hj\to h_lj$. On $t_e$ it gives exactly the projection to $jp(e)$. Yoneda sends $t$ to $\beta:h_l\to H$. By the specified coherent lift, $(\beta j)\sigma_A$ is the identity. Indeed the first equivalence with target $Hj$ instead of $h_zj$ identifies this composite with the family $H(l\to jp(e))(t)$, equipped with its path to the tautological family.

We must extend $\sigma_A$ without assuming $l$ compact. By K5 present $l$ as a small $\kappa$-filtered colimit of compacts. Continuity of $H$ lifts $t$ up to path from $t_c\in H(jc)$ along some $u:jc\to l$, since components of a space colimit are covered by its summands. Compose $\sigma_A$ with precomposition by $u$ to obtain $Hj\to h_{jc}j$. The transformation $h_{jc}\to H$ corresponding to $t_c$ restricts to a retraction by the preceding identity. Both $H$ and $h_{jc}$ are continuous at $\kappa$. Thus K4 and K5 lift the section and the retraction identity to $C$, making $H$ a retract of $h_{jc}$.

For every $z$, restriction now gives an equivalence

$$
\mathrm{Nat}(H,h_z)\longrightarrow\mathrm{Nat}(Hj,h_zj).
$$

For source $h_{jc}$ it is Yoneda on the two domains by fullness of $j$. For source $H$ take the retract of this comparison, with no continuity condition on $h_z$. Thus $\sigma_A$ lifts to $\sigma:H\to h_l$. Precomposition by $\sigma$ from $\mathrm{Nat}(h_l,h_z)$ to $\mathrm{Nat}(H,h_z)$ is an equivalence. Under the displayed identifications it sends $z\to l$ to its composites with the limit legs. This remains true for target $H$ by retracting the target $h_{jc}$. Taking targets $H$ and $h_l$ now gives a left inverse and proves it is also a right inverse. This proves the asserted representation, and continuity gives compactness of $l$. In particular the unit and homotopies are recovered by representability without splitting a bare idempotent in a homotopy category.

Conversely, every corepresentable on an accessible category preserves existing limits by the cone test and is accessible by P0. Given any accessibility and continuity witnesses for $C$ and $H$, K6 permits a common one by its first rank change. This proves the covariant criterion on any complete accessible $C$.

## P6. Both adjoint tests and a completeness criterion

For $F:C\to D$ with $C$ presentable and $D$ locally small, $F$ has a right adjoint exactly when it carries each small colimit cone to a colimit cone. There is no need to assume separately that $D$ has all small colimits. Necessity follows by mapping a cone into every $d$ and applying adjunction. For sufficiency fix $j$ as in P4. The right adjoint is given by applying the inverse nerve on the Ind image to

$$
a\longmapsto\mathrm{Map}_D(Fja,d).
$$

Preservation on compact diagrams puts these presheaves in the image, and preservation on the density cones gives the natural mapping equivalence by P5. This is the K5 continuation argument, which also proves that continuity at $\kappa$ together with preservation on $\kappa$-small diagrams of compacts suffices. Alternatively, P5 applied to $\mathrm{Map}_D(F-,d)$ gives the same functor. The representing objects assemble since the full image of representables is equivalent to $C$ by Yoneda.

For $G:C\to D$ between accessible categories with $C$ complete, $G$ has a left adjoint exactly when it is accessible and takes small limits to limits. To see necessity, for $L\dashv G$ test limit cones by mapping from every object of $D$ and using $L$. For accessibility take compact generators of $D$ at one rank. Their $L$-images are simultaneously compact at a larger common rank by P0. As in P1, testing the filtered colimit comparison for $G$ on the original generators gives precisely compactness of their images. Hence $G$ is continuous at this larger rank.

For sufficiency, fix $d\in D$. The composite $H_d=\mathrm{Map}_D(d,G-)$ is small-valued, preserves limits, and is continuous at a common rank chosen by P0 for $d$, both categories and the witness for $G$. P5 makes it corepresentable by the limit of the small diagram of compact $c$ with $d\to Gc$. As $d$ varies, factor $D^{\mathrm{op}}\to\mathrm{Fun}(C,\mathcal S_i)$ through the full image of $C^{\mathrm{op}}$ under covariant Yoneda. This gives $L$ with $\mathrm{Map}_C(Ld,c)\simeq\mathrm{Map}_D(d,Gc)$ natural in both variables. A separate rank for each $d$ suffices. There is no appeal to a maximum over all objects of $D$.

In particular both assertions hold between presentable categories by P4. Furthermore, any complete accessible category $C$ is presentable. For a small diagram $b:K\to C$, the functor

$$
z\longmapsto\lim_{k\in K^{\mathrm{op}}}\mathrm{Map}_C(b_k,z)
$$

preserves small limits since iterated limits represent the same coherent cones on the product, by currying natural transformations from constant diagrams. P0 chooses a common rank for the vertices exceeding the cell count of $K$. At this rank K2's space commutation makes the functor continuous. P5 gives a corepresenting object. Evaluation of the identity gives its cone, and naturality identifies the representing map with postcomposition by this cone. Thus every small colimit exists, including the empty one.

## P7. Marked sections and the parameter boundary

For a small raw base with a component mark containing identities and a fully cocartesian family in the approved model, suppose all fibers presentable. For ambient families use reconstruction and the actual small chain restriction. The following two cases are useful.

* If every transport preserves small colimits, S1 and H2 give accessibility and pointwise small colimits, hence presentability. This reproves the S2 application. A preserving family map with cocontinuous components induces a left adjoint on sections by H3 and P6. Restriction along a marked base map between such small bases is also a left adjoint. With the M5 hypotheses its right adjoint has the compact-generator formula there.
* If every transport is accessible and the marked transports preserve small limits, S1 gives accessibility and S3 pointwise small limits. P6 makes the sections presentable. Each evaluation is a right adjoint by S1, S3 and P6. A preserving family map between such families with accessible limit-preserving components induces a right adjoint by the same tests. Again restriction is a right adjoint along marked maps between such bases. These conclusions also hold for unrestricted sections with accessible transports, as identity components act by equivalences.

For example, if all transports preserve small colimits and the marked ones also preserve small limits, both arguments apply. With $\kappa$-accessible fibers, pointwise small colimits ensure M1, and the evaluation left adjoints have just been established. Thus M4 gives generation at $\kappa$ on an arbitrary $i$-small base without using the M3 index bound. No part of P0 through P6 used this application.

### P7a. The square and its mate

Keep the same base $X$ and fully cocartesian families $C,D$ over it. Given a preserving map $G:C\to D$ over $X$, suppose $L_x\dashv G_x$ in each fiber, with $L_x:D_x\to C_x$, $G_x:C_x\to D_x$, unit $\eta_x:\mathrm{id}_{D_x}\to G_x L_x$ and counit $\epsilon_x:L_x G_x\to\mathrm{id}_{C_x}$. We ask for a left adjoint in the preserving mapping categories of R5, with vertical unit and counit. The test uses every edge, including those outside the mark for sections. For $u:s\to t$ the square has horizontal maps $G_s,G_t$ and vertical maps $U=u_!^C:C_s\to C_t$, $V=u_!^D:D_s\to D_t$. Its two routes and G5 comparison are

$$
C_s\longrightarrow^{G_s} D_s\longrightarrow^{V} D_t,\qquad C_s\longrightarrow^{U} C_t\longrightarrow^{G_t} D_t,\qquad q_u:VG_s\longrightarrow G_tU.
$$

Here $q_u$ factors the image of a universal arrow through the universal arrow at its new start. It is invertible by preservation. Define the mate $m_u$ in the direction

$$
L_t u_!^D\longrightarrow u_!^C L_s
$$

by transposing $\lambda_u=(q_u L_s)\circ V\eta_s:V\to G_tUL_s$. In particular $m_u=\epsilon_t UL_s\circ L_t\lambda_u$ and $G_t m_u\circ\eta_t V\simeq\lambda_u$. Both maps $L_t V,UL_s$ go from $D_s$ to $C_t$. This construction of $m_u$ needs no inverse. We prove that a preserving left adjoint exists exactly when every $m_u$ is invertible.

**Necessity.** Identify the fiber adjunctions of such an $L$ with the given ones using uniqueness with their units. The G5 factor for $L$ is $g_u:UL_s\to L_tV$. Apply naturality of the vertical unit to the universal arrow from $d$ over $u$. Factoring its two paths through the lift from $d$ gives, naturally in $d$,

$$
G_tg_u\circ q_u L_s\circ V\eta_s\simeq\eta_t V.
$$

Indeed the image under $GL$ of the input lift has factor $G_tg_u\circ q_u L_s$. The other path follows the lift by the unit at $Vd$. Under the equivalence $\mathrm{Map}_{C_t}(L_tVd,c')\simeq\mathrm{Map}_{D_t}(Vd,G_tc')$ given by $h\mapsto G_t h\circ\eta_{t,Vd}$, the two sides at $c'=L_tVd$ correspond to $g_{u,d}\circ m_{u,d}$ and the identity. Thus $g_u\circ m_u\simeq\mathrm{id}_{L_t V}$ with its unit law. This alone is only a retraction. Preservation by $L$ makes $g_u$ invertible, so $m_u\simeq g_u^{-1}$, as in H3.

### P7b. Assembly and substitution

Assume now that the mates are equivalences. Work first over an ordinal simplex of $X$. Use the vertical comma category with objects $(d,c,e:d\to G_s c)$ over $s$ and squares over the given base arrows. It is obtained from the vertical arrow family of $D$ by pulling its target back along $G$, retaining the specified identifications. Restrict fully to objects for which $e$ is universal in its fiber. Projection to $d$ has contractible object fibers by existence and uniqueness of universal pairs, including their units. We may thus compute at $(d,L_s d,\eta_{s,d})$ and $(d',L_t d',\eta_{t,d'})$.

For an input arrow with vertical factor $a:Vd\to d'$, R2 identifies the space of lifts between these pairs with the fiber at $\eta_{t,d'}\circ a$ of

$$
\mathrm{Map}_{C_t}(UL_s d,L_t d')\longrightarrow\mathrm{Map}_{D_t}(Vd,G_tL_t d'),\qquad h\longmapsto G_t h\circ\lambda_{u,d}.
$$

The fiber includes the path across the square. For any target $c'$ in place of $L_t d'$ this comparison is precomposition by $m_{u,d}$ followed by the adjunction equivalence at $t$, by the defining transpose law. Both steps are equivalences. The prescribed point transposes back to $L_t(a)$ by naturality of $\eta_t$. Consequently the lift is contractible and its output factor satisfies

$$
h\circ m_{u,d}\simeq L_t(a),\qquad h\simeq L_t(a)\circ m_{u,d}^{-1}.
$$

For the universal input take $a=\mathrm{id}_{Vd}$. Here the output factor is $g_{u,d}\simeq m_{u,d}^{-1}$. This is where construction of the transport uses the inverse. Every universal input has invertible $a$, so the resulting map preserves universal arrows.

**Pasting.** Work over a base triangle with second edge $v:t\to r$, writing $U',V'$ for its transports. Use the triangle identifications for the long edge denoted by $vu$. G5 gives $q_{vu}\simeq(q_v U)\circ(V'q_u)$. For the identity edge $\lambda$ is the unit and its mate the identity. Even before imposing invertibility we have

$$
m_{vu}\simeq U'm_u\circ m_v V.
$$

Indeed transposing the right hand side gives $G_r U'm_u\circ q_v L_t V\circ V'\eta_t V$. Naturality of $q_v$ at $m_u$ and the transpose law reduce this to $q_v UL_s\circ V'\lambda_u\simeq\lambda_{vu}$. With inverses, for a second input factor $b:V'd'\to d''$ the composite output is

$$
L_r(b)\circ m_{v,d'}^{-1}\circ U'(L_t(a))\circ U'(m_{u,d}^{-1})\simeq L_r(b\circ V'a)\circ m_{vu,d}^{-1}
$$

by naturality of $m_v$ and this pasting law. Identity inputs give identities with their unit paths.

For higher compatibility, the vertical comma construction satisfies the relative spine comparisons by the parameterized spines for the vertical arrow family and pullback. Full restriction tests only the vertices. Thus over every input string the projection is an equivalence by the object and arrow calculations, including the paths of the squares. Inverting this projection gives a coherent $L$ and vertical unit. In particular the pasted and direct lifts agree with their full laws, and higher comparisons come from this inverse on diagrams. The universal subcategory and projection restrict along every simplex operator, including degeneracies. Descent over the simplices of the raw base therefore gives the construction over $X$. Pullback along a substitution restricts the same projection and its inverse up to coherent equivalence. In reconstructed mode use R5 on the chain restriction. This requires no selection of compatible fiber adjoints.

**Adjunction.** For a test family $B$ over $X$ at the same bound and preserving maps $f:B\to D$ and $k:B\to C$, the map on vertical transformations from $Lf$ to $k$ sending $\alpha$ to $G\alpha\circ\eta f$ is an equivalence onto the space from $f$ to $Gk$. Indeed on each vertex it is fiber adjunction. On a test edge over $u$ the mixed diagonal from $L_s d$ to $c'$ compares by $h\mapsto G_t h\circ\lambda_{u,d}$ above, with $d$ the initial $f$ value and $c'$ the final $k$ value. These comparisons commute with the two end maps by functoriality and unit naturality. R2 gives the equivalence on the square pullback, then on strings by spines and on the limit over test simplices. R5 restricts fully to preserving maps.

Taking $f=G$ and $k=\mathrm{id}_C$ gives a vertical counit $\epsilon$ with $G\epsilon\circ\eta G\simeq\mathrm{id}_G$. Under the same equivalence at $f=\mathrm{id}_D$, $k=L$, the composite $\epsilon L\circ L\eta$ maps to $\eta$ by naturality of $\eta$ and the first triangle, proving the second triangle. These comparisons restrict with the projection. In particular a family adjunction acts on marked sections by composition, since both functors preserve the required edges and the section subcategories are full. The section adjunctions obtained directly from P6 need no such family lift.

A failure already occurs on the single edge. Take source fibers the two-element chain $0<1$ with transport constant at $1$, target fibers terminal, and $G$ terminal. These are presentable fibers by P3(6). In a finite chain filtered diagrams attain their maximal value, so every object is compact, and joins compute colimits by the mapping test. All transports here preserve limits and are accessible. Each fiber left adjoint selects $0$. The mate is $0\to 1$, which prevents a preserving left adjoint. P7 still gives the ordinary section adjunction in the second case. In particular fiberwise adjunction alone gives no rule producing an internal adjunction under all substitutions. The internal results of Martini and Wolf in the evidence register use indexed colimits or limits and their base change comparisons. The present use of external cardinals on a small presentation does not establish those hypotheses for arbitrary internal categories.

## P8. Two categories and reversal of adjoints

In $\mathrm{Cat}'_{i+1}$ keep the objects presentable relative to $i$. In $\mathrm{Pr}^L_i$ keep the small-colimit-preserving edges. In $\mathrm{Pr}^R_i$ keep the accessible small-limit-preserving edges. Retain all simplices with these vertices and edges. Both conditions contain equivalences and are invariant under equivalences and composition, using common ranks for a composite. Thus the Segal test restricts and completeness persists. These subcategories are generally not full. Their mapping spaces are cores of the indicated full subcategories of functor categories.

For fixed endpoints there is an equivalence of categories

$$
\mathrm{Fun}^L(C,D)^{\mathrm{op}}\simeq\mathrm{Fun}^R(D,C).
$$

Indeed embed the two sides fully faithfully into $\mathrm{Fun}(C^{\mathrm{op}}\times D,\mathcal S_i)$ by the assignments $(c,d)\mapsto\mathrm{Map}_D(Fc,d)$ and $(c,d)\mapsto\mathrm{Map}_C(c,Gd)$. This is postcomposition with the corresponding Yoneda embedding after currying, so fully faithful on transformations. P6 says exactly that the two images agree. The correspondence takes transformations to mates, reversing direction. On cores the opposite of a space identifies with the space by inversion.

For compatibility with composition and higher simplices, take the space in degree $n$ of families over $J_n$ with presentable fibers, simultaneously cocartesian and cartesian, with equivalences over the base. The cartesian test is the dual of the Stage 3 chain test. In a cocartesian family with transport $F_u$ over $u:s\to t$, an arrow from $x$ to $y$ over $u$ is a map $F_u x\to y$. A cartesian lift ending at $y$ is an object $Gy$ with an arrow $F_u Gy\to y$ inducing

$$
\mathrm{Map}_{C_s}(x,Gy)\longrightarrow\mathrm{Map}_{C_t}(F_u x,y)
$$

invertible for every $x$. Necessity uses the preceding identity edge. For sufficiency, a preceding edge $v$ and object $w$ replace $x$ by $F_v w$ using the composition comparison of transport, exactly the triangle test for cartesianness. The choices for fixed $y$ are contractible by representability. By the Stage 3 chain test, applied dually, this suffices for the cartesian condition, and conversely. The dual calculation starts from cartesian transport. Thus by P6 the same families describe $\mathrm{Pr}^L_i$ in degree $n$ by cocartesian decoding and $(\mathrm{Pr}^R_i)^{\mathrm{op}}$ by cartesian decoding. For the latter apply the direct classifier to the opposite total over the opposite ordinal, then take the opposite of each decoded fiber category and functor. This step uses the full category classifier before imposing presentability on the original fibers. Equivalences over the base preserve both universal tests. Both descriptions restrict by pullback on every ordinal operator, with the reversal of ordinal for the opposite nerve. This proves the coherent antiequivalence without selecting an adjoint for each arrow independently.

Both categories have small limits computed in the large category classifier. In detail let $X$ be the small shape of a diagram in either one and decode its cocartesian family. The category of sections preserving every base edge is the ambient limit. Indeed for a test category $B$ at the fiber bound, a map from $B$ into that category is a map over $X$ from $X\times B$ preserving the universal arrows. At each vertex of $B$ this is precisely the section condition, since a universal arrow in the constant family has invertible $B$ component. By the classifier arrow comparison this is the space of transformations from the constant $B$ diagram to the given diagram, exactly the limit test. The identifications are natural in $B$ with cone projections evaluation. For a small simplicial indexing set use its horizontal presentation and V1 through V3. P7 gives presentability and the correct variance of projections in either case. In the left case a map into the limit preserves colimits exactly when its evaluations do, by H2. In the right case S3 gives this for limits and S1 gives it for accessibility with accessible source. Consequently on mapping spaces from presentable $B$ the cone comparison restricts to the required subspaces, proving the claim. Antiequivalence now gives small colimits in both, calculated by reversing to limits in the other category. This makes no assertion that ambient colimits compute these colimits.

The category $\mathrm{Fun}^L(C,D)$ itself is presentable. P4 identifies it with the full subcategory of $\mathrm{Fun}(A,D)$ preserving the specified compact colimits. Let $I$ index the small list of relation diagrams $a:K\to A$ with apex $b$ from P3. Take the functor between presentable categories

$$
\Phi:\mathrm{Fun}(A,D)\longrightarrow\prod_I\mathrm{Fun}([1],D),\qquad V\longmapsto(\mathrm{colim}_K Va\to Vb)_I .
$$

The input and output are presentable by P7 for constant families with identity components marked and discrete products. The arrows are functorial since colimits are left adjoint to constant diagrams by their mapping property. Both ends commute with small colimits by restriction, evaluation and composition of colimit-preserving functors. Hence $\Phi$ does as well. Pull it back along the product of identity-arrow inclusions from $\prod_I D$. This second functor is fully faithful with essential image the families of equivalences, by the naturality square description, and preserves small colimits pointwise. The categorical pullback is presentable by the left limit calculation above. Its projection identifies it with the desired full subcategory because the choice of an inverse image of an equivalence under the fully faithful inclusion is contractible. No assumption that compact objects of $D$ are projective enters this test.

## P9. Heights and sharpness

Use a common presentation level $i+1$ for the objects classified in P8. This is possible by K5 and K0. The ledger separates bounds on an actual construction from bounds on equivalent presentations.

| Data | Level and reason |
| --- | --- |
| Compact presentations, individual relation indices and lists, elements in P4 and P5, local mapping spaces in accessible categories | $i$ by K0, K3, K5 and the explicit counts. Objects at a larger bound can label the small lists via a diagram into the larger category. The indexing set alone is small. |
| $\mathcal S_i$, $P_i(A)$, Ind, presentable categories and small-base sections at the stated fiber bound | $i+1$ for presentations, $i+2$ for their codes in $\mathrm{Cat}'_{i+1}$. |
| Fixed $\mathrm{Fun}(C,D)$, $\mathrm{Fun}(C,\mathcal S_i)$, and the pairing category of P8 | $i+1$ for presentations. Both input and output diagrams fit here. Arbitrary transformation spaces can be kept at $i+1$. Functors and units for one adjunction and its comparison paths fit at this level. |
| $\mathrm{Fun}^L(C,D)$ and $\mathrm{Fun}^R(D,C)$ | $i+1$ for presentations and $i$ up to equivalence for individual transformation spaces. The left side embeds fully by P4 into $\mathrm{Fun}(A,D)$ whose maps are small by small diagram size and local smallness, and the pairing calculation gives the right side. |
| Mapping spaces in either category of presentables | $i+1$ as cores of the last row, with arrows all allowed functors and paths their equivalences. |
| $\mathrm{Pr}^L_i,\mathrm{Pr}^R_i$ as subcategories of $\mathrm{Cat}'_{i+1}$, and P8 families in each degree | $i+2$ as actual subobjects of the classifier or corresponding spaces of families. Coding the classifier or these subobjects at that bound as types uses $i+3$. |

For the bound on small-domain transformation spaces one can use S1's simplex resolution with the square formula on each edge. Fixed-end maps on a simplex are finite limits of small mapping spaces by its relative spines and the mapping formula for arrows, then take a small limit over the simplices. Equivalently compute the space of transformations by the end over the small twisted arrow category. A computation with a genuinely larger input of presentation level $d$ uses $d$ for diagrams at that level and $d+1$ for its classifier. For example if a mapping functor must first land in $\mathcal S_d$, the auxiliary space-valued functor category can use $d+1$, with code at $d+2$. Only the explicit local smallness factorization allows the smaller entries above. Keep collection room above all levels actually used.

There is a further **equivalent presentation** of each category of presentables at $i+1$. By P3 every object is represented by a small $A$ with specified colimit property and a rank below $\theta_i$. The list of all such codes lives at $i+1$, since small categories have codes in $\mathrm{Cat}'_i$. Equivalences of presentable categories are equivalences in either subcategory, as both directions preserve limits and colimits. Thus this list covers all object classes. With the mapping-space bound of the table, apply K0 at $i+1$. This gives a code for a replacement in $\mathrm{Cat}'_{i+1}$ at $i+2$, without identifying it definitionally with the original subobject.

Neither this presentation nor the bound on mapping spaces can in general be reduced to $i$. By P4's free presheaf calculation at the point, $\mathrm{Fun}^L(\mathcal S_i,\mathcal S_i)$ is equivalent to $\mathcal S_i$. Its core has at least $\theta_i$ components from discrete cardinalities below the cut, since the infinite cardinals are cofinal there and the cut is regular. The right side follows by adjoint reversal. Even the object classes of the categories of presentables include the inequivalent well-ordered complete chains $\alpha+1$ for all ordinals $\alpha<\theta_i$. They have joins and are presentable by P3(6), using all objects at a small regular rank above their size. Indeed a filtered diagram at this rank realizes its supremum since a choice of one index per value has a simultaneous upper cone. Mapping from any chain object therefore gives a filtered diagram of truth values whose colimit is true exactly when some stage is true, by filteredness. Equivalences of chains preserve order type.

For the finite non-cumulative reading, package each bound by its own universe and supply comparisons for lifting diagram shapes, small values and cardinal representatives, using K0's common lifts. The small-object recursion requires the small list, component representatives, ordinal and small colimits in P2. The solution diagram needs the small presentation and coherent values of P5. No inaccessible is produced internally. In split use count the actual levels in $n$, including any larger auxiliary used in the expressions, and all proof trees in $p$. With the classifier as a value include $i+2$, and with its type code include $i+3$, before imposing $h\ge\mathrm{max}(n+1,p)$. Retain the frozen frame, safety, certified deduction and dependent realization premises. This is a semantic construction with an explicit size contract.
